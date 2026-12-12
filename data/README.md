# Data README
 
See the main `README.md` for the project overview and data source.
 
## Files
 
- `original_MATA-D_v9.xlsx`: the original MATA-D.
- `original_MATA-D_v9_qualitative.csv`: only the comments included in the original MATA-D instead of the incident counts and the `Blame` variable added by the authors for the analysis.
- `clean_MATA-D_v9.csv`: the cleaned data used in our analysis (231 incidents), made by `data_cleaning.ipynb`.
- `data_cleaning.ipynb`: the script used to clean the data.
 
## Codebook
 
Variables in `clean_MATA-D_v9.csv`:
 
| Variable | Description | Values |
|---|---|---|
| `Incident Id` | Incident ID from the original MATA-D. Some IDs are skipped because 7 incidents were removed during cleaning since they were coded as not applicable for blame (0, meaning an external cause such as a natural disaster) or were missing a year. | Integer, 1–238 |
| `Industry` | Industry where the accident happened | String |
| `Year` | Year the accident happened | Integer, 1953–2013 |
| `Human Errors` | Number of human-related error factors tallied for the incident | Integer, 0 or more |
| `Machine Errors` | Number of technology/equipment-related error factors tallied for the incident | Integer, 0 or more |
| `Organization Errors` | Number of organization-related error factors tallied for the incident | Integer, 0 or more |
| `Human Error Proportion` | Human Errors / (Human + Machine + Organization Errors) | Float, 0–1 |
| `Blame` | Degree of human blame in the accident's comments (added by us) | 1 = Low; tech/system failures were the main cause, and the human could not reasonably be expected to act differently<br>2 = Medium; a roughly equal mix of human and tech/system causes<br>3 = High; a human mistake was the main cause, and acting differently would have fully prevented the incident |
 
