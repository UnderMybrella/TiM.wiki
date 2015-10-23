# About This Class

The class ModChangeModifiers is a modifier added by Tinkers' Modifiers. It was added to allow for a much higher level of customisability than the vanilla modifier from Tinkers' Construct.

## Class Location

The class is located at: org.abimon.mods.minecraft.tmodifiers.modifiers.ModChangeModifiers
## Constructors
### Constructor 1

    Parameters
        ItemStack[] recipe
            The recipe is the items needed to add the modifier to a tool 
        String dataKey
            The datakey is a unique String given to the modifier that identifies that particular modifier. 
        int modifiers
            How many modifier slots this modifiers gives 
        int uses
            How many times the modifier can be used. Vanilla Tinkers' Construct extra modifiers would have this variable set to 1 

Constructor 2

    Parameters:
        See Constructor 1
        int effect
            The visual effect given to the tool after this modifier is applied. See Effects 
