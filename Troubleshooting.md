# Troubleshooting

**The importer says it's not a SillyTavern folder.**
Pick the folder that has `server.js` in it, not a folder inside it.

**Nothing changed in SillyTavern.**
Close SillyTavern fully, import again, then start it. Refresh the browser tab.

**The character still has an old greeting.**
That's your old chat. Use **☰ → Start new chat**.

**"Mandatory prompts exceed the context size".**
Your tier is too big for your model. Import **LITE** or **STANDARD** instead, or raise the context size.

**The AI thinks I'm someone else.**
Set **Character Names Behavior** to **Message Content**. See [Better Roleplay](Better-Roleplay).

**A character knows things they shouldn't.**
Regenerate the reply. Smaller models slip up sometimes. A bigger tier or model helps.

**I want my old card back.**
Delete the new `Name.png` in `SillyTavern/data/default-user/characters/`, then rename `Name.png.bak` to `Name.png`.

**Windows says the .exe is unsafe.**
Click **More info → Run anyway**. It's unsigned, not harmful. Or use the Python version.
