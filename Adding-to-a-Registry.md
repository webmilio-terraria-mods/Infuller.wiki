For any and all missing registries, please head over to the [issues section of the repo](https://github.com/webmilio-terraria-mods/Infuller/issues) to request for specific additions.

## Common
All registries possess a form of `Register` method. The signature might vary from registry to registry and will usually follow the simple syntax of `Register(int type, T data)` where `T data` corresponds to the data the interface would usually request. You can see an example of this in [the prefix section](https://github.com/webmilio-terraria-mods/Infuller/wiki/Adding-to-a-Registry#Prefixes).

## Items
Adding an item to an existing registry is possible in **two** different ways. The first way is simply implementing the associated interface. For example, registering a `ModItem` as a bow is possible by implementing the `IBow` interface. This example won't ask you for anything more, but some interfaces (such as `IGun`) might ask you to provide more information, in this case the type of gun.

If a certain registry exists but the corresponding interface can't be found, the interface might have the `Infuller` prefix.

## Prefixes
The `IPrefix` interface provides a way to specify if a prefix is Very Bad, Bad, Neutral, Good or Very Good. This is called an alignment. These alignments correspond to the prefix tiers on the [wiki page](https://terraria.fandom.com/wiki/Modifiers#Complete_list). You can register prefixes by adding `IPrefix` to a `ModPrefix` class or by calling `Prefixes.Register(int type, PrefixAlignment alignment)` in `PostSetupContent`.