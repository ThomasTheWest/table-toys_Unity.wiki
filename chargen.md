# Assets/Scenes/chargen.unity
`chargen` shows how character customisation would work in T&B. Features include swapping body geometry (custom combinations of head and body segments), custom skin tones and eye colours, and saving this info for later use.

## Setup
There are several components involved in rendering the character.

### Character rig
The character model is exported with a half-body armature and every possible piece of customisable geometry. With the game's low-fidelity look, this setup has a negligible performance effect.
It's important that the exported mesh has strong naming standards on its segments to prevent any confusion when setting up the outfits script.

### Outfits script
The Outfit script handles the setup of dividing up the character rig. Different elements of the character model are sorted into prefabs that correspond to various outfits (heads and torsos). A single selectable outfit could include several separate components. 
This means that the Chargen script has limited need to mess with unwieldy prefabs, and simply uses functions to swap outfits. 

### Chargen script
The Chargen script enables selected outfits and disables everything else. It loads default values on first boot and creates a .json file when saving changes.
Also handled in the chargen script are public functions that buttons can use to navigate outfit options.

### UI
A simple arrangement of buttons lined up at the head and torso allow for users to change the character's appearance.