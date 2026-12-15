CC ?= cc
CFLAGS ?= -std=c11 -O2 -Wall -Wextra -Wpedantic
LDLIBS = -lm

.PHONY: all run clean
all: build/dft_impedance
build/dft_impedance: src/dft_impedance.c
	mkdir -p build
	$(CC) $(CFLAGS) $< -o $@ $(LDLIBS)
run: build/dft_impedance
	./build/dft_impedance
clean:
	rm -rf build
