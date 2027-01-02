# 1.7.0
* Updated to 26.4

# 1.6.0
* Updated to 26.3

# 1.5.0
* Updated to 26.2
* Add support for integrated debug renderer (`-DMC_DEBUG_ENABLED -DMC_DEBUG_RAIDS`)
* Fixed a bug during raid spawn position search that prevented the innermost ring from being used before the raid wave started
  * This bug was ported from/present in vanilla (before 1.21)
  * There is now a 90% higher chance of a successful spawn in the innermost ring (38 tries instead of 20)
  * This should also improve overall performance (of raid farms) as less positions need to be checked

# 1.4.0
* Now targeting 26.1

# 1.3.0
* Now targeting 1.21.11
* Renamed gamerules
* Requires fabric-api now
  * This is because GameRules are now tracked in a Registry

# 1.2.3
* Remove "Raid Omen" from the advancement requirements, as it's not possible to get it with the mod installed
  * This ensures that the "How Did We Get Here?" advancement works as expected 

# 1.2.2
* Now targeting 1.21.10
* Migrated to "official" mappings

# 1.2.1
* Now targeting 1.21.9

# 1.2.0
* Now targeting 1.21.8
* Added Gamerule ``raiderBadOmenEffectSec`` to control the duration of the Bad Omen effect that is applied when killing a patrol/raid captain #229
  * The default is still ``6000`` (100 minutes)

# 1.1.9
* Now targeting 1.21.6
* [25w21a] Fix compilation

# 1.1.8
* Now targeting 1.21.5

# 1.1.7
* [25w07a] Fix compilation

# 1.1.6
* Now targeting 1.21.5
* [25w05a] Fix compilation

# 1.1.5
* Now targeting 1.21.4

# 1.1.4
* Fix "Non-unique Mixin config name mod.mixins.json used by the mods"

# 1.1.x
* Now targeting 1.21.2
* Restore old raid behavior
  * Reverts "bugfixes" [MC-274911](https://bugs.mojang.com/browse/MC-274911) and [MC-275279](https://bugs.mojang.com/browse/MC-275279)
  * Improve compatibility with other mods (e.g. Lithium)
* Fix compilation

# 1.0.0
* Now targeting 1.21

# 0.2.x
* Now targeting 1.21 Snapshots

# 0.1.1
* Target version is now 1.20.6

# 0.1.0
_Initial release for stable version (1.20.5)_
* 1.21 Raid changes are still experimental therefore this is still a preview

# 0.0.X
_Initial release_
