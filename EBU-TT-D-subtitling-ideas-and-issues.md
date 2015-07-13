We are looking into helping out with integrating the EBU-TT-D implementation ebu/dash.js into Dash-Industry-Forum/dash.js

Issues

1. CustomCaptions playlist is only adding elements. Never removing any
2. The onCaption method is called by 'timeupdate' which is only called every 200ms
3. A default video resolution is assumed in calculation of cellUnit
4. Text size does not scale with video window size.
5. Multiple regions are not supported. Right now it even crashes, since an array will be received in the parser
6. The xml2json_henriko parser used is LGPL. Need to change to another one.
7. Rendering region is not tied to video window
8. ebu/dash.js is far behind dash-if/dash.js

Ideas:

1. Use Cues for timing (avoids extra timer loop. Should work more closely to VTT).
2. Check video window size at rendering time and change font sizes
3. Listen for callbacks for changes to video window size and re-render if needed. Use window resize (http://codepen.io/jondlm/pen/doijJ)
4. Replace xml2json_henriko with xml2json