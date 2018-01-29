[<img alt="Circle Pack" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/circle_pack.jpg">](https://vizartjs.github.io/circle_pack.html)
* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { CirclePack } from 'vizart-hierarchy';
import 'vizart-hierarchy/dist/vizart-hierarchy.css';

const options = {
	data: {
		x: { name: 'School', type: 'string', accessor: 'MX'},
		y: { name: 'Book Borrowings', type: 'number', accessor: 'MY'},
	},

	plots: {
		titleFn: (d)=> { return 'Total: ' + d + ' borrowings'}
	}
};


let chart = new VizArtHierarchy.CirclePack('#chart', options);
$.getJSON('./data/library.json', function(data){
	chart.render(data);
	chart.createLegend('#legendCircles');
});
	
```
# API
Default options:
```javascript
{
    chart: {
        type: 'circle-pack',
        margin: NoMargin,
    },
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
## plots.padding
padding of circles
## circleColors
colors fo circle. must be identical to levels of your hierarchical data.
## mainTextColor
Color of labels
## titleFont
main label font
## titleFn
how to show title for aggregated results within each circle
## bodyFont
bar chart font
## barChartHeight
bar chart height
## barChartHeightOffset
bar chart offset