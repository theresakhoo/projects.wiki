## Requirements
* Using React.js and Node.js, create a Single Page Application that will return the values for a property for each locale
* Input : property name
* Output : list of all locales for which the property exists, and the corresponding value
* Suggest a good UI format to show the data
* Additional features
  * Option to dedupe the data - show all countries with the same property value
    * For example,
        * "value" - country1, country2, country3
        * "value" - country 4, country5 
  * Option to add a new column (ie show data for a new property)
  * Option to delete a column (ie hide/delete the data for a property)
* Add tests to assert it works

### Source for data - COW
* Get COW Property
  * https://github.paypal.com/NodeInfra/node-locale#paypal-country-specifics-or-cow
* Get list of Countries from Griffin
  * https://github.paypal.com/Globalization-R/griffin-paypal#allsupportedcountries
* http://griffin.paypalcorp.com/countryprops#countryData/BR
* https://github.paypal.com/NodeTest/locale-dev-cdbs
* [Get Country List](http://griffin.paypalcorp.com/#playground/en_US-US/var%20griffin%20=%20locality.griffin,%0A%09metadata%20=%20griffin.metadata,%0A%09territoryCodeList%20=%20metadata.allSupportedCountries(),%0A%09territoryNameList%20=%20%5B%5D;%0AterritoryCodeList.sort(function%20(a,%20b)%20%7B%0A%09return(metadata.territoryNameSortKey(a)%20-%20metadata.territoryNameSortKey(b));%0A%09%7D).forEach(function%20(territoryCode)%20%7B%0A%09%09territoryNameList.push(%7Bcode:%20territoryCode,%20name:%20metadata.territoryName(territoryCode)%7D);%0A%09%7D);%0Areturn%20territoryNameList;)

### Sample behavior
1.  Show by Country
    * Input property = "countryGroup"   
    * Output
      * AD = "grpB"
      * AG = "PPZ"
      * DE = "localized"
      * etc   

2.  Deduped
    * Input property = "countryGroup"   
    * Output
      * grpB = "AD, AE, AR, etc"
      * grpA = "AI, AM, AN, etc"
      * PPZ = "AL, BA, BB, etc"
      * etc