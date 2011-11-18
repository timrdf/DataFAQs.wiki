### Set up 

```
cd /opt
sudo git clone git://github.com/timrdf/DataFAQs.git
```

### Piggy-back on an existing twisted configuration

[LOBD](code.google.com/p/twc-lobd/) already set up twisted on sparql.tw, so we'll save some time and deploy within that "application container" (in J2EE speak).

```
/twc-lobd/twc-lobd-read-only/twc-lobd/services/sadi/services/frbr/frbrget.rpy is available on the web at
                           http://sparql.tw.rpi.edu/services/frbr/frbrget
```

```
sudo ln -s /opt/DataFAQs/services/sadi/ /twc-lobd/twc-lobd-read-only/twc-lobd/services/sadi/services/datafaqs
```

gives us the service available on the web at:

http://sparql.tw.rpi.edu/services/datafaqs/contextual-inverse-functional/contextual-inverse-functional