> ---
> ####NOTE: This page refers to WIP (Work in Progress) material! This may not apply to the current release state of the project.
> ---

This page will explain how to create extensions to this mod, either for their own sake or to complement another mod. I've tried to make it as simple as possible to extend.

There are three important parts to every sort bar:

1. The button and bar definitions,
2. The comparison functions, and
3. The graphical display

I'll go over each of them in detail.

## Button and Bar Definitions
The definitions are the starting point. You can either define them with ConfigNode files or, if you're creating a new Sort Bar, programmatically.

Creating ConfigNode files is the recommended way to do define buttons and bars. The files you create can be put anywhere under GameData and KerbalSorter will find and load them. You can define any number of buttons and bars in the same file. To learn more about the ConfigNode specifications, [check this page](Button-and-Bar-ConfigNode-Specs).

Additionally, definitions in ConfigNode files can be modified through ModuleManager. You can modify the hover text or icons on buttons, as well as add or remove buttons from bars. **It is important to note that you should never change the `name` field of any button or bar.** A couple examples follow:
```
// Remove the Sort By Gender button from the Applicants sort bar.
@SORTBAR[Applicants] {
  !BUTTON[ByGender]{ }
}

// Change the hover text of the first state of the Sort By Name button
@SORTBUTTON[ByName] {
  @STATE,0 {
    // Sort by name? More like sort by lame!
    @hoverText = Sort by Lame
  }
}
```

If you define them programmatically, you'll want to use **`KerbalSorter.SortButtonDef`** and **`KerbalSorter.SortBarDef`** for defining sort buttons and sort bars, respectively. This is not the recommended way of defining buttons or bars because no other extension can modify or use your buttons or bars.

## Custom Comparison Functions
The comparison functions are the heart of any sort bar. If you want to add new sorting functionality, you need to create a comparison function. Luckily, these are easy to make. Comparison functions have the following definition:
```
int KerbalComparer(ProtoCrewMember a, ProtoCrewMember b)
```
All you need to do is make a function that takes two kerbal definitions and compares them. It should work like most standard compare functions in that it returns a negative number if `a` comes before `b`, a positive number if `b` comes before `a`, and zero if `a` and `b` are equal as far as that comparison function is concerned.

There is nothing special that you have to do for KerbalSorter to find your function beyond compiling it into a DLL in your mod folder and referencing it in a button definition. You should note, however, that if you want to reference this comparison from a ConfigNode file, it needs to be declared static.

## Custom GUI
This is the most involved part of any extension. You can create new buttons and modify existing sort bars without getting into this, but if you want a new sort bar in a new location (or an existing sort bar in a new location), you're going to have to hook into the KSP UI.

### Bare Necessities
First, you'll need to know how to load buttons and bars from ConfigNode files, presuming you chose to go that route. The **`KerbalSorter.ButtonAndBarLoader`** class does this for you on KSP start up. All you need to do is query it with the name of the button or bar that you want to load. If you defined your bar with all its buttons in a ConfigNode file, all you need to do is ask the `ButtonAndBarLoader` class for your bar -- no need to touch the buttons.

Next, you'll need to learn how to create a Sort Bar instance. **`KerbalSorter.SortBar`** is a pre-made graphical interface that will display all the buttons of your sort bar, take user input, and notify you when you need to re-sort after a user presses a button. Add it as a component to your MonoBehavior or Part, then give it sort bar definition and a sorting delegate, and it will handle the rest.

Next, you'll want to create a class that inherits from **`KerbalSorter.Roster<T>`**. This class will represent whatever list you're trying to sort. `T` represents whatever object is actually in the list, and the `GetKerbal()` method should take that and return a `ProtoCrewMember` object, which is what is actually compared. The `Sort()` function is already implemented for you, and it works as a sorting delegate for `SortBar`.

Finally, you'll want to handle loading, saving, and changing bar states. The **`KerbalSorter.KerbalSorterStates`** class will handle the saving and loading for you, but you'll have to give it a state to save and ask it for the state it's loaded. You can do that via the `SetSortBarState()`, `GetSortBarState()`, and `IsSortBarStateStored()` methods. You can also listen for changes to a named state by subscribing to the `SortBarStateChanged` event. You can get and set the state of a `SortBar` by using its `GetState()` and `SetState()` methods, and you can listen for it to change by subscribing to its `StateChanged` event.

### Other Considerations
Keep in mind that if you define your buttons and bars via ConfigNode files, others may change them. You shouldn't make any assumptions about the contents of the button or bar definitions.

If you need to re-sort the list you have for whatever, you can call the `SortRoster()` method of `SortBar`.
