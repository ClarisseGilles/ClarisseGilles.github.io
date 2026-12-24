# Distant Horizons (NeoForge 1.21.1)

## 10567583

Highlights:

Upped API version 7.3.0 -> 7.4.0

Add MC 26.4.1 support

Reduce VRAM usage by ~66%
Iris requires an update in order to see these savings when using shaders on newer MC versions

Using Iris on an older MC version will result in these savings not being present for compatibility reasons

Increased the max render distance to allow rendering the entire world

Added tree, structure, and foliage generation to surface generation

Significantly improved surface world gen speed for Minecraft 1.19.2 and newer

New BlockID API for shader mods like Iris (needs Iris support)

Accurate glass rendering

Plant model offsets and connected fences in 1.12.2

Known Issues

The world gen ETA is extremely inaccurate for Surface generation

Full Changelog

Additions:

MC 26.4.1 support

Tree, structure, and foliage generation to surface generation

Saved LODs only mode for servers
A server can be set to only send the LODs it already has, without generating new ones for players

F3+U frustum capture debug keybind

Show VRAM usage and LOD buffer count in F3

1.12.2 model offsets

Chat messages for world import errors

New BlockID API for shader mods like Iris (needs Iris support)

Improvements:

New vertex format lowers LOD buffer VRAM usage by ~66%
Iris requires an update in order to see these savings when using shaders on newer MC versions

Using Iris on an older MC version will result in these savings not being present for compatibility reasons

Increased max render distance radius from 4096 chunks to 2 million chunks
A 2 million chunk radius is the entire Minecraft world

Increased the lowest possible LOD detail level from 8 to 20
This allows rendering the entire Minecraft world at the medium quality preset and allows for faster world generation

Significantly improved surface world gen speed for Minecraft 1.19.2 and newer

Glass, stained glass, and water now render per-pixel transparency

Fences, walls, and other connected models now connect across chunk borders in 1.12.2

Changes:

Increased max render distance radius from 4096 chunks to 2 million chunks

Top face of blocks no longer use the LOD color when their texture is overwritten by the API

World import error log is only logged once instead of for every failed chunk

Bug Fixes:

Chunk update tasks no longer grow infinitely when flying faster than the CPU can keep up

Zooming no longer causes rendering errors on OpenGL for 1.21.11 through 26.3

Generic objects (beacons, and clouds) now report the correct materials on OpenGL

Fixed missing server commands on 26.4

## 10154168

Highlights:

Add MC 26.4 support

Improve LOD loading speed

Improve LOD loading speed when zooming in

Full Changelog

Additions:

MC 26.4 support

Improvements:

Improve chunk -> LOD building performance for BigGlobe worlds

Optimize render loading

Reworked zoom and LOD render load priority
LODs will now start loading directly where the camera is looking

Changes:

Updated ZStd library 1.5 -> 1.6

Bug Fixes:

Fix corrupted LOD data not being deleted

Removals:

Remove raw OpenGL rendering for MC 26.4
All older MC versions still have raw OpenGL rendering

This is in preparation for MC moving fully to Vulkan

## 10023969

Highlights:

Upped API version 7.2.0 -> 7.3.0

Add MC 1.7.10 support

Add community submitted support for over 150 languages

Add block model rendering
This doesn't include block entities like chests

Full Changelog

Additions:

Add MC 1.7.10 support

Add localization files for over 150 languages

Add block model rendering
This doesn't include block entities like chests

Add sloped water rendering

Add Iris multi-backend support
This is laying the groundwork for Iris Vulkan support

Display a dialog if the SQL update scripts take a long time to run

Add grass block side-rendering

Improvements:

Allow changing Render Definitions while the game is running

Improve Chunky API handling

Add logging for missing/broken icon textures

Improve how DH handles unknown rendering APIs

Limit GL block mipmap levels so the lowest mip is exactly one block

Clear biome wrapper cache on world close
Should help resolve issues with mods that use DH's biomes

Reduce allocations in chunk update manager queue loop

Save chunk hashes during chunk world gen

Sample the top of LOD columns instead of the bottom
This improves biome/color resolution with modded worlds and underground biomes

Don't have ChunkUpdateQueueManager busy wait

Darken leaf gaps to better match vanilla's fast leaf setting

Changes:

Iris 1.11.99 and older are now incompatible on MC 26.3
Iris 1.12 or newer is needed for the multi-backend support

Bug Fixes:

Fix auto updater failing on Linux due to duplicate quotes

Cancel futures for interrupted world gen tasks so they don't get stuck

Fix null pointer in Camera.update()

Fix a potential deadlock in ServerThreadTaskHandler

Release old world gen tickets in 1.7.10 and 1.12.2

Fix thread preset command missing its comment

Fix Quick Render toggle config when changed via the API

Fix DH getting 0 threads from C2ME and crashing

Fix fog not using the correct max thickness

Fix world gen not unbinding on level close

Fix Blaze3D and beacon rendering at 10 million or more blocks from the world origin

Fix birch leaf tinting

Fix DH crashing the server if the server rejects the client's mods

Fix transparent blocks under overhangs and in full sun

Fix debug keybinds on all mod loaders

Fix rare GL_POLYGON_MODE overflow issue on Mac

Fix GL test renderer on MC 26.3

Fix DH not rendering when at yaw 180 and pitch 0

Fix blocks to ignore tooltip typo

Fix crashing when Sodium is installed on a dedicated server

Maybe fix changing player level to an unloaded server level

Fix a leak caused by PositionalLockProvider cleanup not running

Fix chunk wrapper block getter using the wrong position in MC's debug world

Preserve linear temporal history sampling after the TAA render pass

Fix generation bounds not being properly handled on client

Fix log top colors

Maybe fix infinite LOD reread loop after server generation completes

Fix a race condition with replacement blocks

Fix override injector concurrency issue

Fix shutdown race in AbstractLodRequestState

fix DH world gen not finding biomes for pre-existing chunks on MC 1.21.1 (and potentially other MC versions as well)

## 9004764

Highlights:

Fix Iris on MC 26.1.2 and newer having rendering issues (most noticeable with Bliss shaders)
Fix Iris 26.1.2+ not having access to DH's lightmap

Fix Iris 26.1.2+ having incorrect blend

Only disable DH world gen when Chunky world gen is also active

Up config version 4 -> 5
This will clear your config

This is necessary to fix an issue where some users are missing necessary config values related to grass textures

Full Changelog

Changes:

Allow 1.12.2 to run with just Mixinbooter instead of Cleanroom

Only disable DH world gen when Chunky world gen is active
This feature is only available for MC versions 1.19.2 and newer due to Chunky not providing the necessary API for older MC versions

Up config version 4 -> 5
This will clear your config

This is necessary to fix an issue where some users are missing necessary config values related to grass textures

Ignore DB shutdown errors in update propagator

Start LWJGL 2/3 separation for future MC 1.7.10 support
This shouldn't affect anything, if you notice any rendering issues please report them

rate limit chunk read deserializing error logging

Bug Fixes:

Fix the chat world gen progress getting out of sync

Fix singleplayer server references not closing

Fix Karnatour not being included in the author list

Fix an extremely rare GL crash if your GPU doesn't support GL 4.3 or vertex attribute binding

Fix a rare neoforge lightmap wrapper crash

Fix Iris not getting DH's bound lightmap on some versions

Fix 26.3 world gen sometimes hanging the server thread on shutdown

Fix LOD holes and LODs not generating for CLIENT_ONLY for 1.12.2

Fix DH setting the blend state incorrectly for MC 26.1.2+

## 8943824

Highlights:

Up API version 7.1.0 -> 7.2.0

Mark SSRD (Separate Sable Render Distance) 1.8.6 and below as incompatible
Due to DH's change to rendering with Reverse Z depth, SSRD must update, otherwise incorrect rendering will occur

Improve server thread health check logic

Improve Iris support for MC 26.3
Some fixes may still be necessary on Iris' end as of Iris 1.11.6

Full Changelog

Additions:

Up API version 7.1.0 -> 7.2.0

When a config value is being controlled by the API, API users can now provide their mod's name to show who is actively controlling that option
for old API users this value will appear as "UNKOWN" and a warning will be logged

Add the same Iris frame buffer depth fix to Oculus for MC 1.20.1

Add server thread healthy check for dedicated servers on MC 1.12.2

Improvements:

Improve Iris support for MC 26.3
Some fixes may still be necessary on Iris' end as of Iris 1.11.6

Changes:

Disable chunk regeneration if the chunk gen mode is Pre-existing and the gen plan is surface_only

Mark SSRD (Separate Sable Render Distance) 1.8.6 and below as incompatible
Due to DH's change to rendering with Reverse Z depth, SSRD must update, otherwise incorrect rendering will occur

Increase the server healthy time from 10 -> 25 milliseconds (half of a healthy server tick)
and increase the 99th percentile timeout to 50 milliseconds

This should fix some issues where the server healthy check completely prevented world gen from running

Capture and restore blending/depth mask GL state on MC 1.12.2

Bug Fixes:

Fix the surface generator putting oceans in The End for some MC versions

Fix vanilla fading using DH's depth range instead of MC's

Prevent zooming on extremely low detail LODs causing holes

Fix CleanMix and Gregtech bloom leaking through opaque blocks in 1.12.2

Fix server not applying unsupported configs

Fix Neoforge crashing on MC 26.3 if Blaze3D rendering is enabled

Fix Forge mixin plugin not running

Fix 1.12.2 holes when playing on a dedicated server

Fix crash when iris fork and Gregtech is present on 1.12.2

Fix DH disappearing when a glow is on screen for MC 26.3

Fix 1.12.2 failing to apply Mixins if an old version of Cleanroom is used

## 8908517

Bug Fixes:

Fix Neoforge config options not using lang names

## 8389148

Highlights:

Add LOD Textures
Only available for base DH rendering, Iris shaders will render LODs as untextured (this would need to be fixed on Iris' end)

Increase LOD quality when zoomed in
When zoomed in on distant LODs they will slowly increase in quality, increasing your CPU load will improve the loading speed.

Increase the minimum required OpenGL version 3.2 -> 3.3
Done to fix AMD generic (cloud/beacon) rendering

When using the "Auto" rendering engine, Iris will no longer cause the game to crash

Fix a ByteBuffer memory leak

Full Changelog

Additions:

Add LOD Textures
Only available for base DH rendering, Iris shaders will render LODs as untextured (this would need to be fixed on Iris' end)

Increase LOD quality when zoomed in
When zoomed in on distant LODs they will slowly increase in quality, increasing your CPU load will improve the loading speed.

Add a warning if explicit GC is disabled
Disabling explicit GC is known to cause memory leaks

Add a warning if OpenGL is used on MC 26.2

Improvements:

F3 pooled arrays show total bytes

ByteBuffer pooling

Pool ByteBuffers on LOD loading

Pool IBO cpu buffers

Reduce far plane clipping on LOD only mode

Several minor garbage collection pressure reductions

Changes:

When using the "Auto" rendering engine, Iris will no longer cause the game to crash
Formerly this would cause the game to crash

If DH is set to explicitly use Blaze3D the game will still crash due to Iris not supporting Blaze3D

Increase the minimum required OpenGL version 3.2 -> 3.3
Done to fix AMD generic (cloud/beacon) rendering

Bug Fixes:

Fix replay of waiting client chunks after server level keying

Fix instanced rendering not working on AMD

Fix auto updater looking for the wrong 26.2 version

Fix GL using the last frame's viewport size (fixes Vista camera rendering)

Fix memory leak on GL viewport size change

Fix 1.12.2 self updater crash

Fix 1.12.2 GL states for vanilla

Fix 1.12.2 VBO binding leaks

Fix 1.12.2 beacon tint color using a client-only method

Fix a rare null pointer in Blaze terrain rendering

Fix Immersive Portals mixin warning when Immersive Portals isn't present
