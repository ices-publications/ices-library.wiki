[Info on the figshare API documentation page](https://docs.figshare.com/#stats_breakdown).

Basic HTTP authorization is needed for this (separate from auth token - get it from support).

Other ways of doing this but here is guidance using [Postman](https://www.postman.com/home).

## Making the request on Postman

* Create a GET request using endpoint ([endpoint format](https://docs.figshare.com/#stats_breakdown_endpoint_format))

`https://stats.figshare.com/ices-library/breakdown/{granularity}/{counter}/{item}/{item_id}`

* Make sure basic authorization is added.

![image](https://github.com/ices-publications/ices-library/assets/79839504/45659293-2f47-46de-8c3e-bda43d6abd21)

* Save the request and Send. The response will display in JSON in the lower window. In the right-hand corner there are 3 dots for 'View more actions', so select _Save response to file_ from there.

## Displaying the results

* When the file downloads, open a blank Excel sheet and navigate to _Get Data_ > _From File_ > _From JSON_.
* Open the response file and in Power Query Editor click through the Record entries until you get to the level you want (by country totals or cities), _Convert to table_ then _Close and load_.
* You'll then have a list of geo breakdown of total views for the item.

![image](https://github.com/ices-publications/ices-library/assets/79839504/fdd63bf6-f255-467d-a39d-f8b4f9f8db53)

 