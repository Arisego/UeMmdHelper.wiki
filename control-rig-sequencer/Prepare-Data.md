You must have two data in your `Motion Data Asset`: 
1. The raw morph animation data from `VMD` File
2. The morph mapping data you config

## Morph animation

See [Import data from vmd file](Import-data-from-vmd-file.md) to import `VMD` data into data asset. The target file should contains morph anime. You can check the `Morph Tracks` property to see if they exist.

![motion data morph tracks](/images/motion-data-morph-tracks.png)

## Config morph mapping

There are two kind of morph config.

If the raw morph name is the same with the target mesh, added them to `DirectCopyMorphs`.

If the morph name need mapping, the `MorphMapConfigs` will be reused. You can config it there.

![GenerateControlRigConfig](/images/GenerateControlRigConfig.png)

When config is done, click the `GenerateControlRigConfig` button in `ControlRig` category. Then the `VmdControlRigMorphConfig` and `ControlNameToRawName` will be generated.

`VmdControlRigMorphConfig` will be the config data for next step.

`ControlNameToRawName` is used to check the mapping between raw name and control name. This exists as Unreal will have an internal Sanitized on control rig morph names.

## Next Step

In [next step](/control-rig-sequencer/Setup-Control-Rig.md), we will setup morph controls in Control Rig.