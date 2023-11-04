# Documentation of Cut3r's API

## Settings

at the top of the module script, there is a table for settings. 

- `IterationLimit` is the amount of iterations `:Shatter()` can do. If the number passed through `:Shatter()` is higher than the number set, Cut3r would refuse to continue. You can bypass this by setting this option to a higher number.

## Slice()

**A fair warning, Cut3r does not properly support models yet.**

```lua
local part_Left,Part_Right = Cut3r:Slice(Parts: Either a part or folder/model,UseCFrameOffset:boolean,CFrameOffset:CFrame,Extension:number)
```

This cuts a part or union operation in half.

![image](https://github.com/Lucarkirb/Cut3rRoblox/assets/33953207/baf37f5b-e7f1-470b-97c1-777e0aff0d4b)


From the image shown, the slice by default is top-down, so your results will be half on the left and half on the right

`parts` is one singular part, either a part or an union operation. Or a model or folder (UNSUPPORTED IN v0.1)

`UseCFrameOffset` is a boolean, when set to true, Cut3r would use `CFrame:ToWorldSpace()` [(about CFrames)](https://create.roblox.com/docs/workspace/cframes), else Cut3r would use regular cframes

`CFrameOffset` is the CFrame in question. If you want to rotate the slicer to get a different angle, use `CFrame.Angles()` [CFrame.Angles()](https://create.roblox.com/docs/reference/engine/datatypes/CFrame#Angles). If you had UseCFrame Offset to false, you can just use a regular CFrame to position the slicer.

`Extension` is the extension of the slicer. This should be bigger than your part.

### Example

place a Proximity Prompt along with a script inside a part with this code.

```lua
local Cut3r = require(game.ServerScriptService.Cut3r)
script.Parent.ProximityPrompt.Triggered:Connect(function()
	print(Cut3r:Slice(script.Parent,true,CFrame.new(0,0,0),100))
	script.Parent.ProximityPrompt.Enabled = false
end)
```

This just cuts the part top-down, leaving 2 clean halves. 



## Shatter()

```lua
local parts = {}
parts = Cut3r:Shatter(Part:Instance,UseCFrameOffset:boolean,CFrameOffset:CFrame,Extension:number,ExtraIterations:number)
```
This Shatters a part or union operation into smaller pieces, allowing you to create destruction effects based on Roblox's physics engine.

![RobloxStudioBeta_whNRovlyES](https://github.com/Lucarkirb/Cut3rRoblox/assets/33953207/f3934b09-f8cb-4515-93a8-7abd6b239106)

`Part` is a part or union operation.

`UseCFrameOffset` is a boolean, when set to true, Cut3r would use `CFrame:ToWorldSpace()` [(about CFrames)](https://create.roblox.com/docs/workspace/cframes), else Cut3r would use regular cframes

`CFrameOffset` is the CFrame in question. If you want to rotate the slicer to get a different angle, use `CFrame.Angles()` [CFrame.Angles()](https://create.roblox.com/docs/reference/engine/datatypes/CFrame#Angles). If you had UseCFrame Offset to false, you can just use a regular CFrame to position the slicer.

`Extension` is the extension of the slicer. This should be bigger than your part.

`ExtraIterations` is how many more times Cut3r is going to "break" each part. We recommend limiting this to four as this is exponential and might cause lag at high numbers. We also find that 1-2 is a sweet spot for most cases.

### Example

place a Proximity Prompt along with a script inside a part with this code.

```lua
local Cut3r = require(game.ServerScriptService.Cut3r)
script.Parent.ProximityPrompt.Triggered:Connect(function()
	print(Cut3r:Shatter(script.Parent,true,CFrame.new(0,0,0),100,1))
	script.Parent.ProximityPrompt.Enabled = false
end)
```

When the proximity prompt is triggered, the part would crumble into pieces! 