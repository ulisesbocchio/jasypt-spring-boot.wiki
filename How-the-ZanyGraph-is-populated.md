ModelSimulationResult is created, using the currently selected symbol in SimulationBean, and passing it the desired EMA days for running the simulation.

The current xhtml's **setSimulationResult([jsonObject](https://github.com/ulisesbocchio/jasypt-spring-boot/wiki/Format-of-data-for-ZanyGraph))** javascript function is called with the result of the simulation.

Our List<StockInfo> POJOs end up mapping to JSON objects as described above, as candlestick JSON objects. Since lines are associated with dates, **candlesticks also contain points of other lines as a convenience container**.  Lines render well when drawn by connecting dates, while iterating the dates.

The **EmaAnalyzer** will simulate a given symbol with the **EmaTradingModel **using the **emaDays** value returned by the **SimulationBean**'s property **emaDaysForSimulation**.  Since the container object is the candlestick, any items that are added to the graph are also passed into the **simulate** method, for the same convenience. The simulate method is perhaps badly named, because base graphs can be created by calling simulate, but without running any simulation (TODO).  For now, the only item added is a generic `List<Line> lineInfoArray`.

The **simulate** method will inject properties for each type of line into the **candlestick** container (which, recall is just a JSON object of **candlesticksarray**). The **candlestick** now contains more information than a candlestick should, so we may rename this container to **DailyInfo** in the near future for clarity.  A candlestick is a logical subset of the info available in DailyInfo without loss of functionality. For each EMA line in lineInfoArray, a JSON object will exist of type "EMA" and it will contain these properties [name, type, emaDays, lineDash, color]

The list of lines is populated by the **simulationBean**, which is our managed bean.