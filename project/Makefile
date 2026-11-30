CC       := gcc
CFLAGS   := -Wall -Wextra -O2 -Iinclude
DEPFLAGS := -MMD -MP

TARGET   := build/prog
GEN_BIN  := build/genmul
GEN_SRC  := tools/genmul.c
GEN_OUTS := src/mul.c include/mul.h

FOUND_SRCS := $(shell find src -name '*.c' 2>/dev/null)
SRCS       := $(sort $(FOUND_SRCS) src/mul.c)

OBJS := $(patsubst src/%.c, build/%.o, $(SRCS))
DEPS := $(OBJS:.o=.d)

.PHONY: all clean test

all: $(TARGET)

$(TARGET): $(OBJS) | build
	$(CC) $(CFLAGS) $^ -o $@

$(GEN_BIN): $(GEN_SRC) | build
	$(CC) $(CFLAGS) $< -o $@

$(GEN_OUTS) &: $(GEN_BIN)
	./$(GEN_BIN)

build/main.o: include/mul.h
build/mul.o: src/mul.c include/mul.h

build/%.o: src/%.c
	@mkdir -p $(dir $@)
	$(CC) $(CFLAGS) $(DEPFLAGS) -c $< -o $@

build:
	@mkdir -p $@

test: all
	./tests/test.sh

clean:
	rm -rf build/

-include $(DEPS)

