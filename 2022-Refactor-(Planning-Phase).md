This is a repository for musings about the first refactor / rewrite of the sign project code.

It’s a vehicle for organizing thoughts.

# Objectives
This update will address:
## Enhancements
- Improve caching of information, especially weather API call results
- Improved font size handling (e.g. decide what size will fit)
- Improve extensibility for new message types / generators
- More elegant handling of messages vs message generators
- Bugfix / improvements on calculating time deltas in months (sign now often displays intervals such as 3 mo and 1 mo)
- A way to control the frequency that messages are displayed.  With a long list of messages to display, information such as weather tends to get diluted.  Need a simple method to control the dilution and adjust.

## Implement best practices learned since original development
- Fix import statement mess
- Move structure towards proper python package (\_\_init\_\_.py, submodules, tests, etc)
- Proper unit tests / test driven development

The “font size handling” item sticks out a bit against the rest which are mainly housekeeping items.  It still makes sense to include here because font size handling is a common issue across different `message` types and in version 1 was dealt with in a fragmented/haphazard way.

# Regrets
This update will not address:
- Restructure as installable python package (full setup.py)
- Threaded / asyncio event loop implementation
- On-request messages / Siri integration

# Deprecated / removed from scope
Previous advertised functionality which will be removed in this update:
- Displays other than flip dot (e.g. LCD Display)
- Variable-size flip dot displays
- Message-based transitions (e.g. flashing stars between messages at same font size)

In general this functionality was untested and so was unlikely to work anyway.  Removing it will clean up the code and simplify things.

# Plan for Coding Phase

1. Import / Package Structure
2. Setup `pytest`
3. Docstrings
4. Message Classes
  - Helper Functions: text wrap / draw; weather API calls; date interval months display
  - Date Messages
  - Image Messages
  - Weather Forecast Message
5. Sign Class
6. Message Generators
  - Google Sheets
  - Weather Forecast / Description
  - Google Drive


# Open Questions:
- None at the moment

# Resolved Questions
## Controlling frequency of `Message` display

One of the requirements of the project is for `Message` objects to have adjustable display frequency.  This will allow, for example, for `SpecificDateMessage` objects to display more frequently as the date in question gets closer.

All messages will accept a `frequency` argument in the constructor, which can either be a float or a callable.  If a float, this will be the probability that the message will display.  If a callable, the value returned will be a float representing the probability the message will display.  The callable can accept either no arguments or only arguments present in `**kwargs` in the constructor.

Actual display/non-display selection will happen by editing the `__new__` method of the `Message` class and some of its subclasses.  The modified `__new__` method will sometimes return an instance of the appropriate class (if display was selected) and sometimes return `None` (if non-display was selected).

This approach was preferred over putting this logic inside a Factory function, due to the desire to have different defaults per `Message` subclass.  Embedding this functionality into the `__new__` method keeps the differences in display probability behavior within the class itself.  To handle in a Factory, the defaults for all subclasses would need to live within that same Factory.

## Processing `Message` and `MessageFactory` objects in the same function
Processing of the initial google sheet pull will be handled via a recursive function which calls any `MessageFactory`s it finds.  This will allow `MessageFactory`s to return both `Message`s and `MessageFactory`s with no issue.
```python
initial_list = Google_Sheet_Message_Gen(main_google_sheet_id)
messages = []

def recursive_message_gen(messages_out, to_be_processed):
  # check for end of recursion
  if to_be_processed = []:
    return messages_out
  else:
    next_up = to_be_processed[0]
    # if the first item is None (the message did not display)
    if next_up is None:
      recursive_message_gen(messages_out, to_be_processed[1:])
    # if the first item is a message
    elif isinstance(next_up, Message):
      messages_out.append(next_up)
      recursive_message_gen(messages_out, to_be_processed[1:])
    # vs if the first item is a message generator
    elif isinstance(next_up, MessageFactory):
      to_add = next_up()
      recursive_message_gen(messages_out, to_add + to_be_processed[1:])

recursive_message_gen(messages, initial_list)
```

## `Message` classes in scope
- Specific date messages (e.g. Christmas XXXX-12-15). Generated directly or via google calendar.
- Image messages
- Weather: Icons + Data
- Weather: Description (need to ensure consistent API calls to ensure functional caching)
- Basic text message.  2 subclasses:
  * Basic_Text - accepts full details in `**kwargs` to control centering, font size sets, etc.
  * Basic_Text_DateMatch - shortcut for basic text message settings used by the specific date message classes.  Useful to make a basic text message appear similar to a date countdown message.

## How will font size selection work?
### `Wand` vs `PIL`
Investigated the `Wand` module (based on imagemagic). Does not fit the need because the main text drawing tool (`Drawing().annotate`) requires that all fonts be registered in the system - it cannot simply accept a .ttf file.  Due to the development on Mac / deployment on Raspberry PI this complicates matters and is a showstopper.  Font registries are a mess that does not need to be in scope for this project.  So the font-to-image will again be based on `PIL`.

### Going Beyond Font Size
Instead of a max fontsize and a min fontsize, instead there will now be a set of fonts, sizes and parameters:

| font | size | min_line_spacing | break_words | ... |
-------|------|------------------|-------------|-----|
| PressStart2P | 9 | 1 | False | ... |
| PressStart2P | 8 | 1 | False | ... |
| DatDot | 8 | -2 | False | ... |
| DatDot | 8 | -2 | True | ... |

The configurations will be listed in preference order, and the sets will be iterated through until one fits or there are no more options.  This allows for the font to change as it gets smaller (since a font that looks good at large sizes may not look good at small sizes) and allows a highly customizable set of choices on what is more desirable in different settings.

### Algorithmic Improvements

The improved algorithm is taken from the [`wand` documentation](https://docs.wand-py.org/en/0.6.7/guide/draw.html?highlight=mississippi#word-wrapping).  The core loop of the new approach:
- iteratively reduces the number of characters per row
- feeds that input to pythons `textwrap` module
- uses `PIL`'s `multiline_text_bbox` function to determine the size of the output
- repeats if the text did not fit in the box

If the number of columns reaches a minimum number, then the font configuration is considered not to fit.  
  
Row spacing handling will also be improved - the font size algorithm will run at a minimum row spacing, then row spacing will be expanded to the maximum that fits after the font size is selected.


## Update Method
- How will the sign object and message objects interact?
- When will the messages themselves update?  Will they pull their info when they are added to the list of messages, or as they are displayed?

General outline of key methods for both `FlipDotDisplay` and `Message` classes:
```python
class Message(object):
  def __init__(self):
    # Do as little as possible in the init method
    # Save provided info, look up location keys for weather
    
  def render(self):
    # Get ready to display - determine font sizes, calculate
    # time deltas, make any required API calls, save the
    # resulting image and any key parameters (e.g. font size)
    ... do stuff ...
    self.parameter = parameter_value
    self.image = result
    
  def get_image():
    # Provides the actual image
    return self.image

  
class FlipDotDisplay(object):
  def __init__(self, ...):
    ...
    self.current_message = blank_message # Set an initial state
    
  def show(self, PIL.Image.Image):
    # Display the provided PIL image object on the sign
    ... do stuff ...
    return None
  
  def update(self, new_message):
    # Tell the provided message to update itself
    Message.render()
    # Determine transition function to use - some transition functions
    # may only work for some message types.  Write a function to choose.
    transition_function = select_transition_function(self.current_message, new_message)
    # Transition function returns a list of Image objects - display them
    for image in transition_function(self.current_message, new_message):
      self.show(image)
    # Update current_message
    self.current_message = new_message
```

Some rationale:
- The message update is split into `.render` and `.get_image` methods because future transition functions may look beyond the image and need to go into the message object to determine what intermediate states to display.

# Desired cache / query frequencies:
- Google Sheets - every loop (does not seem to be able to look for updates)
    - Not regenerate list every time
- Google Drive - every loop (is there a way to check if it has updated?)
- Weather - locations daily, weather itself every 4h (longer for calendar locations?


# Handling new `Message` and `MessageFactory` classes:

In the first iteration of the sign, adding functionality in the form of new message types was very cumbersome.  The master list of sign content lives in a Google Sheet, which is polled and then parsed to create the different message classes.  Each line contains the main message type in column A (e.g. `SpecificDateMessage`) and any additional information in columns B and C (e.g. “Christmas” and “20XX-12-25” for `SpecificDateMessage`). This was handled with a long `if … else` block, since the information in columns B and C needed to be passed differently to the message creator for each message type.  A major pain.

## A Better Way?

In google sheet:
- Column A: Class Name
- Column B: `**kwargs` (as json)

Inside python, have a dictionary like so:

```python
{‘SimpleTextMessage’: SimpleTextMessage, ‘SpecificDateMessage’: SpecificDateMessage}
```

That way, adding new message classes is:
1. Code them
2. Add them to the dictionary
3. Write desired instances of them into the google sheet with appropriate `**kwargs`

This will allow for standardized and future-proof handling of messages / message generators within the sign’s main loop without having to resort to `eval`ing anything.  Avoiding the security and stability risks of using `eval` is important even in a small private project.  References to the object types will live in the dictionary, so any typos or malicious attempts will result in `KeyError`.  `**kwargs` will be parsed safely from string to dict/list by the `json` module, and then used inside the class.