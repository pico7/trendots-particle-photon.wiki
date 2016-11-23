## Config items

* **Trendots trendots(isDebug)** - Instantiates the Trendots library, the isDebug determines if debug information will be outputted to the serial port.

## API

* **trendots.post("")** - The action of sending data to trendots, this function will return true if successful 

Here is how the data should be formated:
{\"valueA\": \"4\", \"valueB\": \"55\", \"valueC\": \"55\"}

_you can add as many values as you wish; you will need to map those later in [Trendots.com](https://www.trendots.com)_

