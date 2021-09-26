MarkdowneyJr Customization Guide
================================

[Go to main page](https://github.com/boson-joe/markdowneyJR/wiki)<br>
[Go to User Guide](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-User-Guide)<br>

This is a Customization Guide to the [**MarkdowneyJr**](https://github.com/boson-joe/markdowneyJR) Vim plugin.

-----

Table of contents
-----------------

+ [Links contents](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-Customization-Guide#link-contents)
+ [Time between keystrokes](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-Customization-Guide#time-between-keystrokes)
+ [Remaps](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-Customization-Guide#remaps)
+ [YANP integration](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-Customization-Guide#yanp-integration)

-----


Link contents
-------------

When the plugin [transforms](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-User-Guide#formatting) text into markdown links, it uses functions to determine which path to prepend to the resulting filename. By default, the plugin sets it to the directory of the file being edited for regular links, and '/Img' directory in the directory of the file being edited for image links. You can either turn it off if you don't want to bother with defining your own functions (there will be just an empty space in a place where the path goes), or, well, define your own functions. 

To make the plugin put nothing in place where path goes, you need to define one or both of the following variables in your `vimrc`:

+ `g:MARKDOWNEYJR_no_URL`      - for regular links,<br>
+ `g:MARKDOWNEYJR_no_IMG_link` - for image links.<br>

You can initialize it to anything. 

To actually change the contents of the path, you need to do two things:

1) Define functions that would return a string that is the path to the file. Don't let it include the file name itself, unless that is what you want it. For example, you can do write something like that in you `vimrc`:
>        function! MARKDOWNEYJRDeterminePathForALink()
>            return expand("%:p:h")
>        endfunction
&emsp;&emsp; This will return a path to a directory of a file being edited. 

2) After functions are defined, you need to set a couple of global variables to let the plugin know that you want to use your own custom functions. The variables are:

+ `g:MARKDOWNEYJR_GetPathForUrl` - for regular links,
+ `g:MARKDOWNEYJR_GetPathForImg` - for image links.

&emsp;&emsp; You need to initialize them with `:h Funcref` to your custom functions. You could write something like that in your `vimrc`:

        let g:MARKDOWNEYJR_GetPathForUrl = function("MARKDOWNEYJRDeterminePathForALink")

After that you will have all regular links in a form that you want. Repeat the same for image links, if you'd like to.


Time between keystrokes
-----------------------

You can set the time the plugin would wait for subsequent keystrokes to toggle the available options. Write this in your `vimrc`:

        let g:MARKDOWNEYJR_time_for_repeated_action = <desired time>

`<desired time>` should be set to an integer, which is time in milliseconds.

Default time is `1600` milliseconds.

Remaps
------

Please refer to the relevant sections of the User Guide [here](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-User-Guide#remaps) and [here](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-User-Guide#a-little-bit-more-advanced-remaps) to see how you could interact with the plugin and how to set remaps to your liking.

YANP integration
----------------

If you would like to get this plugin work with [YANP](https://github.com/boson-joe/YANP) notetaking plugin, please initialize `g:MARKDOWNEYJR_integration_with_YANP` variable to non-zero in your `vimrc`, for example like this:<br>
>    let g:MARKDOWNEYJR_integration_with_YANP = 1

-----

[Go up](https://github.com/boson-joe/markdowneyJR/wiki/MarkdowneyJr-Customization-Guide#markdowneyjr-customization-guide)

