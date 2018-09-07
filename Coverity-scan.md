Steps

* Extract coverity archive and add to PATH
* Disabled static linking in cmake
* Set gcc as compiler in cmake
* Test a gcc build without Coverity first, as Coverity build takes forever so check if gcc builds works correctly first
* make clean
* cov-configure --comptype gcc --compiler /usr/bin/g++
* cov-build --dir cov-int make -j 10 && tar czvf sunstrider.tgz cov-int

(not yet complete)