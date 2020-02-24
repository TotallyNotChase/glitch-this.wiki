Welcome to the `glitch-this` library docs! Here you will find all the information you need to get glitching, in any python project you like!

If you don't have the library already, get it on [pypi](https://pypi.org/project/glitch-this/)

A full example of how you can use the class is in [test_script.py](https://github.com/TotallyNotChase/glitch-this/blob/master/test_script.py)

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

That's it! Get glitchin'!