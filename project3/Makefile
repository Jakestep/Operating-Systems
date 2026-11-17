# Makefile for skeleton_project3ModuleA.c

CC = gcc
CFLAGS = -Wall -O2
TARGET = skeleton_project3ModuleA
SRC = skeleton_project3ModuleA.c

all: $(TARGET)

$(TARGET): $(SRC) project3ModA.h
	$(CC) $(CFLAGS) -g -o $(TARGET) $(SRC) -lpthread

clean:
	rm -f $(TARGET)
