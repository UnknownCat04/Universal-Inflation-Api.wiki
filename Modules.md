This will be an overview of all modules, with an explanation of what modules do, and broken up into subsections for each available module

This page is a WIP, if a module is not present, I have not added it in yet

***

# animationBloat.lua

## Modules
### Animation Bloat
`UNInf.animbloat:new(infAnim, time, conditionals)`
* InfAnim - [REQUIRED][ANIMATION] What animation is used to represent your inflation
* Time - [7][NUMBER] How many ticks does it take to fully update the inflation animation
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification and calling its functions

functions:
* `:hotSwap(new)` - Changes the bloat animation of this module to the provided animation

### Animation Overbloat
`UNInf.animoverbloat:new(infAnim, time, conditionals)`
* InfAnim - [REQUIRED][ANIMATION] What animation is used to represent your overinflation
* Time - [7][NUMBER] How many ticks does it take to fully update the inflation animation
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification and calling its functions

functions:
* `:hotSwap(new)` - Changes the overbloat animation of this module to the provided animation

# modelSwap.lua
## Modules
### Model Swap Inflation
`UNInf.modelSwapInflation:new(newModel, origModel, infAnim, minInf, maxInf, conditionals)`
* newModel - [REQUIRED][MODEL PART] What model should this module swap to when you inflate enough?
* origModel - [REQUIRED][MODEL PART] What model should this module swap away from when you inflate enough?
* infAnim - [ANIMATION] Plays the animation when the swap occurs. Can be nil for no animation
* minInf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* maxInf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

***
