# Setup light with music data

You can check sample map `LightControl/LightControlSample` to see a simple light control by music data in engine.

## Generate data with librosa

Use the `Script/analyze_audio.py` to generate time-freqeuncy data from music file. Parameter `-i` is neccery for input music file, the generated csv file will be outputed in the same folder as music file by default. You can use `-o` to specify other location to store csv file.

Script `visualize_data.ipynb` is a Jupyter note to visualizing the csv data. It is not part of the music->light pipeline. Visualizing the exported csv data can help while you want to custmize the light driven logic in plugin part.

## Import to engine

Create a `Data Table` with type `VmdLightControlTableRow`, then import the csv generated above into it.

## Level Sequence

`AVmdLightControlHub` is the core light control logic. Every light or other logic can implement `UVmdLightControlInterface` interface and get a chance to follow the light data with `UpdateLightParams`.

## Setup data

Config `ControlRawData` on `AVmdLightControlHub` with the data table created at previous step.

### SequencerTime

Track the `SequencerTime` of `AVmdLightControlHub`, it's kind of `cheat` to get the seqeuncer time. Take the following step to make it work:

1. Create a key at (0,0).
2. Create another key outside of end frame, like (4500/fps), fps is your seqeuncer fps.
3. Select the two key created and change the interp to `Linear`

Now at any frame, the `SequencerTime` will be the same with the current seqeuncer time.

> This cheat might be a bit dirty, but we can get more freedom on data processing.

### Create light

The light control logic depends on `UVmdLightControlInterface`, create or use existing blueprint and implement the interface can make it work. `UpdateLightParams` will be called while level sequencer changed frame.

### Collect light in scene

Click `CollectAllLight` on `AVmdLightControlHub`, all the Blueprint implements `UVmdLightControlInterface` in the map will be putted in `LinkedLights`.

### Check

Play level seqeuncer, you should see your blueprint update with the control data.
