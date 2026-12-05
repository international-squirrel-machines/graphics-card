# Reproducing the ISM Graphics Card

The standalone generator lives in `scripts/build_graphics_card.py`. It consumes the shared KiCad library and Python build helpers from `international-squirrel-machines/ism-kicad-library` and `international-squirrel-machines/ism-hardware-build-tools`. CI also pins `international-squirrel-machines/ism-cad-verifier` as `tools/` for cad-verify.

## Pins (CI)

| Repo | Ref |
|------|-----|
| `ism-kicad-library` | `03ef1296e7b5082cb1ba091fed146666599f1cbb` |
| `ism-hardware-build-tools` | `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` |
| `ism-cad-verifier` | `69b12c03051669784ef25d67d9bab177906ffdce` |

## Boards

1. Check out the pins above (or current `main` if newer).
2. Place the library at `.deps/library` and symlink `common` → `.deps/library` plus relative `.deps/common` → `library` (KiCad container-safe). Expose build-tools as `scripts/` (with this repo’s `build_graphics_card.py` beside `ism_hw/`).
3. Run `python3 scripts/build_graphics_card.py` from the repo root with KiCad 8 / `kicad-cli` available.
4. Confirm ERC 0 / DRC 0 and refresh `fab/` outputs as needed.

## Firmware

```bash
cd firmware
mkdir -p build && cd build && cmake .. && make -j
# copy ism_graphics_card.uf2 to RPI-RP2
```

## Mechanical

```bash
cd shell && ./export.sh
```

The mechanical export preserves the source STL geometry and the source's STEP placeholders.
