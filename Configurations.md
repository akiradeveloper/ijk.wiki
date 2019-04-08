### Editor configuration

Make .ijk.toml in the project directory and you can override the default behavior by writing like this. The default configuration is put in default.toml in the ijk source tree.

```toml
[lang.ruby] // lang.${lang}
extensions = ["rb", "erb"]
filenames = ["Rakefile"]
indent = 2 // 0: Tab
```

### Use your own snippets

VSCode-style snippet is supported. Make `.ijk/snippets/` under your home directory and put ${lang}.json there. (e.g. ruby.json)