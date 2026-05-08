Hero's Journey adds 16 new Eyes of Ender to the game, each with a unique source. 12 different eyes are required to open the End Portal. This datapack is very much inspired by jack-bagel's [End Remastered](https://modrinth.com/mod/endrem) mod which you should definitely check out!

Mod downloads are available on Modrinth, but this is first and foremost a datapack. This means that there may be some quirks that set it aside from other mods made specifically for their respective mod loaders.

Hero's Journey has been designed with compatibility in mind, no vanilla loot tables are modified making this compatible with any other datapack!

|Eyes|   |
|---|---|
| [Amber Eye](https://github.com/maybejake/Heros-Journey/wiki/Amber-Eye) | <img alt="amber_eye" src="https://github.com/user-attachments/assets/9f816bd1-6272-454d-86e7-31beab12a6df" /> |
| [Aquatic Eye](https://github.com/maybejake/Heros-Journey/wiki/Aquatic-Eye) | <img alt="aquatic_eye" src="https://github.com/user-attachments/assets/3cabe7e3-9476-40ce-9070-41e27b6d8e35" /> |
| [Archaic Eye](https://github.com/maybejake/Heros-Journey/wiki/Archaic-Eye) | <img  alt="archaic_eye" src="https://github.com/user-attachments/assets/579fa470-48ee-4238-8bff-85ca99bb1609" /> |
| [Chimaeric Eye](https://github.com/maybejake/Heros-Journey/wiki/Chimaeric-Eye) | <img alt="chimaeric_eye" src="https://github.com/user-attachments/assets/56f71292-e80b-4c49-ac8f-6240ebddca58" /> |
| [Bound Eye](https://github.com/maybejake/Heros-Journey/wiki/Bound-Eye) | <img alt="bound_eye" src="https://github.com/user-attachments/assets/7b23cf17-ee05-464e-8c33-6579fb07b783" /> |
| [Curious Eye](https://github.com/maybejake/Heros-Journey/wiki/Curious-Eye) | <img alt="curious_eye" src="https://github.com/user-attachments/assets/5479be59-ce43-4c20-8927-92075dca60e7" /> |
| [Elder Eye](https://github.com/maybejake/Heros-Journey/wiki/Elder-Eye) | <img width="32" height="32" alt="elder_eye" src="https://github.com/user-attachments/assets/6bb689ce-81dd-4379-b60a-fa128c162e5d" /> |
| [Eldritch Eye](https://github.com/maybejake/Heros-Journey/wiki/Eldritch-Eye) | <img width="32" height="32" alt="eldritch_eye" src="https://github.com/user-attachments/assets/b6857cb6-4d16-45d4-a0e2-71dbdca315c7" /> |
| [Creeping Eye](https://github.com/maybejake/Heros-Journey/wiki/Creeping-Eye) | <img alt="creeping_eye" src="https://github.com/user-attachments/assets/86356573-e919-40fd-a62e-fdb5189adffb" /> |
| [Forged Eye](https://github.com/maybejake/Heros-Journey/wiki/Forged-Eye) | <img alt="forged_eye" src="https://github.com/user-attachments/assets/ce1ea354-ae79-4742-a354-5de52cb69179" /> |
| [Golden Eye](https://github.com/maybejake/Heros-Journey/wiki/Golden-Eye) | <img width="32" height="32" alt="golden_eye" src="https://github.com/user-attachments/assets/c09c3dc8-c443-4a55-a2d6-19fe60b628e6" /> |
| [Ominous Eye](https://github.com/maybejake/Heros-Journey/wiki/Ominous-Eye) | <img alt="ominous_eye" src="https://github.com/user-attachments/assets/ec1340d2-bc35-43d1-b6de-3c2e411d599c" /> |
| [Opulent Eye](https://github.com/maybejake/Heros-Journey/wiki/Opulent-Eye) | <img alt="opulent_eye" src="https://github.com/user-attachments/assets/49c1e58e-a508-42e8-8984-033abf8f1fce" /> |
| [Queen's Eye](https://github.com/maybejake/Heros-Journey/wiki/Queen's-Eye) | <img alt="queens_eye" src="https://github.com/user-attachments/assets/ef4e7da6-4cd9-4701-9670-0e569eac59e7" /> |
| [Spellbound Eye](https://github.com/maybejake/Heros-Journey/wiki/Spellbound-Eye) | <img width="32" height="32" alt="spellbound_eye" src="https://github.com/user-attachments/assets/11313fb3-aec4-4df2-bf30-8d2f8527d48e" /> |
| [Withered Eye](https://github.com/maybejake/Heros-Journey/wiki/Withered-Eye) | <img width="32" height="32" alt="withered_eye" src="https://github.com/user-attachments/assets/fbac1bd9-64fe-496c-bc1d-cc29250c3e05" /> |

# Commands
The eyes can spawned in via loot tables: `/loot give @s loot give hsj:...`

# Custom Eyes
As of v2.0, the eyes added by Hero's Journey are fully data-driven, meaning that other datapacks can add their own eyes. Use the existing eyes as a template, then change the `hsj.eye.type` field in `minecraft:custom_data` to an identifier for your new eye. Then, change the item model to one for your eye.

The eye's item model also handles its appearance when placed on an end portal frame, using the "head" case. You are free to inherit from `hsj:block/portal_eye` or `hsj:block/portal_eye_sided` and add your own textures.
