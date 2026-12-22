---
title: A very small button
date: 2026-12-22
# When you have the clip: add button.webm and button-still.png to site/assets/notes/, then uncomment this.
# preview: /assets/notes/button.webm
wip: true
layout: layouts/post.njk
---

I recently spent a day on a button that is ten pixels wide.

The game didn't have a good way of telling you when you could interact with something. So now, when you stop in front of something that has something to say, a little A button pops up in the bottom corner of the screen. Simple enough.

Then it needed to look pressed when you press it. Then it needed to shrink away before the text box turned up. Then the text box just appearing looked a bit rude next to it, so that had to slide in from the bottom.

By the evening I had two nice little animations playing one after the other, which is one more than you want to sit through every time you look at a bin. So I made them the same animation. The button *is* the text box now. You press A and it shoots out across the screen, then swells upwards into the full panel. They're both the same blue, and it starts out exactly the shape of the button, so your eye joins the dots.

<!-- Clip goes here. Walk up to something, wait for the button, press A, let the box open. About 5 seconds, no sound. Then uncomment:
![The A button growing into a text box](/assets/notes/button.webm)
-->

The whole thing takes 11 frames, which is under a fifth of a second.

Then I spent some of the next day deciding how long the button should stay hidden after you've finished reading. It was two thirds of a second. Now it's one second.

I don't think anyone will ever mention it, but you'll be pressing that button an awful lot, so I'd like it to feel nice.
