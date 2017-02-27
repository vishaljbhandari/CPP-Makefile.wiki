Detailed Description at
[Link](http://infonoodle.net/tech/examples/beginning-with-makefile-programming/)

### Compiling Steps
[examples@infonoodle SimpleMakeFileProgram]$ gmake <label_name></br>
[examples@infonoodle SimpleMakeFileProgram]$ gmake</br>
g++ -g -Wall -o sample src/sample.cc -I.</br>
[examples@infonoodle SimpleMakeFileProgram]$ gmake clean</br>
rm -f sample</br>
[examples@infonoodle SimpleMakeFileProgram]$ gmake all</br>
g++ -g -Wall -o sample src/sample.cc -I.</br>
</br>
### Output
[examples@infonoodle SimpleMakeFileProgramm]$ ./sample
This is sample program with generic make file
[examples@infonoodle SimpleMakeFileProgramm]$
