You may have noticed when your tests fail, GoConvey provides a link directly to the failing line in the file:

![](http://i.imgur.com/6n5Hn8I.gif)

To enable these links, you need to register a custom URL Scheme handler for your platform. The name of the custom URL Scheme is `goconvey` (clever, huh?).

## OSX

In this example, I will be using MacVim. If you're using Sublime, you will want to change the path to your Sublime installation.

* Find the application you want to handle the `goconvey` URL protocol handler: `/Applications/MacVim.app`
* Edit the `Info.plist` file. There are two ways to do this:
    * Using your terminal:
        * Edit `/Applications/MacVim.app/Contents/Info.plist`
        * Find the section that has `<key>CFBundleURLTypes</key>`
        * Add a new `<dict>` entry that looks like this (lines 1198 - 1207):

        ![](http://i.imgur.com/b5HR4VZ.gif)

        If you don't have an `<array>` section, then create it.

    * Using the GUI
        * In Finder, navigation to the Applications folder and right click on your application and click "Show Package Contents":

        ![](http://i.imgur.com/RyAfLio.gif)

        * Open up the Contents folder and double click on the `Info.plist` file.
        * Find the section labeled `URL types`:

        ![](http://i.imgur.com/HeiAYnz.png)

        * Expand the section and create an entry (by clicking on the "plus" icon) that looks like this:

        ![](http://i.imgur.com/WPxI9lC.png)

        You want to select `Editor` as the `Document Role`, and the string entry inside the `URL Schemes` section **must** be `goconvey`.

        * After you edit this file, you must "update" your application: `touch /Applications/MacVim.app/`

If everything went well, you should click on the `Line #` link in GoConvey's web UI and get a prompt from your browser:

![](http://i.imgur.com/j2kpKwy.png)

Click "Launch Application" (and you'll probably want to check the "Remember..." checkbox as well.

## Windows

Until someone comes up with a good tutorial, here are some resources:

- http://msdn.microsoft.com/en-us/library/aa767914(v=vs.85).aspx
- http://stackoverflow.com/questions/389204/how-do-i-create-my-own-url-protocol-e-g-so

## Linux

Until someone comes up with a good tutorial, here are some resources:

- http://stackoverflow.com/questions/411544/custom-protocol-in-linux