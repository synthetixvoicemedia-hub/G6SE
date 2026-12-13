# G6SE Garage files

The Garage screen of G6SE runs Save Garage's own garage engine, unmodified, in the browser.

- `sgengine160.zip`: the Python source of Save Garage's engine modules that `garage.py` and `charlooks.py` need (124 files),
  from https://github.com/NotHGM/save-garage at commit 4232e85d (Save Garage 1.60.1). Unchanged. Used first.
- `sgengine159.zip`: the Python source of Save Garage's engine modules that `garage.py` needs (119 files), from
  https://github.com/NotHGM/save-garage at commit da1e0ebf (Save Garage 1.59.3). Unchanged. Kept as the fallback.
  Licence: GNU GPL v3 with the additional terms in `save-garage/NOTICE` (copied here with `LICENSE` and `CREDITS.md`).
- `pyodide/`: Pyodide 314.0.8 (Python 3.14 compiled to WebAssembly), from https://github.com/pyodide/pyodide,
  unchanged. Licence: Mozilla Public License 2.0, `pyodide/LICENSE`.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

G6SE is not Save Garage. It is a separate tool that includes Save Garage's engine, and it is not made, checked or
supported by NotHGM. To rebuild `sgengine159.zip`, see `tools/build_garage.py` in the G6SE handoff package.
