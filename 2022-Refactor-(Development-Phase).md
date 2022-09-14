# Imprevistos

1.  How / where to handle all-day events created outside current time zone (e.g. so they show up as starting at 2AM the day before)?  -- Answer:  Handle in calendar harvest.  No time zone corrections occur in the time delta formatting.

# #TODO

- should the drawing happen in the base level or at the top iteration level?
top iteration level would prevent repeating the increase spacing / centering code.
but what to return from the mid-level functions?


# Layers of Abstraction: Text Wrap / Text Sizing

message size measurement function
input: PIL font object, message split into lines, line_spacing, align
how will it work?  draw the message on a giant canvas and then use image.get_bbox()
returns: size, draw_target (where to tell PIL to draw)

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