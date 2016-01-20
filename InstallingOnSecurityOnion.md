First, the default securityonion package doesn't always include the stuff necessary to custom-compile things. So:
> apt-get install dpkg-dev make automake git libsasl2-2 libsasl2-dev pkg-config cmake bison flex swig python-dev libpcap-dev


Next, you need to get and install librdkafka
> git clone https://github.com/edenhill/librdkafka.git

> cd librdkafka

> ./configure

> make

> make install

Next, you need a compiled bro to link the plugin against.

> apt-get source securityonion-bro

compile bro
> cd securityonion-bro-2.4

> DH_VERBOSE=1 LD_LIBRARY_PATH="/opt/pfring/lib"  LDFLAGS="-Wl,--no-as-needed -lrt" LIBS="-lrt -lnuma" ./configure --prefix=/opt/bro --with-pcap=/opt/pfring

> DH_VERBOSE=1 LD_LIBRARY_PATH="/opt/pfring/lib"  LDFLAGS="-Wl,--no-as-needed -lrt" LIBS="-lrt -lnuma" make

Lastly, get and compile kafkalogger
> git clone https://github.com/g-clef/KafkaLogger.git

> cd KafkaLogger

> ./configure --bro-dist=<insert directory of bro from above>

> mkdir /opt/bro/lib/bro/

> mkdir /opt/bro/lib/bro/plugins/

> make

> make install
