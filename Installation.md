Installing Moe
==============

Dependencies
------------

  * google_apputils.py >= 0.2
  * cElementTree >= 1.0
  * simplejson >= 2.0
  * libutf

Installing libutf
-----------------

```sh
curl http://swtch.com/plan9port/unix/libutf.tgz | tar xvz
cd libutf
make install
```

Compiling MOE
-------------

```sh
cd make-open-easy
make install
```