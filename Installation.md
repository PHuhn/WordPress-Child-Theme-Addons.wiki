# Installation

Creating a child theme is a best practice for WordPress theme usage.  Themes are updated periodically.  If one makes changes to a theme, and then updates the theme to a new version, the changes are lost and will now have to be reapplied.  The suggested solution to this problem is a child theme.  Any and all changes should be made to the child theme.  For a child theme, you need at least three things:

1. folder name <theme>-child
1. Containing function.php
1. Containing style.css.

Optionally, you could copy the screenshot from the original theme.

The following is an article on child themes by Nick Schäferhoff: [How To Create And Customize A WordPress Child Theme](https://www.smashingmagazine.com/2016/01/create-customize-wordpress-child-theme/)

## Download
1. Download the WordPress-Child-Theme-Addons by going to the [root folder](https://github.com/PHuhn/WordPress-Child-Theme-Addons/).
1. Click the green **Code** button and select the _Download ZIP_ option.
1. Go to the _Download_ folder (can select _Show in folder_).
1. Locate the download and start to extract the content (can right click and select _Extract All..._).
1. In the extract form navigate to an appropriate folder and extract the files.

## Configure for a specific child theme

Note: I built the current child theme while using the Twenty-Twenty parent theme.

Note: I use VS-Code, but I will try to give general instruction.

For this example I am going to configure this to be a child theme for the Twenty Twenty-One theme.

1. Launch editor.
1. Rename the _ThemeName-child_ folder to the appropriate name (the Twenty Twenty-One theme folder name is _twentytwentyone_, so rename the folder to _twentytwentyone-child_).
1. Globally search and replace 'Twenty Twenty' with the new theme name ('Twenty Twenty' change to 'Twenty Twenty-One', this will be in two occurrences in _Style.css_ file and one occurrence in _function.php_ file).
1. Globally search and replace 'twentytwenty' with the new theme name ('twentytwenty' change to 'twentytwentyone', this will be in one occurrence in _Style.css_ file).
1. Optionally, download the screenshot image of the parent theme:
   - From the _Themes_ page, click the **Theme Details** button.
   - From the _Themes Details_ form, right click the image and select **_Save image as ..._**
   - From the **_Save as_** form, navigate to the folder in step 2 and click the **Save** button.
   - Right click the saved image and edit the image with your favorite image editor.
   - Add the text of _**Child**_ to the screenshot image and save the changes.
1. Optionally, copy the **header.php** page from the parent theme and add to the child theme.  Make any changes to the **header.php** file in the child theme, such as seasonal feature discussed in the documentation.

## Create ZIP Child Theme

1. Create a zip file named appropriately (the Twenty Twenty-One theme folder name is _twentytwentyone_, so name the file _twentytwentyone-child.zip_).
1. Select and copy the folder from step 2 of _Configure for a specific child theme_.
1. Paste the above folder into the zip file.

## Install Child Theme

1. Navigate to the _Themes_ page by **Appearance** => **Themes**.
1. From the _Themes_ page, click the **Add New** button.
1. From the _Add Themes_ page, click the **Upload Theme** button.
1. From the _Add Themes_ page, click the **Choose File** button.  From the Windows _Open_ form select the child theme zip file and click the **Open** button.
1. Returns one to the _Add Themes_ page, click the **Install Now** button.
1. Finally, click the **Activate** link to activate the theme.

