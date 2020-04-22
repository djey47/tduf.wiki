TDU's cameras.bin file contains many camera sets. A set contains generally 4 driving views, matching the most important angles (to be customized upon vehicle mods) : Hood, Cockpit and their respective back view option.

Each set has a unique identifier, often matching vehicle identifier exactly (but not always), and can be attached to many vehicle slots at the same time (bad practice, though). Here are currently attached camera identifiers for TDUCP: https://github.com/djey47/tdu-cp/wiki/Vehicle-Slots

Some sets contain a single view; those are limited and I don't recommend using them.



## Prerequisites
TDUF toolset must be installed and working normally. See TDUF thread and **README** in zip archive for details.

## A. Available camera sets
_Available from TDUF v1.9.0_

Will simply give you the id list of all camera sets contained in specified cameras.bin file.

**Syntax:**

    CameraTool list -n -i "cameras.bin"

**Steps:**

1. You can choose any Cameras.bin file you want; you will find one in TDU Euro/Bnk/Database directory for example
1. Run TDUF CLI, type and execute:
 
        CameraTool list -n -i "path to cameras.bin"

1. That's all!

**Output sample:**
[Source](https://gist.github.com/djey47/f36c352423d5bfec03203d36b55bed82)
```json
     {
       "cameraCount": 150,
       "cameraIdentifiers": [
         1,
         15,
         70,
         71,
         101,
         102,
         103,
         105,
         ...
       ]
     }
```

## B. Get info about a camera set
_Available from TDUF v1.9.0_

Makes it possible to get view properties for a particular camera set (you have to specify identifier of this set).

**Syntax:**

    CameraTool view-set -n -i "cameras.bin" -s cameraIdentiifier

**Steps:**

1. You can choose any Cameras.bin file you want
1. Identify the number of camera set you want to have a look onto. Let's say you've taken **101** that is AC289's camera.
1. Run TDUF CLI, type and execute:
 
        CameraTool view-set -n -i "path to cameras.bin" -s 101

1. That's all!

**Sample output:**

```json
     {
       "cameraSet" : {
         "cameraIdentifier" : 1000,
         "views" : [ {
           "type" : "Cockpit",
           "sourceCameraIdentifier" : 0,
           "sourceType" : null,
           "settings" : {
            "TYPE" : "Cockpit",
            "STEERING_WHEEL_TURN" : 50,
            "STEERING_WHEEL_TILT" : 43,
            "CAMERA_POSITION_X" : -67,
            "CAMERA_POSITION_Y" : -123,
            "CAMERA_POSITION_Z" : 44,
            "VIEW_POSITION_X" : -67,
            "VIEW_POSITION_Y" : 113,
            "VIEW_POSITION_Z" : -77,
            "BINOCULARS" : 57
         },
         ...
     }
```
[Full source](https://gist.github.com/djey47/47045f24a7ad74c03111dd0efe1bb291)

## C. Duplicate camera set(s)

### a. Single camera set at once
Given its #id, you can create a brand new camera set from it.

**Warnings!**
- You can't clone a camera set to replace an existing one. TDUF won't let you do that and thus ignore. Fortunately.
- Some camera set numbers cannot be cloned properly and will make game crash at start. That's the case of following ones: **15**. This might be related to the poor view count of these cameras (less than 4).

**Syntax:**

    CameraTool copy-set -i "cameras.bin" -o "new cameras.bin" -s sourceCameraIdentifier -t newCameraIdentifier

**Steps:**

1. First time, let's take a clean Cameras.bin file; you will find one in latest TDUMT or TDUCP package
1. Identify the number of camera set you want to copy. You can find it with TDUF, TDUMT or TDUPE: let's say you've taken **101** that is AC289's camera.
1. Decide on the number of new camera set you wanna create. Note that some numbers may already be used by other genuine TDU vehicles. So use unused value; let's take **3101**.
1. Run TDUF CLI, type and execute:
 
        CameraTool copy-set -i "path to clean cameras.bin" -o "path to game\Euro\Bnk\Database\cameras.bin" -s 101 -t 3101

1. If success, the in-game cameras.bin file will get a new camera set available, feel free to link it to an existing vehicle slot in CarPhysicsData topic from TDU database (using TDUMT, Installer files, TDUPE....).
1. That's all! 

Note that for next changes you will have to pick previously modified cameras.bin file as source file, not clean one:

        CameraTool copy-set -i "path to game\Euro\Bnk\Database\cameras.bin" -o "path to game\Euro\Bnk\Database\cameras.bin" -s 102 -t 3102

and so on...

### b. Many camera sets
_Available from TDUF v1.8.0_

Similar to previous operation, this one allows to duplicate many camera sets at once (way quicker). All source and target camera identifiers are given by an external file.

**Warnings!**
- source identifiers must refer to an existing camera identifier, otherwise TDUF will crash
- target identifiers must refer to a non-existing camera identifier, otherwise TDUF will ignore
- see also warnings from previous operation.

**Syntax:** 

    CameraTool copy-sets -i "cameras.bin" -o "new cameras.bin" -b "cameras.txt"

Each line from external file having following format : 

    <source identifier>;<target identifier>

**Warning: file must end with at least an empty line!**

As an example for cameras.txt:

```csv
    122;316
    204;254
    204,255
    204;256
...
```
[Full source](https://gist.github.com/djey47/98b28718329b79d94ebdc78574b9dd52)

**Steps:**

1. Let's take a clean Cameras.bin file; you will find it in latest TDUMT package (**xml** folder)
1. Create a new cameras.txt file, with contents matching example above, depending on how many sets you wanna create. Number before semi-colon (;) is an existing identifier, number after is identifier of set you want to be created.

1. Run TDUF, type and execute: 

        CameraTool copy-sets -i "path to clean cameras.bin" -o "path to game\Euro\Bnk\Database\cameras.bin" -b "path to created cameras.txt"

1. If success, the in-game cameras.bin file will get new cameras sets available, feel free to link them to existing vehicle slots in CarPhysicsData topic from TDU database (using TDUMT, Installer files, TDUPE....).
1. That's all!

## D. Re-use view(s) from a set
_Available from TDUF v1.9.0_

Given identifiers of source and target cameras, you will be able to replace one or more view(s) in target camera by a particular view from sources.

**Syntax:**

    CameraTool use-views -n -i "cameras.bin" -c "config.json"

Config.json is an external file, telling TDUF the views it should be using. You can start from provided file: [Full source](https://gist.github.com/djey47/dc915c285d50ba59a476f0e000b7204c)

Basically, above file tells to replace 4 views from camera 101 with matching views from camera 312. Only camera 101's settings will be affected.

**Steps:**

1. You can choose any Cameras.bin file you want
1. Identify the identifier of camera set you want to customize. Let's say you've taken **101** that is AC289's camera.
1. Run TDUF CLI, type and execute:
 
        CameraTool view-set -n -i "path to cameras.bin" -s 101

1. Current camera settings will be displayed
1. Create a Config.json file based on above contents
1. Choose better camera settings, let's say camera identifier **312** provide a better experience
1. Change file contents to your likings (you may use other views from different cameras, or remove views you don't wanna touch)
1. Important: ensure **cameraIdentifier** value matches actual camera identifier (101 here)
1. Important: ensure all **sourceCameraIdentifier** values match better camera identifier (312 here)
1. Save.
1. Type and execute:
 
        CameraTool use-views -n -i "path to cameras.bin" -c "path to config.json"

1. Updated settings should appear, you're done!

**Sample output:**

[Full source](https://gist.github.com/djey47/ec0ce5195d321ee652ca0c5c15d24ac3)

## E. Customize view settings
_Available from TDUF v1.9.0_

Gives control over known view settings of a given camera set.

**Syntax:**

    CameraTool customize-set -n -i "cameras.bin" -c "config.json"

**Steps:**

1. You can choose any Cameras.bin file you want
1. Identify the number of camera set you want to customize. Let's say you've taken **101** that is AC289's camera.
1. Run TDUF CLI, type and execute:
 
        CameraTool view-set -n -i "path to cameras.bin" -s 101

1. Current camera settings will be displayed
1. Create a settings.json file with following contents: [Full source](https://gist.github.com/djey47/a7f3fc6c3fc20868d94c88b9c38051eb)
1. Change its contents to your likings (you may safely remove lines of settings you don't wanna touch)
1. Important: ensure **cameraIdentifier** value matches actual camera identifier (101 here)
1. Here is an example of final settings file: [Full source](https://gist.github.com/djey47/0b0f8e809d3804809337a19dc69672f3)
1. Save.
1. Type and execute:
 
        CameraTool customize-set -n -i "path to cameras.bin" -o "path to cameras.bin" -c "path to settings.json"

1. Updated settings should appear, you're done!

**Sample output:**

[Full source](https://gist.github.com/djey47/7f34c3a35baa300458bf8a5025a80645)

## F. Delete view sets
_Available from TDUF v1.12.0_

Deletes all views with provided identifiers in a text file.

**Syntax:**

    CameraTool delete-sets -n -i "cameras.bin" -b "deletions.txt"

Each line from **deletions.txt** file having following format : 

    <source identifier>

**Warning: file must end with at least an empty line!**

As an example for deletions.txt:

```csv
    101
    108
    110
    ...
```

**Steps:**

1. You can choose any Cameras.bin file you want
1. Identify the number of camera set you want to delete. Let's say you've taken **101** that is AC289's cameras.
1. Create **deletions.txt** with following contents: **101**
1. Please note you are not limited to single cameras identifier; when needed you can write down more identifiers, one per line.
1. Run TDUF CLI, type and execute:
 
        CameraTool delete-sets -n -i "path to cameras.bin" -b "deletions.txt"

1. Updated cameras.bin file location should appear, you're done!
