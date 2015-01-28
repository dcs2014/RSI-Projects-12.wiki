# Administration projects

The administration projects that are designed as components for administration tasks. The application has the following main components
- tabbed web browser component.
- taskbar utility for launching executables and navigation through directory tree.
- folder utility for navigation through directory structure,
- build utility that rebuilds all sources from VisualStudio solution,
- solution explorer utility for viewing, searching, modifying source code (C#),
- xampp administration utility - to be added in complete form.

Application main window has been presented below

[[images/tbv.png]]

Application GUI has the following structure

* upper toolstrip - functionality of Commanline component.
* Folder/Files paths - with two main view Folder view and File view.
* right panel - with tabbed webbrowser or CMD windows.
* left panel - with Folders or Taskbar components.
* application statusbar.

The administration projects that are designed to extend and simplify command line usage. The application runs in two main modes

* command line mode,
* web browser mode.

The application stores the history of navigated pages and folders, that pages and files may be easily navigated when needed.

In command line mode there are two views - taskbar view and folders view.

## Taskbar component
Taskbar utility provides access to folder tree navigation with direct launching of executable files (it means exe, bat files). Selecting exe or bat files - runs these files. The set of extensions may be changed. The files in the component panel are displayed with icon associated with the given file extension.
Taskbar component has thee following actions
* Prev - returns to the previous folder.
* Up - navigation to the parent directory.
* Synchronize - changes the CMD working directory to the folder selected in Folders/File component or Taskbar component.
* FileFilter - adds or removes file extensions - files with selected extensions are displayd in the component.

Taskbar component view has been presented below

[[images/acp.png]]

File extensions are selected - added or removed as shown below. The upper list displays all registered file associations, extensions are added to the lower list - files with these exetnsions are further displayed in the component.

[[images/acps.png]]

## Folder tree component
Folder view presents directory structure in Folders/Files windows, full navigation through directory tree is possible. Folder view has the history list that saves directories that were opened in the component.

Folder tree component additionally can present two-panel directory structure, with two separate folders as presented below

[[images/p2.png]]




## Commandline component
After starting CMD utility, it is possible to run commands. CMD window starts after selecting proper button on the toolstrip. Command line working directory is synchronized with Folder/Files view. Command utility starts command line window (left button on toolstrip). Component has two panes
* Upper pane displays CMD utility (command line window). 
* Lower pane displays panel with text edit component that displays and logs content of the CMD window or is the viewer of the selected text files. 

Statusbar has two buttons - dw, up that show/hide upper or lower pane.

* Taskbar button shows/hides left application panel (with taskbar or folder component).

Commandline component view after starting CMD window and executing dir command has been presented below

[[images/cmd.png]]

In commandline mode, selection of required folder is possible, synchronization with commandline working directory may be peformed. Bolow, the CMD view with Folders view in left panel.

[[images/fld.png]]

## Webbrowser component
In browser mode, the navigation through internet sites is possible in tabbed enviroment. HTML page source viewer is appended, the component displays HTML source of the selected in web browser internet site. Additionaly, simple edition of the HTML page is possible by changing the source code.

*  Save as - saves page as bitmap file.
* Source - displays source code of the HTML page.
* Panel - navigates through right, left and both panels.
* Add (web browser toolstrip) - adds view to the fast navigation view.
* Next (web browser toolstrip) - navigates in fast navigation mode (view).
* Menu - hides or displays menu.
* Folder component displays history of navigation in the listbox view. All visited pages are remembered and saved in the list. Later, navigation through saved pages is possible.

Webbrowser component view has been presented below

[[images/wb.png]]


## Build component

Build component designed for rebuilding source projects (Visual Studio solutions). Main window displays folders and files, after navigating to the Visual Studio solution file, selecting file, solution is opened and then rebuilt. MS Build component view has been presented below with Administration Console Project recompiled and rebuilt.

[[images/build.png]]


Navigate to the project folder (Visual Studio Solution)

[[images/build-up.png]]

Select solution file, open the file as shown below

[[images/build-sel.png]]


Change view to see solution files (items)

[[images/build-vp.png]]


Select Build command as shown below

[[images/build-bb.png]]


Confirm solution build

[[images/build-bbs.png]]


##Solution Explorer Component

The component after opening Visual Studio solution, lists all solution projects and items, the items are visible in the left panel of the Solution Explorer. When project file (for example cs file) is selected, its source code is displayed on the right panel. The workflow for the solution is presented below.

Select Visual Studio solution file. In the next secion, solution for the ConsoleSample has been chosen.
[[images/build-es.png]]


After the solution has been opened, all the files are visible
[[images/build-esf.png]]


After the solution has been opened, we select FormConsoleControlSample.cs. File content is displayed on the right panel

[[images/build-esa.png]]

The source file (C#) structure is visible in the left panel tree node, all methods, fields, properties are ready to check after node FormConsoleControlSample expanding

[[images/build-meth.png]]
