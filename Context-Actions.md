# Context Actions
Context action aim to simplify annoying tasks or tasks that could be forgotten.

## Copy QPATHTOF Path
Copies a `QPATHTOF` macro to the given file. E.g. using the action on a file located at `addons/common/data/camo1_co.paa` will copy `QPATHTOF(data\camo1_co.paa)` to your clipboard.

**Requirements:** Only appears on files/folders in an `addons` folder.
![](https://github.com/DartsArmaMods/LazyArmaDev/blob/main/extras/assets/copyMacroPath.gif)

## Copy QPATHTOEF Path
This works the exact same as the QPATHTOF path, but also includes the addon's name. E.g. using the action on a file located at `addons/common/data/camo1_co.paa` will copy `QPATHTOEF(common,data\camo1_co.paa)` to your clipboard.

## Copy Resolved Path
This works the exact same as the QPATHTOF path, instead uses the "resolved" path. E.g. using the action on a file located at `addons/common/data/camo1_co.paa` will copy `PREFIX\MAINPREFIX\addons\common\data\camo1_co.paa`. The prefix and main prefix are determined from the `$PBOPREFIX$` file in the given addon.


## Generate XEH_PREP.hpp
Generates a `XEH_PREP.hpp` file to compile all valid functions in a given folder.

**Note:** Files that do not end in `.sqf` and contain and underscore will be ignored.

**Requirements:** Only appears on folders named `functions`
![](https://github.com/DartsArmaMods/LazyArmaDev/blob/main/extras/assets/createPrepFile.gif)

## Generate Stringtable Key
Creates a stringtable key in stringtable.xml for the selected text.

**Requirements:** Only appears for files in an `addons` folder. Text must be within an `xSTRING` macro. E.g. `CSTRING(text)`, `LSTRING(text)`, or `LLSTRING(text)`.
![](https://github.com/DartsArmaMods/LazyArmaDev/blob/main/extras/assets/generateStringtableKey.gif)