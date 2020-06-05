iThemer is setup to support all older theming methods and follow all of the older ways to setup themes.

# Basic Structure

You should set up all of your themes into the /Library/Themes folder.
For icon location etc. check out the other sections.

# Categorizing your theme for the App

To sort your theme into 1 main category the main theme and all sub themes should contain an Info.plist inside the /Library/Themes folder. The Info.plist should have a key name "PackageName" and a value of the theme name. To avoid issues or too many categories, try to have the same PackageName for the main theme and all extensions.

Example: if your theme is called "Sweet Theme" your plist should look like this:
```
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">

<plist version="1.0">

<dict> 

 	<key>PackageName</key>

 	<string>Sweet Theme</string> 

</dict>

</plist>
```

# Category Icons

By default iThemer sets the main category icon as the MobileSMS icon of the theme, and the sub themes and extensions will show a preview if possible.

You can Create a custom category icon for your main theme and all extensions by placing an icon called icon.png inside of the IconBundles folder of your theme and inside of each sub theme and extension.
