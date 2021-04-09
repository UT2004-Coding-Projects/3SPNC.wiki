# Release Notes
## 3SPNCv42101
## 3SPNCv42102
* Bug Fixes
  * [Link Hits and Damage](https://github.com/UT2004-Coding-Projects/3SPNC/commit/c16b6f9bd1b9668190c6c4e73837c826fdba256a) - Stat board will now show link prim and alt fire counts and damage correctly. Previously, alt fire was showing as prim fire and vice versa
  * [Link Damage](https://github.com/UT2004-Coding-Projects/3SPNC/commit/fa0a167374bc9c9ee50f4982d8c0eaeab5ee8b67) - Stat board will now correctly show damage and accuracy % for link prim. Previously, 0% and 0 damage was showing.
  * [Mini Damage](https://github.com/UT2004-Coding-Projects/3SPNC/commit/bbdd662bf47d453d529a04a9413970d74c62b10c) - Stat board will now correctly show damage and accuracy % for mini. Previously, 0% and 0 damage was showing.
  * [Shield Gun Kills](https://github.com/UT2004-Coding-Projects/3SPNC/commit/d0899a53f82d6b659b886dc0289a1b2b0b1de998) - Stat board will now correctly show shield gun kills. Previously, 0 was always shown.
  * [Hat Trick Award](https://github.com/UT2004-Coding-Projects/3SPNC/commit/884f291e28ca0bc18dcfe9c330dee680c1bad704) - Hat trick award will now be awarded for every 3 consecutive round wins. Previously, hat trick was awarded for 3 total, inconsecutive round wins.

* Enhancements
  * [Damage Indicator Tab](https://github.com/UT2004-Coding-Projects/3SPNC/commit/38ca1b1830918b3189a15256142d044f6bb06fe2) - Damage indicator tab will now use a dropdown to select preferred damage indicator. The options are None, Centered, and Floating.
  * [Statboard Hits](https://github.com/UT2004-Coding-Projects/3SPNC/commit/6e6d1c69edd229da23631e53456cf9400524b367) - Stat board will now show number of hits next to number of shots fired for each weapon.
  * [Classic Sniper](https://github.com/UT2004-Coding-Projects/3SPNC/tree/3SPNC42102-AddClassicSniper) - Classic Sniper Rifle is now available as a substitute for the LG. This is currently opt-in client-side. In the future, this will be configurable to enable/disable globally server-side.
  * [Misc. Cleanup Items](https://github.com/UT2004-Coding-Projects/3SPNC/commits?author=hvownij) - Various awards and text notifications have been removed to reduce noise.

# How-to
## Maintain colored names across all versions of 3SPN or UTComp
* 3SPN only saves the active name server-side. All other names are stored client-side in the User.ini file.
* If you would like to resurrect old names from years past or just copy names forward from previous versions of TAM, follow the steps below.
  1) Navigate to `{installDir}\Unreal Tournament 2004\System\User.ini` and open in Notepad++
  2) Hit ctrl-f and paste in `ColoredName=`
  3) Click `Find All in Current Document`
  4) Copy all lines that start with `ColoredName=` and that are not located under the latest 3SPN version node, currently `[3SPNRU-B2-3.Misc_Player]`
  5) Paste all `ColoredName=` lines at the bottom of the latest 3SPN version node node, currently `[3SPNRU-B2-3.Misc_Player]`