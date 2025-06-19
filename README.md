## Clone the repo

```sh
git clone "repo-url"
cd rpi-web-kiosk
```

### kiosk_homepage_url

set the kiosk_homepage_url in 
`custom-rpi-image/ext_dir/custom-rpi-image.options`

### device type

Set Device Type in: 
`custom-rpi-image/ext_dir/config/custom-rpi-image.cfg` 

```
[device]
class=pi4
```

## Build the img

```sh
./build.sh
```

## Write the img to an SD card or USB stick

Use the Raspberry Pi Imager tool to install the img file located in custom-rpi-image/deploy
on an SD card or USB stick