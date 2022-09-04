# Imprevistos

1.  How / where to handle all-day events created outside current time zone (e.g. so they show up as starting at 2AM the day before)?  -- Answer:  Handle in calendar harvest.  No time zone corrections occur in the time delta formatting.