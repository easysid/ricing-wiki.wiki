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




So, to get nice looking desktop, we need to customize the following elements:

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
* **lxappearence**, for setting gtk theme and icons.
* Assorted terminal applications like irssi, ncmpcpp to reap /r/unixporn karma.

# Customization

### 1. Window Manager

*TODO*

### 2. GTK Theme

*TODO*


### 3. Terminal Colorscheme

Terminal colors are numbered 0-7, for black, red, green, yellow, blue, magenta, cyan, and white
 respectively, and 8-15 for the corresponding bold colors.

A good colorscheme is a matter of personal preference. A good colorscheme improves 
both aesthetics and readability. The goal is to have the terminal colorscheme nicely 
coordinate with the desktop background, and use that set of colors for various 
terminal applications, as well as our status bar.

There are two choices for terminal colors.

**1. Use existing schemes**

This is by far the easiest thing to do. Select a nice colorscheme from [xcolors](http://www.xcolors.net), 
[dotfiles](http://dotshare.it/category/terms/colors/), or the various forums. Then,
 just use a wallpaper that goes well with that colorscheme. This is really works well with
 vim colorschemes like [base16](http://chriskempson.github.com/base16).

**2. Create your own**

This is what most of us want to do. Create a colorscheme based on the wallpaper of 
our choice, to get a nice coordinated environment.
 
1. Use a script like [this](https://ma.reddit.com/r/unixporn/comments/22cdg8/archcinnamon_wrote_a_small_program_to_get/)
 or [this](https://ma.reddit.com/r/unixporn/comments/1os54a/archherbstluftwm_i_have_a_script_that_can/)
 to generate colors from an image. [Here](http://blog.z3bra.org/2015/06/vomiting-colors.html) 
 is an excellent writeup on this topic.

2. Use Gimp, or an online tool like [palettefx](http://www.palettefx.com), to get the image
color palette and pick colors from it. You can also use [this](http://www.paletton.com) to
 get complementary colors.

You can also use tools like [terminal.sexy](http://terminal.sexy) to test and tweak your colorscheme.

Regardless of the method you choose, you should have atleast 8 colors - 2 for foreground and background, 
and 6 for red to cyan. I mostly use the same colors for normal and bold, eliminating the 
need of further colors. However, I do recommend choosing 4 more colors. 2 shades of 
dark gray (for colors 0 and 8), and 2 shades of light gray (for colors 7 and 15). While 
not necessary, they come in quite handy for colorscheme elements like line numbers and visual, 
and still leave you with whole 46 shades of gray for the more esoteric requirements.

### A note on vim colorschemes
Getting a good, well behaved vim colorscheme that goes well with your setup can be difficult.
There are a few ways to tackle this.

1. You can build your setup around a vim colorscheme, using its colors.
2. You can use a colorscheme that closely follows your terminal colors.
3. You can use colorschemes that use only your terminal colors. They may still require tweaking
some elements in order to create a well behaved colorscheme (By well behaved I mean a 
colorscheme in which different elements are easily distinguishable and which improves 
readability instead of hampering it with out of place colors). Take a look at 
[shblah.vim](http://git.z3bra.org/cgit.cgi/dotfiles/plain/vim/colors/shblah.vim) for this purpose.
4. Finally, you can just use your favorite colorscheme regardless.


