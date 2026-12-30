# ONNX scanner context

ONNX defines a portable model format and provides Python and C++ utilities to
parse, check, transform, and inspect model files. A model file and its external
tensor data may come from an untrusted source.

Focus on memory safety when parsing model bytes and when running the checker,
shape and type inference, or version conversion on untrusted models. Review
external-data handling for file access outside the model directory. Build and
packaging code matters when a defect could affect the integrity of published
artifacts.

The reference evaluator executes model operations. ONNX does not currently
consider it safe for production use on untrusted models. Resource exhaustion
caused by model parsing, checking, inference, or conversion is outside the
project's stated security assurance. Assess suspected findings against the
project's [security policy](https://github.com/onnx/onnx/blob/main/SECURITY.md)
and [security assurance case](https://github.com/onnx/onnx/blob/main/docs/AssuranceCase.md).

Relevant tests are under `tests/python/`, including checker, external-data,
shape-inference, and version-converter tests. Fuzz targets are under
`onnx/fuzz/`; `atheris` is installed, so a harness can be run directly, for
example `python onnx/fuzz/fuzz_checker.py -runs=1000`. The extension is built
with debug info and frame pointers (no sanitizer). After changing C++ code,
rebuild offline with `pip install --no-build-isolation -e .` from `/src`.

Reports should identify the affected API, a model or input that reproduces
the behavior, the supported ONNX versions affected, and the practical impact.
Distinguish a security vulnerability from a specification mismatch or an
ordinary operator correctness bug.
