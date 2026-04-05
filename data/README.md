# Data

## Included Sample Files

| File | Rows | Description |
|------|------|-------------|
| `sisfall_sample50k.csv` | 50,000 | Stratified sample from full SisFall dataset |
| `sisfall_sample100k.csv` | 100,000 | Larger stratified sample |

Both files contain the following columns:

| Column | Description |
|--------|-------------|
| ActivityCode | Activity identifier (D01-D11 = ADL, F01-F15 = Fall) |
| SubjectID | Subject identifier (SA01-SA23) |
| TrialNo | Trial number (R01-R05) |
| ADXL_X/Y/Z | ADXL345 accelerometer readings |
| ITG_X/Y/Z | ITG3200 gyroscope readings |
| MMA_X/Y/Z | MMA8451Q accelerometer readings |
| is_fall | Label: 1 = Fall, 0 = ADL |

## Full Dataset

Download the complete SisFall dataset from:  
http://sistemic.udea.edu.co/en/research/projects/english-falls/

Extract to `data/SisFall_dataset/` with the original folder structure (SA01/, SA02/, ...).  
Then run `notebooks/data_preprocessing.ipynb` to generate the combined CSV.
