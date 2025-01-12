# Context Actions
Context action aim to simplify annoying tasks or tasks that could be forgotten.

## Copy QPATHTOF Path
Copies a `QPATHTOF` macro to the given file. E.g. using the action on a file located at `addons/data/camo1_co.paa` will copy `QPATHTOF(data\camo1_co.paa)` to your clipboard.

**Requirements:** Only appears on files/folders in an `addons` folder.

A video demonstration of this action can be found [here](https://github.com/DartsArmaMods/LazyArmaDev/raw/refs/heads/main/extras/assets/copyMacroPath.mp4). GitHub will not embed these videos, this is the best I can do.

## Generate XEH_PREP.hpp
Generates a `XEH_PREP.hpp` file to compile all valid functions in a given folder.

**Note:** Files that do not end in `.sqf` and contain and underscore will be ignored.

**Requirements:** Only appears on folders named `functions`

A video demonstration of this action can be found [here](https://github.com/DartsArmaMods/LazyArmaDev/raw/refs/heads/main/extras/assets/createPrepFile.mp4).