The advanced editor allows for editing every property in the Highcharts API. When enabled, it appears in a separate tab --- ADVANCED --- in the customize wizard step.

Only the simple property editor is included in baked sources. This is because the required meta data to enable the advanced editor is large enough to be inconvenient in most cases (adds around 700kb to the minified sources).

To build the required meta data from the current API:
    
    node tools/bake.advanced.js

This will pull in the latest API dump from api.highcharts.com, and transform it to editor-compatible meta data and put it in the source tree. Run `gulp with-advanced` afterwards to bake a minified version of the advanced editor. This will create `dist/highcharts-editor.advanced.min.js`, which can be included in your project to enable the advanced editing capabilities. 

Alternatively, you can download the latest pre-built advanced file [here](https://github.com/highcharts/highcharts-editor/releases).