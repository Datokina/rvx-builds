# ginDoki19/GinArena-patch

***Release Version: [v2.18.0](https://github.com/ginDoki19/GinArena-patch/releases/tag/v2.18.0)***  
***Release Date: December 05, 2026, 00:54:34 UTC***  
<details>
<summary><b><i>Changelog:</i></b></summary>

## [2.18.0](https://github.com/ginDoki19/GinArena-patch/compare/v2.17.0...v2.18.0) (2026-12-05)

## The Android TV apps now look the same in Morphe Manager

The six TV apps we patch had patch names that had drifted apart over time. PlayZ
offered "Remove ads, popups & restrictions", CrexiFy offered "Remove configured
startup and banner ads", and SK Tech offered "Keep playback controls hidden". Same
job, three different labels, so nobody could tell whether a patch they liked in one
app even existed in another.

In 2.18.0 all six speak with one voice:

| Patch | PlayZ | CrexiFy | CricZ | CricFy | Playfy | SK Tech |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| Remove ads & restrictions | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Hide playback controls at stream open | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Improve Android TV playback controls | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Pin favourite categories to the top | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |

One thing to know before you update: **patches keep their settings only if the name
stays the same.** A few were renamed, so if you had switched one of those off on
purpose, check your selection once after upgrading.

## Pin your favourite categories to the top

Long-press a category to pin it above the rest, and long-press a pinned one to
reorder it. On Android TV the menu offers Arrange to move several in one go, plus
Move to top, Move left, Move right, Move up and Move down a whole row. On a phone you
get Move left, Move right, Move to top and Unpin — one place at a time.

The order you choose is the order you get, and it survives a restart. Nothing moves
until you pin something, so an existing install looks exactly as it did before.

## Push notifications that would not go away

PlayZ and CrexiFy could still put a notification on the screen even with the ads
patch turned on — the kind of "match starts in 10 minutes" alert that arrives with the
app's icon. Both apps had their notification service reachable through two separate
doors, and closing only one left the other working.

In 2.18.0 both doors are shut: the service is gone from the app's manifest, and the
two methods that receive a message and register a device are emptied out. You also
will not be asked for notification permission any more. If you saw those notifications
on your TV, they should stop.

Playfy needed nothing here — it never had a working push path once patched.

## The bar across the Playfy screen

Playfy showed a scrolling "downloading PLAYFy TV · Click Here to Join" bar over the
live list, and it came back in the player too. Hiding the text alone was not enough:
it left an empty card sitting on the screen. The bar and the card behind it are both
gone now, on the Events screen and in the player.

## PlayZ 2.5

PlayZ TV 2.5 (build 9) is supported. Support for 2.3.1 has been dropped, because two
obfuscated builds for one app is how the wrong one gets patched. If you are still on
2.3.1, update the app from the store first.

## Running a patch twice is safe now

Patching an already-patched APK used to be a way to break it. Every patch is now a
no-op when it finds its own work already done, so a second run reports "already
applied" instead of corrupting the file. This applies to all apps, not just the TV
ones.

## Smaller fixes

- CricZ no longer plants its category hook twice.
- MX Player no longer calls `document()` from patched bytecode.
- 1DM's three patches that broke on a second run now no-op correctly.
- PlayZ's re-apply refusals now say what actually went wrong.

## Installing

Unchanged from any other release: add `github.com/ginDoki19/GinArena-patch` as a
patch source in Morphe Manager, or download `patches-2.18.0.mpp` below and load it
directly. This bundle carries **48 patches across 15 apps**.

As always, read the app's section in the README before patching — a few apps need a
specific stock version, and the README lists the exact build for each.

**Full changelog:** `CHANGELOG.md` in the repository.
</details>

# MorpheApp/morphe-desktop

***Release Version: [v2.6.3](https://github.com/MorpheApp/morphe-desktop/releases/tag/v2.6.3)***  
***Release Date: December 03, 2026, 08:59:34 UTC***  
<details>
<summary><b><i>Changelog:</i></b></summary>

## [2.6.3](https://github.com/MorpheApp/morphe-desktop/compare/v2.6.2...v2.6.3) (2026-12-03)


### Bug Fixes

* Update Patcher dependency ([e4e4f2c](https://github.com/MorpheApp/morphe-desktop/commit/e4e4f2cad7f9da60a61f133c8667d285b450e966))
</details>

# REAndroid/APKEditor

***Release Version: [V1.4.9](https://github.com/REAndroid/APKEditor/releases/tag/V1.4.9)***  
***Release Date: May 19, 2026, 11:25:01 UTC***  
<details>
<summary><b><i>Changelog:</i></b></summary>

## What's Changed
* Fix: Merging issue #228 
* Fix: Smali wide register handling #229 


**Full Changelog**: https://github.com/REAndroid/APKEditor/compare/V1.4.8...V1.4.9</details>

