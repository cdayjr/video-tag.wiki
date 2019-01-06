Here's how to get the video tag bbcode working on Jcink Forum Hosting

# Prerequisites

Make sure [custom BBCodes](https://jcink.com/main/wiki/jfb-acp-custom_bbcodes) are enabled. This is a requirement as this is a custom bbcode script.

Add the following CSS and JavaScript to your board wrappers in the `<head>` tag.
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/video-tag@beta/dist/video-tag.css" />
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/video-tag@beta/dist/video-tag.js"></script>
```
Eventually the `@beta` tag will be swapped for `@stable` or something similar.

You can style the tag a bit as well. I recommend adding the following CSS to your stylesheets to start:
```css
.video-tag {
  margin: 1em 1em 1em 0;
  max-width: 100%;
}
```
You can also style the fallback link as well with the `video-tag-fallback` class.

By default the video should go the width of a post in a 16:9 aspect ratio.

# BBCodes

The main BBCode is a 1-param code where users can just paste in an URL. It only accepts URLs- don't paste just a video ID in the code.

## Main Code

Create a new 1 param code called `video` (you can call it whatever you want, but video probably makes the most sense)

```html
<div class="video-tag" data-source="(PARAM1)"><a class="video-tag-fallback" href="(PARAM1)">(PARAM1)</a></div>
```

Here's an example of the bbcode in a post:

```bbcode
[video]https://www.youtube.com/watch?v=g4Hbz2jLxvQ[/video]
```

## 2-param version

You can enable a two-param version where the user inputs what kind of video they want to use (youtube, twitch, and vimeo are the only ones supported right now). This allows a user to enter just a video ID and not a full URL if they wish. Full URLs will still work as well. The disadvantage to this is the fallback link will not work if it's not a link- so you may want to change the fallback HTML to suit your needs.

Here's the two param version- you can also call it `video`:

```html
<div class="video-tag" data-source="(PARAM2)" data-provider="(PARAM1)"><a class="video-tag-fallback" href="(PARAM2)">(PARAM2)</a></div>
```

And here's an example with a URL:
```bbcode
[video=youtube]https://www.youtube.com/watch?v=g4Hbz2jLxvQ[/video]
```
and one with just a video ID:
```bbcode
[video=youtube]g4Hbz2jLxvQ[/video]
```

## Individual service codes

For those looking to replace the `youtube` tag with a drop-in solution, creating tags with the `data-provider` attribute filled in will work for creating service-specific tags. Each of these will be 1-parameter tags. This works identical to the two-param version, it just has a parameter pre-filled; so Much like the 2-param version of the code, the disadvantage to this is the fallback link will not work if it's not a link- so you may want to change the fallback HTML to suit your needs.


Here's an example for YouTube:

```html
<div class="video-tag" data-source="(PARAM1)" data-provider="YouTube"><a class="video-tag-fallback" href="(PARAM1)">(PARAM1)</a></div>
```

And here's a usage example with a URL:
```bbcode
[youtube]https://www.youtube.com/watch?v=g4Hbz2jLxvQ[/youtube]
```
and one with just a video ID (like the example bbcode in Jcink's custom BBCode documentation):
```bbcode
[youtube]g4Hbz2jLxvQ[/youtube]
```

# Notes

- This won't work in mobile mode because it requires JavaScript. However, if you install the bbcode as instructed you should at least get a link- for the main 1-param bbcode anyway.