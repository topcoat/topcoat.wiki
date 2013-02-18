Work in progress - stay tuned

# Chrome telemetry investigation
[Chrome telemetry](http://www.chromium.org/developers/telemetry) offers some nice ways to measure performance, but limited to Chrome browsers (for now). 
In essence, chrome telemetry is a python framework on top on chrome remote debugging protocol, which can be used to script the browser. It can also start/stop browsers for a complete automation. 

## Installing telemetry
Unfortunately, the telemetry code has some nasty dependencies on the chromium codebase - my attempt to extract only the telemetry code for simpler use in topcoat have failed. Extracting the full chromium codebase is necessary. 

The telemetry framework is located under `src/tools/telemetry`, and chromium's performance tests are under `src/tools/perf`. In order to run our own tests or augment the telemetry framework (by adding new Actions, for example) we'll need to copy them under these folders. For this reason, I'm thinking to use the same folder names as chromium (telemetry and perf_tests). 

## Measuring performance with telemetry
A telemetry test is essentially any sub-class of `multi_page_benchmark.MultiPageBenchmark`. Take a look at `LoadingBenchmark` (in `src/tools/perf/loading_benchmark.py`) and `SmoothnessBenchmark` (in `src/tools/perf/smoothness_benchmark.py`) - these two tests are of particular importance for us. 

There are two ways the telemetry tests measure performance: by using the Timeline API and events in WebKit remode debugger protocol (`LoadingBenchmark`), and by using Chromium's rendering benchmark system for GPU (`SmoothnessBenchmark`). 

To measure performance using the timeline API, a telemetry benchmark needs to call `tab.StartTimelineRecording()` before performing the action to be measured, and `tab.StopTimelineRecording()` when that action is complete. The events received between these two calls are recorded into `tab.timeline_model.GetAllEvents()`. `LoadingBenchmark` is the best example for this kind of testing. It starts collecting timeline data on the `WillNavigateToPage` notification, and ends it when `onLoad` DOM event is received. The events are then processed to calculate the benchmark metrics. 

To measure data using Chromium's rendering benchmark system for GPU, the browser needs to be starte with some special flags: `--enable-gpu-benchmarking` and `--enable-threaded-compositing` (`SmoothnessBenchmark` does this automatically for you - look for `CustomizeBrowserOptions`). When started with the `--enable-gpu-benchmarking` flag, the browser exposes a global called `window.chrome.gpuBenchmarking`, which exposes the actual data in a property called `renderingStats`. Look at `SmoothnessBenchmark` (in `smoothness_benchmark.py`) to see it in action; it's also described [here](http://www.chromium.org/developers/design-documents/rendering-benchmarks)



## Using telemetry for TopCoat

TBD - working on it