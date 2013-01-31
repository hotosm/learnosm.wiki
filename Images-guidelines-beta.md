All images are stored in the [images](https://github.com/hotosm/learnosm/tree/gh-pages/images) folder to which the markdown posts link. For clarity, the images are named following the scheme below:

`chapter_name_image00_language.png` [1]

for example: `start_josm_image06_en.png`

The width of the images should not be over 520px. While there is no obvious advantage to have all images in `.png` format, it does make batch changes easier when doing batch processing. Most screenshots are by default in `.png`. The takeaway: Use `.png` whenever possible.

### 1. How images are linked in the markdown post

This is the format of the link. What goes in the `[]` will show on hover.

`![]({{site.baseurl}}/images/start_josm_image06_en.png)`

### 2. Processing image names, formats and sizes in batch

After downloading google docs as webpage (.html), the images will be neatly packaged and numbered as `image00`, `image01`, etc in the `images/` folder that comes with it. A few steps of processing will make it clean for the markdown posts. All process happens in the image directory and are executed in terminal. 

#### - adding prefix and suffix 

To conver `imageXX.png` to `start_josm_imageXX.png`, run

`for image in dir -d *; do echo mv $image $(basename start_josm_$image .png)_en.png; done`

This is a dry run (without actually producing the new files). If you think what you see in terminal looks good, remove `echo` and the script will take effect.

`for image in dir -d *; do mv $image $(base start_josm_$image .png)_en.png; done`

**The following the operations require [imageMagick](http://www.imagemagick.org/script/index.php), a software suite for manipulating images.** It is most helpful when batch-editing images. All process happens in the image directory and are executed in terminal.

If you are not familiar working with command line tools, feel free to manually tweak the images with the software of your choice. Both PC and Mac should have default image editing software. You can also use an open source image editor such as [Seashore](ge.net/The_Seashore_Project/About.html).

#### - converting to png

`for image in *.jpeg; do echo convert $image $(basename $image .jpeg).png; done`

Dry run. Take away `echo` when executing.

#### - resizing

`for image in *.png; do echo convert $image -resize 520x\> $(basename $image); done`

Again, dry run. Take away `echo` when executing. The `\>` targets at images wider than 520px and shrinks them down to 520px.

[1]: Current images might differ from the neat-looking numbers because the conversion method at the time produced those artifacts (for example, when odt is saved as html in Libreoffice, it produces randomized UID for each image, thus the long name). This is no longer a concern. When using google drive to pipe out html, the naming scheme should be simple and clean.