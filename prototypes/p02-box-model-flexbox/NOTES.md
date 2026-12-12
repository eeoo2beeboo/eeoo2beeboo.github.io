# NOTES — P2 - Box model + Flexbox

## Intent
I built a page that ranks five different indie games that I've loved. Each game is subjectively ranked on four categories, Difficulty, Strategy, Reflexes, and Story. Each game also has a link to its steam page. The audience is intended to be for people wanting to try some of the biggest indie games.

## AI use
I used Claude Code to make the core webpage, but I decided the ratings and descriptions for the games, as well as the games themselves.

## Accepted / changed / rejected
Originally, the agent wrote its own descriptions and ratings, but I replaced them with my own.

## Dig deeper
https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/background?
I learned about how we built the stat bar: it's a gradient, but without the fade effect, so it looks like a normal stat bar. Pretty interesting.

## Open questions
I'm pretty good, I don't have any questions.

## Spacing 
space-s: 0.5 rem
space-m: 1 rem
space-l: 2 rem

## Stretch Goal
The browser decides card wrapping using the flexbox, so on computer it has 2 and 3 cards per row, and on phone it has just one column.