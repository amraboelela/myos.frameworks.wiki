Parent page: [[Setup Android NDK Objective C Environment]]

* According to guidance from file://localhost/Users/amr/develop/adt/ndk/documentation.html "Standalone Toolchain" we will run:

        /Users/amr/develop/adt$ ndk/build/tools/make-standalone-toolchain.sh \
        --install-dir=/Users/amr/develop/adt/standalone \
        --toolchain=arm-linux-androideabi-4.8 \
        --llvm-version=3.3

* Or

        /Users/amr/develop/adt$ ndk/build/tools/make-standalone-toolchain.sh --platform=android-18 \
        --install-dir=/Users/amr/develop/adt/standalone \
        --toolchain=arm-linux-androideabi-clang3.3

