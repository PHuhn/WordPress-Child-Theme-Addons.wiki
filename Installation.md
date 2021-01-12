# Installation

Creating a child theme is a best practices for WordPress theme usage.  The following is an article on child themes by Nick Schäferhoff:

[How To Create And Customize A WordPress Child Theme](https://www.smashingmagazine.com/2016/01/create-customize-wordpress-child-theme/)

## Download
1. Download the WordPress-Child-Theme-Addons by going to the [root folder](https://github.com/PHuhn/WordPress-Child-Theme-Addons/).
1. Click the green **Code** button and select the _Download ZIP_ option.
1. Go to the _Download_ folder (can select _Show in folder_).
1. Locate the download and start to extract the content (can right click and select _Extract All..._).
1. In the extract form navigate to an appropriate folder.

## Configure for specific child theme

Note: I built the current child theme while using the Twenty-Twenty parent theme.

Note: I use VS-Code, but I will try to give general instruction.

For this example I am going to configure this to be a child theme for the Twenty Twenty-One theme.

1. Launch editor.
1. Rename the _ThemeName-child_ folder to the appropriate name (the Twenty Twenty-One theme folder name is _twentytwentyone_, so rename the folder to _twentytwentyone-child_).
Slide 27)	Child Theme
Themes are updated periodically.  If one makes changes to a theme, and then updates the theme to a new version, the changes are lost and will now have to be reapplied.  The suggested solution to this problem is a child theme.  I need to create a Twenty Twenty child theme.  Any and all changes should be made to the child theme.  For a child theme, you need at least three things:
1.	folder name <theme>-child
2.	Containing function.php
3.	Containing style.css.
Optionally, you could copy the screenshot from the original theme.
Slide 28)	Child Theme: function.php
The code in the function.php file joins the parent and the child style sheets.  You can add any custom short-codes here (you will learn about short-codes at the end of this introduction).
Slide 29)	Child Theme: style.css
The style sheet must contain:
Theme Name, Author, Description, Version, Template
Then the overriding style values ...

## Install Child Theme

1. Navigate to the _Themes_ page by _Appearance_ => _Themes_.
1. From the _Themes_ page, click the **Add New** button.
1. From the _Add Themes_ page, click the **Upload Theme** button.
1. From the _Add Themes_ page, click the **Choose File** button.  From the Windows _Open_ form select the child theme zip file and click the **Open** button.
1. Returns one to the _Add Themes_ page, click the **Install Now** button.
1. Finally, click the **Activate** link to activate the theme.

