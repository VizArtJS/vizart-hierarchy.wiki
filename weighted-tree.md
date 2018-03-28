[<img alt="Weighted Tree" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/weighted_tree.jpg">](https://vizartjs.github.io/weighted_tree.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { weightedTree } from 'vizart-hierarchy';
import 'vizart-hierarchy/dist/vizart-hierarchy.css';

d3.json("./data/flare.json", (data)=> {
	const chart = weightedTree('#chart', {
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
const DefaultOptions = {
  chart: {
    type: 'weighted-tree',
  },
  color: DefaultCategoricalColor,
  plots: {
    mode: 'tree', // tree or cluster
    branchPadding: -1,
    fixedSpan: -1,
    nodeOpacity: 0.4,
    nodeStrokeOpacity: 0.6,
    linkOpacity: 0.35,
    textOffset: 12,
  },
};
```
## mode
draw a tree or cluster. could be 'tree' and 'cluster'. 'tree' by default
## branchPadding
branch padding. -1 by default
## fixedSpan
fixed span. -1 by default
## nodeOpacity 
node opacity. 0.4 by default 
## nodeStrokeOpacity
node outer stroke opacity. 0.6 by default.
## linkOpacity
link opacity. 0.35 by default.
## textOffset
text offset. 12 by default.