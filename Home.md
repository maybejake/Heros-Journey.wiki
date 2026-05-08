Hero's Journey adds 16 new Eyes of Ender to the game, each with a unique source. 12 different eyes are required to open the End Portal. This datapack is very much inspired by jack-bagel's [End Remastered](https://modrinth.com/mod/endrem) mod which you should definitely check out!

Mod downloads are available on Modrinth, but this is first and foremost a datapack. This means that there may be some quirks that set it aside from other mods made specifically for their respective mod loaders.

Hero's Journey has been designed with compatibility in mind, no vanilla loot tables are modified making this compatible with any other datapack!

|Eyes|   |
|---|---|
| [Amber Eye](https://github.com/maybejake/Heros-Journey/wiki/Amber-Eye) | ![amber_eye](https://github.com/user-attachments/assets/daca89fc-1542-4715-84ca-a41e60d31f75) |
| [Aquatic Eye](https://github.com/maybejake/Heros-Journey/wiki/Aquatic-Eye) | ![aquatic_eye](https://github.com/user-attachments/assets/562dc115-bb97-410f-965a-ccea899846ad) |
| [Archaic Eye](https://github.com/maybejake/Heros-Journey/wiki/Archaic-Eye) | ![archaic_eye](https://github.com/user-attachments/assets/fded0a4b-36fa-4639-adee-ce597b10cf1c) |
| [Beastmaster's Eye](https://github.com/maybejake/Heros-Journey/wiki/Beastmaster's-Eye) | ![beastmasters_eye](https://github.com/user-attachments/assets/ecf2e2f4-4270-46cc-babc-383f18c204fa) |
| [Bound Eye](https://github.com/maybejake/Heros-Journey/wiki/Bound-Eye) | ![bound_eye](https://github.com/user-attachments/assets/c37b5427-5270-4d43-81c6-8e7c8df227df) |
| [Curious Eye](https://github.com/maybejake/Heros-Journey/wiki/Curious-Eye) | ![curious_eye](https://github.com/user-attachments/assets/8d87d549-2afb-49b8-8fe4-b5824c61f5db) |
| [Elder Eye](https://github.com/maybejake/Heros-Journey/wiki/Elder-Eye) | ![elder_eye](https://github.com/user-attachments/assets/6354b065-3435-42a1-90f1-9a5f471346e2) |
| [Eldritch Eye](https://github.com/maybejake/Heros-Journey/wiki/Eldritch-Eye) | ![eldritch_eye](https://github.com/user-attachments/assets/74752568-52ac-4352-9298-b91d59b79a0d) |
| [Entombed Eye](https://github.com/maybejake/Heros-Journey/wiki/Entombed-Eye) | ![entombed_eye](https://github.com/user-attachments/assets/393ee5a7-634f-4914-a0fd-9e1fcfabb538) |
| [Forged Eye](https://github.com/maybejake/Heros-Journey/wiki/Forged-Eye) | ![forged_eye](https://github.com/user-attachments/assets/90c218fb-b661-4d69-a52a-8c816600cacf) |
| [Golden Eye](https://github.com/maybejake/Heros-Journey/wiki/Golden-Eye) | ![golden_eye](https://github.com/user-attachments/assets/06602a3b-1eba-4b47-86d3-c3567616a374) |
| [Ominous Eye](https://github.com/maybejake/Heros-Journey/wiki/Ominous-Eye) | ![ominous_eye](https://github.com/user-attachments/assets/61dce328-0737-476f-b127-ff44ed869fbe) |
| [Opulent Eye](https://github.com/maybejake/Heros-Journey/wiki/Opulent-Eye) | ![opulent_eye](https://github.com/user-attachments/assets/a6a141d4-02e3-487a-8a22-b7fccba23a39) |
| [Queen's Eye](https://github.com/maybejake/Heros-Journey/wiki/Queen's-Eye) | ![queens_eye](https://github.com/user-attachments/assets/c85359d8-38fd-48da-a089-fe166c063ee7) |
| [Spellbound Eye](https://github.com/maybejake/Heros-Journey/wiki/Spellbound-Eye) | ![spellbound_eye](https://github.com/user-attachments/assets/e0f81fa3-b4ac-4fb7-ae79-eb05b56e107c) |
| [Withered Eye](https://github.com/maybejake/Heros-Journey/wiki/Withered-Eye) | ![withered_eye](https://github.com/user-attachments/assets/4aa97cac-0b0f-4248-9989-677257d4f6e0) |

# Commands
The eyes can spawned in via loot tables: `/loot give @s loot give hsj:...`

# Custom Eyes
As of v2.0, the eyes added by Hero's Journey are fully data-driven, meaning that other datapacks can add their own eyes. Use the existing eye's as a template, then change the `hsj.eye.type` field in `minecraft:custom_data` to an identifier for your new eye. Then, change the item model to one for your eye.

The eye's item model also handles its appearance when placed on an end portal frame, using the "head" case. You are free to inherit from `hsj:block/portal_eye` or `hsj:block/portal_eye_sided` and add your own textures.
