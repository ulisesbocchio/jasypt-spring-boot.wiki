Line types are defined by an array of lines (if any).  This will tell the rendering engine to look for a property called "EMA10" under candlesticks and connect their dots on the graph.

Line types are defined by an array of lines (if any).  This will tell the rendering engine to look for a property called "EMA10" under candlesticks and connect their dots on the graph.

``` 
{
	"company": { 
	 	"symbol:"TNDM", 
	 	"name":"Tandem", 
	 	"marketCategory":"cat", 
	 	"testIssue":0, 
	 	"goodStatus":1, 
	 	"roundLot":100
		},
	"lines" : [
		"EMA10" : {
                        "type" : "EMA",
                        "emaDays" : 10,
			"lineDash" : [5,15],
			"color" : "blue"
		}
	],
	"candlesticksArray": [
			{
				"close": 50.89,
				"date": date,
				"high": 51.88,
				"low": 50.11,
				"open": 51.79,
				"EMA10" : 51.22,
				"accountSnapshot": {
									
				},
				"action": "buy",
				"reason": "blah blah reason for buying."
			},...
	 ]
}
```