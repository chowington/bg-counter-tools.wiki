The purpose of this script is to pull smart trap data from the Biogents server.

Biogents provides an [API](http://live.bg-counter.com/swagger/#/Captures/exportTrapCapturesForTimeframe) which allows you to request data given an API key, a start date, and an end date. However, currently this API can only send 1000 data points (captures) per trap per API call, so you may not end up getting all of the data in the timeframe you requested. This script handles this limitation by repeatedly performing API calls until you have all of the data that exists for the requested timeframe, then combining the results into a single file (or multiple files, depending on the options passed). Thus it abstracts away the technical limitations of the API from the user and allows arbitrarily large data downloads.

The download script provides a graphical view of its progress that looks similar to the following image.
