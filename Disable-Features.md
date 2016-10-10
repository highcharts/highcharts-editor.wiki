Editor features can be turned off by passing various options into the `highed.Editor` constructors. `highed.SimpleEditor` has a fixed feature set.

*Example*

    highed.Editor(document.body, {
        features: 'import export customize'
    });

The above example will effectively disable the welcome screen and the template selector.

The available features for the editor are:
  * `import` - the import UI
  * `export` - the export UI
  * `customize` - the chart customizer
  * `welcome` - the welcome screen
  * `templates` - the template picker

By default, they're all enabled.

