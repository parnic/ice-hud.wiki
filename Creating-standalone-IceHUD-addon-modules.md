It is now possible to create a standalone addon that adds modules into IceHUD. You can use the inheritance structure and all of the tools available from IceHUD to plug in your own custom modules.

At a minimum you'll want to implement an `init()` method which will get called by the base IceElement class whenever you `:new()` your module. `init()` should call `IceHUD.IceCore:RegisterExternalModule(self)` to get your module registered with the others and ready to use. From there, override methods from your base class(es) as necessary to create the desired functionality.

Note: as of this writing, your custom module's settings will be saved into IceHUD's SavedVariables file. If it turns out that there's demand for these standalone addons, I would be happy to implement a method to accept your own settings rather than using IceHUD's.

If you create a separate module, please let me know! I'd be happy to chat about it or link over to it.

Sample TOC:

```
## Interface: 11508, 20505, 38000, 120000, 120001
## Author: YourName
## Name: My IceHUD custom module
## Title: IceHUD |cff7fff7f-My custom module-|r
## Notes: My custom module for IceHUD
## Version: v1.0.0
## IconTexture: Interface\Icons\Spell_Frost_Frost
## Dependencies: IceHUD, IceHUD_Options
## Group: IceHUD

MyBar.lua
```

Sample `MyBar.lua` that displays Evoker Essence charges in bar form:

```lua
local EssenceBar = IceCore_CreateClass(IceBarElement)

function EssenceBar.prototype:init()
    EssenceBar.super.prototype.init(self, "EssenceBar")
    IceHUD.IceCore:RegisterExternalModule(self)
end

function EssenceBar.prototype:Enable(core)
    EssenceBar.super.prototype.Enable(self, core)

    self:RegisterEvent("UNIT_POWER_FREQUENT", "UpdateEssence")
end

function EssenceBar.prototype:UpdateEssence(...)
    local percentage
    if self:IsInConfigMode() then
        percentage = 1
    else
        percentage = UnitPowerPercent("player", Enum.PowerType.Essence)
    end

    self:UpdateBar(percentage, "EssencePowerNumeric")
end

function EssenceBar.prototype:Update()
    self:UpdateEssence()
end

local _, class = UnitClass("player")
if class == "EVOKER" then
    IceHUD.EssenceBar = EssenceBar:new()
end
```