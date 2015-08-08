> ---
> ####NOTE: This page refers to WIP (Work in Progress) material! This may not apply to the current release state of the project.
> ---

You can define buttons and sort bars for use in your extensions simply by creating ConfigNode files. These are what KSP uses to define practically everything, and they're compatible with ModuleManager. This page presumes that you're familiar with ConfigNode format in general.

Note that simply writing a ConfigNode file isn't enough to make a new sort bar appear in-game. You will need to write a plugin that hooks into whatever UI you're adding to and displays the sort bar.

##Sort Button Definitions
Each sort button is defined with a `SORTBUTTON` node. This contains its name and the states it can be in, in the order they should be toggled.

* The name of the button must be defined by the `name` field.
* Each state the button can be in must be defined by a `STATE` node. This contains the icon location, the hover text to display, and the comparer to use.
    * The icon location of each state must be defined by the `iconLoc` field. This is a path relative to the GameData folder.
    * The hover text of each state may be defined by the `hoverText` field. This is displayed when the user hovers over the button with their mouse.
    * The comparer to use in each state must be defined by the `comparer` field. This must be a fully qualified method name. Ex: If you want to use a static comparer method called `ByAgeAscending()` within the class `MyComparers` within the namespace `MyName.MyKerbalSorterExt`, then you would set `comparer` to `MyName.MyKerbalSorterExt.MyComparers.ByAgeAscending`.

Here is the definition of the ByName button within this mod:

    SORTBUTTON {
      name = ByName
      STATE {
        iconLoc   = KerbalSorter/Images/SortName
        hoverText = Sort by Name
        comparer  = KerbalSorter.StandardKerbalComparers.None
      }
      STATE {
        iconLoc   = KerbalSorter/Images/SortNameAsc
        hoverText = Sort by Name, Ascending
        comparer  = KerbalSorter.StandardKerbalComparers.NameAscending
      }
      STATE {
        iconLoc   = KerbalSorter/Images/SortNameDes
        hoverText = Sort by Name, Descending
        comparer  = KerbalSorter.StandardKerbalComparers.NameDescending
      }
    }

##Sort Bar Definitions
Each sort bar is defined by a `SORTBAR` node. This contains its name, the buttons that appear in it, and the default comparer. Each button that appears in a sort bar defined this way must have been defined using the ConfigNode format, as above.

The default comparer is the first comparison to be made when sorting a list, regardless of which buttons are pressed in which order. This is useful for defining the default order of a list when no buttons are pressed. It is not necessary to define one.

* The name of the bar must be defined by the `name` field.
* The default comparer may be defined by the `defaultComparer` field. This must be a fully qualified method name. Ex: If you want to use a static comparer method called `ByAgeAscending()` within the class `MyComparers` within the namespace `MyName.MyKerbalSorterExt`, then you would set `comparer` to `MyName.MyKerbalSorterExt.MyComparers.ByAgeAscending`.
* To put a button on the bar, you must reference it with a `BUTTON` node.
    * Each button must be referenced by name using the `name` field.

Here is the definition of the Applicants sort bar within this mod:

    SORTBAR {
      name = Applicants
      defaultComparer = KerbalSorter.StandardKerbalComparers.DefaultApplicant
      BUTTON {
        name = ByName
      }
      BUTTON {
        name = ByClass
      }
      BUTTON {
        name = ByGender
      }
    }
