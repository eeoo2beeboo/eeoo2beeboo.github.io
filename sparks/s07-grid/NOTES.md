# NOTES — S07 · Grid layout

## Prediction
Prediction: I think the grid template will align the parts into a grid of elements, letting us format it, and I think flex-wrap will automatically put the cards side by side and format it based on the width of the box.

After: I was misremembering, the "grid template" was just the page layout, and I was remembering the names of a couple properties (specifically the grid-template-columns and grid-template-areas) Apparently I didn't read about the assignment all the way, the flexbox doesn't work with the grid we had to use.

## Intent
I want to get a webpage that details what you should have in a good design doc before you even start building your game. The page is much closer to an actual checklist and is a bit easier on the eyes and lighter than my previous sparks.

## AI use
Prompt: And you know what, let's go the gamedev route and have the topic be about something like making sure your game checks off a bunch of boxes, or making sure your design doc has everything you need to start building.
The AI built almost everything this time, and I didn't have much I needed to change.

## Accepted / changed / rejected
The AI filled out the page, and I adjusted it to be a bit more general and applicable to a lot more theoretical games. Specifically the "Obstacles" list, which used to be the "enemies" list.

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/minmax
I learned about the minmax() function in CSS. This actually combines really well with repeat() and auto-fit to fix what I was talking about in the last spark, having elements resize to make a good grid that keeps things consistent.

## Open questions
minmax() is still a bit confusing to me (specifically the 1fr thing), but I'm sure it'll click eventually.
