TARGET=bfs.ll top.ll

# RoboGem noble compat: Ubuntu 24.04 ships only versioned `clang-14`; bare `clang`
# would require update-alternatives or a PATH shim that risks shadowing system g++.
CLANG ?= clang-14

# RoboGem multi-arch compat: when targeting `armv7-pc-none-eabi` clang skips its
# host auto-include for the host triplet, so glibc headers like <stdlib.h> can't
# resolve `bits/libc-header-start.h`. Re-add the host triplet's include dir.
HOST_TRIPLET := $(shell $(CLANG) -print-multiarch)

%.ll : %.c
	$(CLANG) -O1 -S -target armv7-pc-none-eabi -isystem /usr/include/$(HOST_TRIPLET) \
	    -emit-llvm -o $@ $<
build : $(TARGET)

clean:
	rm -f *.ll
