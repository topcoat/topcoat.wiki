Work in progress - stay tuned

# Chrome telemetry investigation
[Chrome telemetry](http://www.chromium.org/developers/telemetry) offers some nice ways to measure performance, but limited to Chrome browsers (for now). 
In essence, chrome telemetry is a python framework on top on chrome remote debugging protocol, which can be used to script the browser. It can also start/stop browsers for a complete automation. 

## Installing telemetry
Unfortunately, the telemetry code has some nasty dependencies on the chromium codebase - my attempt to extract only the telemetry code for simpler use in topcoat have failed. Extracting the full chromium codebase is necessary. 

The telemetry framework is located under src/tools/telemetry, and chromium's performance tests are under src/tools/perf_tests. In order to run our own tests or augment the telemetry framework (by adding new Actions, for example) we'll need to copy them under these folders. For this reason, I'm thinking to use the same folder names as chromium (telemetry and perf_tests). 

## Measuring performance with telemetry
