# Building from Source

The lore lives in `source/` as one file per character, place or topic. Everything else is built from it.

```
python tools/build_data.py                 turn source/ into data/
python tools/build_bundles.py --tier all   make the SillyTavern cards and lorebooks
python tools/validate.py                   check everything
python tools/build_release.py              build the .exe and release zip (needs: pip install pyinstaller)
```

## Making a release

1. Change `APP_VERSION` in `tools/importer_app.py`, for example to `1.1.0`.
2. Run `python tools/build_release.py`.
3. On GitHub, create a release tagged `v1.1.0` and attach the zip from `bundles/`.

Everyone using the app is told about the new version the next time they open it.
