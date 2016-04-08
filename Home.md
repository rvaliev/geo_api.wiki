# How to use Geo API.

Firstly, you need to get an API key (link will be available soon).

Then you can use a base url to get json formatted data. (A base URL will do a search by city name in English)

`http://geoapi.ruslan.im/data.php?key=YOUR_API_KEY&data=London`

There are 2 required parameters:
*  key — stands for your API key
*  data — stands for search data


The response will be in JSON format. The json decoded response will look like this:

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
 As you can see there are 17 fields within each array. If you wish to disable some of the fields, then you need to modify a base URL.

For example you don't need **[alternative_names]**, **[latitude]** and **[longitude]**. So the URL will look like this:

`http://geoapi.ruslan.im/data.php?key=YOUR_API_KEY&data=London&altNames=false&cityLatitude=false&cityLongitude=false`

Here is the list of all available parameters:
*  cityId — responsible for [id], which is an internal record id
*  altNames — responsible for [alternative_names], which is a list of alternative names separated by ","
*  cityLatitude — responsible for [latitude], which is a city's latitude
*  cityLongitude — responsible for [longitude], which is a city's longitude
*  countryCode — responsible for [country_code], which is an Alpha-2 code from ISO 3166-1 
*  countryName — responsible for [country_name], which is a full country name
*  cityPopulation — responsible for , which is an 
*  cityTimeZone — responsible for , which is an 
*  cityGmt — responsible for , which is an 
*  cityDst — responsible for , which is an 
*  cityRawOffset — responsible for , which is an 
*  countryDial — responsible for , which is an 
*  currencyNumericCode — responsible for , which is an 
*  currencyAlphaCode — responsible for , which is an 
*  currencyName — responsible for , which is an 
*  isIndependent — responsible for , which is an 


# Querying.

By default all data is being found by name of the city. If, however, there's need to find data by anther parameter, you can add query parameter to the base URL.

For example you want find all cities by alternative name, so your url should look like this:

`http://geoapi.ruslan.im/data.php?key=YOUR_API_KEY&query=findCitiesByAltName&data=Москва`

Here is the list of all available query parameters:

*  findCitiesByCountryName — finds all cities by country name
*  findCitiesByCountryCode — finds all cities by country code
*  findCitiesByAltName — finds all cities by alternative name


# Using with Ajax.

If you want to use this API with jQuery's getJSON(), be sure to add **&jsoncallback=?** to the base URL.