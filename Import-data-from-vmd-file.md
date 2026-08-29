We use a custom data asset to store the motion data from `VMD` file.

## Create Motion Data Asset

Create a new data asset in `Miscellaneous`/`Data Asset`, search and select `Motion Data Asset`

> Now on UE5.8 `Data Asset` is located in `Data` category, you can always search it by name to find it if it's not in the described place.

<img width="464" height="302" alt="74hNlPuQOi" src="https://github.com/user-attachments/assets/c61fe76b-dffb-4a91-91d9-1df93211e050" />

## Import data

Open the created asset, head to the `Default` section. 

1. Click on the `...` at `Motion Path` and pick your VMD file
2. Click `LoadFromVmdFile` button and wait

Imported data will be showed in the `Motion Data Asset` section.

<img width="231" height="184" alt="1GrXEz1XBt" src="https://github.com/user-attachments/assets/f5abd494-f2c9-47b1-970c-b3e755dda967" />

> Notice: if your `VMD` file does not contain any Camera motion or Morph motion, nothing will show. We do not handle bone animation and those data will not be showed up.
