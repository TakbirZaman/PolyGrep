# Single-File Extension Filter Fix

Branch: `commercial/root-file-extension-filter`

## Issue

Directory scans applied configured extension filters, but scanning a single file as the root path bypassed `ext_allowed`. The same options therefore produced different results depending on whether the user selected a directory or a file.

## Implemented

- Apply the same normalized extension filter to a single-file root before submitting it to the worker pool.
- Keep directory traversal behavior unchanged.
- Reject an existing root path that is neither a regular file nor a directory with a clear error.
- Add regression coverage for both a matching `.txt` root file and a non-matching `.md` root file.

## Changed files

- `core/src/engine.cpp`
- `tests/test_main.cpp`

## Verification

The regression tests were added but not executed in this session. Run:

```powershell
cmake -S . -B build -DTF_BUILD_QT=OFF
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```
