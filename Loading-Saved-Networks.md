1. Make sure that your `var spec = {}` match what you trained with
2. Procedure just like [Simple Start](https://github.com/mbithy/Trevel/wiki/Simple-Start) but before you set `env.stop=true` do

```js
var netString='copy paste your network model here';
var netObject=JSON.parse(netString);
agent.fromJSON(netObject);
```