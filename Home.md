Welcome to the ricing-wiki!

More specifically, this is a dummies guide to ricing (customizing) bspwm desktop. Although a lot of info would be useful for other window managers as well.

# Getting Started

This guide assumes that you have bspwm installed and running. If that is not the case look that [Archwiki](https://wiki.archlinux.org/index.php/Bspwm) or [this link](https://github.com/windelicato/dotfiles/wiki/bspwm-for-dummies).

This is the default look of bspwm, using the settings provided with the package

![default](https://raw.githubusercontent.com/easysid/ricing-wiki/master/images/full/default.png)

meh.

This is how we want it to look

![riced.png](https://raw.githubusercontent.com/easysid/ricing-wiki/master/images/full/2014_december.png)

which isn't half bad, and definitely an improvement over the default.




So, to get nice looking desktop, we need to customise the following elements:

* Wallpaper (duh).
* Window Manager, which in case of bspwm, is properties like border width, and window gap.
* GTK+ theme, and icons.
* Terminal colorscheme. This also includes the various applications that run in the terminal - irssi, weechat, ncmpcpp, vim etc.
* Status bar.

That is all.

### Recommended programs
* **[Text editor](http://vim.org)**
* **[conky] (https://github.com/brndnmtthws/conky)**, for status info. You can use scripts, but more on that later.
* **[compton] (https://github.com/chjj/compton)**, for some nice compositing effects
* **[dzen2] (https://github.com/robm/dzen)**, for popups.
* **lxappearence**, for setting gtk theme and icons. Yes, I know this could be done by editing the config files, but you could also [program using butterflies](https://xkcd.com/378/), doesn't mean that you should always do it.
* Assorted terminal applications like irssi, ncmpcpp to reap /r/unixporn karma.


