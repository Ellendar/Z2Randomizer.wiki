Beginning with version 4.3.13, Z2Randomizer incorporates [z2ft](https://github.com/TheRealQuantam/z2ft) to support custom, randomly selected music per seed from a library of [FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker) tracks. This page describes how to use this feature.

Custom music has proven very popular in other randomizers. However, there is an important caveat: FamiTracker is a much more powerful music engine than Z2's own. This allows custom music to be much more complex than Z2's engine allows (and much more faithfully reproduce music from other games), but it also means playing custom music uses more of the CPU, potentially increasing the range of situations that will experience lag. As such there is a tradeoff to keep in mind.

Two options in the `Customize` tab control custom music:
* `Use Custom Music If Any` enables the use of custom music if any is provided (see Libraries).
* `Disable Unsafe Music` excludes tracks that are likely to be non-streaming-safe - that is, they are liable to be caught by copyright scanners on streaming platforms like Twitch. This should generally be enabled for seeds which are streamed, but may be disabled for seeds played privately to allow a larger music selection.

**IMPORTANT**: There is currently a bug in z2ft that can make games played on save slot #2 uncompletable. **Do not use save slot #2 when custom music is enabled.**

# Libraries

For copyright reasons music tracks are not included in the randomizer and must be manually supplied through library files. These are [JSON5](https://json5.org/) files which contain [FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker) modules in `.bin` format - the binary format resulting from exporting FTMs through Dn-FamiTracker, and the same format used in FT NSFs. However, the library files also contain metadata about where in the seed each track may be used by the randomizer.

There isn't a standard place to find library files for already stated reasons, but they will probably be passed around on Discord and elsewhere. Note that while the library format is the same for multiple randomizers (e.g. the [Mega Man 2 Randomizer](https://github.com/squid-man/MegaMan2Randomizer2)), libraries for one randomizer require metadata changes to work with another; see the next section for more information about this.

Given a library file, the process of using it in the randomizer is as follows (apart from enabling custom music as previously described):
1. Create a `Music` folder in the same folder as `Z2Randomizer.exe`
2. Place any library files in the `Music` folder with a `.json5` extension. Any files in this folder with that extension will be loaded by the randomizer if custom music is enabled.

# Making Library Files

There are two ways to get tracks into library files.

## Existing Library Files

The easiest way to make a library file is to modify an existing library file. The library file format was specifically designed to allow sharing of libraries between randomizers (e.g. the [Mega Man 2 Randomizer](https://github.com/squid-man/MegaMan2Randomizer2) has an official [library](https://github.com/squid-man/MegaMan2Randomizer2/blob/develop/MM2RandoLib/Resources/FtSoundTrackConfiguration.json5) of around 1000 tracks which is included with MM2R and can easily be pulled from). However, as each game has different uses for music, metadata about how the randomizer should use each track is randomizer-specific and must be modified when using a library from a different randomizer.

There are two key pieces of metadata for modifying existing library files:

### enabled

The `enabled` value (`true` or `false`) determines whether the randomizer will use the track at all (tracks are enabled by default).

This is mainly used to allow library files such as MM2R's to contain tracks that are not suited to their game but may be suited to a different game e.g. Z2. Alternately, unwanted tracks may simply be deleted from the library.

### uses

The `uses` value determines where in the game the randomizer will use the track, and is a list of one or more usage strings. **This is the primary change required to adapt libraries from other randomizers to Z2R**. If omitted entirely the default uses in Z2R are `["Palace", "GreatPalace"]`. 

The full set of uses in Z2R (note that usage strings are case-insensitive, so `Town` and `town` will work just as well):
* `Overworld`
* `Town`
* `Encounter`: Random enemy encounters and fixed encounters that are not described by one of the other uses
* `Cave`: Cave fixed encounters
* `Palace`: Any of the first 6 palaces
* `Boss`: Bosses in the first 6 palaces
* `GreatPalace`
* `LastBoss`: The fight with Dark Link
* `Credits`

## Importing New FamiTracker Tracks

TODO