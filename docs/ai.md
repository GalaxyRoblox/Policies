# Galaxy AI Policy

This document governs the AI usage of Galaxy development staff members and external collaborators.

## AI Assets

In short: absolutely not. Generative AI for art assets in Galaxy is entirely prohibited. No AI imagery or audio is to be used in Galaxy or to represent Galaxy under any circumstances. This includes Decals/ImageLabels, textures, models, sounds, and music. Anyone intentionally contributing AI-generated assets to Galaxy will be immediately removed from the staff team, or if an external collaborator, collaborations will be ceased.

If an agreement is made to cease the use of AI asset generation, rejoining the staff team or resuming collaborations is allowable.

### Exception: Data within models

It is acceptable to use language models to manipulate the values inside the Configuration folder of a ship, or to move turret plates, alter spinal barrels, et cetera.

### Exception: Mechanical model manipulation

It is acceptable to use language models to write code to mechanically manipulate model files. For example, rescaling a model or changing the color of an existing part/mesh is okay.

Using AI to call mechanical mesh manipulation code is currently prohibited. For the time being, if we want to decimate a mesh, a human is required to open Blender and click the decimate button.

### Exception: Voicelines

Unfortunately, the Galaxy community and broader Roblox freelancing community do not presently include voice actors with acceptable recording studios to produce the voicelines we use in-game. Generative AI is used to create voicelines when no human is available to create the relevant asset.

If you have the recording studio setup and voice acting talent to replace an existing AI-generated voiceline that is currently in the game, please open a ticket in the [Galaxy Support Discord server](https://discord.gg/S2gvNbvA9f). We would love to eliminate any AI-generated voicelines in the game ASAP.

## AI Code

Using LLMs to generate code within Galaxy inside the dev team is acceptable and encouraged. All generated code must be reviewed by a human before it is shipped to main. It is additionally acceptable and encouraged to use AI to review changes to flag potential mistakes to the human reviewing a patch.

Galaxy's codebase is confidential information, and only trusted AI providers are to be used with it. Currently, it is only permissible to use OpenAI, Anthropic, Google, or your own hardware as an inference provider. Avoid contributing Galaxy's codebase to training data.

Developers using LLMs to write code must review their own code and test that it works as best they can **before** requesting review from other devs. Giving AI-generated code to other devs to review is a "slop grenade" and provides negative value to the team.

## AI Prose

Within human-reviewed code, small snippets of prose (notification contents, UI text, etc.) are permitted, but discouraged. Keep in mind that human-authored text universally reads more pleasantly, and you are encouraged to write your own prose.

Using AI to write large blocks of prose (e.g. Galaxy lore, ship descriptions intended for player consumption, etc.) is prohibited.

AI proofreading is acceptable, including applying AI-proposed typo and grammar fixes, provided a human authored the content. AI-enhanced find/replace is also allowable (for example, changing the class in a ship's description when changing its class).
