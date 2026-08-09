Welcome to the wiki of Club Neoluma!
This is a Repo for a VRChat world.

The main Link is this: https://vrchat.com/home/world/wrld_d3c63056-8295-432a-bb9d-a0f6319444b6/info

There is however a Stable and Unstable Development version:
- Stable Development: https://vrchat.com/home/world/wrld_41dfc5c5-212f-4249-85b0-97a5cc2f8cd6/info
- Unstable Development: https://vrchat.com/home/world/wrld_e1548481-417c-4b2e-b2be-7e49ce669549/info

# General
In the Club there are two main operating modes:
- Controlling the lights in AudioLink mode: see [AudioLink Page](./AudioLink) or [Midi](../blob/main/MIDI/README.md)
- Controlling the lights via DMX Info inside the playing Video/Stream (see [DMX Page](./DMX))

Additionally there is also a Security system (see [Security System](./Security-System)), which is worth looking into.

# Screen Mappings
And Finally if you want to do something fancy with the Screens inside the Club, you might want to look at [the Screen Mappings](../tree/main/ScreenMappings).
Specifically there are three Mapping modes:

## Full
The entire Stream is visible on all Screens

## Cropped
The lower 208px in a Stream with 1080px Height will be cut-off, to hide DMX Gridnode Data.
<details><summary>Mapping Image</summary>

![An 1920x1080 image with only white pixels, except the lower 208px, which are black](https://raw.githubusercontent.com/The-Land-of-Future/TLOF-Club/refs/heads/main/ScreenMappings/Cropped.png)

</details>

## Mapped
Each Screen is Mapped onto different Sections of the Stream. This effectively makes it, so that each Screen only has 1/4'th of the Stream resolution. If you usually stream in 1280x720 (or 720p), then it would be advised to stream instead in 1920x1080 (or 1080p).
<details><summary>Mapping Image</summary>

![An 1920x1080 image, with differently Coloured Sections for each Screen in Club Neoluma](https://raw.githubusercontent.com/The-Land-of-Future/TLOF-Club/refs/heads/main/ScreenMappings/Mapped.png)

</details>

# Security System

To learn more about the Security System, [go here](./Security-System)