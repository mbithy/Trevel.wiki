# Welcome to Trevel!!
Trevel the smartest provably fair bot for [Freebitco.in](http://freebitco.in/?r=856671) in this document you will learn how to use Trevel, how to train networks, save trained networks and load a saved network.

# Simple Start
1. Open [Freebitco.in](http://freebitco.in/?r=856671)
2. Navigate to MULTIPLY BTC
3. Open DevTools in your browser (F12-Chrome)
4. Copy and paste everything in the file DQ-Trevel.js

**setting up Trevel for live betting**

In Trevel there are many settings you can modify but we will start with the simplest that follow after 4 above
**Basic Settings**

```js
//type all this in console press enter after every line
env.maxBet=0.1;// set your maximum bet in BTC
env.minBet=0.00000002;//set your minimum bet in BTC cannot be less than 0.00000001
env.showEvery=100;//Log betting info to console after
env.seedEvery=100;//change seed after n bets
env.useMartingale=true;// martingale?
env.martingaleMultiplier=2;//multiplier used to increase balance on loose
env.stop=false;//start betting
```

and you are done, watch the BTC pile up!!
