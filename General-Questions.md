# Questions

This page hosts a variety of questions you might need answers about the mod. Feel free to create an issue for concerns with any part of the wiki.

## About Performance

Simply No Shading does not necessarily improve performance, and any effect on it may be negligible. It's important to be clear that Simply No Shading does not aim to generate better performance or be another performance mod, but it still should consider performance or minimize its impact when implementing or changing features.

A proper measure in performance is needed for actual confirmation. Anyway, here is a summary of version six and seven's modifications:
 - for static blocks: every check for shading is modified to include another check if shading should be outright disabled; all of this happens only when building chunks
 - for clouds: a similar check is added once for each direction and is reused for all clouds; happens only when the clouds are built
 - for experimental entity support: it's implemented by removing the lighting mixing code in the core shaders, which might negligibly improve performance

## Supported Minecraft Versions and Mod Loaders

Following are versions that will receive the latest updates for Simply No Shading:

 1. Latest major release (e.g. `1.21`, `1.21.1`, ...)
 2. Past major release (e.g. `1.20.6`, `1.19.4`, `1.18.2`)
 3. Joke updates (e.g. `24w14potato`)

Following are versions that may receive a single release:

 1. Latest snapshots
 2. Highly requested old versions

Other mod loaders have been considered, and attempts have been made, but are not yet ready, stable, or fleshed out to be usable and maintainable in their current state. Quilt might be able to run this mod, but there are no guarantees. Older versions are also considered and will be part of the mod loader support.

## Other Mod Loaders

Maintaining potentially different code or messing with a different build plugin may take time. Compatibility for ported mods (e.g. Sodium ports to Forge like Rubidium) may factor also take time. It isn't impossible, though it isn't a huge priority.

For Quilt, as long as it can support Fabric mods with no change, then it's all good.

## More Mod Support

Simply No Shading will try to maintain compatibility with other mods. There's no active search for incompatibilities, and only depends on issue reports! Compatibility with OptiFine via OptiFabric, as of now, will not be considered; similarly, closed-sourced mods are unlikely to be considered.