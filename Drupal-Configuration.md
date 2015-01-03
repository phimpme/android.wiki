# Drupal Configuration

<img width="256px" src="https://www.drupal.org/files/drupal_logo-blue.png" />

## Install Drupal

First of all, here is [The official installstion guide of Drupal](https://www.drupal.org/documentation/install) which provides a clear and detailed instruction to set up Drupal.

Here is a quick guide:

1. [Check system requirements](/requirements)
2. [Download and extract Drupal](/documentation/install/download)
3. [Create the database](/documentation/install/create-database)
4. [Create the settings.php file](/documentation/install/settings-file)
5. [Run the installation script](/documentation/install/run-script)  
Please be patient during this step, otherwise errors may occur.
6. [Set up cron](/cron)
7. [Configure clean URLs](/getting-started/clean-urls)
8. [After Installation](/documentation/install/after)

If you meet *blank pages* or *white screen of death* during installation, open update.php in a text editor and uncomment the following line:  
`ini_set('display_errors', FALSE);`  
If the problem occurs somewhere else, please refer to this documentation [Blank pages or "white screen of death" (WSOD)](https://www.drupal.org/node/158043).

## Change Permissions

`cd` to the drupal folder, then run `sudo chown -R www-data ./` and `sudo chmod -R 755 ./`
The `www-data` should be the user running the website, it could be `www` or others on your server.

## Work with Phimp.me Android app

When you generate the app, please provide the URL of your Drupal website. It should be the folder where `index.php` and `xmlrpc.php` stays.

### Upload Images

The app will upload all images to the folder specified during generation. You can see those images in the *content* of Drupal.

You need to install the **Drupapp** plugin into the Drupal website. While using the app to upload images, an account of your Drupoid site is required. Make sure those accounts have appropriate permissions.

Drupapp is part of [the GitHub repository of Drupoid](https://github.com/swentel/Drupoid). You can see the Drupapp plugin at https://github.com/swentel/Drupoid/tree/master/drupal/drupapp.

Please follow [the instructions of Drupoid](https://github.com/swentel/Drupoid/blob/master/README.md#drupal-installation) to install the plugin.

> Enable the module, give yourself the 'administer drupapp' permission and go to admin/config/media/drupapp where you need to configure settings like image field etc.

### Timeline

A number of timeline plugins are available for Drupal. One choice is [A Simple Timeline](https://www.drupal.org/project/simple_timeline). It's an open-source module licensed under GPLv2.

<table>
  <tr>
    <td><img src="https://www.drupal.org/files/styles/grid-3/public/project-images/text%20timeline.png?itok=rJ98H3J0" /></td>
    <td><img src="https://www.drupal.org/files/styles/grid-3/public/project-images/picture%20timeline.png?itok=rEReOQCK" /></td>
  </tr>
</table>

#### Usage

1. Download and enable this module.
2. Create / Edit a view.
3. In the 'Format' section, set the 'Format' as 'Simple Timeline'.
4. Also in the 'Format' section, set the 'Show' as 'Simple Timeline Item'.
5. Configure the fields that should be shown in the title and body.
6. Configure any other parameters you may need and save the view.
7. You can also use Node-view or the Panel-fields as row plugins with the simple timeline Plugin.

More details are available at [A Simple Timeline | Drupal.org](https://www.drupal.org/project/simple_timeline).

### Image Map

If users of Phimp.me Android app turn on the geographic location when uploading images, the GPS data (latitude and longitude) will be included in the EXIF data of images.

You can find a plugin which displays a map with that information automatically.

One choice is to use the plugins called *GMap*, *Views* and *Location*. You can see detailed information in [How to Display Maps using GMap, Views and Location in Drupal 7](http://webwash.net/tutorials/how-display-maps-using-gmap-views-and-location-drupal-7)

> In this tutorial, we'll use two modules to create our map: [Views](http://drupal.org/project/views) to build a block and [GMap](http://drupal.org/project/gmap) for the actual map.
> 
> The map that we'll create will be fairly basic. The block will only be visible on the article page if an address is entered in.
> 
> Below is an image of the finished product:
> 
> ![Fig 1.9](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-10-hi.jpg)
> 
> If you're looking for other mapping modules, then check out [IP Geolocation Views & Maps](https://drupal.org/project/ip_geoloc). If you know of any other modules that integrate well with Location, leave a comment below.
> 
> #### Getting Started
> 
> I'll assume that you have read [part one](http://webwash.net/node/157), and most importantly you downloaded and installed all required modules.
> 
> #### Create Block View
> 
> Let's jump right in and create a block view for our map.
> 
> 1. Go to Structure, Views and click on "Add new view".
> 
> 2. Fill in the "Add new view" form with the values defined in Table 1.0.
> 
> _Table 1-0. Create a new view_
> 
> <table>
> <thead>
> <tr>
>   <th>Option</th>
>   <th>Value</th>
> </tr>
> </thead>
> <tbody>
> <tr>
>   <td>View name</td>
>   <td>Article map</td>
> </tr>
> <tr>
>   <td>Machine name</td>
>   <td>article_map</td>
> </tr>
> <tr>
>   <td>Show</td>
>   <td>Content (default)</td>
> </tr>
> <tr>
>   <td>Of Type</td>
>   <td>All (default)</td>
> </tr>
> <tr>
>   <td>Create a page</td>
>   <td>Unchecked</td>
> </tr>
> <tr>
>   <td>Create a block</td>
>   <td>Checked</td>
> </tr>
> <tr>
>   <td>Display format</td>
>   <td>GMap</td>
> </tr>
> </tbody>
> </table>
> 
> ![Fig 1.0](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-0-hi.jpg)
> 
> 3. Click on Settings next to GMap in the Format area to configure the map.
> 
> ![Fig 1.2](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-2-hi.jpg)
> 
> 4. Make sure that the "Data Source" is set to "Location.module". Also, you can change what the marker looks like by selecting a different one from the "Marker / fallback marker to use" drop-down list.
> 
> ![Fig 1.1](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-1-hi.jpg)
> 
> Once everything has been configured click on Apply.
> 
> #### Add Contextual Filter
> 
> The next important piece to the puzzle is a contextual filter. We'll add a filter so that the view only displays the address of the article that is being viewed.
> 
> 1. Click on the Advanced link on the right, and then click on the Add button next to "Contextual filters".
> 
> ![Fig 1.3](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-3-hi.jpg)
> 
> 2. Search for "nid", select "Content: Nid" and click on Apply.
> 
> ![Fig 1.4](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-4-hi.jpg)
> 
> 3. We need to configure the contextual filter to use the content ID in the url.
> 
> This can easily be achieved by choosing the "Provide default value" radio button and then select "Content ID from URL"  from the Type drop-down list.
> 
> ![Fig 1.5](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-5-hi.jpg)
> 
> At this point, we have a working view. Now all we need to do is add the view to a region and test it to make sure it works.
> 
> Save the view and then go to Structure, Blocks and assign the "View: Article map" block to a region.
> 
> ![Fig 1.6](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-6-hi.jpg)
> 
> Now head over to an article that has an address. You should see a map in the specified region.
> 
> ![Fig 1.7](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-7-hi.jpg)
> 
> #### How to Configure the Map
> 
> As you can see, the map works, but I had to zoom all the way out to see the marker. Let's now configure the map so that it centers on the marker and sets an appropriate zoom level.
> 
> 1. Go back to the edit page for the view and click on Settings next to GMap.
> 
> 2. You can configure the map's width, height and zoom-level by defining a macro.
> 
> For this tutorial, copy and paste the macro below into the macro text-area.
> 
> `[gmap zoom=10 |width=100% |height=200px]`
> 
> ![Fig 1.9](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-8-hi.jpg)
> 
> > If you need help with defining macros then look at the "GMap Macro Builder" sub-module.
> 
> 3. Scroll further down on the settings page and check the "Center on node argument" checkbox. This will make sure that the map centers on the marker.
> 
> ![Fig 1.9](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-9-hi.jpg)
> 
> Save the settings options and the view. Now if you go back to the article page you should see a more usable map, centered and zoomed in at the right level.
> 
> ![Fig 1.10](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-10-hi.jpg)
> 
> #### How to Display Multiple Markers on a Map
> 
> Adding multiple Markers to a map is pretty easy. Just configure Location to allow you to store more than one address.
> 
> In [part one](http://webwash.net/node/157), we used the "Location CCK" module, so all you have to do is change the field's "Number of values" to unlimited.
> 
> ![Fig 1.11](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-11-hi.jpg)
> 
> This will then allow you to add multiple addresses.
> 
> I also recommend that you change the zoom value in the macro so you can see both markers.
> 
> Here is the updated macro code:
> 
> `[gmap zoom=8 |width=100% |height=200px]`
> 
> Here's what the map looks like with multiple markers:
> 
> ![Fig 1.12](https://s3.amazonaws.com/ww-static/images/article-158/location-module-part-2-fig1-12-hi.jpg)
> 
> That's it for our two part series on Location and GMap. As you have seen, both modules work brilliantly together. With relatively little work: you can store addresses and create pretty decent maps in fairly little time.