# Permission Levels

The Security System works by separating into multiple Permission Levels:
- Dancer: Can teleport to Dancer-Podiums, toggle Spotlights onto the Dancer-Podiums and go onto the Stage (excluding DJ-Booth)
- Staff: Removes blockades, which prevent access to any parts of the map.
- Dancer Manager: Staff + Dancer + Can Manage Dancers via a Separate, Persistent Security-List (from Auth-TXL) [currently with a max of 100 users].
- Light-Jockey: Can Additionally also access the Light-Jockey panel, which also allows setting a Spotlight onto any person and changing the Mappings used for the Screens inside the World
- Disk-Jockey: Can Additionally access the Player and can use the Microphone
- Host: Can Additionally accept Permission-Requests and change the Permission-Level of already accepted Permission Levels

# Assigning Permission Levels to Users

There are two different ways of mapping a user to a Permission Level inside the Security-System.
There is:
1. A List of Usernames, with implicit Permission Levels
2. A List of VRChat User Id's (note: Those Id's are NOT the Id's of the API and also don't persist, if a person rejoins!)

The Security-System will always map a user onto whichever permission is highest from both Mappings.

## Codes
Because the VRChat User Id's change with each time a Player joins a world, it is recommended, to use the List of Usernames where possible.
However a List of Usernames can only be used, if you have a Code to input (if you don't have a code, you can use the code 0, to use the security-system in only the second mode).

Inputting a code will load a Permission List from this repo in addition to a Club-Logo and 3 (possibly only 2 in the Future) Posters.

The Club Logo will replace the Main Logo in-front of the DJ-Booth inside the Club.
2 Posters will replace the Posters inside the Main Club-Room and also inside the Club-Entrace.

The 3rd Poster can only be seen inside the Club-Entrance.

### Getting a code
To get a Code for the Club you need to apply for one inside the support discord in the "code-requests" channel: https://discord.tlof.party
If your code-request is accepted, you will get the code for your club and access to https://neoluma.tlof.party/ , where you can login with discord and manage Posters, VRChat Permissions granted by the code and the Discord-Users, who can access your Club.

Please be aware, that NO changes will automatically be reflected in the club.
You will need to press the "Request a Club-Update with the saved information" Button, which will open up a PR in this Repository for Review.
This is just to make sure, that there is no explicit content in the club (via pictures, or maybe later via signs, visible to visitors).
Therefore I ask, that you give me a reasonable amount of time to review changes (usually I see Club-Update requests within at-most a day).

### Managing a code
To manage your existing Code you can use the Website: https://neoluma.tlof.party
There you can queue-up changes of everything the code allows you to customize.

When you are done adding changes you can Submit the Changes, which will automatically open up a ["Pull Request"](../pulls) in this Repository for me to review.