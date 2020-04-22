_Available from TDUF 1.11.0_

Mini-patch concept is brought by TDUF, to replace and enhance TDUMT abilities (concerning cameras contents).
Patch description is done via a different file format that is JSON. 

You'll find more info about JSON format [here](https://www.tutorialspoint.com/json/json_overview.htm).

## Cameras mini-patch reference

### Sample file
A mini-patch file may contain one or more change actions, for a single camera set to multiple ones

````
{
  "changes" : [ {
    "id" : "71",
    "changes" : [ {
      "viewKind" : "Cockpit",
      "properties" : {
        "TYPE" : "Cockpit",
        "STEERING_WHEEL_TURN" : "25640",
        "STEERING_WHEEL_TILT" : "47659",
        "CAMERA_POSITION_X" : "16015",
        "CAMERA_POSITION_Y" : "16215",
        "CAMERA_POSITION_Z" : "-16611",
        "VIEW_POSITION_X" : "16015",
        "VIEW_POSITION_Y" : "16194",
        "VIEW_POSITION_Z" : "16276",
        "BINOCULARS" : "16697",
        "UNKNOWN_1" : "14682",
        "UNKNOWN_2" : "-8831",
        "UNKNOWN_3" : "9112",
        "UNKNOWN_4" : "-30119",
        "UNKNOWN_5" : "-31545"
      }
    }, {
      "viewKind" : "Hood",
      "properties" : {
        "TYPE" : "Hood",
        "STEERING_WHEEL_TURN" : "11565",
        "STEERING_WHEEL_TILT" : "32556",
        "CAMERA_POSITION_X" : "15080",
        "CAMERA_POSITION_Y" : "16195",
        "CAMERA_POSITION_Z" : "-17040",
        "VIEW_POSITION_X" : "15080",
        "VIEW_POSITION_Y" : "16195",
        "VIEW_POSITION_Z" : "16240",
        "BINOCULARS" : "19265",
        "UNKNOWN_1" : "16730",
        "UNKNOWN_2" : "12272",
        "UNKNOWN_3" : "-3353",
        "UNKNOWN_4" : "12272",
        "UNKNOWN_5" : "-3881"
      }
    }
  ]
}
````

### Specifying camera set identifier to update

        "id" : "71"
_^ Example above will affect single camera view set having 71 for identifier (that is Caterham Superlight's, in fact)._


### Smart Patching System (SPS)
This feature allows you to use placeholders instead of real data in following items: **id**, **properties**.

A placeholder is a convenient way to provide data without knowing exact value at the time your patch is created. That exact value can be given later by a properties file, with name matching your mini patch one.

e.g a _patch.cam.json_ file with placeholder,

    {
        "changes" : [
          {
              "id" : "{CAM}",
              "changes": [ ... ]
          }
        ]
    }

Corresponding property file: _patch.cam.json.properties_,

    CAM=15

When applying patch file above, contents of property file will be used to fill template with provided values.

#### Special behaviour

- When a placeholder does not have a value in property file, the patch can't be applied.

- To watch generated values after applying patch, have a look at _effective-cam.mini.json.properties_ file.

## Applying and generating mini-patches

### DatabaseEditor 

See this article: [[TDUF-Database-Editor-Cameras]]
