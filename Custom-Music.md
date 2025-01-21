Beginning with version 4.3.13, Z2Randomizer incorporates [z2ft](https://github.com/TheRealQuantam/z2ft) to support custom, randomly selected music per seed from a library of [FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker) tracks. This page describes how to use this feature.

Custom music has proven very popular in other randomizers. However, there is an important caveat: FamiTracker is a much more powerful music engine than Z2's own. This allows custom music to be much more complex than Z2's engine allows (and much more faithfully reproduce music from other games), but it also means playing custom music uses more of the CPU, potentially increasing the range of situations that will experience lag. As such there is a tradeoff to keep in mind.

Several options in the `Customize` tab control custom music:
* `Use Custom Music If Any` enables the use of custom music if any is provided (see Libraries).
* `Mix Custom and Original Music` includes the original Z2 tracks in the music shuffle candidates when using custom music. If disabled, original Z2 tracks will only be selected for uses that have no custom music candidates.
* `Disable Unsafe Music` excludes tracks that are likely to be non-streaming-safe - that is, they are liable to be caught by copyright scanners on streaming platforms like Twitch. This should generally be enabled for seeds which are streamed, but may be disabled for seeds played privately to allow a larger music selection.

**IMPORTANT**: There is a bug in z2ft in 4.3.x that can make games played on save slot #2 uncompletable, and is fixed in 4.4. **Do not use save slot #2 when custom music is enabled in 4.3.x.**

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

Importing custom tracks is not difficult, though it can be laborious for large numbers of tracks. To get started, download [Dn-FamiTracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker), the current active branch of FamiTracker with many features absent in the original, and the version whose binary format is used by z2ft. Dn-FT fully supports loading tracks from older versions, but note that it can only save tracks in the Dn-FT format.

For each module the process is then:
1. Export the module in `.bin` form
1. Convert the file to base64
1. Add the module to the library file

NOTE: Currently only FamiTracker modules are supported. Z2's music engine, like many of Nintendo's, does not have self-contained tracks, and parts of a track's music may even be a part of the engine's code. As such they are not suitable for use in libraries. It is possible in the future support will be added, but this will require designing a custom music format capable of storing Z2-style tracks in a self-contained way, and custom playback code to play them.

### Export the .bin

First of all, open the module in Dn-FamiTracker and verify it ought to work in z2ft. While z2ft supports a large majority of modules, it does not yet support all features and some modules will not work. Some of the most common unsupported features:
- Expansion chips, including MMC5
- DPCM samples
- 256 rows per pattern (z2ft only supports up to 255 rows per pattern)
- Echo buffer
- Hardware envelope and sweep (E, H, and I effects)
- Large files (what this means will be explained shortly). Most hand-written modules are fine, but files auto-generated from things such as NSF Importer are often too bloated to be used.

To export the module in the proper format for z2ft:
1. Select `File->Create NSF...`
1. For `Type of file` select `BIN - Raw music data` and click `Export`
1. Select the filename and click `Save`

Finally, check the resulting file size. Tracks for z2ft are limited to 8 KB, and if the `.bin` is more than 8192 bytes it is too large.

### Convert the File to Base64

For this step you will need a binary to base64 converter. Any such converter should do, but the instructions below use [Rapid Table's online encoder](https://www.rapidtables.com/web/tools/base64-encode.html).

1. For `Input type` select `Binary`
1. Click `Open Binary File` and select the `.bin`.
1. Click `Encode`
1. Hold on to the output text it gives for the next step

### Add the Module to the Library

As already mentioned, library files use JSON5 format. This format was chosen because it's very concise yet powerful, not because it's pretty (it isn't). It's also quite programmingish. The following is a simple library file with the basic structure as well as 1 module with a single song (though the song's data is omitted to save space):

```json5
{
	single: [
		{
			title: "Legend of Zelda: Ocarina of Time - Saria's Song",
			author: "Kaenotech",
			uses: ["Town"],
			streaming_safe: false,
			primary_square_chan: 1,
			data: "...",
		},
	],
	groups: [
	],
}
```

To give an extremely brief overview of the format:
- `{...}` represents a dictionary or "object": a set of key-value pairs, each separated by a comma. Note that the *entire* file is a dictionary, and must be enclosed in `{...}`.
- `[...]` represents a list of things or values
- The `single` section is for standalone modules that are not part of a group. You will mostly use this.
- `groups` is for collections of modules that share properties. It is mainly useful for things like a game's soundtrack consisting of multiple modules; this allows things like the game name and composer to not need to be duplicated for each module.

Each module is a dictionary, with the following fields:
- `title`: The name of the module. The convention is to name it `game_title - song_title` for singles (`game_title - song_title (original_game_title - original_song_title)` for covers), but this isn't required.
- `author`: The author of the module. If the song is a cover, the convention is to use `module_author (original_composer)`. Optional, but as the `.bin` form of modules eliminates all the module metadata it's good to give proper attribution if known.
- `enabled`: Discussed previously.
- `uses`: Discussed previously.
- `streaming_safe`: Whether or not (`true` or `false`) the track is "safe" to stream, where "unsafe" tracks are liable to be muted by copyright scanners on sites like Twitch. This is mostly trial and error, though some companies e.g. Nintendo, SquareSoft, Disney are known to be particularly aggressive.
- `primary_square_chan`: To be discussed in its own section.
- `data`: The module data in base64. Do *not* use the `deflate:` prefix seen in some examples; this is for compressed tracks, and compression is too complicated to do manually. Simply put the encoded base64 data here.

#### `primary_square_chan`

The NES only has 5 sound channels - 2 square, 1 triangle, 1 noise, and 1 DPCM - with which it must play both music and SFX. The sound engine handles this by silencing music on channels needed by a SFX when the SFX begins and restoring them when the SFX ends.

As there are 2 effectively identical square wave channels, game music and SFX are designed so that SFX will have as little impact on music as possible. This is done by designating 1 square channel as the "SFX channel" and the other as the "music channel". SFX will only ever use the music channel when the SFX needs both square channels, and the composer will place the most important parts of the music on the music channel and the less important parts on the SFX channel. This way, most SFX will never silence the most important parts of the music.

`primary_square_chan` is the square channel containing the most important parts of the music. The randomizer knows which channel the game uses for SFX, and will swap the square channels of music if the primary music channel is the game's SFX channel.

As every module is different, you will need to listen to the module with 1 square (pulse) channel muted, then the other muted. Whichever makes the song sound worst when muted is the primary channel. 

NOTE: `primary_square_chan` is either 0 or 1, while FamiTracker has `Pulse 1` (0) and `Pulse 2` (1). Make sure to enter the correct number.
