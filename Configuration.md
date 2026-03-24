Configuring NoTrackLimits is one of the main features of this mod. You can edit the `.ini` file found within `Mod_NoTrackLimits` folder as `Config.NoTrackLimits.ini`.

>[!NOTE]
> Although the file uses the `.ini` file extension, it can be opened in any text-based editor. ([Visual Studio Code](https://code.visualstudio.com/) is recommended but not required)

> [!TIP]
> If you can not see the `.ini` extension, please enable "File Name Extensions" in the file browser.

> [!TIP]
> Values that are not numbers or `true` / `false` MUST be within quotes (`""`)
> i.e. `"realistic"`

> [!TIP]
> If you don't want to modify any of the `float`/`int` values, you can set the value to `nil` (no quotes, NOT `null`) and the mod would not modify with that value.

## Base Config

### Config Mode | `eConfigMode`<br/>
Default: `realistic` <br/>
Values: `realistic` | `custom`<br/>
Sets the config's preset mode. See: [[Realistic Preset]]

### Enable Camera Effects | `bEnableCameraEffects`
Default: `false`<br/>
Values: `true` | `false`<br/>
Enables / Disables the Camera Look-Ahead movement on all ride camera views. Some trains may have incorrect rotations on ride view and can be fixed with `bPatchTrainCameras` (see: [[Camera Effects]])

### Patch Train Cameras | `bPatchTrainCameras`
Default: `true`<br/>
Values: `true` | `false`<br/>
Enables / Disables the ability to patch specific train cameras through Prefab editing. (see: [[Camera Effects]])

### Allow All Interchangeable Coaster Trains  | `bAllowAllInterchangableCoasterTrains`
Default: `true`<br/>
Values: `true` | `false`<br/>
Adds every single train (excluding go-karts) to the list of Interchangeable Coaster trains.
> [!NOTE]
> Requires `Interchangeable Trains` to be enabled in the Planet Coaster 2 game settings.

### Print Debug Log | `bPrintDebugLog`
Default: `false`<br/>
Values: `true` | `false`<br/>
Prints more verbose debug information, helpful when trying to troubleshoot what's going on. Requires a debugger mod like Kai's External Debugger or ACSEDebug

## Main Config | `tConfig`
> [!NOTE]
> Values set in this section are only utilised if [[Config Mode|Configuration#config-mode--econfigmode]] is set to `custom`

### Appended Track Elements | `tAppendedElements`
Type: `string list`<br/>
Appends a track element to ALL tracked rides.<br/>
List of tracks to append are found in the [List of Elements and Rides](https://docs.google.com/spreadsheets/d/1cVSFZGFiiHsZtI_h2G3UReHZJv6u7bx1R0D0zhmEXr4/edit?gid=607079123#gid=607079123)

### Appended Elements to a Tracked Ride | `tAppendedElementsToRide`

### Append To Elements | `tAppendToElements`

### Track Length | `tTrackLength`
Type: `float`<br/>
Units: `Meters`

### Slope Range | `tSlopeRange`
Type: `float`<br/>
Units: `Degrees`

### Ride Slope Range | `tRideSlopeRange`
Type: `float`<br/>
Units: `Degrees`

### Banking Range | `tBankingRange`
Type: `float`<br/>
Units: `Degrees`

### Bank Pivot Range | `tBankPivotRange`
Type: `float`<br/>
Units: `Meters`

### Track Curve Range | `tCurveRange`
Type: `float`<br/>
Units: `Degrees`

### Booster | `tBooster`

#### Acceleration | `tAcceleration`
Type: `float`<br/>
Units: `Meters per Second`

#### Speed | `tSpeed`
Type: `float`<br/>
Units: `Meters per Second`

### Hydraulic Launch | `tHydraulicLaunch`

#### Acceleration | `tAcceleration`
Type: `float`<br/>
Units: `Meters per Second`

#### Speed | `tSpeed`
Type: `float`<br/>
Units: `Meters per Second`

#### Return Speed | `tReturnSpeed`
Type: `float`<br/>
Units: `Meters per Second`

### Holding Section | `tHoldingSection`

#### Stop Location | `tStopLocation`
*also known as: Stop Distance*
Type: `float`<br/>
Units: `Meters`

#### Release Speed | `tReleaseSpeed`
Type: `float`<br/>
Units: `Meters per Second`

### Brakes | `tBrakes`

#### Minimum Speed | `tMinSpeed`
Type: `float`<br/>
Units: `Meters per Second`

#### Deceleration | `tDeceleration`
Type: `float`<br/>
Units: `Meters per Second`

### Chain Lift | `tChainLift`
#### Speed | `tSpeed`
Type: `float`<br/>
Units: `Meters per Second`

### Max Track Height | `tMaxTrackHeight`
Type: `int`<br/>
Unit: `Feet` (Imperial)

### Car Count | `tCarCount`
Type: `int`

### Train Count | `tTrainCount`
Type: `int`

### Powered Cars | `tPoweredCars`
#### Speed | `tSpeed`
Type: `float`<br/>
Unit: `Meters per Second`

### Passes Through Station | `tPassesThroughStation`
Type: `int`