In this step we will setup morph mapping on `Control Rig` asset, this article assumes a basic knowledge of Control rig system, you can read [Control Rig Doc](https://dev.epicgames.com/documentation/unreal-engine/control-rig-in-unreal-engine) if you are confused.


## Construction Event

Add `initmorphcontrol`  fucnticon call to `Construction Event`. You can find it by drag and search:

![initmorphcontrol](/images/InitMorphControl.png)

If you do not have `Construction Event`, just right click and search it.

After function ready, drag the `Morph Config` and promote it to variable.

![promoteToVariable](/images/promoteToVariable.png)

You can find the variable in `Graph Explorer`

![morph-config](/images/morph-config.png)

Now you can copy and paste the config value from `VmdControlRigMorphConfig` we generated in [last step](/control-rig-sequencer/Prepare-Data.md).

## Forward Solve

Add call to `UpdateMorphControl` in `Forward Solve` as how its done in above.

Use the `Morph Config` varaible for parameter, so we can ensure they are the same.

In a empty new control rig, the final config may look like this:

![Morph control rig](/images/Morph-control-rig.png)

## Next Step

Now we can use this control rig to generate morph anim in level sequencer in [next step](/control-rig-sequencer/Generate-Sequencer-Curve.md)