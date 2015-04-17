![Statistic draw](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/Unredd_Statistics_draw.svg)

## Statistics
The ingestion flow will gather information about which Statistics are interested in the just updated layer.

**StatsDef** Resources contain information about which layers every single statistic is interested in. 

*StatsDef* resources contain the complete info for computing the statistics. The statistic action may be parametrized in order to use the layerName, year, month information.

For every statistic run, a corresponding StatsDef Resource is created.

![statistics administration UI screenshoots](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/statistics.png)

## Charts
Charts are built using the outcome of the statistic step. 

**ChartScript** Resources contain information about which Stats every single statistic is interested in. 

Each script will be run by the flow. Scripts may be parametrized in order to use the layerName, year, month information.

Scripts will interact with GeoStore on their own, by reading the **StatsData** Resources and by storing results into **ChartData** Resources.

![charts DRC](https://raw.githubusercontent.com/wiki/slms4redd/utils/img/charts.png)