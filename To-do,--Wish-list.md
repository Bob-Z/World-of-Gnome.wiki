# TODO
## Syntax / protocol
 - Add facilities to add "tags" to characters,items and maps.
 - Add a font subdirectory and default font files (chat, UI...).
 - Allow media download from http servers
 - Allow sending of individual data of a configuration file from server to client (useful for tile set and types) i.e. network equivalent functions to  entry_write_*. 
 - character sprite should be a list of stacked image file (useful for RLTiles puppets media)

## Server
 - Add LUA functions to set-up complete map's set in one call.
 - Add cool down timer on action file (rather than on LUA script file).
 - item specific action (will probably appear in contextual menu on client side).
 - Quest system ?
 - Character creation system
 - collision character script
 - buff
 - Bufferize network command ( context send ) for a single script execution to minimize network bandwidth.

## Client
 - Connection screen
 - Percentage related fill-in of attribute background.
 - Tooltips.
 - Download default font files.

## General
 - World selection
 - Timing selection (real-time, turn based, number of action point...)
 - Sound
 - Animations ("bullet" between two sprites)
 - map list (multiple map files rendered by the client)

## Demo
 - Dungeon master like spell casting

# DONE

## Syntax / protocol
 - Add script param to action configuration file (a la map event)

## Server
 - sprite orientation.
 - characters as platform/transport.
 - Player to NPC communication system

## Client
 - Right click to redo the same action.
 - Display inventory's selected item under equipment.
 - Add zoom capability.
 - Highlight mouse over tile (add an alpha value ?).
 - Always show play field under UI (for inventory and speak screen)

## General
 - Get rid of GLib dependancies in favor or SDL
 - Refactoring file I/O
 - add advanced options to log (filtering by file, by function)
 - Log: Display thread name and GetTicks instead of clock
 - Refactoring map (2 image set (foreground/background), 1 type set)
 - Replace strtok with a function detecting empty strings (strsep)
 - Pop-up window (same way speak screen is sent ?)
 - Map display type (regular, isometric, hexagone...)

## Demo
 - Ant demo for infinite map creation
 - RLTiles media
 - Battle for Wesnoth media
