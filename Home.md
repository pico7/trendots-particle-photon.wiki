## Properties

* **isDebug:** determines if debug information will be outputted to the serial port.

_The constructor also takes this parameter on instantiation ie: Trendots trendots(isDebug)_

***

## Functions

* **bool post(String data)** - sends data to Trendots, this function will return true if successful 

Here is how the data should be formated:
{\"valueA\": \"4\", \"valueB\": \"55\", \"valueC\": \"55\"}

_you can add as many values as you wish; you will later need to map those in [Trendots.com](https://www.trendots.com)_

