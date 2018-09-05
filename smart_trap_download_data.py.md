# Description
The purpose of this script is to pull smart trap data from the Biogents server.

Biogents provides an [API](http://live.bg-counter.com/swagger/#/Captures/exportTrapCapturesForTimeframe) which allows you to request data given an API key, a start date, and an end date. However, currently this API can only send 1000 data points (captures) per trap per API call, so you may not end up getting all of the data in the timeframe you requested. This script handles this limitation by repeatedly performing API calls until you have all of the data that exists for the requested timeframe, then combining the results into a single file (or multiple files, depending on the options passed). Thus it abstracts away the technical limitations of the API from the user and allows arbitrarily large data downloads.

# Graphical Display
The download script provides a graphical view of its progress that looks similar to the following image.

![Download graph](https://github.com/chowington/bg-counter-tools/blob/darwin/download_graph.png?raw=true)

In the graph, time goes from left to right, with the requested start time at the far left and the requested end time at the far right. The graph can be interpreted as follows:
* The long numbers at the left are trap IDs that were detected in the initial request.
* The amount of data collected for each trap is represented by the solid horizontal bars. Thus if you requested data from 2018-01-01 (Jan. 1) to 2018-03-01 (Mar. 1) and one of the trap bars is at halfway, then the script currently has data up to about 2018-02-01 (Feb. 1) for that trap.
* The green bars represent data that has already been collected from previous requests.
* The white bars represent new data collected from the request that just finished.
* The vertical bar in the middle marks the beginning of the timeframe that the next request is asking for (the next request always asks for the data from that time to the very end).
* The numbers at the right are the number of new data points (captures) that were received for each trap from the last request.