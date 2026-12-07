# NOTES — S03 · Theme palette

## Intent
I built a webpage for showing off the color palette I built. The palette is inspired by The Amazing World of Gumball, with the addition of black for a background color. I also checked and made sure the specific colors it chose worked for contrast. I kind of wanted a bit of a retro cartoon vibe, but some of the design decisions didn't support that. You can see remnants of it with the gradient in the title box.

## AI use
Prompt: Why don't we stick with the main gumball colors, with black or white as an extra? Blue (gumball/nicole), Orange (darwin), and Pink (richard and anais). i guess for the vibe we should keep the chaotic, almost retro energy of the series, so whatever colors you think work best for that.
I had the agent make most of the webpage, but I went in to tweak some things that I wanted.

## Accepted / changed / rejected
I kept most of the page. Originally, the agent had rotated the cards to try and make it feel more chaotic, but I reverted that. Also, if you didn't notice, I added a bit of a joke to the sample button. Both of these changes were entirely made by me, without the agent helping. I allowed it to use black when given options, specifically white or black.

## Dig deeper
I actually looked this up so I could add a specific part to the page! An initial search on how to link using a <button> instead of a <a> told me to use a bit of javascript with "onclick='window.location.href'...''", though I understand now that's not a very clean way to do it, especially since we're not working with javascript and I don't totally understand what I was doing. Next time, when writing my own code, I'll use CSS to style a normal <a> as a button instead of trying to force <button>.
MDN link to the <button> tag: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button

Update: apparently the validator checks for javascript, so I changed it. It now uses an <a> haha.

## Open questions
I still don't entirely understand what I was doing with the button javascript, but I don't think I have to worry about it for now. Other than that, I understand this pretty well. My agent recommended digging deeper into HSL, but I understand it pretty well, coming off of Scratch, where the color values are very similar.
