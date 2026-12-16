# GeoQA — Survey Point Quality Checks

**Free beta · V2.2 · Build 16 Dec 2026**

Try it: https://hffeizollahi-commits.github.io/geoqa/

GeoQA is a browser-based quality assurance tool for surveying, GIS and drone-mapping professionals. Drop in a CSV/TXT of GCPs, control points or measured coordinates and check them before delivery.

## Features

- Automated coordinate quality checks
- Duplicate ID and duplicate coordinate detection (configurable distance tolerance)
- Missing/invalid value detection with strict numeric validation
- Statistical outlier flagging — flagged for review, never auto-deleted
- Separate GCP and independent checkpoint assessment
- Residual analysis and RMSE (X/Y/Z/horizontal), raw vs user-approved filtered
- Coordinate reference system consistency checks (EPSG selection, plausibility validation)
- Separate measured/reference files matched by point ID
- Optional AOI upload for spatial distribution assessment
- QA report export (CSV and printable/PDF)
- Sample dataset and interactive tutorial included
- 59 automated unit/regression tests, including 200,000 and 1,000,000 value stress tests

## Privacy

Processing runs entirely in your browser. Uploaded survey data never leaves your device — no account, no upload, no tracking.

## Limitations

- CRS checks are plausibility checks against your declared EPSG code; GeoQA cannot verify the true CRS from coordinates alone.
- RMSE is only computed when reference coordinates are provided.
- Statistical outliers are flagged for human review, not automatically removed.
- Beta software: validate results before use in production deliverables.

## Feedback

Beta feedback is very welcome — use the feedback button in the app.

## Author

Hanieh Feizollahi — GNSS/PNT and geospatial data processing, Netherlands.
Independent, AI-assisted engineering project.
