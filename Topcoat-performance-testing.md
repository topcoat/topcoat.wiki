Lessons learned while using Chromium Telemetry. Screencast below (http://www.youtube.com/watch?v=U_tigEZW30A)

1. Get the code http://www.chromium.org/developers/how-tos/get-the-code
    * **No building step** or anything of that sort. Just download it in a folder and export an environment variable with that path. In my case `export CHROMIUM_SRC=/home/andrei/chromium/src/`
2. Made it so far? Good. That was the last step.

My first advice would be to have a peak under `/home/andrei/chromium/src/tools/perf/page_sets` at `top_25.json` for instance. It give a good idea about the format under which you can specify the tests.
To run a test cd into `/home/andrei/chromium/src/tools/perf` and run 
`./run_multipage_benchmarks loading_benchmark --browser=system page_sets/top_25.json --allow-live-sites`

This will go through all of the 25 websites defined in top_25.json and test loading time and other related metrics.

Run `./run_multipage_benchmarks --browser=list` to see all available browsers which you can use to test. Could be chrome stable, beta, canary or even chrome for android. There is a guide https://github.com/topcoat/topcoat/wiki/Running-TopCoat-Performance-Test-on-Android for getting chrome for android running with Telemetry.

Run `./run_multipage_benchmarks --browser=system` to see a list with the tests that you can do. I will only be referring to smoothness and loading benchmarks. The metrics they provide are loading time and mean frame time. Mean frame time is 1 / FPS and is a more accurate measurement for scrolling performance. 

There are two tools I have created to help along with the process.
* https://github.com/topcoat/topcoat-grunt-telemetry
* https://github.com/topcoat/topcoat-server

Which I will be discussing in the following screencast.

[![ScreenShot](http://i1.ytimg.com/vi/U_tigEZW30A/hqdefault.jpg)](http://www.youtube.com/watch?v=U_tigEZW30A)