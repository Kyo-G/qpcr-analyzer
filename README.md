# qPCR Analyzer

A lightweight, browser-based tool for analyzing qPCR data. No installation required — just open the page and start uploading files.

**Live: https://kyo-g.github.io/qpcr-analyzer/**

## Features

- Upload one or multiple `.xlsx` / `.xls` result files
- Auto-detects the data table header row (compatible with different instrument software)
- Calculates ΔCt, ΔΔCt, and relative expression (2^−ΔΔCt)
- Highlights rows where SD exceeds the threshold or is missing (NaN)
- Rename gene names across all files to merge inconsistent labels (e.g. `gata3` vs `gata-3`)
- Drag to reorder files — analysis output follows the same order
- Filter results by gene
- Copy selection with Ctrl/Cmd+C (Excel-style range selection)
- Export results as `.xlsx`

## How to use

1. Open the [live page](https://kyo-g.github.io/qpcr-analyzer/)
2. Drag and drop your qPCR result files into the upload area, or click **＋** to browse
3. Select the **Housekeeping Gene** and optionally a **Control Sample**
4. Click **Analyze**
5. Use **Copy** or **Export** to get the results

## Input file format

The tool looks for a sheet named `Results` (falls back to the first sheet if not found), then scans for a header row containing `Sample Name` and `Target Name` columns. It also expects columns with `Mean` (Ct mean) and `SD` in their names.

This matches the default export format of Applied Biosystems instruments, but should work with other platforms that use similar column naming.

## Notes

- All processing happens locally in your browser — no data is uploaded to any server
- If the same gene appears under different names across files, use the **Gene Names** tags in the sidebar to rename and merge them before analyzing
