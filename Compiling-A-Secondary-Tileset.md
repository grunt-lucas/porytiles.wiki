_Note: this tutorial assumes that the `porytiles` executable exists on your system path. It also assumes your `pokeemerald` project is stored at the `$HOME` location. If your executable or project lives elsewhere, you'll need to change those paths in the commands below._

If you haven't read [Compiling A Primary Tileset](https://github.com/grunt-lucas/porytiles/wiki/Compiling-A-Primary-Tileset), go do that now since this tutorial is a direct continuation of that one.

First up, let's create another directory to hold our tile assets for this secondary set:

```
$ mkdir $HOME/porytiles-secondary-tutorial
```

Just like before, we'll create a `bottom.png`, `middle.png`, and `top.png`, each 128x128 pixels and filled with `RGB=255,0,255`. Again, they should all look like the following:

![A blank layer PNG](https://github.com/grunt-lucas/porytiles/blob/trunk/img/primary_tutorial_png_01.png)

Let's add some content to these layers. We'll again be using [TheDeadHeroAlistair's Project Heliodor Tileset](https://www.deviantart.com/thedeadheroalistair/art/Project-Heliodor-Tileset-866752039), since it's awesome.

![bottom.png](https://github.com/grunt-lucas/porytiles/blob/trunk/img/secondary_tutorial_png_01.png)

![middle.png](https://github.com/grunt-lucas/porytiles/blob/trunk/img/secondary_tutorial_png_02.png)

![top.png](https://github.com/grunt-lucas/porytiles/blob/trunk/img/secondary_tutorial_png_03.png)

Notice how our secondary layer sheets include content that looks like it duplicates tiles that were on our primary layer sheets. That's OK! Porytiles is smart enough to figure out when it can re-use tiles and palettes from the paired primary set. In this case, since the grass tiles we used in our secondary layer sheets match those from the primary sheets, Porytiles will effectively re-use them without duplicating the assets.