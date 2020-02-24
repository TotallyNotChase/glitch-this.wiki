Welcome to the glitch-this docs! Here you will find all the information you need to get glitching!

If you don't have the library already, get it on [pypi](https://pypi.org/project/glitch-this/)

Let's start off with the commandline script, you can invoke the script using `glitch_this [image_path] [glitch_level]` from anywhere, anytime! Once you have the library installed.

## Usage - `glitch_this` commandline
The script is designed to be used from the terminal, you can invoke it using `glitch_this` and pass in the required/optional parameters.

### TL;DR - Basic Usage

Simply pass in the **image path** and **glitch level**!

![basic](https://github.com/TotallyNotChase/glitch-this/blob/master/example/basic_command.gif)

### TL; DR - GIF creation

Same as last time, just include the `-g` option

![gif](https://github.com/TotallyNotChase/glitch-this/blob/master/example/gif_command.gif)

Here's some points about the parameters - and what they do!

* `-h` : Shows help text, use this to get used to the parameters!

  Ex - glitch_this -h`

  (OR) `glitch_this -h`
#### Required Parameters
  * `IMAGE_PATH` : The script needs to know, what file you want to glitchify right?

    That's *exactly* what this is for, you supply the full/relative path to the image you want to glitchify.

    Remember, the path **must** *exist as an image file*. `PNG`, `JPEG` are certainly preferred.

    This is also where the output will be stored.

    Ex - `glitch_this test.png`

    (OR) `glitch_this test.png`

  * `GLITCH_LEVEL` : An integer between 1 to 10 (including both 1 and 10), signifying *how glitched* the output image should be.

    1 stands for "you call this glitched?", 10 stands for "good luck understanding this one"

    *my personal favorite is 2 if anyone cares :P*

    Ex - `glitch_this 2`

    (OR) `glitch_this 2`

So, with all the required parameters in place, this is how the command should look like - `python ./glitch_this.py test.png 2`
#### Optional Parameters

  * `-c` : If included, the glitched image will have a color offset, **more realistic** glitching!

    Ex - `glitch_this -c test.png 2`

    (OR) `glitch_this -c test.png 2`

  * `-s` : If included, the glitched image will have scan lines

    Ex - `glitch_this -s test.png 2`

    (OR) `glitch_this -s test.png 2`
  * `-g` : If included, the output will be GIF

    Ex - `glitch_this -g test.png 2`

    (OR) `glitch_this -g test.png 2`

  * `-f FRAMES` : Specify the number of glitched images to be used in GIF

    Defaults to 23

    Ex - `glitch_this -g -f 10 test.png 2`

    (OR) `glitch_this -g -f 10 test.png 2`

  * `-d DURATION` : Specify the time (in centiseconds - hundredths of a second), a single frame is visible

    Defaults to 200

    Ex - `glitch_this -g -d 500 test.png 2`

    (OR) `glitch_this -g -d 500 test.png 2`

    *tip : if you want the GIF to be slower, supply a bigger duration value*

## Usage - `glitch_this` library
A full example of how you can use the class is in `test_script.py`

First you need to import the required class - `ImageGlitcher`
```python
from glitch_this import ImageGlitcher
```

Now you can instantiate the class

```python
glitcher = ImageGlitcher()
```

Now all you have to do is call `glitch_image` and pass in the necessary parameters!

## Method- `glitch_image(self, src_img_path, glitch_amount, color_offset=False, scan_lines=False, gif=False, frames=23)`

Returns an `Image` object if `gif` is set to `False`
Returns a **list of `PngImageFile`** objects if `gif` is set to `True`

#### Required Params
* `src_img_path`: *Full/Relative path* to the **Image** you'd like to glitch
* `glitch_amount`: An integer between 1 to 10 (including both 1 and 10), signifying *how glitched* the output image should be
#### Optional Params
* `color_offset`: Specify whether to use **color offset** effect (recommended `True`)
 
  Defaults to `False`
* `scan_lines`: Specify whether to use **scan lines** effect, for an *old school CRT TV* look!

  Defaults to `False`
* `gif`: Specify whether the returned object should be ready to be saved as a GIF
    
  If `True`, the function will return a **list of `PngImageFile`** objects, ready to be made into a GIF!
     
  Defaults to `False`

* `frames`: Specify how many glitched images to store in the **list of `PngImageFile`**

  Defaults to 23

For example if I wanted to get a glitched image, of glitch level 2 (with color_offset), for an image file in the same folder named `test.png`, I'd do-

```python
from glitch_this import ImageGlitcher
glitch_img = glitcher.glitch_image('test.png', 2, color_offset=True)
```

I can now save it using

```python
glitch_img.save('glitched_test.png')
```

Or you can do anything at all with the returned `Image` object!

How about GIFs? Let's do one of those!
```python
from glitch_this import ImageGlitcher
glitch_img = glitcher.glitch_image('test.png', 2, color_offset=True, gif=True)
```
Same thing right? Well how do we save it? Like this!

```python
DURATION = 200      # Set this to however many centiseconds each frame should be visible for
glitch_img[0].save('glitched_test.gif',
                   format='GIF',
                   append_images=glitch_img[1:],
                   save_all=True,
                   duration=duration,
                   loop=0)
```

That's it! Have fun glitching!