Scripts in KAPLAYGROUND are merged when your project is on dev/production. 

## Execution order (or Merging order)

- kaplay.js - The KAPLAY configuration is what runs first
- Scenes - All KAPLAY scenes are loaded in the order selected by the user
- main.js - Now you should put your intial `go()` and stuff like that