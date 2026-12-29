- **Order of Bazel's platform config:** the options of `build:linux` and the like are read right after the
  `--enable_platform_specific_config` that brings them, so a later option wins over them, as in Bazel. What follows `--`
  is the program's, never an option of Bazel ([#927](https://github.com/found-empty/emptyproof/issues/927)).
