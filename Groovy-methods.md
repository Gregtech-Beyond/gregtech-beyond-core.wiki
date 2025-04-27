# Steam machine addition with Groovy

The method to call is located in [GTBMetaTileEntities](https://github.com/Gregtech-Beyond/gregtech-beyond-core/blob/166a932710f5d5e7812655ae30d9aa3c1f237642/src/main/java/gtb/common/metatileentities/GTBMetaTileEntities.java#L277) :
```java
@ZenMethod
    public static void addSteamMachine(String machineName, boolean isHighPressure, @NotNull RecipeMap<?> recipeMap)
```
* `machineName` is the unlocalized name that will be used for the textures and lang entry.
* `isHighPressure` like in GTCEu
* `recipeMap` is any `RecipeMap`, even with multiple fluids inputs and outputs.

For more details, see the the class [BasicSteamMachine](https://github.com/Gregtech-Beyond/gregtech-beyond-core/blob/main/src/main/java/gtb/api/metatileentity/BasicSteamMachine.java).

## How to use it in a groovy script

### Groovy

The method must be called during the `preInit` phase. In a fresh groovy instance, the `preInit` phase involves all the files in `groovy/preInit`.
Here is a very basic example :

```groovy
import gtb.common.metatileentities.GTBMetaTileEntities;
import static gregtech.api.recipes.RecipeMaps.*;

GTBMetaTileEntities.addSteamMachine("blabla", false, MIXER_RECIPES)
```

### Textures overlay
The machine use an `OrientedOverlayRenderer` so textures must look like `overlay_front`, `overlay_front_active` and so on.

Textures must be placed in `groovy/assets/gregtech/textures/blocks/machines/<machineName>/`.

### Lang entry
Since the machine is registered within `gtb`, the lang entry must be added in `groovy/assets/gtb/lang/en_us.lang`.


Example:

```lang
gtb.machine.machineName.name=Machine Name
```