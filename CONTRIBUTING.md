# Contributing to `rattle-prop`

Keep every crate strictly `<= 1,000 LOC`, plain `.rt` roots, zero C, zero `unsafe`, and automated negative mutation guards in `scripts/prove.py`.

```bash
python3 scripts/ci_check.py
python3 scripts/prove.py --target arm64-macos --negative
python3 scripts/build.py tests/test_prop.rt --target arm64-macos -o build/test_prop && build/test_prop
```
