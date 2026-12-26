# haversine-blood: a port of the Python library haversine in Blood

haversine-blood is an independent port of part of the Python library [haversine](https://github.com/mapado/haversine) 2.9.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: distance between two places on the globe. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`haversine`, `haversine_vector` and `inverse_haversine`, in all units

**Limits:** `haversine_vector` has no `normalize`, and `inverse_haversine_vector` is missing. The longitude that `inverse_haversine` gives for a start at a pole is rounding noise and can differ. Otherwise equal to the original within a relative difference of 1e-12. The original was measured without the optional Numba.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/haversine-blood.git
cd haversine-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("haversine")
```

## Tests

3 tests in Blood, and 754 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 1,000 distances, one call each | 1.13 | 1.51 | 1.3 times slower |
| 1,000 targets, one call each | 0.8 | 1.93 | 2.4 times slower |
| Matrix of 1,000 by 1,000 with NumPy | 91.6 | 100 | about the same |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can haversine-blood replace the Python library haversine?

Only for the part it covers: `haversine`, `haversine_vector` and `inverse_haversine`, in all units. `haversine_vector` has no `normalize`, and `inverse_haversine_vector` is missing. The longitude that `inverse_haversine` gives for a start at a pole is rounding noise and can differ. Otherwise equal to the original within a relative difference of 1e-12. The original was measured without the optional Numba. For input it does not cover it stops with an error. You build it yourself, and importing haversine still loads the original.

### Is haversine-blood faster than haversine?

In the main task (1,000 distances, one call each) this project measured 1.13 ms for the original and 1.51 ms for the Blood version, which is 1.3 times slower. 2 of the 3 measured tasks were slower.

### Does haversine-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
