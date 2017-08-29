To figure out the API, use [this documentation](http://wiki.open311.org/GeoReport_v2/) along with the example URL below to build a request. You can just paste these URLs into your browser, or run them with `curl` on the command line.

The GET requests do not require a key.

You can get XML in addition to JSON but who wants that.
## Request to show all the possible services
`http://311t.austintexas.gov/open311/v2/services.json`

This endpoint will return JSON including all the codes for each type of service request. For instance, a pothole repair request has the code 53606226844eedb146000267.

## Request to show recent service requests
`http://311t.austintexas.gov/open311/v2/requests.json?start_date\=2017-07-01T00:00:00Z\&end_date\=2017-08-28T00:00:00Z\&status\=open\&service_code\=53606226844eedb146000267`

Here we have to hit the endpoint `requests.json`, start the parameters with `?`, and then provide our additional parameters. Without the `service_code` at the end, we'll get back all the service requests people have made to the City of Austin, for anything. 

Currently I am getting back fewer requests than I expected, based on a comparison with [this spreadsheet](https://data.austintexas.gov/Government/Pothole-Repair/fmm2-ytyt).