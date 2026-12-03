# CHANGELOG

## 0.1

- Initial release

## 1.2.5-rc.1 (2026-12-02)

## 1.2.5-rc.2 (2026-12-03)

### Installation and Distribution

- Added a dedicated installation manifest for the V14 compatibility fork.
- Enabled installation through Foundry's package manager.
- Established a dedicated release branch for future update distribution.
- Added a version-specific GitHub download URL.
- No changes to gameplay mechanics or character data models.

Direct installation and update functionality are subject to deployment testing. All known limitations from rc.1 remain applicable.

### Unofficial Foundry V14 Compatibility Port

Maintained by Witch Queen IAO.

Based on Lone Wolf Fists v1.2.4. Targeted and initially tested against Foundry VTT 14.370.

### Changes

- Migrated grid configuration to the modern manifest format.
- Removed the obsolete Active Effects legacy transferral configuration.
- Restored superclass Actor data preparation for compatibility with the V14 Active Effects framework.
- Corrected the duplicate utility namespace to restore embedded item creation.
- Removed upstream manifest and download URLs for independent local maintenance.

### Compatibility Testing

- World initialization and character creation.
- Player character and NPC sheets.
- Squad, Platoon, Titan, Domain and Vehicle sheet rendering.
- Archetypes, masteries and compendium access.
- Equipment, armor, martial arts forms and techniques.
- Effort rolls and custom chat rendering.
- Character data persistence after interface reload.
- Scene creation, token placement, initiative and round advancement.
- Initial-phase Active Effects application and removal.

### Known Limitations

- ApplicationV1 sheets and dialogs remain deprecated.
- Deprecated global renderTemplate and FormDataExtended calls remain.
- Automated technique activation is not implemented.
- Final-phase and item-transferred Active Effects require further testing.
- Embedded item creation requires explicit regression test confirmation.
- Foundry V13 compatibility is not maintained or verified.

This is an unofficial compatibility release candidate. The original developers' attribution and licensing remain unchanged.
