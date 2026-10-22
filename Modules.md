This will be an overview of all modules, with an explanation of what modules do, and broken up into subsections for each available module

This page is a WIP, if a module is not present, I have not added it in yet

***

# animationBloat.lua

This module pack is focused on the main representation of inflation. Both serve to interpolate your inflation animations, turning it into visible inflation. To set this module up, you will need to make an inflation animation, which linearly transitions your model from minimum size to maximum size. This animation is then played on top of your model as needed, using your inflation level as the timestamp it sets your model to, percentage wise.

## Modules
### Animation Bloat

This module is used to represent base inflation via an inflation animation. This animation is always active, unless the module is deactivated via conditionals

`UNInf.animbloat:new(infAnim, time, conditionals)`
* InfAnim - [REQUIRED][ANIMATION] What animation is used to represent your inflation
* Time - [7][NUMBER] How many ticks does it take to fully update the inflation animation
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification and calling its functions

functions:
* `:hotSwap(new)` - Changes the bloat animation of this module to the provided animation

### Animation Overbloat

This module is used to represent overinflation via an inflation animation. This animation is always active, unless the module is deactivated via conditionals. It is also played ONTOP of you base inflation animation, so make sure you account for that when making you overinflation animation.

`UNInf.animoverbloat:new(infAnim, time, conditionals)`
* InfAnim - [REQUIRED][ANIMATION] What animation is used to represent your overinflation
* Time - [7][NUMBER] How many ticks does it take to fully update the inflation animation
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification and calling its functions

functions:
* `:hotSwap(new)` - Changes the overbloat animation of this module to the provided animation

## Auto Start
Via : Animation Names, case sensitive. Add `/` Followed by a conditional white list to add a conditional white list
* Animation Bloat - `bloat`
* Animation Overbloat - `overbloat`

***

# partSwap.lua

Allows you to toggle the visibility of select model parts based off of your inflation, revealing more details as you get bigger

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

***

# modelSwap.lua

Allows you to toggle a model's visibility with another model, allowing you to swap to a fully blimp body at a certain level of inflation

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

***

# camControl.lua

Allows you to shift your camera based off of your inflation level, includes functionality for both first and third person cameras

## Modules
### Third Person Camera

Adjusts the third person camera when active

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

Adjusts the first person camera when active, based off the position of a camera bone

`UNInf.firstPersonCam:new(cameraBone,defOffset,minInf,maxInf,conditionals)`
* CameraBone [REQUIRED][MODEL PART] What bone should the first person camera be locked to?
* Def Offset [VECTOR3] What default should this module set the camera to when it is deactivated?
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

***

# conditionalEffects.lua

This allows you to link basic visual functions to conditionals, which can either be manually set or automatically set via your current mode.

## Modules
### Conditional Effector

Allows you to apply multiple basic texture functions to a conditional. Any non-required component can be left as nil to not utilize that aspect of the module.

`UNInf.ConditionalEffector:new(condtional, minColor, maxColor, newTexture, origTexture, textureTarget, animation, minInf, maxInf)`
* Conditional [REQUIRED][STRING] What confitional does this module track
* Min Color [VECTOR3] What is the color multiplier on the model at minimum inflation for this module?
* New Texture [TEXTURE] What is the texture to be applied when the conditional is active?
* Orig Texture [TEXTURE] What is the texture to be applied when the conditional is deactivated? Should be the original texture most times.
* Texture Target [MODEL PART, TABLE (MODEL PARTS)] What should the texture modifications be applied to?
* Min Inf - [0.01][NUMBER] What is the minimum inflation percentage that should activate this module
* Max Inf - [1][NUMBER] What is the maximum inflation percentage that this module should be active for?
* Conditionals - [{"any"}][TABLE] What conditionals does this module care about

Returns itself for modification

***