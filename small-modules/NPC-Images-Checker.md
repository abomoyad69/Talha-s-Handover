# NPC Images Checker

A Python script that verifies the existence of images referenced in an Excel file and generates a detailed report. It was made for the images issue at NPC, almost 2k images went missing and this is the script that validates which is missing and which is not.

## What it does

1. Reads an Excel file containing image references and related data
2. Checks if each referenced image exists in the specified directory
3. Generates a new Excel report with:
   - All original data
   - Image existence status (YES/NO)
   - Color coding (green for existing, red for missing)
   - Summary statistics

## Summary Statistics

The report includes:
- Total number of records
- Number of missing images
- Number of unique children with missing images

## Configuration

The script uses these paths:
- Input Excel: `data/data.xlsx`
- Images folder: `data/images`
- Output file: `check_results.xlsx`

## Output Format

The results are saved in an Excel file with:
- Text formatting for ID columns
- Color-coded status column (green = exists, red = missing)
- Summary rows at the bottom