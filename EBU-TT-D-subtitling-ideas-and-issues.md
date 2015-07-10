We are looking into helping out with integrating the EBU-TT-D implementation ebu/dash.js into Dash-Industry-Forum/dash.js

Issues

1. CustomCaptions playlist is only adding elements. Never removing any
2. The onCaption method is called by 'timeupdate' which is only called every 200ms
3. Text size does not scale with video window size
4. A default video resolution is assumed


Ideas:

1. Use Cues for timing (with a callback function)
2. Check video window size at rendering time and change font sizes
3. Listen for callbacks for changes to video window size and re-render if needed.