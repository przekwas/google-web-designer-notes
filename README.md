# Notes

## General

Banner
Environment

-   Display & Video 360
    -   ad for double clicking
-   Google Ad
    -   obvious lol
-   Non-Google Ad
    -   good for anything generic or personal website

AMPHTML Banner

-   Accelerated Mobile Pages
-   AMP specific websites
-   Just specifically restricts components/elements to AMP specs for reliability, speed, security, cross-platform, and etc.

Expandable Ad

-   literally as it sounds, they can expand for extra details

### Interstitial Ad

-   appear in the middle of long form content with option to close as they appear

## Interface

Design and Code Views
Preview loads our ad into browsers for testing
Publish, test in locally regularly

Left Side Bar is the Toolbar

-   create and manipulate elements on the banner
-   Pen Tool
    -   creates SVG shapes
-   Mask Tool
    -   think image in "background" and a mask layer can shift over it
        -   think James Bond gun intro almost but Bond is in the "background" as a static pic and the barrel of the gun is the mask you're moving e.g. a circle mask

Top Bar is the Tool Options Bar

Bottom Bar is the Timeline

-   edit animations
-   keyframes and etc

Right Bar is the Panel Section

-   color, properties, text, components, css, and etc.

If we import an asset like an image:

-   go to color -> SWATCHES
    -   extract will give you the set of colors from the image for quickly styling to a color theme

## Components

Pre-built modules or functionalities in GWD that lets us add unique cool features to our ads quickly. We can code them by hand, but that takes time.

#### Galleries

-   present multiple images in different ways
-   **360 degree Gallery**
    -   as the name describes
    -   he noted to do shift+drag when doing transform on elements - prolly to maintain a ratio
    -   keep "Wrap" property selected
        -   keeps first and last image aligned e.g. a 360 constant rotation, otherwise you get to the end and have to rotate back to the beginning instead of it wrapping over itself
    -   Autoplay means the 360 effect just starts unprompted
    -   adjust size of gallery e.g. if image and gallery sizes are different
        -   change size of gallery to size of image if you can
-   **Swipeable Gallery**
    -   pretty obvious options to manipulate
    -   Exit URL property
        -   url1,url2,url3 comma separated list for each custom url for each image in a swipe gallery
            -   e.g. multiple different products with their own unique url/id
    -   can include videos in the swipe gallery as well - BUT YOU CANNOT INCLUDE VIDEOS CURRENTLY IN GOOGLE SWIPE ADS
        -   can select an option to pause media when leaving frame
-   **Carousel Gallery**
    -   gives 3d effect but is similar to a swipe gallery
    -   neighbor rotation option lets adds rotation to the next/prev media as it carousels in
-   **Gallery Navigation**
    -   flexibility to add the nav buttons on a gallery separately from the built-in options from the other components
        -   e.g. text under the photos kept but the nav buttons anchored to the bottom
-   **Parallax**
    -   Build creatives for Display & Video 360 in an immersive display format designed for mobile web. Layer images to create the illusion of depth as viewers scroll the page.
-   **HTML UI components**
    -   Add and configure common UI elements like buttons, text fields, dropdowns, and checkboxes.

### Interaction

This is where you can swap the environment to general banner ad to get the extra options

-   Add to Calendar
    -   self-explanitory
-   Image Button
    -   easy way to do a mouseover and onclick events to a clickable element e.g. an image

Events and Actions

Gesture Component

Tap Area Component

-   adds custom url's in generic ads
-   Google Ads isn't supported, because it only allows references to end destination url's mentioned in the ad itself

Image Effect Component

-   wave
    -   use mask and 2nd static image e.g. sky and waves
-   breathe
-   reveal
    -   for like a fake scratcher ticket add
    -   needs a before and after image

Sprite Sheet Component

Star Rating Component

Media Component

-   **Google Ads do not support these**
-   Video/Audio/YouTube Components

Easing Types

-   linear
    -   steady constant speed
-   ease
    -   medium speed and speed up at end
-   ease-in
    -   start slow finish quick
-   ease-out
    -   start quick finish slow
-   ease-in-out
    -   start and end slow but quick in the middle
-   step-end
-   step-start
-   custom
    -   cubic-bezier

Motion Paths

-   animate something on a curved path
-   can do via step-by-step with Keyframes but that's massively tedious
-   add tangent control points to keep customizing the curve further as needed
-   double click a tangent point to make it a sharp corner rather than smoothed
-   orient to path option makes the asset rotate itself to fit and adjust in curved path

### AMPHTML Ads

No expandable creatives. Nor are bindings. Nor are custom JS functions. Lots of components aren't, either.

### Publish an Ad

Preferred is Locally

-   ad saved on my sdd
-   save file saves a zip for you

Studio is Double Click Studio

Display Video and 360

### Dynamic Advertising

Spreadsheet/file that links to product images, prices, descriptions, or content

It'll be static and dynamic parts

-   like a logo or something
-   the product, image, price, tag, description, can be read from a sheet or Google ads info
-   the link can also be an "exit to item"

Place placeholder texts and image until you get your bindings

Dynamic Bindings **require** an ID on the element

-   Head to Dynamic panel
-   Element ID
    -   element affected by dynamic data
-   Attribute
    -   element attr that is modified by the data e.g. font or bg color or src
-   Data Schema Object
    -   part that has the actual data