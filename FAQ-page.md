## Frequently Asked Questions

**Q.1: Page load timing should be full page load or 1st element in waterfall?**  
A.1: This is a topic of much debate and open to different interpretations. At GoDaddy, we measure "Page Load Time" as the moment the browser starts the `onload` event. Per the W3C navtiming [processing model](https://www.w3.org/TR/navigation-timing/#processing-model), this would be the `loadEventStart` event. Where this event occurs in the waterfall depends heavily on the loading order of the page's resources. Measuring the "1st resource in the waterfall" is not a good representation of the user experience. The 1st resource is often times a CSS file that will be used to render the page but the page still needs to fetch other resources such as images and fonts to actually render something meaningful in the browser. The `onload` event has traditionally been a good measurement but with the increasing popularity of Single Page Apps/Web Apps, the focus is shifting to metrics like "first meaningful paint" and "visual complete".

**Q.2: What are "75th percentile of Actual PLT" and "75th percentile of Baseline" in the Kibana charts**  
A.2: All of the metrics shown in Kibana's visualizations (chart, table, etc.) are statistical aggregates. WHen a dashboard is pulled up, Kibana will query Elasticsearch for the metrics that are defined in each visualization, along with any filters that have been applied, and it will ask elasticsearch to calculate the statistical aggregations for the time range that is selected in the upper right corner. In the case of tables, this results in a single value, per metric, per row - for example, the 75th percentile. In the case of charts, Kibana will automatically determine the time intervals and you will see a value, per metric, per time-interval.

**Q.3: What are the most important graphs to show to management**  
A.3: Of course, this is subjective and depends on the point you're trying to convey. Generally, the "SLA vs Actual" chart, the "Pass vs. Fail" chart show progress over time. The list of URLs and PLT table can be used to stack-rank URLs and identify potential problem cases.

**Q.4: At what point is the JS injected and the result obtained?**  
A.4: The best time to inject the JS code (obtained from the `injectjs` API) is after a page has **fully loaded**. You can perform a visual check (`isElementVisible()`) or functional assert before you inject the code to ensure that the page is (a) the expected page and (b) fully loaded. Keep in mind that the injected JS also collects all of the resources from the browser. If you inject the code too early, you may not see a complete waterfall. If you are also setting a "visual complete" mark, you definitely want to inject the JS _after_ setting the mark.

**Q.5: How is the baseline calculated?**  
A.5: When you submit a result to the API using the `navtiming`, `usertiming` or `apitiming` APIs, the API will build the baseline query based on the following:
- The URL of the current result
- The metric being validated (`pageLoadTime` or `visualCompleteTime` - set in the `sla` key)
- Different baseline settings (days, percentile, padding, etc.)
- Information set in the `log` key

Example:
```
"baseline" : {
  "days": 7,
  "perc": 75,
  "padding": 1.2,
  "incl": {
    "browser": "_log_",
    "env_target": "_log_"
  }
}
```

Will get the 75th percentile of the sla metric, based on the last 7 days, filtered on the current URL AND on the browser and env_target that are set in the log key. So if the log key has `browser: "Chrome"` and `env_target="PROD"` then those values will be used as filters in the baseline query.

**Q.6: How do "{sla: pageLoadTime: }}" and the baseline interact?**  
A.6: The metric `pageLoadTime` is what the API will get the baseline for. See also Q.5

**Q.7: What's the best way to troubleshoot and/or "sanity check" your data?**  
A.7: There are different options, depending on how precise you want to be:
- Turn on the `debug` and `esTrace` flags. This assumes that you can see & review the APIs response. The `debug` messages will provide additional data about whether the baseline was successful, what was calculated and whether the baseline or the "flat sla" was used as the ultimate threshold.
- Run queries directly against elasticsearch. You can use the "Dev Tools" tab in Kibana. This requires some knowledge of the Lucene query language but you can copy the "SEARCH query" from the `esTrace` output.

**Q.8:  config.yaml parameters info**  
A.8:'**common parameters**' section in the documentation of the API: https://github.com/godaddy/timings/blob/master/README.md#common-parameters-navtiming-usertiming-and-apitiming

**Q.9: WARNING: The HOSTNAME variable is not set. Defaulting to a blank string**  
A.9: Refer to solution mentioned in https://github.com/Verkurkie/timings-docker/issues/3

**Q.10: elasticsearch exited with code 1, timings exited with code 124**  
A.10: Refer to solution mentioned in https://github.com/Verkurkie/timings-docker/issues/4

**Q.11: import script `import.py` running from docker host vs inside elasticsearch container**  
A.11: Refer to solution mentioned in https://github.com/Verkurkie/timings-docker/issues/5

  >> UPDATE, the import.py script is now obsolete. The API will check for presence of 
     Kibana items on startup and import as needed

**Q.12: How & where the results get saved**  
A.12: Refer to solution mentioned in https://github.com/Verkurkie/timings-docker/issues/6

**Q.13: Steps to do after fetching new code change**  
A.13: stop container, delete container and delete respective image.
* Refer to solution https://github.com/Verkurkie/timings-docker/issues/12#issuecomment-347225262
* https://github.com/Verkurkie/timings-docker/issues/8#issuecomment-342291158

**Q.14: Is is possible to capture just one of the element load time in waterfall**  
A.14: https://github.com/Verkurkie/timings-docker/issues/8#issuecomment-341485001

**Q.15: baseline Parameters**  
A.15: https://github.com/godaddy/timings/wiki/The-baseline-parameter

**Q.16: waterfall data is not matching between kibana and chrome browser**  
A.16: https://github.com/Verkurkie/timings-docker/issues/15

**Q.17: Updating your docker compose environment**  
A.17: https://github.com/Verkurkie/timings-docker/wiki/Updating-your-docker-compose-environment

**Q.18: Check version of timings container version**  
A.18: check current version of container
- https://hub.docker.com/r/mverkerk/timings/tags/
- Goto http://localhost/ > click on /health end point > Click on Try it out > 
  click on Execute > check version number in response body

**Q.19: timings command, how to use ?**  
A.19: The timings command is only used in the NPM install method
- https://github.com/godaddy/timings/issues/3#issuecomment-350959898

**Q.20: Website Perceived Performnace & tips for improving pageLoadTime**  
A.20: https://github.com/godaddy/timings/issues/9
- Refer to comment dated 22nd Dec 2017

**Q.21: Which data is captured by "inject_code" from browser ?**  
A.21: https://github.com/godaddy/timings/issues/18

**Q.22: waterfall link points to localhost instead of IP Address of kibana**  
A.22: You need to fix this through kibana settings. 
- https://github.com/Verkurkie/timings-docker/issues/23     

**Q.23: Capturing performance data on various network speed & mobile browsers**  
A.23 Refer to comment https://github.com/godaddy/timings/issues/17#issuecomment-362664588