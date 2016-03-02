<center>
<img src='images/dialogs.png' class='drop-shadow'> 
</center>

The workfiles application is the main tool you will be using to create, open and save scene files in your content creation application. It consists of two dialogs, the "File Open" and the "File Save" dialog. With these, you will be able to see which tasks are assigned to you, all the working scene files for that an entity and the files that have been published for it.

## File Open dialog

### Navigating Shotgun Data

<center>
<img src='images/tasks.png' class='drop-shadow'> 
</center>

The main dialog is split in two halves. On the left hand side, there is a series of tabs. The first tab is called "My Tasks" and will display all the tasks that are assigned to the current user. It is very reminiscent of the "My Tasks" page on the Shotgun website.

Alternatively, the user can also browse for a Shotgun entity using the entities tabs. By default, the workfiles application allows to browse for any tasks associated on shots or assets by looking at the respective tab.

The list of entity tabs is entirely configurable through the `entities` settings in the environment files.

### Finding files

<center>
<img src='images/file_selection.png' class='drop-shadow'> 
</center>

Regardless of the tab, the browser will show on the right hand-side the working files and publishes associated with the selection from the left hand-side. Working files and publishes can be viewed together or separately using the tabs "All", "Working" and "Publishes".

### Accessing previous versions

<center>
<img src='images/previous_versions.png' class='drop-shadow'> 
</center>

There are two ways to access previous versions. First, the user can click on the "All versions" box at the top of the browser, which will uncollapse the versions and list them all individually in the browser. Another option is to right-click on a file, which will allow you to access the last 10 versions.

### User sandboxes

<center>
<img src='images/sandboxes.png' class='drop-shadow'> 
</center>

When your pipeline configuration uses user sandboxes, only the files for the current user will be seen by default. If the user wants to see the files from other user's sandboxes, a button at the top will allow to pick which sandboxes to show files from.

### Narrowing results

<center>
<img src='images/search.png' class='drop-shadow'> 
</center>

You can narrow results in the any of the views by typing text. The search will match any item's name.

## File Save dialog

By default, the "File Save" dialog allows the user to save a file in the current context. The user will be prompted for a scene name, version number and an optional file extension, if available and the "Save" button will be greyed out. Only once the application has confirmed the next available version number for a scene name will the Save button at the bottom right be enabled.

### Saving in a different context

<center>
<img src='images/expanding_save.png' class='drop-shadow'> 
</center>

In order to save a file in a different context, a user can click on the expand button at the top-left of the dialog which will expand the "File Save" dialog and allow to pick another context to save into.

## Known Issues

- **3ds Max and Motionbuilder Support** - File performance is slower in these DCCs under Windows compared to Maya and Nuke.
- **Perforce/Versionless files** - The application still needs to go through testing with the Perforce workflow so it is very likely that it won't work well.
