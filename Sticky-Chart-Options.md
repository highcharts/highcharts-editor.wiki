In some cases, it makes sense to enforce strict option overrides.

This could be in cases where e.g. the export server URL should point to a private server, where the credits settings should always display certain information, or where the appearance should be "hard set".

This can be achieved by setting the global `stickyChartProperties` option by calling `highed.option('stickyChartProperties', {..});`. Any options passed into the second argument will be merged into the chart options with a precedence.