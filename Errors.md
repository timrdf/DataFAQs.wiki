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

See CKAN for the command to install CKAN's python client:

```
sudo easy_install http://pypi.python.org/packages/source/c/ckanclient/ckanclient-0.9.tar.gz#md5=cb6d09eb2e60a01bce60c82c6c3a0c85
```