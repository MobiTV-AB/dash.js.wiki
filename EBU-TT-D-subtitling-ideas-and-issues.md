We are looking into helping out with integrating the EBU-TT-D implementation ebu/dash.js into Dash-Industry-Forum/dash.js

Issues

1. CustomCaptions playlist is only adding elements. Never removing any
2. The onCaption method is called by 'timeupdate' which is only called every 200ms


Ideas:

1. Use Cues for timing (with a callback function)