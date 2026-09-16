# Assets/Scenes/chargen.unity
`chargen` shows how character customisation would work in T&B. Features include swapping body geometry (custom combinations of head and body segments), custom skin tones and eye colours, and saving this info for later use.

## Setup
There are several components involved in rendering the character.

### Character rig
The character model is exported with a half-body armature and every possible piece of customisable geometry. With the game's low-fidelity look, having every outfit on the single .fbx has a negligible performance effect.
It's important that the exported mesh has strong naming standards on its segments to prevent any confusion when setting up the outfits script.

### Outfits script
The Outfit script handles the setup of dividing up the character rig. Different elements of the character model are sorted into prefabs that correspond to various outfits (heads and torsos). A single selectable outfit could include several separate components. 
This means that the Chargen script has limited need to mess with unwieldy prefabs, and simply uses functions to swap outfits. 

The Outfit script also handles colour changes. As it swaps outfits, it goes through the materials in each segment, seeing if they match the user-variable skin, hair, or eye materials. If they do contain any of those materials, the script accesses their colour attribute and changes it to the colour set in the Chargen script.

### Chargen script
The Chargen script handles changing outfits and colours, as well as loading and saving user preferences. Player preferences are stored as a single string, allowing for new cosmetic options to be tacked on to the end of the string, or for users to convieniently share their configurations with each other by copy pasting their string. The Chargen script parses the different outfit indices and colours each time the preferences file is loaded, turning the substrings into usable variables.

Also handled in the chargen script are public UI functions that in-scene buttons can use to navigate outfit options.

### UI
A simple arrangement of buttons lined up at the head and torso allow for users to change the character's appearance. The three user-variable colours (skin, hair, and eye colours) each have a colour-picker to change colours..