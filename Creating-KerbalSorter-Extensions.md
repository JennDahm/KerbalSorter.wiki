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

If you define them programmatically, you'll want to use `KerbalSorter.SortButtonDef` and `KerbalSorter.SortBarDef` for defining sort buttons and sort bars, respectively. This is not the recommended way of defining buttons or bars because no other extension can modify or use your buttons or bars.

## Custom Comparison Functions
The comparison functions are the heart of any sort bar. If you want to add new sorting functionality, you need to create a comparison function. Luckily, these are easy to make. Comparison functions have the following definition:
```
int KerbalComparer(ProtoCrewMember a, ProtoCrewMember b)
```
All you need to do is make a function that takes two kerbal definitions and compares them. It should work like most standard compare functions in that it returns a negative number if `a` comes before `b`, a positive number if `b` comes before `a`, and zero if `a` and `b` are equal as far as that comparison function is concerned.

There is nothing special that you have to do for KerbalSorter to find your function beyond compiling it into a DLL in your mod folder and referencing it in a button definition. You should note, however, that if you want to reference this comparison from a ConfigNode file, it needs to be declared static.

## Custom GUI
This is the most involved part of any extension. You can create new buttons and modify existing sort bars without getting into this, but if you want a new sort bar in a new location (or an existing sort bar in a new location), you're going to have to hook into the KSP UI.
