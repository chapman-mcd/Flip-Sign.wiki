# Imprevistos

## 1.  How / where to handle all-day events created outside current time zone (e.g. so they show up as starting at 2AM the day before)?

Answer:  Handle in calendar harvest.  No time zone corrections occur in the time delta formatting.

## 2. Aligning text in date messages

### Problem

The time strings can be either length 2 ('3d', '4h', '5m') or length 3 ('6mo', '15d', '45m').  This interacts poorly with the alignment option since it can only align on filled space.  The idea is to have the date messages print with letters exactly on top of each other, regardless of whether the time strings have a length of 3 or 2.

### Solution

Update to alignment options.  Instead of `center_vertical` and `center_horizontal` there will now be `vertical_align` and `horizontal_align` options.  The default for both `vertical_align` and `horizontal_align` will be 'center', which will function exactly the same as `center_vertical=True` or `center_horizontal=True`.  An int will also be accepted, which is to be interpreted as the offset to be added to the draw target from the top left origin.  So a `horizontal_align` of 2 will cause the draw target to be shifted 2 pixels to the right, and a `vertical_align` of 2 will cause the draw target to be shifted 2 pixels down.

## 3.  Time Zone handling in the calendar harvest

- Package operates on the time zone of the machine running it.
- All-day events are treated as being in the current time zone
- Events with a time associated should be displayed in the current timezone
- Google calendar seems to store events as a full timestamp (including timezone offset) and then with an associated timezone
- As a result, the google calendar timezone can be ignored and the full timestamp converted to the current timezone

## 4. Google Calendar treatment of all-day events.

Google Calendar has a different convention for all-day events than the date message architecture.  For a single-day all-day event, for example Tax Day of April 15th:
- Google provides start date of YYYY-04-15 and end date of YYYY-04-16 (as dates with no associated timestamp) and does not have an internal boolean to indicate the event is all-day
- The date message is set up to expect a start date = end date, both being YYYY-04-15, and all-day=true.


### Options
1. Rearchitect the `EphemeralDateMessage` class (and tests) to conform to the way Google handles the all-day events, given that the `EphemeralDateMessage` class essentially only exists to handle google calendar events.
2. Handle the translation from one convention to the other inside the `GoogleCalendarMessageFactory` class.

Decided on option 2, since:
- It is a simple convention, no change in data.
- Google could change their convention in the future.

The translation will happen inside the `GoogleCalendarMessageFactory` class.

## 5. Time-zone naive vs time-zone aware datetime objects

In the helper functions development, time-zone naive datetime objects were used.  The google calendar pull will often/always return time-zone aware datetime objects, especially when the event is created outside the "native" time zone of the calendar (e.g. while on vacation).

Time-zone aware and time-zone naive datetime objects cannot be subtracted or compared.  So the system must either use all time-zone naive or all time-zone aware datetime objects.

### Options:
1. Inside the google calendar pull, generate time-zone aware datetime objects from the google calendar, convert them to the time zone of the sign, and then make them time-zone naive.
2. Refactor previous code to use time-zone aware datetime objects instead of time-zone naive datetime objects (principally in the calls to datetime.datetime.now()).

### Issues / Considerations:

- Using all time-zone aware datetime objects has the benefit of properly accounting for daylight savings time, at the cost of adding dependencies on `pytz` and `tzlocal` (`tzlocal` important because of the way functions like `add_months` work)
- `tzlocal` and `pytz` are in the process of breaking up, where `tzlocal` will no longer return `pytz` objects.  However, at least on the systems of interest (macOS and Raspbian) `tzlocal.get_localzone_name` returns a proper timezone name, which can be fed into `pytz.timezone` for future-proofing against versions of `tzlocal` which do not directly return `pytz` objects.
- Refactoring / rewriting is not super fun, but does offer opportunity to learn about how to use `git stash` to clean up current changes, refactor the old code, and then replace the current changes.
- All things considered, standardizing on time-zone naive objects is probably the faster solution but obviously the less 'complete/correct' one.


Decision: refactor to use time-zone aware objects.

### Sub-dilemma during refactor: should recurring date messages (like Christmas, Carnival, etc) be required to provide timezone-aware objects or should they be time-zone naive?

Reflection: they already have to provide datetime objects and not simple strings like '1999-12-31'.  Why should they not have to provide timezone-aware ones?

Decision: recurring date messages should expect timezone-aware input.

## 6. How to parse input (specifically for GoogleSheetMessageFactory) so that it is safe but can also reference functions defined in the project?

### Problem Statement

Stated initially to use a dictionary to store the objects and parse the `args` and `kwargs` as JSON from the google sheet.  However, found out JSON cannot reference local objects, nor can a similar python equivalent `ast.literal_eval`.  The `asteval` project seeks to provide a "safe" alternative to `eval` but adds another dependency, which I am making a face at.

### Proposed solution

Parse arguments using `ast.literal_eval`.  Within the `GoogleSheetMessageFactory` object, check for the presence of any string `**kwargs` in the local function dictionary.  If they exist, replace the string with a reference to the function.  This is less elegant than a simple parse (requires a few more lines) but accomplishes what I need without adding a dependency.


# #TODO

# Resolved Questions

## Error Handling

Errors/problems in the `__init__` method of a Message class will be handled, logged and the message's `self.display` attribute will be set to False - all inside the Message object.

Errors/problems in the `render` method of a Message class will be handled and logged at the Display level.  To help this, the display's `update` function will need to return a boolean to indicate if the update was successful (to allow for another message display to be attempted).

Errors in a MessageFactory during `generate_messages` will depend on the error in question, and what it is symptomatic of.  Errors which suggest global issues (such as internet offline) will not be caught, so that the main loop can run an exponential backoff.  Errors which suggest issues specific to the message factory (such as "invalid google drive folder") will be logged and the message factory will return a single `BasicTextMessage` to get the log checked.

### Table (comedy?) of Errors

| Error | Where it Happens | Why it Happens | Handling |
|-------|-------------|----------|---------|
|`google.auth.exceptions.TransportError`| `hlp.get_credentials` |DNS failure / no internet | Handled in main loop for exponential backoff |
|`urllib.error.URLError` | `hlp.accuweather_api_request` | No internet / cable disconnected | Main loop for `generate_messages` in `MessageFactory`, inside `FlipDotDisplay.update` for `Message.render` |
| `googleapiclient.errors.HttpError` | `generate_messages` for Google Sheet | Probably various reasons, including bad sheet_id | Inside Google Sheet Message Factory |

## Should the drawing happen in base level or top iteration level?
Top iteration level, to have common code for increasing line spacing / centering the message after the best font is found.

## Confusing nomenclature in text wrapping between message / text / message written to image.
Needs a consistent way to refer to the text, the text drawn in an image.  Preferably without the word message because that is heavily used elsewhere in the project.

Decisions:
- refer to the text to be drawn simply as "text"
- "wrapping" is the act of fitting text in a given number of columns (e.g. `textwrap.wrap`)
- need a good name for iteratively wrapping until the text either fits or does not
* 'fitting'
* 'bboxing' <- chosen
* 'boxing'

## For the draw_text_best_parameters function:

### `check_bbox_no_word_wrap` function
This function turned out to be necessary to handle cases where line breaks are to be specified in the text itself using `\n` characters.  For those, no word wrap function is necessary, but syntactically it is sort of necessary.  As a result, this simple function was added which performs no word wrapping but does check if the provided text fits in the bounding box.

### Is `fixed_spacing` necessary?
- Yes, on calendar messages absence of characters which dip below the line on the second line can change the alignment.  Still want this option to keep calendar messages consistent.

### Are `center_horizontal` and `align` redundant?
- No, they do different things and so can be different.  For example calendar messages use `center_horizontal=True` and `align='left'`.

### Does `**kwargs` even make sense for this function?
- No, actually kwargs for the wrap function should be a parameter for each font setup.  Changed.

### What should be a wrap parameter (e.g. changes per iteration) and what should be a function argument?
- `wrap_text`: Function parameter.  `wrap_text=False` will mostly be used by calendar messages for consistency and manually for specific messages.  As a result, it makes sense to keep this function-level instead of possibly changing per iteration.
- `placeholder` (for word wrap functions): font parameter.  handled in `wrap_kws` dictionary in font parameters.
- `break_long_words` (word wrap function kwarg): font parameter.  also handled in `wrap_kws` dictionary.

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

	Returns a boolean indicating if the text can fit, and a list containing the text
	post-wrap.
	'''

	# gradually reduce # of columns and call appropriate wrap function until the text either 
	# fits in box_size or is too tall

	return fits, text_wrapped


def bbox_text_truncation(bbox_size: tuple, line_spacing: int, text: str, split_words: Boolean,
			 font: PIL.ImageFont, align: str, **kwargs):
	'''
	Attempts to iteratively wrap text to fit in bbox_size, truncating if necessary.  Given
	truncation, the message will always fit unless a single line of text is too tall for
	bbox_size.  **kwargs are passed to textwrap.wrap or wrap_text_split_words

	Returns a boolean indicating if the text can fit, and a list containing the text
	post-wrap.
	'''

	# reduce columns until first line fits in width
	# then reduce lines until text fits in height

	return fits, text_wrapped

def draw_text_best_parameters(params_order: OrderedDict, bbox_size: tuple, text:str,
			      center_vertical: Boolean, center_horizontal: Boolean, align: str,
			      fixed_spacing=None, **kwargs):
	'''
	Iterates through the font parameters in params_order until text fits in bbox_size.
	Font parameters are provided as namedtuple with params: font, size, split_words,
	min_spacing, truncate, wrap_text.  **kwargs passed through to textwrap.wrap

	After the best font parameters are found, adjusts spacing, vertical centering and
	horizontal centering, depending on parameters.

	Returns an image of bbox_size with text drawn in it as per best found parameters.
	'''

	# iteratively call appropriate function with min_spacing until best font found
        # (if wrap_text is false, do not wrap text and rely on newlines in the string)
	# increase spacing until no longer fits
	# calculate draw point based on centering and best fit and draw image

	return text_drawn_in_bbox
```