### 🐛 Bug Fixes

- Import `eval_results` from `datalad.interface.base` instead of the deprecated `datalad.interface.utils`.  DataLad's pytest plugin turns that deprecation warning into an error, so the commands failed to load in tests, making `xnat_init` and `xnat_update` unimportable from `datalad.api`.  (by [@yarikoptic](https://github.com/yarikoptic))
