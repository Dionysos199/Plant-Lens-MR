# Plant Lens

**Look at a plant through a Meta Quest headset, take a picture, and find out what it is.**

[![Watch the demo](https://i.ytimg.com/vi/stWM5Vy0kuI/hqdefault.jpg)](https://www.youtube.com/watch?v=stWM5Vy0kuI)

*Click to watch the demo (23 seconds).*

## How it works

1. The headset's passthrough camera takes a picture of what is in front of you.
2. The picture is sent to the [plant.id](https://plant.id) service.
3. The answer appears as text inside the headset.

## The code

`Scripts/PlantIdentifier.cs` turns the picture into a web request, sends it and shows the result.

This repository contains my own script, not a complete Unity project. The full prototype is in the [PlantLens branch](https://github.com/Dionysos199/XRBootcamp_Prototypes/tree/PlantLens) of my fork. You need your own plant.id key, which you set in the Inspector.

## Status

A short prototype from May 2025.

## Built with

Unity 2022.3, C#, Meta Quest Passthrough Camera API, plant.id

## Credits

Built on Meta's [Passthrough Camera API samples](https://github.com/oculus-samples/Unity-PassthroughCameraApiSamples).
