# BulgeSealBerth 1.0

[配布ZIPをダウンロード](./BulgeSealBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free offline drawing-authoring aid for ornamental outlines, badge rings, capsule embellishments and precise planar vector paths. It consolidates exact adjacent circular arcs and same-direction collinear lines into a **minimum number of LWPOLYLINE segments** subject to a maximum absolute bulge, mandatory source vertices and an optional closed-path start lock. The path is not fitted or approximated in the rational model. It exports the original and consolidated DXF and SVG previews plus the exact compact JSON and a group witness.

This is an authored rational JSON → DXF/SVG workflow, not an arbitrary existing DXF importer or tolerance-based CAD cleaner. Source and result DXF coordinates are serialized to floating point, and native renderers may approximate curves differently. Do not use Draw's direct DXF importer for these arcs: the tested build rendered chord polygons rather than circular arcs. Use the SVG preview for visual review, or a CAD reader that supports bulges.

## Run

Python 3.10+ and free ezdxf 1.4.5. No network or account. Work on trusted nonpersonal geometry. Choose a new output directory:

```sh
python3 bulge_seal.py examples/case-00.json review
```

Output on APPROVED (exit 0): source.dxf, compact.dxf, source.svg, compact.svg, compact.json, result.json. HOLD (exit 2) emits only a reason and report, no geometry; no output directory is overwritten. An input example is below; each vertex contains [x, y, bulge-to-next]. Use integer/fraction/decimal **strings** or JSON integers, never JSON floats.

```json
{
  "curves": [{
    "id": "Ring",
    "closed": true,
    "start_locked": false,
    "protected": [],
    "cap": "1",
    "vertices": [
      ["25", "0", "1/3"],
      ["7", "24", "1/2"],
      ["-25", "0", "1/3"],
      ["-7", "-24", "1/2"]
    ]
  }],
  "max_segments": 2
}
```

This circle has four exact arcs and consolidates to two semicircles. Negative bulge is clockwise. Zero bulge is a straight line. Each cap is positive and at most 4. A bulge of 1 means a semicircle; a cap above 1 permits a major arc but never a full turn. In an open curve the last bulge must be 0. Protected indices are source indices, each kept. `start_locked:true` keeps closed source vertex 0 as the output seam; any open curve always keeps its first/last vertex. When false, closed paths can rotate their seam to achieve the minimum. The optional global max_segments is a hard budget across curves. If any input primitive exceeds its per-curve bulge cap, HOLD rather than adding new vertices.

## Exact model and boundaries

1–8 named curves, 2–32 vertices per curve; planar XY millimetres; coordinates bounded to ±10,000, rational input numerator/denominator up to 512 bits, chord lengths at least 1e-6 mm, nonzero source bulges from 1e-4 to 4 in absolute value, radii and centers bounded. Only contiguous line/circular arc segments. A line run requires exact collinearity and consistent direction (retraces cannot disappear). An arc run requires exact common center and squared radius, same sign and endpoint continuity, and no full turn. Opposite direction, different circles, corners and protected internal vertices stop a group. No merging based on floating tolerance, no vertex insertion, no width/linetype/OCS transforms, no arbitrary DXF data, no hatch/fill/topology manufacturing guarantee. Self-crossing or retracing authored paths can remain so; this is not a self-intersection solver. Curves use zero-width continuous LWPOLYLINE with layer names and color; DXF units are mm. SVG is a stroke preview with y inversion, not CAD units or a machining specification.

For endpoints A and B, bulge b, center C equals (A+B)/2 plus the ninety-degree rotation of (B-A) multiplied by (1-b²)/(4b). Radius squared is rational. Compose adjacent same-circle, same-sign bulges b1,b2 by (b1+b2)/(1-b1*b2). A nonpositive denominator means full/over-full turn; the group is not representable as one such segment. Reject exceeding the cap, cutting through protected points, and equal group endpoints. The suffix dynamic program enumerates all possible legal first groups. On closed curves, each permissible original vertex is tried as the seam; every legal cyclic partition has an original seam candidate. Stable tie-breaking is segment count, then seam index, then cut coordinates (sequence offsets). Curves are independent, so the sum is minimal within this exact existing-vertex, oriented path model.

Independent oracle reconstructs circles via a different complex rational rotation equation, multiplies unnormalised quarter-angle complex factors, enumerates *all cut sets* rather than the suffix DP, and checks ordered source coverage and rational geometry witnesses.

## Verification

31 synthetic cases: 28 APPROVED, three HOLD. 34 curves, 230 → 103 source/output segments (55.2% fewer), 15 protected vertices retained, nine altered unlocked seams, three major output arcs. Independent fixture cut sets 73,769; synthetic cases 671 / 55,697 cut sets / 19,975 candidate intervals; 21 invalid input checks.

- ezdxf 1.4.5 reopened all 56 DXF files and 333 virtual LINE/ARC primitives, verifying coordinates, circles, orientation and sweep. Max numeric error rounds to 0 at 12 decimal places.
- GDAL 3.10.3 and actual QGIS 3.40.6 OGR provider read all 56 DXFs; same 7,520 tessellation point coordinates. Independently examined 10,989 arc/line positions with OGR_ARC_STEPSIZE=2°. Max analytic sample to native tessellation distance: 0.005026 mm; max total-length difference: 0.010527 mm. Point-to-exact-path distances round to 0 at 12 decimals. Both readers share the GDAL backend, not independent algorithms.
- FreeCAD 1.0.0 native Part adapter built actual OCCT edges from ezdxf's read LINE/ARC parameters (not the direct DXF import). At 10,989 positions, point-to-curve distance rounds to 0 at 12 decimals. 28 pinned compact FCStd files (individual Part edge features, 34 curves) successfully reopened and rechecked. Native FCStd serialization bytes are pinned and not asserted deterministic. Direct FreeCAD DXF read failed with RuntimeError on a pilot, and Part.makeCompound also exited without a result; no external importer fetched. Individual Part features avoid the compound failure. 
- Actual Inkscape 1.4 rendered all 28 source/compact SVG pairs (640×640). Seven exact RGBA pairs; 43,467 changed RGBA positions out of 11,468,800 due to stroke/tessellation/antialias differences. Threshold alpha≥128 masks differ at 1,015 positions; mutual Chebyshev dilation by one pixel covers all occupied pixels. This is an empirical raster diagnostic, not proof of exact rendering; exact path proof is separate.
- Negative: wrong bulge in a source-compatible compact DXF produces 5 mm maximum measured analytic distance in GDAL and OCC. Actual LibreOfficeDev Draw 26.8 directly opened case-00 DXFs but rendered chord paths (no cubic segments; 1,156 changed pixels). Do not use its direct DXF rendering to certify bulges.

AutoCAD, other CAD applications, physical manufacture, arbitrary input DXF, variable line widths, actual print/laser operation, performance and user demand untested. Inspect intended consumer before relying on the result.

## Files and replay

`examples/` and `outputs/`: all approved synthetic paths and HOLD reports. `native_artifacts/`: pinned actual FreeCAD adapter output, plus intentionally wrong negative DXF for testing (not a usable design). `oracle-result.json`, `native-result.json`, `SOURCES.md`, `README.ja.md`, `overview.pdf`. The MIT license applies to our original materials.

```sh
bash tests/verify_release.sh /path/to/new/proof-directory
```

Production: Python + ezdxf. Tests: system Python with QGIS/GDAL; FreeCAD Part module using installed path; Pillow, PyMuPDF, Inkscape, LibreOffice Draw. No package downloads, extra installs or external calls. Native tests reopen pinned FCStd and replay original/compact DXF import and SVG rendering. We verify deterministic DXF/SVG/JSON artifacts, not byte-deterministic proprietary app saves.
