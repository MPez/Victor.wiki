# Create a new project
To make your own project you need a source file and a **make** file. It follows a simple program for loading in memory a CIF file and the necessary makefile.

    #include <CifLoader.h>
    #include <Protein.h>
    #include <iostream>

    using namespace Victor::Biopool;
    using namespace Victor; 

    int main( int argc, char* argv[] ) {

       string inputFile = "MyPdbFile.cif";
       ifstream inFile( inputFile.c_str() );
       CifLoader cl(inFile);    // creates the CifLoader object

       Protein prot;            
       prot.load( cl );         // creates the Protein object
    }



To generate the corresponding executable you can use the following '''make''' file.

    #------------------------------------------------------------------------------
    #
    #   Standard makefile
    #
    #------------------------------------------------------------------------------

    # Path to project directory
    UPDIR = /home/Victor/
    # Path to subdirectories
    SUBDIR =
    # Path to directory for binaries
    BINPATH = /home/Victor/bin

    #
    # Libraries and paths 
    #

    LIBS = -lBiopool -ltools

    LIB_PATH = -L.  -L/home/Victor/lib/

    INC_PATH +=    -I. -I/home/Victor/tools/ -I/home/Victor/Biopool/Sources/          

    #
    # Options
    #

    CC=g++
    CFLAGS=-I.  -ansi -pedantic -DNEXCEPTIONS -DLINUX -c -O3 -ffast-math -DNDEBUG -ftemplate-depth-36 -Wno-reorder -Wno-uninitialized -Wno-write-strings -Wno-narrowing 

    #
    # Install rule
    #

    install:  
           $(CC)   $(CFLAGS)   $(INC_PATH) -c test.cc -o test.o  
           $(CC)   test.o -o test $(LIB_PATH) $(LIBS)

Notice that in this example only  Biopool and tools modules are used.

