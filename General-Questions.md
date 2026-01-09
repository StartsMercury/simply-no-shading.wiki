# Questions

Not necessarily an FAQs page though it is a page with questions that have answers.

## About Performance

The aim of Simply No Shading is not improved performance. Performance is a consideration when implementing features. It's always welcomed to do your own performance measurements, perhaps even find performance issues caused by this mod, if so feel free to [open an issue].

[open an issue]: https://github.com/StartsMercury/simply-no-shading/issues/new/choose

Here are some technical information:
 - For static blocks, a check is ran once per quad during chunk mesh building (client-side chunk loading). 
 - For clouds, a similar check is ran once for an individual cloud's face during cloud rebuild. A rebuild usually occur when old clouds leave the render distance and new once enter.
 - For entities:
    - Prior to `1.21.6`, specific core shader internals are copied to handle the Totem of Undying use animation and with item components allowing any item to have said animation on use. They use the same core shader manipulation mentioned below, except that there is no check, the original shading call is omitted.
    - For `1.17`, or around when core shaders are added, and newer, checks are ran during resource loading, specifically during shader preprocessing. Additionally, a check is added into select core shaders to conditionally skip the original shading for entities.
    - Prior to `1.17`, shading calculation is normally toggled and ran constantly throughout the rendering code. It may call underlying legacy OpenGL functions. A few checks are added to skip the toggle for certain areas to emulate `1.17+` entity shading features.

## Supported Minecraft Versions and Mod Loaders

> [!NOTE]
> Target versions are currently being reconsidered. It may be something like this:
> * version `7.x` will remain in maintenance for the same target Minecraft versions, older versions may be considered.
> * versions `8.x` or later will likely only be maintained for the latest version of Minecraft.

Simply No Shading should be simple enough to port to many version of Minecraft, both old and new. Though there's only so little time to support a few subset of it all.

Following are versions that will receive the latest updates for Simply No Shading:

 1. Latest major release (e.g. `1.21`, `1.21.1`, ...)
 2. Past major release (e.g. `1.20.6`, `1.19.4`, `1.18.2`)
 3. Joke updates (e.g. `24w14potato`)

> [!NOTE]
> With the new content drops the set of supported versions may require reconsideration. It may look something like:
> 1. Latest major release or drop and respective hotfixes (e.g. `1.21.6`, `1.21.7`, `1.21.8`)
> 2. Previous major releases and drops (e.q. `1.17.1`, `1.19.4`, `1.20.6`, `1.21.1`, `1.21.2`, `1.21.4`, `1.21.5`)
> 4. Handpicked versions (e.q. `1.20.1`)
> 3. Joke updates (e.g. `24w14potato`)

Following are versions that may receive a single release:

 1. Latest snapshots
 2. Highly requested old versions

Support for other mod loaders is considered but no promises just yet.

## Additional Mod Support

Simply No Shading will try to not break other mods. Incompatibilities can only be discovered through encountering in the wild and as such, feel free to [open an issue]. The more documentation or proper information, the better. Closed-sourced mods may be considered but it will most likely be of lowest priorities.

Also, compatibility with OptiFine via OptiFabric, as of now, will NOT be considered