apt-get install dkpg-dev make automake git libsasl2-2 libsasl2-dev pkg-config cmake bison flex swig python-dev

get and install librdkafka
	git clone https://github.com/edenhill/librdkafka.git
	./configure
	make
	make install

apt-get source securityonion-bro
compile bro

	DH_VERBOSE=1 LD_LIBRARY_PATH="/opt/pfring/lib"  LDFLAGS="-Wl,--no-as-needed -lrt" LIBS="-lrt -lnuma" ./configure --prefix=/opt/bro --with-pcap=/opt/pfring

	DH_VERBOSE=1 LD_LIBRARY_PATH="/opt/pfring/lib"  LDFLAGS="-Wl,--no-as-needed -lrt" LIBS="-lrt -lnuma" make

compile kafkalogger
	git clone https://github.com/g-clef/KafkaLogger.git
	./configure --bro-dist=<insert directory of bro from above>
	create /opt/bro/lib/bro/plugins directory
	make
	make install
configure kafkalogger