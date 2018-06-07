Server resizing images refers to altering the physical dimensions of an image on the server and responding to the client with the different sized image. This is usually done by including the desired dimensions of an image directly inside the request URL of the image. Once the server receives the request for the image, its able to resize the image according to the provided dimension in the URL. More info at [Image server from Wikipedia](http://en.wikipedia.org/wiki/Image_server).

There is no standard format to do this or any standard code that works across all servers. However, resizing images on the server is nothing new, most (if not all) server-side languages have the ability to take an image and dynamically resize it. Depending on which platform used, such as php, java, .net, python, ruby, etc., each one has their own way to complete the task, but the overall concept is the same. 

_**Below is just a small sample of resources for dynamic image resizing. Please feel free to contribute any other links which may be useful to others:**_

* **C**
    * [libvips](https://github.com/jcupitt/libvips)

* **Java**
    * [Google App Engine (Java): Images API](https://developers.google.com/appengine/docs/java/images/overview)
    * [Java image resizer servlet](http://greatwebguy.com/programming/java/java-image-resizer-servlet/)
    * [imgscalr](https://github.com/thebuzzmedia/imgscalr)

* **.Net**
    * [Dynamic Image Resizing Using HTTP Modules](http://www.codeproject.com/Articles/28807/Dynamic-Image-Resizing-Using-HTTP-Modules)
    * [ImageResizer](http://imageresizing.net/)
    * [Resizing an Image On-The-Fly using .NET](http://www.codeproject.com/Articles/191424/Resizing-an-Image-On-The-Fly-using-NET)
    * [Pixtulate, intelligent cropping and scaling of responsive images](http://www.pixtulate.com)

* **GoLang**
    * [Imaginary](https://github.com/h2non/imaginary)
    * [Halfshell](https://github.com/oysterbooks/halfshell)

* **Node**
    * [node-gm](http://aheckmann.github.io/gm/)
    * [imgr](https://github.com/sydneystockholm/imgr) (express/connect middleware layer on top of node-gm)
    * [Image Server](https://github.com/blomming/image-server) (A full Image Resizer and Server written 100% in Node.js and used in production for years on blomming.com)
    * [sharp](https://github.com/lovell/sharp) libvips for node.js

* **PHP**
    * [How to build a scalable, caching, resizing image server](http://sumitbirla.com/2011/11/how-to-build-a-scalable-caching-resizing-image-server/)
    * [Server Side Image Resizer (CSS-Tricks)](http://css-tricks.com/snippets/php/server-side-image-resizer/)
    * [TimThumb PHP Script](http://www.darrenhoyt.com/2008/04/02/timthumb-php-script-released/)
    * [phpThumb](http://phpthumb.sourceforge.net/)

* **Python**
    * [Google App Engine (Python): Images API](https://developers.google.com/appengine/docs/python/images/overview)
    * [Image resizing tips general and for python](http://united-coders.com/christian-harms/image-resizing-tips-general-and-for-python)
    * [Image Resizing Server](https://github.com/noony/ImageResizingServer)
    * [Pilbox](http://agschwender.github.io/pilbox/)
    * [Thumbor](https://github.com/globocom/thumbor)
    * [OpenRoss](https://github.com/ssaw/openross)

* **Ruby**
    * [Ruby+ImageMagick](http://www.imagemagick.org/RMagick/doc/)
    * [Dragonfly](https://github.com/markevans/dragonfly)
    * [rack-thumb](https://github.com/vidibus/rack-thumb)
    * [ruby-vips](https://github.com/jcupitt/ruby-vips)

* **Apache Modules**
    * [mod_pagespeed](https://developers.google.com/speed/docs/mod_pagespeed/filter-image-optimize)
    * [mod_dims](https://github.com/beetlebugorg/mod_dims)

* **nginx Modules**
    * [HttpImageFilterModule](http://nginx.org/en/docs/http/ngx_http_image_filter_module.html)

_**Content Delivery Networks (CDN):**_

Some content delivery networks already come with image resizing capabilities. If you know of any other please add them to the list.

* [Amplience Dynamic Media](http://amplience.com/solutions/#dynamic-media)
* [ReSRC.it](http://www.resrc.it/)
* [Adobe Scene7: Dynamic Imaging](http://www.scene7.com/solutions/dynamic_imaging.asp)
* [Cloudinary](http://cloudinary.com/)
* [Dynamic Image Delivery with CloudFront](https://www.sitepoint.com/dynamic-image-delivery-with-cloudfront-2/)
* [Google Page Speed Service](https://developers.google.com/speed/docs/pss/OptimizeImages)
* [Maiko](https://www.maikoapp.com/)
* [WIT (WURFL Image Tailor)](http://wurfl.io/#wit)
* [GetResized](http://www.getresized.com)

_**Content Management Systems (CMS):**_

Some of the common content management systems have some sort of plugin already available. Below isn't by any means the all encompassing guide to CMS image resizing, but offers a few links for well known systems. If you have any additional resources please feel free to add them.

* **Drupal**
    * [Image Resize Filter](http://drupal.org/project/image_resize_filter)

* **Joomla**
    * [Image Resize](http://extensions.joomla.org/extensions/photos-a-images/images/articles-images/5694)

* **Sitecore**
    * [Querystring Image Resizing](http://briancaos.wordpress.com/2011/02/28/sitecore-image-parameters/)

* **Wordpress**
    * [Function Reference/image resize](http://codex.wordpress.org/Function_Reference/image_resize)
    * [WPThumb](http://wordpress.org/extend/plugins/wp-thumb/)
    * [IMAGE EXTRACTOR](http://wordpress.org/extend/plugins/image-extractor/)
    * [Dynamic image resize (on the fly) using already available functions](http://core.trac.wordpress.org/ticket/15311)

* **Magnolia CMS**
    * [Magnolia's Dynamic Imaging Module](http://documentation.magnolia-cms.com/modules/imaging.html)

_**Image Server Resources:**_

* [Open Source Image Servers (Wikipedia)](http://en.wikipedia.org/wiki/Imaging_server#Open_Source_imaging_server) 
* [Commercial Image Server (Wikipedia)](http://en.wikipedia.org/wiki/Imaging_server#Commercial_Image_Server)
* ["What is the best image manipulation library?" discussion on StackOverflow](http://stackoverflow.com/questions/158756/what-is-the-best-image-manipulation-library)