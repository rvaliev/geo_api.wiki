How to use Geo API.

Firstly, you need to get an API key [HERE](http://geoapi.ruslan.im).

Then you can use a base url to get json formatted data. (A base URL will do a search by city name in English)

`http://geoapi.ruslan.im/data.php?key=R3TQK6GqMeGO7pLRVFlFmpPHuAwb45cyqBWIxqc&data=London`

There are 2 required parameters:
*  key — stands for your API key
*  data — stands for search data


The json decoded response will look like this:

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

`http://geoapi.ruslan.im/data.php?key=R3TQK6GqMeGO7pLRVFlFmpPHuAwb45cyqBWIxqc&data=London&altNames=false&cityLatitude=false&cityLongitude=false`

Here is the list of all available parameters:
*  cityId
*  altNames
*  cityLatitude
*  cityLongitude
*  countryCode
*  countryName
*  cityPopulation
*  cityTimeZone
*  cityGmt
*  cityDst
*  cityRawOffset
*  countryDial
*  currencyNumericCode
*  currencyAlphaCode
*  currencyName
*  isIndependent




