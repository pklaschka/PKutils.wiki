# What these classes do
These classes were implemented to make it easier to print informations to the console. Also, they enable you to not print the text to the console, but to save them and notify "ConsoleObserver"-Objects with the new text, if something gets printed to the console, so that you could for example set up a textarea in a gui to be your console.

# How to use them
## The `Console`
The Console-Class has a few simple static methods. They will be explained here:
### Attributes:
- `private static int indentionLevel` is the level of indention used when calling `printlnIndented([...])`.
- `private static printingToConsole` determines, whether the print methods are outputting the text to the actual console via `System.out.print()`.
- `private static String consoleText` is where all lines printed will be stored in.
- `private static ArrayList<ConsoleObservers> observers` is a list of objects implementing the class `ConsoleObserver` (see below), which will be notified, if something gets printed.


### Methods:
#### `static Console.print(Object object)`
This method simply adds the String given by `object.toString()` to the console text (and, if `printingToConsole` is true, to the actual console) (this will from here on be reffered to as 'printing') without generating a new line or indenting.
#### `static Console.println(Object object)`
This method simply prints the String given by `object.toString()` after a generated new line (via '\\n').
#### `static Console.printlnIndented(Object object)`
This method simply prints the String given by `object.toString()` after a generated new line (via '\\n') and tab-indentions specified by the attribute `indentionLevel`.
#### `static Console.printlnIndented(Object object, int indentionLevel)`
This method simply prints the String given by `object.toString()` after a generated new line (via '\\n') and tab-indentions specified by the parameter `indentionLevel`.
#### `static Console.increaseIndentionLevel()`
This method increases the attribute `indentionLevel` by 1.
#### `static Console.decreaseIndentionLevel()`
This method decreases the attribute `indentionLevel` by 1.
#### `static Console.addObserver(ConsoleObserver observer)`
Adds the `ConsoleObserver observer` to the list of Console observers getting notified, if something gets printed.
#### `static Console.removeObserver(ConsoleObserver observer)`
Removes the `ConsoleObserver observer` from the list of Console observers getting notified, if something gets printed.

## The `ConsoleObserver`
The ConsoleObserver-Interface allows objects to receive notifications, when the console updates.

### Methods to be implemented:
#### `notifyConsoleChange(String consoleString)`
This method gets called everytime something gets printed to the console, **if the object implementing the interface is added to the console's static observer-list.**

# Use cases
_Practical examples, tips and tricks will follow soon._