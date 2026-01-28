# Autmake hw

To run code the process is as follows:
1. run `aclocal` to prepare the environment
2. run `autoconf` and `automake --add-missing` to genereate Makefile.in from Makefile.am
3. run `./configure` to generate Makefile
4. run `make install` to compile the program
5. finally run `helloworld` to run the program
