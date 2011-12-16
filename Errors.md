### SADI is not installed

```
$ python tag-dataset.rpy 
Traceback (most recent call last):
  File "tag-dataset.rpy", line 1, in <module>
    import sadi
ImportError: No module named sadi

```

See [[SADI Semantic Web Services framework]] for the command to install sady.py:

```
sudo easy_install http://sadi.googlecode.com/files/sadi-0.1.3-py2.6.egg
```


### CKAN python client not installed

```
$ python tag-dataset.rpy 
Traceback (most recent call last):
  File "tag-dataset.rpy", line 12, in <module>
    import ckanclient
ImportError: No module named ckanclient

```

See CKAN and run:

```
sudo easy_install http://pypi.python.org/packages/source/c/ckanclient/ckanclient-0.9.tar.gz#md5=cb6d09eb2e60a01bce60c82c6c3a0c85
```

```
pterodactyl-65:ckan yanningchen$ python tag-dataset.rpy 
/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/internet/_sslverify.py:5: DeprecationWarning: the md5 module is deprecated; use hashlib instead
  import itertools, md5
/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/python/filepath.py:12: DeprecationWarning: the sha module is deprecated; use the hashlib module instead
  import sha
Traceback (most recent call last):
  File "tag-dataset.rpy", line 166, in <module>
    sadi.publishTwistedService(resource, port=9090)
  File "/Library/Python/2.6/site-packages/sadi-0.1.3-py2.6.egg/sadi/sadi.py", line 269, in publishTwistedService
    reactor.listenTCP(port, site)
  File "/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/internet/posixbase.py", line 356, in listenTCP
    p.startListening()
  File "/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/internet/tcp.py", line 858, in startListening
    raise CannotListenError, (self.interface, self.port, le)
twisted.internet.error.CannotListenError: Couldn't listen on any:9090: [Errno 48] Address already in use.

```