#CFLAGS += -pg -ggdb -Wall -Wextra -Wpedantic -Wstrict-prototypes -Wmissing-prototypes -Wshadow -Wconversion
CC = gcc
CFLAGS += -std=gnu11 -ggdb -D __DEBUG__
CFLAGS += -Wall -Wextra -Wpedantic -Wstrict-prototypes -Wmissing-prototypes
CFLAGS += -Wshadow -Wconversion
CFLAGS += -fsanitize=undefined -fsanitize=leak -fsanitize=address -fpie
LDLIBS =
BIN = qemuctld
OBJS = qemuctld.o net.o str.o requests.o # config.o requests.o sys.o

$(BIN): $(OBJS)
	$(CC) $(CFLAGS) $(LDLIBS) $(OBJS) -o $@

sandbox.o:

clean:
	rm -f $(OBJS) $(BIN)

gprof: $(BIN)
	gprof $@ gmon.out > analysis.txt
