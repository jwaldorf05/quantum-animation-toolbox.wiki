Did you know that Manim can be used not just for videos, but also for creating animated slide decks? Using the [Manim Slides](https://manim-slides.eertmans.be/latest/installation.html#dependencies) package, slide decks can use our ManimGL code to make must more customizable presentations than what’s possible with Powerpoint or other softwares. Manim Slides includes seamless integration of your scenes along with the ability to interact with your scenes, play them in reverse, and much more.

To look at the official installation guide, [click here](https://manim-slides.eertmans.be/latest/installation.html). To find official Manim Slides examples, [click here](https://manim-slides.eertmans.be/latest/reference/examples.html).

# Manim Slides Download

1. Go into Terminus in your virtual environment and run `pip install "manim-slides[pyside6-full]"`
2. Check your installation using `manim-slides --version` and if a version comes up you should be good to go!

# Creating your first Manim Slide

1. In your `Animation_Projects` folder create a new file called `manim_slides_test.py` and open it in Sublime
2. At the top of your file after `from manimlib import *` add the line `from manim_slides import Slide`
3. Our class will be a subclass of `Slide` rather than `Scene` so we will write `class Example(Slide):` before the constructor. The only classes Manim Slides adds are `Slide` as a subclass of `Scene` and `ThreeDSlide` as a subclass of `ThreeDScene` , and their documentation can be found [here](https://manim-slides.eertmans.be/latest/reference/api.html)
4. Create your entire animation, or use my example code:

```python
from manimlib import *
from manim_slides import Slide

class Example(Slide):
	def construct(self):
		dot = Dot()
		self.add(dot)
		
		self.play(Indicate(dot, scale_factor=2))

		square = Square()
		self.play(Transform(dot, square))

		self.play(Rotate(square, angle=PI/2))
```

1. Insert slide breaks where you want them in your animation using `self.next_slide()` . You can also create loops by adding `loop=True` as a keyword argument. Here they are in my example code:

```python
from manimlib import *
from manim_slides import Slide

class Example(Slide):
	def construct(self):
		dot = Dot()
		self.add(dot)
		self.next_slide(loop=True)
		self.play(Indicate(dot, scale_factor=2))
		self.next_slide()
		square = Square()
		self.play(Transform(dot, square))
		self.next_slide()
		self.play(Rotate(square, angle=PI/2))
```

1. Render your code using `manim-slides render --GL manim_slides_test.py Example`
    1. Note: Since we are using ManimGL we must put a `--GL` flag after “render”!
2. Open your slides using `manim-slides Example` or generate an `HTML` presentation using `manim-slides convert Example slides.html --open`
3. After opening the slide deck either locally or in your web browser, press the right arrow to go to the next slide and the left arrow to go to the previous one

# Presentation Keybinds

When you’re presenting your slides, here are the default keybinds:

|**Action**|**Key**|
|---|---|
|Quit|`Q`|
|Play / Pause|`SPACE`|
|Next Slide|`Right Arrow`|
|Previous Slide|`Left Arrow`|
|Reverse Animation|`V`|
|Replay Slide|`R`|
|Toggle Fullscreen|`F`|
|Hide/Show Mouse|`H`|

You can change them by entering the configuration wizard with `manim-slides wizard`

# Features Table

To present your slides, you can present them locally using `present` , or convert them into `html` (web-based), `pptx` (Microsoft Powerpoint), or `pdf` files. Here are the features of the different file types:

|Feature / Constraint|[`present`](https://manim-slides.eertmans.be/latest/reference/cli.html)|[`convert --to=html`](https://manim-slides.eertmans.be/latest/reference/cli.html)|[`convert --to=pptx`](https://manim-slides.eertmans.be/latest/reference/cli.html)|[`convert --to=pdf`](https://manim-slides.eertmans.be/latest/reference/cli.html)|
|---|---|---|---|---|
|Basic navigation through slides|Yes|Yes|Yes|Yes (static image)|
|Replay slide|Yes|No|No|N/A|
|Pause animation|Yes|No|No|N/A|
|Play slide in reverse|Yes|No|No|N/A|
|Slide count|Yes|Yes (optional)|Yes (optional)|N/A|
|Needs Python with Manim Slides installed|Yes|No|No|No|
|Requires internet access|No|Yes|No|No|
|Auto play slides|Yes|Yes|Yes|N/A|
|Loops support|Yes|Yes|Yes|N/A|
|Fully customizable|No|Yes (`--use-template` option)|No|No|
|Other dependencies|None|A modern web browser|PowerPoint or LibreOffice Impress[[1]](https://manim-slides.eertmans.be/latest/features_table.html#id4)|None|
|Works cross-platforms|Yes|Yes|Partly[[1]](https://manim-slides.eertmans.be/latest/features_table.html#id4)[[2]](https://manim-slides.eertmans.be/latest/features_table.html#id5)|Yes|

# Command Line Interface

# HTML Templates

When your Manim Slides are exported into `HTML` , you can use `HTML` templates to customize your presentation. When you run your `.html` slides in your browser, they are rendered using the default Manim Slides template found [here](https://github.com/jeertmans/manim-slides/blob/main/manim_slides/templates/revealjs.html). To edit this configuration, look at this [documentation page](https://manim-slides.eertmans.be/latest/reference/html.html).

# Sharing Slide Decks

Maybe one of the most important features is the ability to share your presentation with other people, or even with yourself but on another computer!

There exists a variety of solutions, and all of them are exposed here.

### Sharing a Python file

### Sharing as an HTML link

### Sharing with Powerpoint

Manim Slides can be exported as `.pptx` files to be run in Microsoft Powerpoint for computers that cannot

### Sharing a Static PDF

This is not ideal since `.pdf` files are composed of static images rather than animations, but you can create a pdf slide deck using:

```python
manim-slides convert --to=pdf BasicExample basic_example.pdf
```

Note that you will lose all the benefits from animated slides. Therefore, this is only recommended to be used as a backup plan. By default, the last frame of each slide will be printed. This can be changed to be the first one with `-cframe_index=first`.