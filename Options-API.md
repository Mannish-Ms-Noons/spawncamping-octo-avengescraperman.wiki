In order to get an options chain for a ticker you should follow the format below:
http://www.google.com/finance/option_chain?q=GOOG&expd=22&expm=5&expy=2015&ei=&output=json
```javascript
var ticker;
var expiryDay;
var expiryMonth;
var expiryYear;
var url = "http://www.google.com/finance/option_chain?q="
    + ticker 
    + "&expd=" 
    + expiryDay
    + "&expm="
    + expiryMonth
    + "&expy="
    + expiryYear
    + "&ei=&output=json";
```