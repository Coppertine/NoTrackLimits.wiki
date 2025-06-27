This preset is essentially a port of distantz's [No Track Limits V3: Realism Overhaul ](https://www.nexusmods.com/planetcoaster/mods/3) mod for Planet Coaster 1. Aptly named `realistic`, it's used as a fallback if there's a problem with the mods config file or if the `eConfigMode` is set to `"realistic"`

## Config
```lua
tConfig = {
    eConfigMode = "realistic",
    bEnableCameraEffects = false,
    bAllowAllInterchangableCoasterTrains = true,
    bPrintDebugLog = true,
    tAppendedElements = { "default_LSM", "default_LSM_HoldingSection", "default_chainlift" },
    tAppendedElementsToRide = {
        CC_Vector = { 'TK_040_ShuttleLaunch_station_leftleft', 'TK_040_ShuttleLaunch_station_leftright',
            'TK_040_ShuttleLaunch_station_rightleft', 'TK_040_ShuttleLaunch_station_rightright',
            'TK_040_Shuttle_booster' }
    },
    tTrackLength = {
        min = 1,
        max = 50,
        step = 1
    },
    tSlopeRange = {
        min = -50000.0,
        max = 50000.0
    },
    tRideSlopeRange = {
        min = -360.0,
        max = 360.0
    },
    tBankingRange = {
        min = -50000.0,
        max = 50000.0
    },
    tBankPivotRange = {
        min = -2.0,
        max = 2.0
    },
    tCurveRange = {
        min = -360.0,
        max = 360.0
    },
    -- meters per second
    tBooster = {
        tAcceleration = {
            min = 1.0,
            max = 35.0
        },
        tSpeed = {
            min = 0.0,
            max = 80.4672
        }
    },
    -- meters per second
    tHydraulicLaunch = {
        tAcceleration = {
            min = 1.0,
            max = 35.0
        },
        tSpeed = {
            min = 0.0,
            max = 89.408
        },
      tReturnSpeed = {
            min = 1.0,
            max = 13.4112
        }
    },
    tHoldingSection = {
        tStopLocation = {
            min = 0,
            max = 2.0
        },
        tReleaseSpeed = {
            min = 0.0,
            max = nil -- default value
        },
        tReleaseAcceleration = {
            min = 1.0,
            max = 35.0
        }
    },
    tBrakes = {
        tMinSpeed = {
            min = 0.27777777,
            max = nil -- default value
        },
        tDeceleration = {
            min = nil,
            max = 20.0
        }
    },
    tChainLift = {
        tSpeed = {
            min = 0.0,
            max = 10.0
        }
    },
    tAnimatedTrack = {
        tPostDepatureDelay = {
            min = 0.1,
            max = 0.1
        }
    },
    tMaxTrackHeight = 10000,
    tCarCount = {
        min = 1,
        max = 200
    },
    tTrainCount = {
        max = 200
    },
    tPoweredCars = {
        tSpeed = {
            min = 0.2777,
            max = 35.7632
        }
    },
    tPassesThroughStation = {
        min = 1,
        max = 20
    }
}
```