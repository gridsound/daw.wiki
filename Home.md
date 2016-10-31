# Welcome to the __*GridSound*__ 's wiki!

<img align="right" src="https://avatars2.githubusercontent.com/u/18252268" width="250"/>
### :information_source: What is *GridSound* ?

__*GridSound*__ is a free open source HTML5 **Digital Audio Workstation** (DAW) based on the new fresh **Web Audio** technology. Drag and drop your *samples*, mix them and create a *composition* directly in your **modern browser** at [**gridsound.com**](http://gridsound.com)!

This project is currently in an active rush development and it's sadly possible to find severals known or unknown bugs and a lot of features are still missing.

### :computer: The technologies used
GridSound uses many new HTML5 technologies, the main one is the [**Web Audio API**](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) *who provides a powerful and versatile system for controlling audio on the Web*. We chose to extract all the **reusable** Web Audio code into a standalone library: [**_webaudio-library_**](https://github.com/GridSound/webaudio-library).  
The intial audio sample files have to be dropped into the app and after into the *samplegrid* for these actions we use the [**Drag and drop API**](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API), and for opening and read the files we use the [**File API**](https://developer.mozilla.org/en-US/docs/Web/API/File).  

All the project is written in **pure vanilla** [**JavaScript**](https://developer.mozilla.org/en-US/docs/Web/JavaScript) files compressed and minified into one by using [**_UglifyJS_**](https://github.com/mishoo/UglifyJS2). We dispatch DOM change by hand without *jQuery* to let every modern optimisations possible and because we are focusing only the modern browsers compatible Web Audio. All the code base is obviously not limited by any heavy framework like *Angular*, *React*, or whatever to keep a really fast application to download and to maintain a low CPU usage.

### :art: User Interface
We write our design with a modern [**CSS3**](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS3) without any browser prefixes (eg : `-webkit`, `-moz`) and by using properties like `transition` and `display: flex`, the CSS is organised into different files using [_**Sass**_](http://sass-lang.com/) (*SCSS*).  
The **HTML** part is separated into different templates, for that we use [_**Handlebars**_](http://handlebarsjs.com/). This to avoid any `innerHTML =` or `createElement()` in the UI code.
We use [**`<canvas>`**](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas) to draw a live audio analyser of the master output, and all the audio waveform are drawn with [**SVG**](https://developer.mozilla.org/en-US/docs/Web/SVG).
