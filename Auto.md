## This optimizer will do two things:

- automatically encode PNG's to JPEG's, if the source PNG doesn't contain any transparent pixels (otherwise retains original format)
- optimize both PNG's and JPEG's using [imgmin](https://github.com/rflynn/imgmin)

## Warning

This plugin may be very slow / resource intensive. It's very strongly recommended that you test the load difference before rolling out into production. You have been warned.

## Requirements
- imgmin + it's requirements

** It's strongly recommended that you install pngquant2 (requirement for imgmin) and do not use Ubuntu/Debians pngquant package ... it's old and has been updated massively. See the `.travis.yml` for build inspiration **

## Enable and Config
- Install thumbor-plugins in a working install of thumbor. `pip install thumbor-plugins`
- Add `auto` to thumbor optimizers
```
OPTIMIZERS = [
    'thumbor_plugins.optimizers.auto'
]
```
- specify the imgming path as `IMGMIN_PATH` in [config](https://github.com/thumbor/thumbor/blob/master/thumbor/thumbor.conf)

## Usage
Use the format filter, like so:
`http://localhost:8888/unsafe/filters:format(auto)/http://someremotedomain.com/animage.png`

## Issues, feedback and help
Submit an issue to this repo. You can also ping [@okor](https://github.com/okor) who created this plugin and may be responsible for any pain you are feeling : )