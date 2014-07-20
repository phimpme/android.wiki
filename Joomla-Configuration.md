# Joomla Configuration
## Install Joomla


## Change permissions

`cd` to the joomla folder, then run `sudo chown -R www-data ./` and `sudo chmod -R 755 ./`
The `www-data` should be the user running the website, it could be `www` or others on your server.

## Work with Phimp.me Android app

When you generate the app, please provide the URL of your Joomla website. It should be the folder where `index.php` stays.

### Upload images

The app will upload all images to the folder specified during generation. You can see those images in the Media Manager of Joomla.

You need to install the "Joooid" plugin into the Joomla website. While using the app to upload images, an account of your Joomla site is required. Make sure those accounts have appropriate permissions.

### Timeline

Timelines are provided by Joomla plugins, you can search for them in the back-stage management of Joomla.
1. Log in to the back-stage management (the `administrator` folder)
2. Enter menu "Extensions" -> "Extension Manager", then you will see the "Install from Web" tab
3. Use keywords like "timeline" to search for plugins

> TODO: To be continued

### Image Map

If users of Phimp.me Android app turn on the geographic location when uploading images, the GPS data (latitude and longitude) will be included in the EXIF data of images.

You can either find a plugin which displays a map with that information automatically. Another way is to install "Google Maps by Reumer" and turn on the function of adding short code for this plugin during generation. If so the app will post an article containing an image and the associated map.
