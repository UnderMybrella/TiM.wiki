# Arrays

Arrays are collections of objects. These objects can be almost anything, even other arrays! Most often, arrays will come up in reference to the recipe for modifiers, or the values multiple items may represent. Arrays are denoted as an object followed by two square brackets, such as Object[].
JSON Form Edit

Arrays in JSON are constructed by having a key and then a value, like all other objects in JSON. However, the value is a collection of other objects without a key, separated by a comma between each object, and contained within square brackets.

For instance,

	"values":[0, 1, 2, 3]
	"names":["Diamond", "Iron", "Gold"]

## Common Types of Arrays
    ItemStack Arrays (ItemStack[])
    Integer Arrays (Integer[] or int[]) 