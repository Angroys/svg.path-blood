# svg.path-blood: a port of the Python library svg.path in Blood

svg.path-blood is an independent port of part of the Python library [svg.path](https://github.com/regebro/svg.path) 7.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: reading, writing and measuring the paths of SVG images. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse_path`, `Path` with `d`, `length`, `lengths`, `point`, `tangent`, `boundingbox` and the list operations, and the segments `Move`, `Line`, `Close`, `CubicBezier`, `QuadraticBezier` and `Arc` with their own `point`, `tangent`, `length` and `boundingbox`

**Limits:** A segment cannot be changed after it was made, and its coordinates are stored as complex numbers. No `set_smooth_from`, no center and angles of an `Arc`, and no coordinates above 1e50. A length is refused if it needs more than 4 million steps, which happens with an `error` that is too small. Numbers are equal within 1e-9.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/svg.path-blood.git
cd svg.path-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("svg.path")
```

## Tests

4 tests in Blood, and 5250 cases with the same result as the original. The port refused 12 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read 20 icons | 1.85 | 0.655 | 2.8 times faster |
| Read and write a path of 500 curves | 7.11 | 0.519 | 14 times faster |
| Bounding boxes of 20 icons | 0.818 | 0.062 | 13 times faster |
| Length of a path with 3 curves | 1.92 | 0.0984 | 19 times faster |
| 101 points on a path that was measured before | 0.14 | 0.296 | 2.1 times slower |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can svg.path-blood replace the Python library svg.path?

Only for the part it covers: `parse_path`, `Path` with `d`, `length`, `lengths`, `point`, `tangent`, `boundingbox` and the list operations, and the segments `Move`, `Line`, `Close`, `CubicBezier`, `QuadraticBezier` and `Arc` with their own `point`, `tangent`, `length` and `boundingbox`. A segment cannot be changed after it was made, and its coordinates are stored as complex numbers. No `set_smooth_from`, no center and angles of an `Arc`, and no coordinates above 1e50. A length is refused if it needs more than 4 million steps, which happens with an `error` that is too small. Numbers are equal within 1e-9. For input it does not cover it stops with an error. You build it yourself, and importing svg.path still loads the original.

### Is svg.path-blood faster than svg.path?

In the main task (Read 20 icons) this project measured 1.85 ms for the original and 0.655 ms for the Blood version, which is 2.8 times faster. 1 of the 5 measured tasks was slower.

### Does svg.path-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
