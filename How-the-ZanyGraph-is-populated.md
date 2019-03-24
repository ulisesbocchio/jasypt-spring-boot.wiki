ModelSimulationResult is created, using the currently selected symbol in SimulationBean, and passing it the desired EMA days for running the simulation.

The current xhtml's **setSimulationResult([jsonObject](https://github.com/ulisesbocchio/jasypt-spring-boot/wiki/Format-of-data-for-ZanyGraph))** javascript function is called with the result of the simulation.

Our List<StockInfo> POJOs end up mapping to JSON objects as described above, as candlestick JSON objects. Since lines are associated with dates, **candlesticks also contain points of other lines as a convenience container**.  Lines render well when drawn by connecting dates, while iterating the dates.

The **EmaAnalyzer** will simulate a given symbol with the **EmaTradingModel **using the **emaDays** value returned by the **SimulationBean**'s property **emaDaysForSimulation**.  As such, any items that are added to the graph are passed into the **simulate** method. For now, the only item added is a generic **List<Line> lineInfoArray**.

The **simulate** method will inject properties for each type of line into the **candlestick** container (which, recall is just a JSON object of **candlesticksarray**). For each EMA line in lineInfoArray, a property "EMAN" will exist where N is the number of days in that line's moving average. Properties of that line are: []