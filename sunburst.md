[<img alt="Sunburst" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/sunburst.jpg">](https://vizartjs.github.io/sunburst.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { sunburst } from 'vizart-hierarchy';
import 'vizart-hierarchy/dist/vizart-hierarchy.css';

d3.json("./data/flare.json", (data)=> {
	const chart = sunburst('#chart', {
		chart: {
			margin: {
				top: 40,
				bottom: 40,
				left: 0,
				right: 0
			},
		},
	});

	chart.render(json);
});
```
# API
Default options:
```javascript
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
## plots.drawLabels
draw sunburst labels? true by default