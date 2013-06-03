### What is first

* [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms)

### What we will cover

How to use DataFAQs within Prizms.

### Let's get to it


```
lebot@datafaqstest:~$ bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")

lebot@datafaqstest:~$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user lodcloud --repos git@github.com:timrdf/lodcloud.git --upstream-ckan --our-base-uri http://aquarius.tw.rpi.edu/projects/datafaqstest --our-source-id us --our-datahub-id datafaqs
```


#### Create advanced PURL

/twc/datafaqs

Target URL: http://datafaqstest.tw.rpi.edu

http://datafaqstest.tw.rpi.edu/

### What is next