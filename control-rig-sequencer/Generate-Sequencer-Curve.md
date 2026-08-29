If you are not familiar with `Level Sequencer`, please refer to official document. It will be a lot of work to explain how to make control rig work in level sequencer, so we will ignore it here.

> Make sure the control rig configured in [last step](/control-rig-sequencer/Setup-Control-Rig.md) works in level sequencer, you can control the morph with the control rig track if every thing is ok.

To push mroph anime data into level control rig track, do the folloing step. You can find detail info in `Output log` to find why operation failed.

1. Open `Motion Data Asset` holding data and configs.
2. Select the target `Control Rig Track` in level seqeuncer.
3. Click `PushMorphDataToLevelSequencer` button in `Control Rig` section of `Motion Data Asset`.

You will see the morph curver keys in level sequencer if every thing goes right. If not, you can check the output log for detail info.

![morph curve in sequencer](/images/ControlRigSeqeuncerMorph.png)

This is a sample image of how level sequencer will look after cuver creation.