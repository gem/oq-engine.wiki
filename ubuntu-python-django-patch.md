If you want install python-oq-engine on Ubuntu 12.04 and for any reason you need to keep standard-conforming-strings = on in your postgresql.conf you must install a patch for python-django.

To apply the patch:

<pre>
wget https://code.djangoproject.com/raw-attachment/ticket/16778/postgis-adapter-2.patch
sudo patch /usr/lib/python2.7/dist-packages/django/contrib/gis/db/backends/postgis/adapter.py ./postgis-adapter-2.patch
</pre>

**WARNING**: if the official ubuntu python-django package is updated for any reason it will overwrite your patch and it will be necessary to apply a possibly new patch to python-django.

Please see [https://code.djangoproject.com/ticket/16778](https://code.djangoproject.com/ticket/16778) for further details.