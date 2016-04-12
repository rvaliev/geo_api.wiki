# How to use Geo API.

***
_**NOTE: This api is currently in dev mode — don't use it in production.**_
***

Firstly, you need to get an API key [HERE](http://geoapi.ruslan.im).

There are two ways to search for data:

1. Using autocomplete — returns list when data parameter contains >= 3 characters.
2. Using a full match pattern — returns list when data parameter is fully matched.

# Using autocomplete.

For search data by autocompletion use following base URL:

`http://geoapi.ruslan.im/v1/autocomplete.php?key=YOUR_API_KEY&data=Lond`

There are 2 required parameters:
*  key — stands for your API key
*  data — stands for search data


The response in this example will be a JSON object with cities whose name starts with 'Lond' and the JSON decoded output will look like this:

``````Array
(
    [0] => Array
        (
            [name] => London
            [id] => 9834
            [alternative_names] => Landona,London,Londonas,Londono,YXU,leondeon,lndn,lndn  antaryw,londoni,lun dui,lun dun,lwndwn,rondon,Лондон,לונדון,لندن,لندن، انتاریو,لندن، اونٹاریو,ლონდონი,ロンドン,伦敦,런던
            [latitude] => 42.98339
            [longitude] => -81.23304
            [country_code] => CA
            [country_name] => Canada
            [population] => 346765
            [time_zone] => America/Toronto
            [gmt] => -5.0
            [dst] => -4.0
            [raw_offset] => -5
            [country_dial] => 1
            [currency_numeric_code] => 124
            [currency_alphabetic_code] => CAD
            [currency_name] => Canadian Dollar
            [is_independent] => Yes
        ) ... ... ...
``````
There are 17 fields within each array. If you wish to disable some of the fields, then you need to modify the base URL.

For example you don't need **[alternative_names]**, **[latitude]** and **[longitude]**. So the URL will look like this:

`http://geoapi.ruslan.im/v1/autocomplete.php?key=YOUR_API_KEY&data=London&altNames=false&cityLatitude=false&cityLongitude=false`

Here is the list of all available parameters:
*  **cityId** — responsible for [id], which represents an internal record id
*  **altNames** — responsible for [alternative_names], which represents a list of alternative names separated by ","
*  **cityLatitude** — responsible for [latitude], which represents a city's latitude
*  **cityLongitude** — responsible for [longitude], which represents a city's longitude
*  **countryCode** — responsible for [country_code], which represents an Alpha-2 code from ISO 3166-1 
*  **countryName** — responsible for [country_name], which represents a full country name
*  **cityPopulation** — responsible for [population], which represents a city's population
*  **cityTimeZone** — responsible for [time_zone], which represents an alphabetic time zone
*  **cityGmt** — responsible for [gmt], which represents a Greenwich Mean Time
*  **cityDst** — responsible for [dst], which represents a Daylight saving time 
*  **cityRawOffset** — responsible for [raw_offset], which represents a raw time offset without DST
*  **countryDial** — responsible for [country_dial], which represents a country code from ITU-T recommendation E.164, sometimes followed by area code
*  **currencyNumericCode** — responsible for [currency_numeric_code], which represents an ISO 4217 currency numeric code
*  **currencyAlphaCode** — responsible for [currency_alphabetic_code], which represents an ISO 4217 currency alphabetic code
*  **currencyName** — responsible for [currency_name], which represents an ISO 4217 currency name
*  **isIndependent** — responsible for [is_independent], which represents a country status, based on the CIA World Factbook




By default all data is being found by name of the city in English. If, however, there's need to find data by another parameter, you can add **query** parameter to the base URL.

For example you want find all cities by alternative name, so your url should look like this:

`http://geoapi.ruslan.im/v1/autocomplete.php?key=YOUR_API_KEY&query=findCitiesByAltName&data=Москва`

There is just 1 extra query available in autocompletion mode: **findCitiesByAltName**





# Using a full match pattern.

For search data by full match pattern use following base URL:

`http://geoapi.ruslan.im/v1/fullmatch.php?key=YOUR_API_KEY&data=London`

There are 2 required parameters:
*  key — stands for your API key
*  data — stands for search data

The response in this example will be a JSON object with cities whose name matches to 'London'.

To disable some of the returned fields in JSON object, use the same parameters as in 'Autocomplete' section.


## Querying in full match mode.

Querying here happens the same way as described in 'Autocomplete' section but there are more available queries. 

Here is the list of all available query parameters:

*  **citiesByCountryName** — finds all cities by country name
*  **citiesByCountryCode** — finds all cities by country code
*  **countriesByCurrencyCode** — finds all countries by currency code
*  **getAllCountries** — just returns list of all countries (using this query the data parameter is not required)


# Limiting cities by city population

If you want to limit cities founded by city population add &population=[amount] to the base url.

For example you need the search to be done by taking in account cities with the population >= 10000. Then add **&population=10000** to the base url.

# Using with Ajax.

If you want to use this API with jQuery's getJSON(), be sure to add **&jsoncallback=?** to the base URL.