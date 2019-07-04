Minimum steps to follow to run valgrind on ramses target (entry or high)

1. Before starting the local build modify script tools/build/scripts/strip-compress-files from local build enviroment in order to create not stripped files (with debug symbols). These files are required by valgrind.

non_stripped_files=($(find ${prodfsdir} -type f -not -name "*.ko" -not -name "libcas-hal.so" -not -name "libswl*.so" -not -name "libcas-tpconn.so" -not -name "libcas-vcs.so" -not -name "libcas-pcl.so" -not -name "swl_can_download_d" -not -name "*libc-glibc*.so*" -not -name "*ld-glibc*.so*" -not -name "*libpthread-glibc*.so" -not -name "libg*.so*" -not -name "vgpreload*.so" -not -name "*.mbn" -exec file '{}' \;| \
grep 'not stripped' | awk -F: '{print $1}'))

Note:
non stripped *ld-glibc*.so* is mandatory for valgrind.

2. Perform local build

3. Perform IL

4. adb push valgrind /data/valgrind/

5. on-target: chmod -R 777 /data/valgrind/

6. on-target: export VALGRIND_LIB=/data/valgrind/lib/valgrind

7. on-target: mount -o remount,exec /data

8. Take not stripped executable from local build enviroment from /release/fs/devel/usr/bin/DRT and push it on target to /data/

Note:
Executable can be added on step 1 to non stripped files.

9. on-target:

/data/valgrind/bin/valgrind --tool=memcheck --leak-check=full --show-reachable=yes --error-limit=no --log-file=<name>.log /data/<executable>

 or

/data/valgrind/bin/valgrind --tool=massif --pages-as-heap=no --massif-out-file=<name>.out --detailed-freq=1 /data/<executable>

Massif specific file (*.out) can be interpreted in Ubuntu using massif-visualizer.

massif-visualizer can be installed in Ubuntu using the following command: sudo apt-get install massif-visualizer.


Additional pages
http://buic-confluence:8090/display/TP/Valgrind?focusedCommentId=107791158#comment-107791158

Valgrind compiled for the target (entry and high)