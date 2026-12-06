## Archive Layouts for YOOtheme 2.0.2

Update site name only. The update site of the plugin is now called **Archive Layouts**. On sites that came from the old shared WebG catalog it was listed as the generic "WebG Joomla Extensions", and Joomla never changes the name of an existing update site by itself: this update renames it (only the name, the address is the same).

**What you do**: nothing special. Update from *System > Update > Extensions*, or install `plg_system_yooarchive-2.0.2.zip` over the current one with *System > Install > Extensions > Upload Package File*. Your settings are kept.

**What changes**: the update site name in the plugin manifest and a small step in the installation script that renames the existing update site. Same code, same behaviour as 2.0.1.

**Checked**: clean install and update from 2.0.1 on Joomla 5 and 6 in Docker (Joomla 6 also with *Behaviour - Backward Compatibility* off): the update site is named Archive Layouts; JED Checker `master` and `develop`.

Docs: [docs/yooarchive/USAGE.md](https://github.com/WebG-it/archive-layouts/blob/main/docs/yooarchive/USAGE.md)
