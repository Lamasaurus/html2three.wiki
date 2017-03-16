# HTML2VR
### Functions
* `init()` : Initiates HTML2VR by setting everything up.
* `add()` : Add a DOM element to the VR canvas on a certain position. Can be used like this:

        HTML2VR.add("#element1", {azimuth: 120, elevation: 50});
        HTML2VR.add("#element2",  {azimuth: 180});

* `setStylesheet()` : Sets a certain stylesheet to use in VR.

        HTML2VR.setStylesheet("#custome_VR_stylesheet");

* `setBackground()` : Sets a spherical background image that, by default, turns round. The boolean sets if the background image is symmetric.

        HTML2VR.setBackground("background.jpg");
        HTML2VR.setBackground("background.jpg", true);

* `startVR()` : Starts VR mode if the browser is VR-capable.
* `stopVR()` : Stops VR mode.
* `toggleVR()` : Toggles VR.
* `inVR` : Returns true if in VR.
* `seatedExperience` : Will enable Turn Assist and turn the view 180°, when enabled like so:

        HTML2VR.seatedExperience = true;

* `setVrOnlyStylesheet()`: Set a stylesheet that will only be used when in VR-mode on the non-VR page, so don't expect to see a difference in VR-mode. This is handy if you want to hide elements from the non-VR page. You pass the id of the surrounding style tag. You could use it like this:

    ```html
    <style>
        .vrOnly{
            visibility: hidden;
            position: absolute;
            top:0;
            z-index: -1;
        } 
    </style>
        
    <style id="onlyInVR">
        .vrOnly{
            position: static;
        }
    </style>
    
    <!-- Web content and stuff -->
    
    <script>
        HTML2VR.init();
        HTML2VR.setNonVrStylesheetForVr("onlyInVR");
    </scrpit>
    ```

    This way the elements with the `onlyInVR` class will take no place in the original non-VR page, but will be clickable in VR. The HTMLVR object will automatically toggle the vrOnlyStylesheet stylesheet on and off.

* `setAnimationFrameRate()`: Set the frame rate for animations in VR. This is 15 by default.

# CSS
html2three uses a separate stylesheet when in VR. This separate sheet should be set in the HTML2VR library like this:

    HTMLVR.init();
    HTMLVR.setStylesheet("#custome_VR_stylesheet");

The non-VR part of the page could also use this stylesheet in its styling.

### Example:
    <style>
        /* This sheet only gets used by the non-VR page. */
    </style>
        
    <style id="custome_VR_stylesheet">
        /* This sheet gets used by the non-VR page 
           and by the VR side of it if passet to HTMLVR */
    </style>

Every element you want to use and click on should have a size and must not be behind any other element. So don't use "display: none" because all objects should take up space to be clickable in VR. Use something like this instead:

    .vrOnly {
        visibility: hidden;
    }

This will stretch the page with empty space, so see `setVrOnlyStylesheet()` for a better approach.

Tag names should be in lower case, so use `h1` instead of `H1` to identify a h1 header.

Id selectors can't be rendered in Firefox, so try to use unique class names in stead of an unique id.

You can set "debugTextures" in DebugOverlay.js to debug.