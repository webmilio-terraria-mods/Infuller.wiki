Welcome to the Infuller wiki!

## Currently Supported
### Items
All items registries posses the `Is(int type)` method which will return `true` if the item falls under the category. A category that mentions `registered by existence` simply means the library knows of it's existence but that various subcategories (i.e. types of Guns) are not present.
- Guns : registered by existence and type
  - The types are a form of flag, meaning it's possible for something to be both a Pistol and a Rifle (`Pistol | Rifle`)
  - The existing types are: `Pistol`, `Shotgun`, `SMG`, `Cannon`, `Flamethrower`, `Rifle`, `SemiAutomaticRifle` (possesses `Rifle` flag), `AutomaticRifle` (possesses `Rifle` flag), `Other`
- Bows : registered by existence
- Repeaters : registered by existence

### Prefixes
- Simple alignment information, such as if a prefix is "good" or "bad". These alignments correspond to the prefix tiers on the [wiki page](https://terraria.fandom.com/wiki/Modifiers#Complete_list).