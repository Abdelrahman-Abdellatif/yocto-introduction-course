# Toolchain prefix: override on the command line or via the environment, e.g.
#   make CROSS_COMPILE=aarch64-linux-gnu-
CROSS_COMPILE ?= aarch64-buildroot-linux-gnu-
CC            := $(CROSS_COMPILE)gcc

CFLAGS  ?= -Wall -Wextra -O2
LDFLAGS ?=

TARGET  := hello
LIBNAME := message
# dynamic linking {dynamic libarary}
LIB     := lib$(LIBNAME).so

.PHONY: all clean

all: $(TARGET) $(LIB)

# 1) Library object: -fPIC = position-independent code, required for a .so
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

# 2) Link the object into a shared library
$(LIB): message.o
	$(CC) -shared $(LDFLAGS) -o $@ $^

# 3) Application object
main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

# 4) Link the app against the library BY NAME (-L. -lmessage).
#    -Wl,-rpath,'$$ORIGIN' tells the runtime loader to look in the
#    executable's own directory ($$ escapes $ for make; quotes stop the shell).
$(TARGET): main.o $(LIB)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -l$(LIBNAME) -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f $(TARGET) $(LIB) *.o