This app provides a lot of the functionality of the previous File Manager but also improves it in a number of ways following the feedback we've received from you.

## New Features
Some of the things we've changed from the previous file manager include

- We've removed the **Change Work Area** dialog as it was a clunky work-flow and also became very slow to use when a project had a significant number of Assets, Shots or Tasks.
    - Instead, when opening and saving work, it is now possible to navigate to a different Work Area using the **My Tasks** list and configurable **Entity Trees** on the left of the main UI.
    - Using this new navigation, it's possible to Open a file into your current Work Area (from another Work Area) and also Save directly into a different Work Area.
- We've removed the **Version Up** dialog and this functionality is now built directly into the **Save** dialog.
- We've added support for an `{extension}` key in the work template.
    - If this is defined then the user will be given a list of file extension options which they can choose from when saving a file.
- We've sped things up a bit!  The app has to spend lots of time querying the file system and Shotgun to get the list of Work Files and Publishes and we've tried to optimize this quite a bit so that everything feels snappy!
- We've added many of the UI elements found in the new **Loader** including search boxes, navigation buttons and breadcrumb controls.  We hope you'll feel right at home in these new UI's :)
- We've added support for custom actions (these appear in the right-click context menu for a file) which can be set up by implementing your own **custom_actions** hook...

## Known Issues
There are currently a few use-cases that aren't fully supported by this app yet.  We do intend to add support for them in the near future so if you are affected by any of these then please let us know and we'll make sure we contact you when support is added.

- **3ds Max and Motionbuilder Support** - File performance is slower in these DCCs under Windows compared to Maya and Nuke.
- **Perforce/Versionless files** - The app is still to go through testing with the Perforce workflow so it is very likely that it won't work.