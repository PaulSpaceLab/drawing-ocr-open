# ViewAro Drawing Inspector Open

[![No Anthropic](https://img.shields.io/badge/No-Anthropic-C62828)](LICENSE)

A standalone Python workbench for extracting candidate inspection dimensions from PDF and image drawings. Upload a drawing, review the OCR items and crops, correct and confirm a result, then export an Excel inspection sheet.

## From drawing to inspection sheet

[![Synthetic drawing DEMO001 with a diameter and a linear dimension](examples/DEMO001.png)](examples/DEMO001.png)

[Download the sample Excel sheet](examples/DEMO001.xlsx) · [Open the original drawing](examples/DEMO001.png)

The local OCR run found two candidates on this synthetic drawing. The spreadsheet includes the image crop for each row. Local file paths have been removed from this copy.

| Drawing text | Feature | Lower limit | Upper limit | Review |
| --- | --- | ---: | ---: | --- |
| DIA 10.00 +/-0.05 | Diameter | 9.95 | 10.05 | Pending |
| 40.00 +/-0.10 | Length | 39.90 | 40.10 | Pending |

Try the example below and compare the two limits with the drawing before confirming either row.

## Run locally

Use Python 3.11. In a fresh virtual environment run:

```sh
python -m pip install -r requirements-ocr.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8010
```

Open http://127.0.0.1:8010. Upload `examples/DEMO001.png` (a synthetic drawing), click an inspection item, review its crop and limits, save corrections, then export Excel. Only use the workbench on a trusted machine; this demo is not configured for public hosting. Data and corrections are stored in the local `storage/` directory, which must not be committed.

OCR produces candidates, not verified measurements. Check the original drawing and tolerances manually; recognition varies with layout and image quality. No customer drawings, labels, correction datasets or runtime data are distributed.

## Tests

```sh
python -m pip install -r requirements-dev.txt
python -m pytest
```

## Changelog

- 2026-12-14: First public release. Run the local OCR workbench with a synthetic drawing, review the detected dimensions, and export an inspection sheet.
- 2026-12-20: Adopted PNAL 1.0 for original project material and the synthetic example. Earlier grants remain in effect.

## License

Original project code, tests, configuration, documentation and the synthetic drawing in `examples/DEMO001.png` are offered under the [Public No-Anthropic License 1.0](LICENSE) (`LicenseRef-PNAL-1.0`). See [NOTICE](NOTICE) for scope, credits and prior grants.

Eligible users may use, modify and distribute the covered material commercially under these terms. Anthropic and other Excluded Parties receive no general grant. Keep covered material out of Claude and other Restricted Tools, including through repository access, indexing or automated review. See sections 4 and 9 for narrow exceptions.

Earlier MIT grants for the software and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) grants for the example drawing remain effective for the material they cover. Credit ViewAro Drawing Inspector Open for the example. Third-party packages and models keep their own licenses.
