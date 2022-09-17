# Imprevistos

1.  How / where to handle all-day events created outside current time zone (e.g. so they show up as starting at 2AM the day before)?  -- Answer:  Handle in calendar harvest.  No time zone corrections occur in the time delta formatting.

# #TODO

- should the drawing happen in the base level or at the top iteration level?
top iteration level would prevent repeating the increase spacing / centering code.
but what to return from the mid-level functions?

## Confusing nomenclature in text wrapping between message / text / message written to image.
Needs a consistent way to refer to the text, the text drawn in an image.  Preferably without the word message because that is heavily used elsewhere in the project.

Decisions:
- refer to the text to be drawn simply as "text"
- "wrapping" is the act of fitting text in a given number of columns (e.g. `textwrap.wrap`)
- need a good name for iteratively wrapping until the text either fits or does not
* 'fitting'
* 'bboxing' <- chosen
* 'boxing'

# Layers of Abstraction: Text Wrap / Text Sizing

```python
def text_bbox_size(font: PIL.ImageFont, text: list or str, line_spacing: int, align: str):
	'''
	Calculate size in pixels of provided message, along with where to draw the message 
	so that the first pixel is at the origin (0,0).
	'''

	# draw the text on a giant canvas and then use image.get_bbox()

	return text_size (rows of pixels, cols of pixels), draw_target (x, y)


def wrap_text_split_words(text: str, width: int, replace_whitespace=True, drop_whitespace=True,
			  max_lines=None, placeholder='[...]'):
	'''
	'Wraps' text to fit in width columns, with no regard for breaking words in half at the end of
	a line.  Very similar to string slicing, but it also handles line-leading whitespace and 
	accepts arguments similar to textwrap.wrap so that it can be a drop-in replacement.

	Returns a list containing the message wrapped into lines.
	'''

	# recursively? string-slice, replacing leading whitespace at each line
	# apply appropriate textwrap.wrap keywords

	return message_wrapped

def bbox_text_no_truncation(bbox_size: tuple, line_spacing: int, text: str, split_words: Boolean,
			    font: PIL.ImageFont, align: str, **kwargs):
	'''
	Attempts to iteratively wrap text to fit inside bbox_size without truncating at the end.  
	Does not change font or size, and so allows for possibility text cannot fit.  Follows method 
	from the wand package documentation.  Uses either textwrap.wrap or wrap_text_split_words 
	internally, depending on split_words argument.  **kwargs are all passed to textwrap.wrap or
	wrap_text_split_words

	Returns a boolean indicating if the message can fit, and a list containing the message
	post-wrap.
	'''

	# gradually reduce # of columns and call appropriate wrap function until the message either 
	# fits in box_size or is too tall

	return fits, text_wrapped


def bbox_text_truncation(bbox_size: tuple, line_spacing: int, text: str, split_words: Boolean,
			 font: PIL.ImageFont, align: str, **kwargs):
	'''
	Attempts to iteratively wrap text to fit in bbox_size, truncating if necessary.  Given
	truncation, the message will always fit unless a single line of text is too tall for
	bbox_size.  **kwargs are passed to textwrap.wrap or wrap_text_split_words

	Returns a boolean indicating if the message can fit, and a list containing the message
	post-wrap.
	'''

	# reduce columns until first line fits in width
	# then reduce lines until message fits in height

	return fits, text_wrapped
```

num_columns_no_truncation
input: font / size pair, message unsplit, split_words (boolean), box size
returns: whether the message can be made to fit (boolean), image of the message written (if fits)
uses textwrap or textwrap_breakwords internally.  same logic as example from Wand docs

num_columns_truncation
input: font / size pair, message unsplit, split_words (boolean), box size
returns whether the message can be made to fit (boolean), image of the message written (if fits)

textwrap_breakwords (called instead of textwrap.wrap)
wraps text into num_columns, breaking words as necessary
need for recursion if going to remove leading whitespace from newlines

font size iteration function
input: ordered sets of font parameters (font, size, split words, min spacing, truncate) (dict?  pd.DataFrame?)
        box size
        message unsplit
        center_vertical
        use_textwrap <- to allow for custom formatting in the base string
 returns: image with the message drawn in the box with largest parameters