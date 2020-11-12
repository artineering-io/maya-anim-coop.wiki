**Welcome**, this is the open source repository for the cooperative **Maya animation tools**!

> This repository contains a set of open source tools meant to ease the animation workflows of students and professionals alike.

_Tested with Maya 2018-2020_

---
# Releases
## **[First semester animation shelf](https://github.com/artineering-io/maya-anim-coop/releases/latest)**  
This animation shelf contains only the essential tools for animation newcomers in Maya. It provides tools to add shortcuts, remove unnecessary shelves (also restore them) and use Maya only for the purpose of animation. No fancy pose libraries or utilities to automate animation are provided to encourage the learning process.

### ![animInfo](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animInfo.png) • Info
* _Left click_ - opens the browser with the documentation of the shelf (this page).
* _Right click_ 
  * Set Animation Environment - Sets the animation environment (auto keyframe, 24 fps playback, unlimited undo, manipulator size, frame rate, gimbal rotation, world translation, special and breakdown keyframe colors, time-slider height and default hotkeys)
  * Restore Environment - Restores deleted shelves, unloaded plugins and settings to Maya defaults
  * Default Hotkeys
    * **_o_** - Open Outliner
    * **_a_** - Open Attribute Editor
    * **_g_** - Open Graph Editor
    * **_t_** - Open Tool Settings
    * **_ctrl + t_** - Open Trax Editor
    * **_alt + s_** - Special keyframe
    * **_shift + s_** - Breakdown keyframe
    * **_alt + i_** - Open Script Editor
  * ALT Hotkeys 
    * **_alt + o_** - Open Outliner
    * **_alt + a_** - Open Attribute Editor
    * **_alt + g_** - Open Graph Editor
    * **_alt + t_** - Open Tool Settings
    * **_ctrl + t_** - Open Trax Editor
    * **_alt + s_** - Special keyframe
    * **_shift + s_** - Breakdown keyframe
    * **_alt + i_** - Open Script Editor
  * Reset Hotkeys - Resets the hotkeys to Maya defaults

### ![animShow](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animShow.png) • Show
* _Left click_ - shows only the elements necessary for animation on the viewport (nurbs curves/surfaces, polygons, motion trails and grease pencil)
* _Right click_ 
  * Layout objects - shows only the elements necessary for layout on the viewport (same as above but with cameras)
  * Playblast view - shows only the elements necessary for playblasting on the viewport (nurbs surfaces and polygons)

### ![animOpenRecentPlayblast](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animOpenRecentPlayblast.png) • Open recent Playblast
* _Left click_ - Opens the most recent saved playblast with the default player
* _Right click_ 
  * Second recent - Opens the second most recent saved playblast with the default player
  * Third recent - Opens the third most recent saved playblast with the default player

### ![animPlayblast](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animPlayblast.png) • Quick Playblast
* _Left click_ - Creates and saves a playblast with the settings defined in `userPrefs.py`

### ![animGhostToggler](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animGhostToggler.png) • Ghosting toggler
* _Left click_ - Toggles ghosting of selected objects
* _Right click_ 
  * Enable Ghosting - Forces ghosting of selected objects
  * Disable Ghosting - Forces disabling of ghosting of selected objects

### ![animMotionTrailToggler](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_animMotionTrailToggler.png) • Motion trail toggler
* _Left click_ - Toggles motion trails of selected objects
* _Right click_ 
  * Create Trails - Forces the creation of motion trails for selected objects
  * Delete Trails - Forces the deletion of motion trails for selected objects

### ![detach](https://github.com/artineering-io/maya-anim-coop/blob/main/icons/coop_detach.png) • Pop-up shelf
* _Left click_ - Pop's up the shelf into its own window, allowing you to use other shelves without switching

---
## Installation
1. Download the [anim_shelf_2020.zip](https://github.com/artineering-io/maya-anim-coop/releases/latest)
2. Extract the files into any directory (keep the same folder structure)
3. Drag and drop the _install.mel_ file onto the viewport
4. Restart Maya and you should see the _anim_ shelf appear

## Report a bug or issue
Please use GitHub's [Issue tracker](https://github.com/artineering-io/maya-anim-coop/issues) and submit a new issue to help us tackle it down.

## Feature requests
Please use GitHub's [Issue tracker](https://github.com/artineering-io/maya-anim-coop/issues) and submit a new issue **as a feature request**. This will help contributors document and work on future features.

## Contribute
Feel free to contribute to this repository by sending pull requests.  
We can all benefit from better, open source animation tools for Maya.