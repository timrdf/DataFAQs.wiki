When [developing an example SADI service](SADI Semantic Web Services framework) in python, we deployed it temporarily by invoking the script from the command line, which put it on localhost on port 9090. Although this is really convenient for development, it is not suitable for long-term public deployment. This page describes how to make a finished SADI service implementation available on the web for others to use.

As an example, we'll show how we deployed [services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/contextual-inverse-functional/contextual-inverse-functional.rpy) on one of [TWC](http://tw.rpi.edu/)'s machines, http://sparql.tw.rpi.edu.

Step 1: First, we'll get DataFAQs' source code, putting it in `/opt`:

```
cd /opt
sudo git clone git://github.com/timrdf/DataFAQs.git
```

### Piggy-back on an existing twisted configuration

[Twisted](http://twistedmatrix.com/trac/) provides an "application container" type functionality for a directory of python scripts.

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