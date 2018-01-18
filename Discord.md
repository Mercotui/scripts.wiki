Discord actually works really well,
except they always seem to miss some dependencies:

It didn't depends on `libXss`, the X screensaver, provided by `libXScrnSaver`.

If the application runs, but shows a blank screen, it might need `libcxx` to be installed.