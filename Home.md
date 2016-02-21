Just add some note here.

1. Installation
For bazel, edit ./tools/cpp/CROSSTOOL and ./src/main/tools/BUILD for build-runfiles. (IMPORTANT)
For TF, edit third_party/gpus/crosstool/CROSSTOOL and third_party/gpus/crosstool/clang/bin/crosstool_wrapper_driver_is_not_gcc, (modify #! linw as well)