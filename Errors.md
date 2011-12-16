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

```
/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/internet/_sslverify.py:5: DeprecationWarning: the md5 module is deprecated; use hashlib instead
  import itertools, md5
/System/Library/Frameworks/Python.framework/Versions/2.6/Extras/lib/python/twisted/python/filepath.py:12: DeprecationWarning: the sha module is deprecated; use the hashlib module instead
  import sha
Traceback (most recent call last):
  File "tag-dataset.rpy", line 12, in <module>
    import ckanclient
ImportError: No module named ckanclient

```