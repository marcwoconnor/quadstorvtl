include ../build/rules.mk

CFLAGS += -Wall -I$(QUADSTOR_ROOT)/includes -I$(QUADSTOR_ROOT)/common -I$(QUADSTOR_ROOT)/core -Wl,-rpath=$(QUADSTOR_ROOT)/library/common -Wl,-rpath=$(QUADSTOR_ROOT)/library/client -Wl,-rpath=/quadstorvtl/lib -Wl,-rpath=$(QUADSTOR_ROOT)/library/server

LDLIBS += -L../library/common/ -L../library/client -L../library/server -ltlclnt

all: scctl dbrecover vctl

dbrecover: dbrecover.c
	$(CC) $(CFLAGS) -D_GNU_SOURCE -I../export/ -I../pgsql/include -I../library/server -o dbrecover dbrecover.c $(LDLIBS) $(LIBGEOM) -ltlmsg -ltlsrv

install:
	@set -e;
	mkdir -p $(QUADSTOR_INSTALL_ROOT)/bin
	cp -f scctl $(QUADSTOR_INSTALL_ROOT)/bin
	cp -f dbrecover $(QUADSTOR_INSTALL_ROOT)/bin

clean:
	rm -f *.o scctl vctl dbrecover

clobber: clean
