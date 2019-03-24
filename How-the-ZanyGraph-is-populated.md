ModelSimulationResult is created, using the currently selected symbol in SimulationBean, and passing it the desired EMA days for running the simulation.

The current xhtml's **setSimulationResult([jsonObject](https://github.com/ulisesbocchio/jasypt-spring-boot/wiki/Format-of-data-for-ZanyGraph))** javascript function is called with the result of the simulation.

Our List<StockInfo> POJOs end up mapping to JSON objects as described above, as candlestick JSON objects. The 