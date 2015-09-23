## Functionality
Once installed, this optimizer will be automatically run on any PNG requested from Thumbor. No extra url parameters needed.

## Requirements
- pngquant: https://pngquant.org/
- For OSx: `brew install pngquant`
- For Linux: See the [.travis.yml file](https://github.com/thumbor/thumbor-plugins/blob/master/.travis.yml) for help, the travis file was tested on Ubuntu 12.04

## Enable and Config
- install the plugins: `cd <thumbor path> && pip install -I https://github.com/thumbor/thumbor-plugins/archive/master.zip`
- add `thumbor_plugins.optimizers.pngquant` to the `OPTIMIZERS` array in the thumbor config
- specify the pngquant path as `PNGQUANT_PATH` in [config](https://github.com/thumbor/thumbor/blob/master/thumbor/thumbor.conf)
- optionally, tune `PNGQUANT_QUALITY` in [config](https://github.com/thumbor/thumbor/blob/master/thumbor/thumbor.conf) ([0..100]-[0..100])
- optionally, tune `PNGQUANT_SPEED` in [config](https://github.com/thumbor/thumbor/blob/master/thumbor/thumbor.conf) (1-11)

## Returning Pngquant optimized images from thumbor
Once installed, this optimizer will be automatically run on any PNG requested from Thumbor. No extra url parameters needed.

## Issues, feedback and help
Submit an issue to this repo. You can also ping [@okor](https://github.com/okor) who created this plugin and may be responsible for any pain you are feeling : )

## Production implementation
As of today, nobody is known to be using this plugin in production. However, Vox Media plans to roll this out soon. But it's not battle tested, you have been warned. Also, as with all optimizers/encoders that use a fixed quality value, mileage with vary for each image. So you will probably want to run some tests of your own.
