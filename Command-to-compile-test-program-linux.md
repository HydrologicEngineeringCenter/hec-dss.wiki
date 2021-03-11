#!/bin/bash

# example for RHEL
cc -m64 -c -fPIC -g -std=gnu99 -I../heclib/headers -I ../../heclib/headers test.c 
cc -m64 -fPIC test.o ../heclib/Output/heclib.a -o test -lz -lrt -lgfortran -lm
