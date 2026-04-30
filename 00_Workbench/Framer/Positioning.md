---
tags:
aliases: c4b60222-e9a5-45dc-b12d-cda5abf79f33
created: 2025-08-01 03:21:56
modified: 2026-02-15 19:28:42
visit-later: true
parent:
updated: 2025-11-25T01:18
---
## Type of Positioning
- **Absolute**: Freely position in relationship to their parents frame
	- Floating. Disregard other sibling layers. 
	- Setting a layer inside a stack from **relative** to **absolute** effectively removes it from the flow of the stack stack
- **Relative**: Position is determined by the flow of content  in a stack or grid 
- **Fixed**: Position of a layer is fixed relative to the view port
- **Stick**: A layer switches from relative to fixed when it hits the top a view port then back to relative when it hits the bottom of its parents frame
- **Pinning**: Means to maintain a fixed amount of space, whereas unpinned means we don't care if that spaces changes. if we pin 20px right and left this forces the frame to be resized with the parent frame maintaining the pin size.
	- **Child Layer**: Don't have to resize and reposition in a single step.
[video](https://www.framer.com/academy/lessons/framer-fundamentals-absolute-positioning)
## Stacks
- Simply adding **Layout** to a frame converts it to a stack
- Stacks are used to arrange elements in a  vertical column or a horizontal where you want elements to flow in a single direction.
- Automatically handles spacing so its equal and consistent. Automatically fits the content. 
- Allows the the size of child layers to be in charge
- Direction is the axis of the stack
- Layout -> distribution determine horizontal child distribution 
	- Space around doubles space between size-by-size elements
	- Gap feature to control gaps manually
- Layout -> Align: Vertical Dsitrbution
- Padding spcae around the inside of the stack.
- Padding + fit content for better customisation
- Wrap: No more horizontal room, move to next row.
- Apply layout to the entire breakpoin frame to make it easier to move around sections of th epage
- Stacks unlock: 
	- Fill
	- Fit
- Stack can be set to fit content to snug themselves around their child elements
## Fill and Fit content
- Relative positioned layers are aware of their siblings
- Generally height of stack to fit since unlimited space vertically
- Width to fill to keep things flexible for viewport sizing
- Fit and fill directly conflict with one another
	- If parent is set to fit content ** there needs to be a child layer  with an explicit size to support
	- if a child is set to fill the parent needs an explicit size to support 
	- ! Someone has to be in charge.

## Grids
- Good for bento layouts
- Fill the layer fill the entire width for the container it occupies. Where as if its fixed or relative its sized differs from the container and we can choose its alignment position.  
- Can also nesst absolute layers if there is an need for an absolute layer

## Fixed and sticky positioning
Each has unique behaviour. Fixed and Sticky positioning are two essential modes for controlling how elements move (or don’t move) as a visitor scrolls through your pages — but each has its own unique behaviour. In this lesson, we’ll explore how and why to use each — to keep important elements in view exactly when and where they’re needed.

[video](https://www.framer.com/academy/lessons/framer-fundamentals-fixed-and-sticky-positioning)

### Fixed 
Stays on the same spot on the screen no matter how far the user scrolls. Think about a nav bar that never leaves the screen. or a floating action button that stays on the bottom right corner. Anchors itself to the view port rather than a frame on the page.

### Stick
A layer stick on top of the view port and stay there temporarily until the bottom of its parents frame  scoops it up and make sit continue scrolling again. 


> [!NOTE] Title
> Overflow set to visible for all parents or sticky just won't work. Or the upper most parent.

## Sizing
[video](https://www.framer.com/academy/lessons/framer-fundamentals-fixed-and-relative-sizing)

> Creating layouts that look and behave the way we want them to largely comes down to choosing the right sizing mode for each element.

As you know, we have several to choose from — and each has a unique purpose, depending on how static or flexible we want things to be.
Earlier in this chapter, we unpacked “Fill” and “Fit Content” sizing — but there’s also a time and place to use “Fixed”, “Relative”, and “Viewport” sizing.
Whether we want our elements to remain at a specific size, scale with our layout, or even respond to a viewer’s screen size, we’ve got options to get the job done.
So let’s dive a bit deeper into how these next three sizing methods work and when to use each one.
### Fixed sizing
Doesn't change size with parents. Especially good for icons or avatars and locking aspect ratio of media elements before changing it to anther sizing category. Lock Icon where sizing is.

### Relative sizing
sizing in relationship to the parent. A specific proportion or percentage. Ignore parents and doesn't care about available space. 
Can go about 100% if we want elements to be larger than their parents. Good decorative purposes. This is what makes it different fill sizing. 
- Relative sizing works with any position time including absolute and fixed.
- Ignores sibling layers and doesn't care about available space
- goes above 100%
	- Decorative elements in background or foreground that we can flex in size

### Viewport sizing
Viewport is essentially the screen sizing or the viewing size for a specific device and the measure is vh => viewport height (100 mean 100%)

**Rule of thumb:**
If dimension is flexible then mix / max woul dbe fixed but if a dimension is fizxed then min / man would flexible (%)

## Trick for textbox
### To limit the number of lines a text should be
a job for max height (fixed) : number of lines x text size x lineheight = max height

## mask effect
mask + rotate 