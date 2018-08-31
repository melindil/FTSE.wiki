## What are triggers?

In certain places in the Fallout Tactics code, we may want to add customized behavior. This could be at game startup, when a game variable changed, when an attack takes place, etc. FTSE provides a number of conditions for which a specifically-named Lua function will be called. The Lua code can then make use of the FTSE exported functions, plus any other Lua functionality, to customize behavior of the game engine.

## Defined trigger functions in FTSE

### OnStart

``` Lua
function OnStart()
  -- your code here
end
```

OnStart is called at the very beginning of the BOS.EXE startup, just after command line arguments are parsed, and after any hex patches defined in the FTSE configuration file are applied.  Because the game has not yet initialized, only a subset of API calls may be made. At present, only the following function(s) can be called:

* hookexecutor:ReplacePerk
* logger:log

Example: See the example [[Custom Perk: Hulk Smash!]].

### OnLocaleLoad

``` Lua
function OnLocaleLoad()
  -- your code here
end
```

OnLocaleLoad is called after all of the game's locale .txt files have been loaded. It provides a hook for the Lua code to add new localized strings, so that they do not have to be added directly to the .txt files.

The following API functions can be called from OnLocaleLoad:

* hookexecutor:AddLocaleString
* logger:log

