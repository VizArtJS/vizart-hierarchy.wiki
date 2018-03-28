[<img alt="Sequential Sunburst" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/sequential_sunburst.jpg">](https://vizartjs.github.io/sequential_sunburst.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { sequentialSunburst, buildHierarchy } from 'vizart-hierarchy';
import 'vizart-hierarchy/dist/vizart-hierarchy.css';

d3.text("./data/visit-sequences.csv", (text)=> {
	const csv = d3.csvParseRows(text);
	const json = buildHierarchy(csv);

	const sunburst = sequentialSunburst('#chart', {
		chart: {
			margin: {
				top: 40,
				bottom: 40,
				left: 0,
				right: 0
			},
		},
                uiConfig: {
		    sequence: '#sequence',
		    explanation: '#explanation',
		    percentage: '#percentage'
	        }
	},);

	sunburst.render(json);
	sunburst.drawLegend('#legend')
});
```
# API
Default options:
```javascript
const DefaultOptions = {
  chart: {
    type: 'sequential-sunburst',
  },
  plots: {
    breadcrumb: { w: 75, h: 30, s: 3, t: 10 },
    legendMargin: { w: 75, h: 30, s: 3, r: 3 },
  },
};
```
## constructor uiConfig
```javascript
{
    sequence: '#sequence',
    explanation: '#explanation',
    percentage: '#percentage'
}
```
* sequence: id of sequence div
* explanation: id of explanation div
* percentage: id of percentage div
## breadcrumb
breadcrumb size
## legendMargin
legend size
