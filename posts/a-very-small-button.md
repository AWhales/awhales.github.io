---
title: A very small button
date: 2026-12-22
preview: /assets/notes/button.webm
wip: true
layout: layouts/post.njk
---

It’s been a busy week! A large chunk of work has gone into polishing the vertical slice and it’s coming together nicely, but typically along the way I detoured into things that probably aren’t that important - like this lovely little 10 pixel button.  The idea has been on a long list of to do’s for a while, and was finally spurred on by working on a scene where the player suddenly finds themselves in *darkness* - its quite hard to tell what is and isn’t interactive in the dark!
 So now, when you stop in front of something that DOES anything, a small indicator button pops up in the corner of the screen. Except clearly that wasn’t enough, it also had to look ‘pressed’ when it was pressed. Then it needed to shrink away nicely if you turned away from the ‘something’, and once all of that was in suddenly the text box just APPEARING instantly felt wrong... so I dug up the long disabled animation code for the text box and began tinkering.   Anyway you get the picture. By the end of the evening I had both animations playing nicely with each other, when the button is pressed it grows across the screen a swells upward into the full panel in one motion. I think it’s pretty nice, and probably totally unnecessary. I blame all the UI/UX videos in my YouTube feed.  

![The A button growing into a text box](/assets/notes/button.webm)

The whole thing takes 11 frames, which is under a fifth of a second. Here it is close up.

![The A button up close, swelling into the text box](/assets/notes/button-close.webm)

And again at a quarter of the speed.

![The A button up close at a quarter of the speed](/assets/notes/button-close-slow.webm)

I don't think anyone will ever mention it, but you'll be pressing that button an awful lot, so I'd like it to feel nice.
