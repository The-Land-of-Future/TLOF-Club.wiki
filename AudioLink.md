# Lighting Panel In AudioLink Mode

## Section & Side Specific Toggles
To note: Yellow Toggles and Sliders are not supposed to sync in the UI! 
Most of those Toggles and Sliders are affected by what you have selected in the Advanced Section.
The Toggles will however affect the Lights for everyone.

Special Exceptions are:
- the R,G and B Sliders and the "Set Value to Color" Toggle. The Colour Grid itself is synced, but the Sliders and Toggle isn't.
- For the Macros the "Set from Action Buffer", "Apply Manually", "Bypass Apply", "Clear Apply", since the Action-Buffer is not synced. The Macro-Buttons themselves are synced however.
- For the Macros "Page 1" and "Page 2", since those only change the visuals of the Panel.
- In the Advanced Section the Selection of Section and Sides

## Macros
The main use for this is in Programming Macros.
The first macro Page is preprogrammed Colour combinations (which can however be changed).
The second macro Page is for your usage.

### Programming Macros

To Programm a Macro:
1. Enable the ⁨⁨`Apply Manually`⁩⁩ mode.
2. You can make any changes you like (except for changing a Color-Slot and changing Intensity Sliders), which will be queued up (inside an "Action-Buffer").
3. Press ⁨⁨`Set from Action Buffer`⁩⁩ and press a Macro-Button to set the Queued-Up Changes to the Macro!
4. Optionally go out of ⁨⁨`Apply Manually`⁩⁩ mode

Tip: If you only want to Append to a Macro, you can enable ⁨⁨`Apply Manually`⁩⁩, press the respective Macro-Button, queue up more changes and then save the changes back to the Macro-Button

## Apply Manually Mode

In Apply Manually Mode, you queue up changes into an Action-Buffer.
The changes inside the Action-Buffer can then be all applied at once, by pressing the ⁨⁨`Apply`⁩⁩ button or by going out of the ⁨⁨`Apply Manually`⁩⁩ mode.
If you don't want your queued-up changes to play, when going out of the ⁨⁨`Apply Manually`⁩⁩ mode, you can hit ⁨⁨`Clear Apply`⁩⁩ (or save the queued-up changes to a macro). This will get rid of your queued-up changes.

## A note about Intensity Sliders and Colours

Any changes to Sliders in the Intensity Panel and any Changes to Colours inside the Colour Grid will instantly be reflected inside the Club, regardless of the state of `Apply Manually`.
This is because those parts don't go through the Action-Buffer.

For the Colour the reason it doesn't go through the Action-Buffer is a limitation of 19 bits per value inside the Action-Buffer.
One Colour has however 24 bits of information (3*8 bits), which is too much.

The Intensity Slider don't go through the Action-Buffer system, because it is too much of a hassle.
Syncing Sliders is just annoying to get right and have it not be un-performant.
The decision was made, that those sliders are just not important enough.