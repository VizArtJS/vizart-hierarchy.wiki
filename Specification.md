* [Circle Pack](#circle-pack)
* [Sunburst](#sunburst)
* [Icicle Tree](#icicle-tree)
* [Weighted Tree](#weighted-tree)


## Circle Pack
```
{
    chart: {
        type: 'circle-pack',
        margin: NoMargin,
    },
    color: DefaultCategoricalColor,
    renderer: 'canvas',
    data: {
        x:  { name: 'dimension', type: 'string', accessor: 'MX'},
        y: { name: 'metric', type: 'number', accessor: 'MY'},
    },
    plots: {
        padding: 20,
        circleColors: ['#bdd7e7',
            '#6baed6',
            '#3182bd',
            '#08519c'],
        mainTextColor: [74, 74, 74],//"#4A4A4A",
        titleFont: "Oswald",
        titleFn: (d)=> { return 'Total ' + d},
        bodyFont: "Merriweather Sans",
        barChartHeight: 0.7,
        barChartHeightOffset: 0.15
    }
}
```

## Sunburst
```
{
    chart: {
        type: 'sunburst',
        margin: NoMargin
    },
    color: DefaultCategoricalColor,
    plots: {
        drawLabels: true
    }
}
```

## Icicle Tree
```
{
    chart: {
        type: 'icicle-tree',
        margin: NoMargin
    },
    color: DefaultCategoricalColor
}
```

## Weighted Tree
```
{
    chart: {
        type: 'weighted-tree',
        margin: NoMargin
    },
    color: DefaultCategoricalColor,
    plots: {
        mode: 'tree',
        branchPadding: -1,
        fixedSpan : -1,
        nodeOpacity: 0.4,
        nodeStrokeOpacity: 0.6,
        linkOpacity: 0.35,
        textOffset: 12
    }
}
```