The camera motion works with `VmdCineCamera` in `Level Sequence`, the helper function will convert `VMD` camera motions to `Level Sequence` track.

## Prepare

1. Add a `VmdCineCamera` into your map,
2. Move the camera actor to your model's position and rotate it to face your character model

<img width="342" height="304" alt="Camera default" src="https://github.com/user-attachments/assets/cbf94d33-2c46-4276-8f80-8025dfc9b8bd" />

## Sequence track

1. Open sequence
2. Select `VmdCineCamera`
3. Copy current camera transform to `Center Trans`
4. Select imported camera motion asset in `Motion Data`
5. Enable `Config Ready`
6. Click the `Sync Camera Motion` button

A new camera track will be created in level sequence.

<img width="368" height="221" alt="Sample Camera Config" src="https://github.com/user-attachments/assets/41106614-b61b-419d-86bf-4b41cfbff83e" />

## Quick test

You may find the camera blur as it may not focusing your character, You can use the tracking settings in focus to get a quick result.

<img width="372" height="221" alt="Tracking" src="https://github.com/user-attachments/assets/8b4cb3dc-b2e6-4884-87ce-478f4d064861" />


