World rules edits the game's sandbox settings in `<data folder>\Server\<id>_SandboxVars.lua`: zombie population and behaviour, loot, time and day length, XP, vehicles, farming and the rest of the game's sandbox options.

## Using it

- **Search** finds a setting by name or description.
- **Only settings changed from the default** narrows the list to what you've customised.
- Settings use the right control: a dropdown for choices, a checkbox for on/off, a number box for numbers.
- A changed setting is highlighted, with a **Default** button to put it back.

Click **Save** to write the file, or **Discard changes** to drop your edits. The bottom line counts the settings and how many differ from the default.

## When changes apply

Changes apply when the server restarts. Some only affect parts of the map nobody has visited yet: loot, for example, is decided when an area is first loaded. Set the world rules before players spread out, or [Reset & wipes](Reset-and-Wipes) to a new world.

## Safety

- The page is built from the file itself, so settings added in future game versions appear automatically.
- ezpz only changes values in place. Comments, order and anything it doesn't recognise are kept.
- Each save keeps the previous file as a `.bak` copy.
- If the file looks unfamiliar, ezpz won't edit it and offers **Edit in Notepad** instead.
