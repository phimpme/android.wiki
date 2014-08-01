# WordPress Configuration

<img width="300px" src="https://s.w.org/about/images/logos/wordpress-logo-hoz-rgb.png" />

## Install WordPress

Here's the quick version of the instructions. For more details, please visit [Detailed Instructions](http://codex.wordpress.org/Installing_WordPress#Detailed_Instructions)

1. Download and unzip the WordPress package from http://wordpress.org/.
2. Create a database for WordPress on your web server, as well as a MySQL user who has all privileges for accessing and modifying it.
3. Upload the WordPress files to the desired location on your web server.
4. Change permissions (see next section).
5. Run the WordPress installation script by accessing the URL in a web browser. This should be the URL where you uploaded the WordPress files. Follow the installation steps to configure your website.

## Change Permissions

`cd` to the wordpress folder, then run `sudo chown -R www-data ./` and `sudo chmod -R 755 ./`
The `www-data` should be the user running the website, it could be `www` or others on your server.

## Work with Phimp.me Android app

When you generate the app, please provide the URL of your WordPress website. It should be the folder where `index.php` and `xmlrpc.php` stays.

### Upload Images

Our app uses XMLRPC to upload images, so no plugins are required to install on the WordPress site. However, users of the app need an account of your website to upload images. Make sure those accounts have appropriate permissions.

### Timeline

To enable timelines, you need to install a plugin in WordPress. Take "Timeline Pro" as an example, to install the plugin, first log in to the back-stage of WordPress (the `wp-admin` folder), then go to Plugins -> Add New, search for "Timeline Pro" and click "Install Now". After that you will see "Timeline Pro" on the left menu of the webpage. Click "Add New Timeline Pro" and change the settings to meet your requirement. At the bottom of the page there is a "Short Codes" like `[timeline_pro  id="244" ]` Insert it to the posts or pages where you want to see the timeline.

> TODO: Screenshots

### Image Map

If users of Phimp.me Android app turn on the geographic location when uploading images, the GPS data (latitude and longitude) will be included in the EXIF data of images.

There are many plugins of WordPress which can show a map of images through the GPS data inside the EXIF of images. You can use keywords "exif map" or "image map" to search for those plugins.

You can also choose to install "Google Map Shortcode" and turn on the function of adding short code for this plugin during generation. If so the app will create a post containing an image and the associated map.
