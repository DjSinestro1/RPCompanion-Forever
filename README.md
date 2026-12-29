# RP Companion for WoW Forever

**WoW Forever on Windows x64. AI drafts require the separate Windows companion and access to the hosted service.** Installing the addon alone does not enable writing. Check the release page for availability before installing.

Describe your character in one sentence, then open **/rpc** or click the inkpot on your minimap. A courtly priest and a dockside mage can give very different answers to the same question.

- **Reply** to a line you select from chat. Add up to three more lines if the conversation needs context.
- **Emote** an action. Give the writer a cue like *I hide the torn map in my sleeve*.
- **Rewrite** a rough draft in your character's voice. Try **Another** for a different take.

Edit the result, check the channel, then choose **Place in chat**. You decide whether to press Enter. RP Companion never sends messages or controls your character.

## Setup

1. Close WoW. Get **RPCompanion-Setup.exe** manually from the project release page below. The Windows installer is unsigned. It includes the addon, the companion and 200 small numbered reply addons. Leave those enabled. They carry drafts back into the game.
2. Open **RP Companion** from the Windows Start menu. Keep it running with one visible Forever window in windowed or borderless mode.
3. Log in, type **/rpc** and save your character. Try **Rewrite** with a short line. Turn on chat capture only if you want to select messages. Use **/reload** if your reply slots run out.

## What the companion reads and sends

The companion samples the upper-left area of the visible game window to read the addon's brief encoded progress strip. It decodes locally. Screenshots are not uploaded. It writes temporary reply data into the addon's own files. If you move the game, it checks the running Forever installation before switching folders.

Chat capture is optional. Whispers require separate permission. A writing request sends your active character details, your input, the selected line and any context you approved to RP Companion and its AI provider, OpenAI. Only select messages you have permission to share. Avoid personal or sensitive information. The service records usage and quota information. OpenAI may retain content for abuse monitoring. Review generated suggestions for mistakes and tone.

## Links and credits

- [Windows companion, availability and setup](https://github.com/DjSinestro1/RPCompanion-Forever/releases)
- [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)
- Transport adapted from [chelinho139/wow-ai](https://github.com/chelinho139/wow-ai) under the MIT license. Notice included. The quill icon was made with AI assistance.
