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

# partSwap.lua
## Modules
### Model Part Inflation
```
parts = {
  --Inflation parts go here
}
UNInf.modelpartInflation:new(parts,infAnim, minInf, maxInf, conditionals)
```
* Parts - [REQUIRED][TABLE] What parts should this module toggle on when you're inflated enough?
* Inf Anim - [ANIMATION] Plays the animation when the toggle occurs. Can be nil for no animation
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

# modelSwap.lua
## Modules
### Model Swap Inflation
`UNInf.modelSwapInflation:new(newModel, origModel, infAnim, minInf, maxInf, conditionals)`
* New Model - [REQUIRED][MODEL PART] What model should this module swap to when you inflate enough?
* Orig Model - [REQUIRED][MODEL PART] What model should this module swap away from when you inflate enough?
* Inf Anim - [ANIMATION] Plays the animation when the swap occurs. Can be nil for no animation
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

# camControl.lua
## Modules
### Third Person Camera
`UNInf.thirdPersonCam:new(minPull, maxPull, minLift, maxLift, defOffset, minInf, maxInf, conditionals)`
* Min Pull [0][NUMBER] How far should the camera be pulled back at the minimum inflation for this module?
* Max Pull [-3][NUMBER] How far should the camera be pulled back at the maximum inflation for this module?
* Min Lift [0][NUMBER] How much should the camera be lifted up at the minimum inflation for this module?
* Max Lift [2][NUMBER] How much should the camera be lifted up at the maximum inflation for this module?
* Def Offset [VECTOR3] What default should this module set the camera to when it is deactivated?
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

### First Person Camera
`UNInf.firstPersonCam:new(cameraBone,defOffset,minInf,maxInf,conditionals)`
* CameraBone [REQUIRED][MODEL PART] What bone should the first person camera be locked to?
* Def Offset [VECTOR3] What default should this module set the camera to when it is deactivated?
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

***
