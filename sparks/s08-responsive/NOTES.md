# NOTES — S08 · Responsive at 320px

## Prediction
If we're using grid again, autofit handles most of that, right? and minmax() helps with it.
What it used: grid-template-columns with minmax(0, 1fr) so ensure one column on phones, a media query for bringing the sidebar back on widescreens, and overflow-x: auto so the table doesn't push the page sideways.

## Intent
I wanted to make a concept playtest results table to see what I could change for the tutorial of my cyberpunk platformer. All of the data is fake since I haven't playtested yet, but the idea behind it is right.

## AI use
I used claude code to write the webpage and generate the data, since this is a mockup of what an example could look like, not a real representation.

## Accepted / changed / rejected
I kept everything it built this time, without changing anything.

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Using
I learned about how to use media queries. They're like if-statements, but where the value is already decided. I suppose more like the backend of a settings menu in a game- if they want it on easy mode, decrease enemy damage. etc.

## Open questions
This is pretty much the same stuff we've been working on. I think I'm good.
