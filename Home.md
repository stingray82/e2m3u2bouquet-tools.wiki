# Welcome to the e2m3u2bouquet-tools wiki!

## Basic Fault Finding Steps:

**Use terminal / putty and assuming you're using the plugin run as below:**

_if you haven't set up a config file:_

First:

`chmod 755 /usr/lib/enigma2/python/Plugins/Extensions/E2m3u2bouquet/e2m3u2bouquet.py `

Second:

`/usr/lib/enigma2/python/Plugins/Extensions/E2m3u2bouquet/e2m3u2bouquet.py -m="Insert your providers Playlist URL here" -e="Providers EPG URL Here" -n"Providers Name"`

Third:

`wget -O /dev/null -q http://127.0.0.1/web/powerstate?newstate=3`

_If using a config file:_

First:

`Chmod /usr/lib/enigma2/python/Plugins/Extensions/E2m3u2bouquet/e2m3u2bouquet.py 755 `

Second:

`/usr/lib/enigma2/python/Plugins/Extensions/E2m3u2bouquet/e2m3u2bouquet.py`

Third:

`wget -O /dev/null -q http://127.0.0.1/web/powerstate?newstate=3`