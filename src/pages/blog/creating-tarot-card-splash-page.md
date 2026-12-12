# Creating a Tarot Card splash page

## The container

First, we make the container. this container should span the full height and width of the page, except for
the height taken up by the header. we calculate for that and remove it using a css variable (--header-height).

From there, we generat the borders. since we are going for an art noveau effect, 2 borders will be used.
the outer border will use the new corner-shape property, progressively enhanced through the use @supports at rule.
if supported, it will scoop out the corner, and if not supported, it will look like a normal border.

Now for the second border. This element is also going to act as the 'viewport' for all of the tarot card content.
so, we are going to give it a margin to make it slightly narrower and shorter than the scooped out border. this is
to achieve the nice art noveau effect. then, since this also acts as the 'viewport' we're going to give it a `overflow: hidden` so that all overflowing content is cut off.

## The content

The content of the tarot card is next. The desired effect is a wood cutout parallax effect. there will be a foreground,
middleground, and background. and each will move with the users's pointer at different rates. this will only be done for larger screens where a user is using a pointer (note: is there a more explicit way of checking for pointer use?)

### The background

The background is going to be the sky. The sky will contain a sun and clouds. I'm also hoping to add a fun light-mode/dark-mode variant, where the sun rotates out of the sky and the moon appears.
The background will be absolutely positioned and set to the top of the container. It is going to contain a container for the sun-and-moon, as well as some absolutely positioned cloud elements.

The sun and moon container is going to be set to 200% of the container. The sun will be rendered at the top, and the moon will be placed at the bottom, using flex with `justify-content: space-between`. that way, we can apply a transform to the sun and moon container when .dark class is applied to the html that will perform a nice rotating animation, emulating the setting of the sun and rising of the moon.

A note on the svg illustrations: I generally remove the height and width attributes from my svg's so that their sizing can be controlled using classes on the svg's themselves or controlled by allowing them to fill the space of whatever container they are in. Otherwise, the svgs will render much too large.

For the other elements like the clouds, these will be added in ad-hoc and placed within the background container. some requirements we have for these clouds:

- they should only cover the sun a little bit
- they can overflow outside the viewport if needed
- they can display lower than the sun, acting as a focul wrapper for some of the middleground content

In order to accomplish the above, when using absolute positioning, push them away from the far side, not from the near side, otherwise unwanted overlap can occur. (ex: the cloud on the left side is positioned away from the right side. and the cloud on the right side is positioned away from the left side)

### The middleground

The middleground will contain the text, cta, and a focul point illustration. at the time of writing, an illustration of a soldier. For the most part this is straight forward, use an h2 for the title, a paragraph for some extra info, a button for the cta. The harder part will be positioning the soldier. We want the soldier to be fully in screen on smaller sizes, so emulate a mobile device to find the width that works best for that. in this case a width of 75% or w/3/4 in tailwind. However, this doesn't work as we scale up the width of the screen. the soldier gets much to large. so i added a max width of 15 rem to stop them from growing. then, below the soldier, i'm rendering a circle and positioning it a bit with transform to make it look like the soldier is standing on solid ground

### The foreground

## adding parallax effect

## animating between day and night

## Svg optimizations

A lot of the fun from the parallax effect comes from overlapping illustrations. however, because of how some of the illustrations were made, the overlap didn't look as it should. some were lacking a fill, which meant that even if the z-positioning was correct, the content that 'should' look covered, didn't look covered. So i needed to go in and make some updates to the svgs. not all of them were built in a way where adding a straight 'fill' to all paths solved the issue. i had to go in and find the 'outline' path and target that specifically.
