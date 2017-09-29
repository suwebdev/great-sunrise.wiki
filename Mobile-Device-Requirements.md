**Requirement Set Name:** Mobile Device Requirements

**Description:**

The following requirements outline the basic guidelines for the site rendering on mobile devices in a manner that ensure an enjoyable browsing experience for visitors.

**Requirements**

** Note:** We will be developing this site with a "mobile first" approach to ensure that the site looks and responds as well as possible regardless of device...
* Detect Mobile Device
    * Site will detect and enable appropriate breakpoints when mobile device is determined. 
* Supported Mobile Device Screen Sizes:
    * Smallest: 320X568
    * Largest: 1024X1366
    * Special Considerations:
        * Due to some sizes of screens that fall in between phone and full sized tablet, we should remain aware of special cases that will require additional thought around breakpoints, such as the iPad Mini (1024X768).
* Layout
    * For mobile, we will use a single column design to simplify navigation and access to content.
    * Elements such as text and images will be resized appropriately for screen size.
* Navigation
    * Navigation and site search will be at the top of the page to ensure easy access.
    * Navigation menu will be in a `hamburger` style, expanding and collapsing on touch.
    * A 'Back' button will only be available on pages other than the homepage. 