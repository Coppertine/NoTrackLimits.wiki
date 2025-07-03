Configuring NoTrackLimits is one of the main features of this mod. You can edit the `.ini` file found within `Mod_NoTrackLimits` folder as `Config.NoTrackLimits.ini`.

>[!NOTE]
> Although the file uses `.ini`, it can be opened in any text-based editor. (Visual Studio Code is recommended but not required)

> [!TIP]
> If you can not see the `.ini` extension, please enable "File Name Extensions" in the file browser.

> [!TIP]
> Values that are not numbers or `true` / `false` MUST be within quotes (`""`)
> i.e. `"realistic"`

## Base Config

### Config Mode | `eConfigMode`<br/>
Default: `realistic` <br/>
Values: `realistic` | `custom`<br/>
Sets the config's preset mode. See: [[Realistic Preset]]

### Enable Camera Effects | `bEnableCameraEffects`
Default: `true`<br/>
Values: `true` | `false`<br/>
Enables / Disables the Camera Look-Ahead movement on all ride camera views. This also adds a prefab fix for particular trains (see: [[Camera Effects]])

### Allow All Interchangeable Coaster Trains  | `bAllowAllInterchangableCoasterTrains`
Default: `true`<br/>
Values: `true` | `false`<br/>
Adds every single train (including transport and water slide rides) to the list of Interchangable Coaster trains.
> [!NOTE]
> Requires `Interchangable Trains` to be enabled in the Planet Coaster 2 game settings.

### Print Debug Log | `bPrintDebugLog`

## Main Config | `tConfig`
> [!NOTE]
> Values set in this section are only utilised if [[Config Mode|Configuration#config-mode--econfigmode]] is set to `custom`

### Appended Track Elements | `tAppendedElements`

### Appended Elements to a Tracked Ride | `tAppendedElementsToRide`

### Append To Elements

### Track Length | `tTrackLength`

### Slope Range | `tSlopeRange`

### Ride Slope Range | `tRideSlopeRange`

### Banking Range | `tBankingRange`

### Bank Pivot Range | `tBankPivotRange`

### Track Curve Range | `tCurveRange`

### Booster | `tBooster`

#### Acceleration | `tAcceleration`