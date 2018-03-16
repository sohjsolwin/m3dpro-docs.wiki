## How To Manually Delete M3D Folders
There are two folders that can be deleted before reinstalling, both of which have special behavior in Finder (one is treated as an application bundle rather than a basic folder, the other is under a hidden path)

### Displaying/viewing these locations on macOS 10.11 - 10.13
* In Finder:
 * Choose "Go" > "Go to Folder..." and enter the complete location:
 * e.g. "/Users/YourUserName/.local/share/com.M3D.software"

* In Terminal:
 * Issue "cd" as is customary:
 * e.g. "cd /Applications/M3D.App", or "cd /Applications", "cd M3D.app"

### Where the Folders are located
* /Applications/M3D.app
* /Users/YourUserName/.local/share/com.M3D.software

  **NOTE**: /Applications/M3D.app is the default install location when the M3D application is dragged from the package file to the top-level macOS applications location.  Depending on a user's particular install of the M3D software, this may not be the actual location on all systems.

## Common Print Issues

### STL Files/Models won't load
  Try dragging and dropping the file into the UI. MacOS has an issue using the "Load File" dialog currently. 