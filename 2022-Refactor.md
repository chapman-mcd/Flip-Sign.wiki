This is a repository for musings about the first refactor / rewrite of the sign project code.

It’s a vehicle for organizing thoughts.

# Key Motivations:
## Enhancements:
- Improve caching of information, especially weather API call results
- Improved font size handling (e.g. decide what size will fit)
- Improve extensibility for new message types / generators
- More elegant handling of messages vs message generators

## Implement best practices learned since original development:
- Fix import statement mess
- Move structure towards proper python package (\_\_init\_\_.py, submodules, tests, etc)
- Proper unit tests / test driven development

The “font size handling” item sticks out a bit against the rest which are mainly housekeeping items.  It still makes sense to include here because font size handling is a common issue across different `message` types and in version 1 was dealt with in a fragmented/haphazard way.

# Open Questions:
- Where does the update method live?
- How to handle messages updating?  Will they pull their information as they are displayed, or as they are added to a list of messages to display?
- How will the initial google sheet pull (or any other `message_generator`) differentiate between returned `message`s and `message_generator`s?

# Punted to later improvement scope:
- Restructure as installable python package
- Threaded / asyncio implementation

# Desired cache / query frequencies:
- Google Sheets - every loop (does not seem to be able to look for updates)
    - Not regenerate list every time
- Google Drive - every loop (is there a way to check if it has updated?)
- Weather - locations daily, weather itself every 4h (longer for calendar locations?


# Handling new `message` and `message_generator` classes:

In the first iteration of the sign, adding functionality in the form of new message types was very cumbersome.  The master list of sign content lives in a Google Sheet, which is polled and then parsed to create the different message classes.  Each line contains the main message type in column A (e.g. `SpecificDateMessage`) and any additional information in columns B and C (e.g. “Christmas” and “20XX-12-25” for `SpecificDateMessage`). This was handled with a long `if … else` block, since the information in columns B and C needed to be passed differently to the message creator for each message type.  A major pain.

## A Better Way?

In google sheet:
- Column A: Class Name
- Column B: `**kwargs` (as json)

Inside python, have a dictionary like so:

`{‘SimpleTextMessage’: SimpleTextMessage, ‘SpecificDateMessage’: SpecificDateMessage}`

That way, adding new message classes is:
1. Code them
2. Add them to the dictionary
3. Write desired instances of them into the google sheet with appropriate `**kwargs`

This will allow for standardized and future-proof handling of messages / message generators within the sign’s main loop without having to resort to `eval`ing anything.  Avoiding the security and stability risks of using `eval` is important even in a small private project.  References to the object types will live in the dictionary, so any typos or malicious attempts will result in `KeyError`.  `**kwargs` will be parsed safely from string to dict/list by the `json` module, and then used inside the class.