# Patient Data Cleaning

Cleaning a mock patient appointment dataset in Python (Google Colab).

> **Note:** All data in this project is mock data. It contains no real patient information.

## Project overview
This is my first data cleaning project. I took a messy appointment dataset of 20 records and cleaned it so it is ready for analysis, flagging problems instead of silently hiding them.

## Files
| File | Description |
|---|---|
| `patients_raw.csv` | Original messy data |
| `patients_clean_v2.csv` | Cleaned data with flag columns |
| `patients_data_cleaning.ipynb` | Notebook with all cleaning steps |

## What I cleaned
- **Duplicates:** removed duplicate records (patient IDs 5 and 15), leaving 18 rows
- **Dates:** standardised visit dates into one format (`VisitDateClean`); unreadable dates left blank
- **Phone numbers:** flagged invalid numbers (`PhoneValid`) and numbers shared by more than one patient (`PhoneShared`)
- **Fees:** flagged invalid or missing fees (`FeeValid`, `FeeMissing`) and filled them using a fixed fee per doctor (`FeeImputed`)
- **Unknown values:** left missing ages and names blank instead of guessing

## Fee imputation
Each doctor charges a fixed fee, so invalid or missing fees were filled using that doctor's usual amount:

| Doctor | Fee |
|---|---|
| Dr. Ako Adjei | 120 |
| Dr. Adjei Israel | 150 |
| Dr. Kwame Boateng | 200 |
| Dr. Nhyira Antwi | 250 |
| Dr. Andrew Stephenson | 300 |

## Flag columns
| Column | Meaning |
|---|---|
| `PhoneValid` | False if the phone number is not a valid format |
| `PhoneShared` | True if the number appears for more than one patient |
| `FeeValid` | False if the original fee was invalid |
| `FeeMissing` | True if the original fee was blank |
| `FeeImputed` | True if the fee was filled in by me |
| `Fee_raw` | The fee from the raw data converted to a number. Blank (NaN) where the fee was missing or could not be read as a number |

## Results
| Status | Appointments | Total fees billed |
|---|---|---|
| Cancelled | 1 | 200 |
| Completed | 8 | 1,620 |
| No-show | 1 | 120 |
| Scheduled | 8 | 1,590 |

*Total fees billed is the sum of listed fees, including imputed ones. It is not revenue.*

## Tools
Python, pandas, Google Colab

## Author
Apedo Gideon, Data Science and Analytics student at UMAT. [LinkedIn](https://www.linkedin.com/in/gideon-apedo-aa3b5239a)
