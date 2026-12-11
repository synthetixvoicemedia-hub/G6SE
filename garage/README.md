# G6SE Garage files

The Garage screen of G6SE runs Save Garage's own garage engine, unmodified, in the browser.

- `sgengine158.zip`: the Python source of Save Garage's engine modules that `garage.py` needs (119 files), from
  https://github.com/NotHGM/save-garage at commit c363c6d6 (Save Garage 1.58.0). Unchanged.
  Licence: GNU GPL v3 with the additional terms in `save-garage/NOTICE` (copied here with `LICENSE` and `CREDITS.md`).
- `pyodide/`: Pyodide 314.0.8 (Python 3.14 compiled to WebAssembly), from https://github.com/pyodide/pyodide,
  unchanged. Licence: Mozilla Public License 2.0, `pyodide/LICENSE`.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

G6SE is not Save Garage. It is a separate tool that includes Save Garage's engine, and it is not made, checked or
supported by NotHGM. To rebuild `sgengine158.zip`, see `tools/build_garage.py` in the G6SE handoff package.
