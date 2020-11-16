# DetectEnvironment

Detect RPA Environment

This activity determines the RPA environment in a deterministic and repeatable way. The RPA environment will be one of the following, depending on where the bot is running, development, test or production.

The value of the `RPAEnvironment` asset, if present and valid, is used by this activity. 

If the asset cannot be found or is invalid, the default environment of 'development' is returned.

## Arguments

| Name | Purpose | Direction | Type | Default Value |
| ---- | ------- | --------- | ---- | ------------- |
|DetectedEnvironment|Returns the detected environment, will be 'production', 'test' or 'development' (default).|Out|String||
