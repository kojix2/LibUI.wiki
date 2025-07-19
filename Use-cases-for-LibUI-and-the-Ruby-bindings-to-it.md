This page will attempt to describe some use cases of LibUI, as it pertains to Ruby.

Of course this may be incomplete, because other folks can have many more ideas here,
so this is just a page that may give newcomers some ideas as to how LibUI could be
used.

Some examples and screenshots are available here on the wiki:

https://github.com/kojix2/LibUI/wiki

And, of course in the two example-directories (example/ by koji2 and example2/ by
shevy). There are also various external projects; the most well-known is probably
Andy's glimmer-libui-dsl, which has many examples and screenshots too, and can
be found at https://github.com/AndyObtiva/glimmer-dsl-libui).

Having said that, let's look at the main question asked here: what are the use
cases for LibUI that may not be instantly obvious?

I (shevy) can give a documented use case for a commandline-project mostly,
which I called "backup_paradise". I use this project to backup all my personal
data, primarily onto external USB devices. On Windows it works too, but I wanted
a graphical notification when backup has finished. I implemented this via LibUI
and the pop-over functionality that LibUI makes available. Specifically I was
just using LibUI.msg_box(), available via LibUI itself, similar to how zenity
works (on Linux), though of course in a simplified manner. So I kind of have
a message-box on Windows, thanks to LibUI, which I found super convenient.

Thus, the use case I described here is basically that you can use LibUI as 
a simple "notification system" on Windows. (You can also probably close these
windows automatically, e. g. using Thread.new {} and then killing these 
windows.)
