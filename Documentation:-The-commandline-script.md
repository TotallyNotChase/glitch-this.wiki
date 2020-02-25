Welcome to the `glitch-this` commandline script docs! Here you will find all the information you need to get glitching, directly from your commandline!

If you don't have the library already, get it on [pypi](https://pypi.org/project/glitch-this/)

You can invoke the script using `glitch_this [image_path] [glitch_level]` from anywhere, anytime! Once you have the library installed.

## TL;DR - Basic Usage

Simply pass in the **image path** and **glitch level**!

![basic](https://github.com/TotallyNotChase/glitch-this/blob/master/example/basic_command.gif)

## TL; DR - GIF creation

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

#### Optional Parameters - File Path Management

  * `-o` : Specify full/relative path to write the output file into

    Defaults to `current_dir/glitched_(src_img_filename)`

    Ex - `glitch_this -o /home/not_glitched.png test.png 2`

    The above command, will take `test.png` as input from current working directory, glitch it and save it in `/home` with the name `not_glitched.png`

  * `-f` : Force overwriting existing file. If the output file happens to have the same name as another file in that path, the program will abort without overwriting, unless `-f` is included

    Defaults to False

    Ex - `glitch_this -f test.png 2`

#### Optional Parameters - Image Manipulation

  * `-c` : If included, the glitched image will have a color offset, **more realistic** glitching!

    Ex - `glitch_this -c test.png 2`

  * `-s` : If included, the glitched image will have scan lines

    Ex - `glitch_this -s test.png 2`

  * `-g` : If included, the output will be GIF

    Ex - `glitch_this -g test.png 2`

  * `-fr Frames` : Specify the number of glitched images to be used in GIF

    Defaults to 23

    Ex - `glitch_this -g -fr 10 test.png 2`

  * `-d Duration` : Specify the time (in centiseconds - hundredths of a second), a single frame is visible

    Defaults to 200

    Ex - `glitch_this -g -d 500 test.png 2`

    *tip : if you want the GIF to be slower, supply a bigger duration value*

  * `-l Loop_Count` : Specify how many times the output GIF should loop

    Defaults to 0, i.e infinite loop

    Ex - `glitch_this -g -l 10 test.png 2`

  * `-ig` : Use this when input image is a GIF. Takes an input GIF and outputs a glitched output GIF

    Defaults to False

    Presence `-g` and `-f FRAMES` parameters will make no difference if `-ig` is specified
    
    Remember, this is a time consuming process!

    Ex (with duration) - `glitch_this -ig -d 500 test.gif 2`

That's it! Have fun glitching!