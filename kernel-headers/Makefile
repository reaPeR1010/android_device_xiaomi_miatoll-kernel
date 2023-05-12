VERSION = 4
PATCHLEVEL = 14
SUBLEVEL = 356

headers_install:
        @mkdir -p $(O)/usr
        @if [ -d "$(shell pwd)/include" ]; then \
                cp -rf $(shell pwd)/include $(O)/usr/; \
        fi
        @if [ -d "$(shell pwd)/techpack" ]; then \
                cp -rf $(shell pwd)/techpack $(O)/usr/; \
        fi

all:
        @true
