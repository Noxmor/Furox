FILES := $(shell find src -type f -name '*.frx')

all:
	$(MAKE) -C ../bootstrap/
	../bootstrap/bin/debug/furoxc -o furoxc $(FILES)
