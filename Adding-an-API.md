This document is part of the [Hydroshare Developers' Guide](https://github.com/hydroshare/hydroshare2/wiki/Hydroshare-Developers'-Guide). This guide will demonstrate how to add web API endpoints to your extensions so that other applications can work with them. 

### To use this guide, you will need to:
* Complete the [[Getting a working copy of Hydroshare]] guide
* Complete the [[Customizing Hydroshare]] guide, up to the [Working on your own Hydroshare extention](https://github.com/hydroshare/hydroshare2/wiki/Customizing-Hydroshare#wiki-working-on-your-own-hydroshare-extension) portion

# Working with Tastypie
We are using [Tastypie](http://tastypieapi.org/) to provide APIs for Hydroshare applications. From the website: "Tastypie is an webservice API framework for Django. It provides a convenient, yet powerful and highly customizable, abstraction for creating REST-style interfaces." 

Tastypie already has extensive documentation available in the [documentation section of its website](http://django-tastypie.readthedocs.org/en/latest/index.html). If you have a specific question about using Tastypie, that would be a good place to start.

If you are new to using Tastypie, you can begin with the tutorial on the [Tastypie website](http://django-tastypie.readthedocs.org/en/latest/tutorial.html) or in the [Tastypie GitHub repo](https://github.com/toastdriven/django-tastypie/blob/master/docs/index.rst). Other unofficial tutorials can be found on the [Real Python!])http://www.realpython.com/blog/python/create-a-super-basic-rest-api-with-django-tastypie/#.UwI7F2RdUhU) blog or on [Rkblog](http://www.rkblog.rk.edu.pl/w/p/rest-api-creation-django-tastypie/).

# Interacting with a Tastypie API

Once you have an API set up, you can begin using it by following the [Interacting With The API](http://django-tastypie.readthedocs.org/en/latest/interacting.html) guide on the Tastypie docs site. This guide assumes that you have [cURL](http://curl.haxx.se/) installed, but also includes examples using [jQuery](http://api.jquery.com/).