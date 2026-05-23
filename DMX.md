This Wiki-Entry won't go too much into specific DMX-Controlling Software.
You are expected to figure that bit out yourself.

# DMX Format

For DMX in this Club the expected format is:
- [HNode](https://github.com/Happyrobot33/HNode/releases/latest)
- in Binary Stage Flight mode
- The HNode Output should be at the very Top of the screen

Internally the Output data is translated back to VRSL Data with https://github.com/Happyrobot33/MDMX-To-VRSL/

<details><summary>Example Image for HNode Positioning</summary>

![An 1920x1080 image with only white pixels, except the lower 208px, which are all black](https://raw.githubusercontent.com/The-Land-of-Future/TLOF-Club/refs/heads/main/ScreenMappings/Cropped.png)

</details>

# Fixture Addresses

There are two ways which you can find out which fixtures exist where.

## QLC+
You could install [qlc+](https://www.qlcplus.org/download) (either v4 or v5 should work).
v4 has been out for a long time and is really stable.
v5 brings some neat new improvements, such as a 3d viewer and a different (imo better) way of setting dmx values, but it's not as stable as v4.

Afterwards [download the repository](https://github.com/The-Land-of-Future/TLOF-Club/archive/refs/heads/main.zip) and extract it.
Now you should be able to just open up QLC+ and open the `DMXLightMap.qxw` file in the `qlcplus` folder inside the `DMX` folder.

And Finally if you go towards the Device View you can see all Lighting Fixtures and their Channel assignments.

## JSON

Otherwise there is also [a JSON file](https://raw.githubusercontent.com/The-Land-of-Future/TLOF-Club/refs/heads/main/DMX/VRSL%20DMX%20Patch%20Data.json), which provides an export of all fixtures.
In the JSON each fixture-id is mapped to one type of Fixture, [as listed here](https://raw.githubusercontent.com/The-Land-of-Future/TLOF-Club/refs/heads/main/DMX/FixtureIds.txt).

### Missing Fixture in JSON
Another thing to note, is that there is one thing missing from the JSON.
There are an additional 128 consecutive WallLineHistory Fixtures in Universe 4 (starting at Channel 1 and filling the entire Universe).
Each Fixture consists of 4 channels:
- Red
- Green
- Blue
- (Emission) Intensity

### About specific Channel-Information

For exact details on what each fixture does at which channel values you can look at [the `.qxf` files in the Repository](https://github.com/The-Land-of-Future/TLOF-Club/tree/main/DMX/qlcplus).

### Naming Schema in JSON

The Names of each Fixture are structured in this way: `(<key>:<value>;)+<number>`
Where `<key>` and `<value>` are text, however not containing `:` or `;` and `<number>` is just a number.

These are (roughly) the Keys you can expect:
- `Section`
- `SubSection`
- `Side`
- `Direction` (mostly for Co2)
- `DirectionVertical` (mostly for Co2)

The Number from the Name is distinct in each combined Section,SubSection and Side.
Please note for this, that a Name without any Side is seen as differing from a Name with a Side, assuming that all other things stay the same.
One example for these are tree different Fixtures: `Section:CenterScreen;SubSection:Top;1`,`Section:CenterScreen;SubSection:Top;Side:Left;1` and `Section:CenterScreen;SubSection:Top;Side:Right;1`

# About each (new/custom) Fixture:
All channel Values should be taken as roughly.
If you want consistent behaviour you should seek out the middle of each range, or if a range goes to the very beginning or end, just use the beginning or end.

## Co2, Confetti, Bubbles
All of those have one Channel, which relates to if the Effect should activate.

190-255: The Effect will fire once, with it's predefined Length. After firing once, the Effect will need to be "reset" to fire again.
64-189: Nothing happens. This is indented as a sort-of Buffer-Zone.
0-63: The Effect "resets" and will be ready for activation again.

## Fire

For the Fire fixture each Channel has the same Behaviour, except there are 3 Channels:
- Left Fire
- Middle Fire 
- Right Fire

## Toggle

This is mostly used for activating Signs in the Club.
0-127: Off
128-255: On

## Wall Lines

This Fixture controls how the effects on the Walls Behave.
This Fixture additionally pulls Colour and Intensity information from the Wall Line History.

State:
0-42: "Fix", all Wall-Lines will take on the Colour in the first Wall Line History (Universe 4, Channel 1-4)
43-84: "Wave Forward", the further a Wall Lines is from the "Front" (where the DJ-Booth is) of the Stage is, the further back in the Wall Line History the Colour is from
85-127: "Wave Center" similar to "Wave Forward", except the it's relative to the Centre of the Club
128-169: "Wave Up" similar to "Wave Forward", except from the Bottom of the Club
170-212: "Wave Down" similar to "Wave Forward, except from the top of the Club
213-255: "Flash". The Wall-Lines will Flash repeatedly. The intensity of the first Wall Line History (Universe 4, Channel 4) will make it flash faster.

Emission Intensity (for all of the Wall-Lines)
0-255: Increasing Intensity

Speed:
0-255: Will make the Wall-Line-History repeat itself inside the Club faster and faster. 0 maps the Wall-Line-History exactly once

## Wall Line History

There are 128 Consecutive Wall Line History Fixtures Starting in Universe 4, Channel 1.
Each Fixture has 4 Channels:
- Red
- Green
- Blue
- Emission Intensity
