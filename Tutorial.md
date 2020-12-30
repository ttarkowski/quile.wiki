# Tutorial
This tutorial is aimed at the first-time Quilë library users who would like to understand library basics. In order to follow this tutorial you'll need C++20 compiler, e.g. GCC 10.2.0 or later, and Git revision control system. Examples will be shown in GNU/Linux environment with GCC 10.2.0 installed.

## Basics

Let us start with creating directory for programming projects:

    cd ~
    mkdir repos
    cd repos

Now, let us clone the Quilë library:

    git clone https://github.com/ttarkowski/quile.git

The directory called *quile* should now be present. Let us create directory for purpose of this tutorial:

    mkdir tutorial
    cd tutorial
    touch basic.cc

Open the *basic.cc* file with your favorite text editor and enter the following code:

    #include <quile/quile.h>
    
    using namespace quile;
    
    int main() {
    }

Save the file and then execute this compilation command:

    g++ -Wall -Wextra -pedantic -O3 -std=c++20 -pthread -I../quile/ basic.cc

Some Linux distributions might use different naming convention and C++ compiler might be called g++-10 - hence the compilation command is:

    g++-10 -Wall -Wextra -pedantic -O3 -std=c++20 -pthread -I../quile/ basic.cc

The meaning of flags being used is as follows:

- *-Wall*, *-Wextra* - enables warnings about some questionable code constructs
- *-pedantic* - forbids non-standard code to compile
- *-O3* - enables optimization of result object code (if you are using an old machine then you might want to omit that flag to make compilation shorter and less resource demanding)
- *-std=c++20* selects C++20 standard
- *-pthread* enables POSIX threads
- *-I../quile/* is an include path to the Quilë library

Compilation should have finished successfully and you should be now able to execute this empty example with following command:

    ./a.out

Of course, nothing happens. We'll fix that in next section.

## (Under construction)
