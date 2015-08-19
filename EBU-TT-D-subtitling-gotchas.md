The following things need to be considered when using the HTML-rendered EBU-TT-D subtitling in dash.js.

1. Chrome shows an narrow black vertical line for empty subtitles. It can be removed by setting ::cue background to transparent. We would like to do this on the video element, but the video element need to have an id for us to do that. If there is no id, we do this on all the video tags in the page.
2. The div for rendering subtitles must currently have the id "caption-container". It should instead be changed to a div that is injected. Where should we put the API for it?
3. The caption-container needs certain CSS. The z-index and top/left properties are for rendering on top of the video in full-screen. To do that, the div must also be after the <video> element in the HTML document.
