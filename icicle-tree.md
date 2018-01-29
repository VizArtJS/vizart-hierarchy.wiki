[<img alt="Icicle Tree" src="https://github.com/vizartjs/vizartjs.github.io/blob/master/img/charts/icicle_tree.jpg">](https://vizartjs.github.io/icicle_tree.html)

* [Quick Reference](#quick-reference)
* [API](#api)
# Quick Reference
```javascript
import { IcicleTree } from 'vizart-hierarchy';
import 'vizart-hierarchy/dist/vizart-hierarchy.css';

d3.json("./data/flare.json", (data)=> {
	let chart = new IcicleTree('#chart', {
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
    type: 'icicle-tree',
  },
  color: DefaultCategoricalColor,
};
```
No extra plots config are needed