# NetFlow v2 intrusion-detection data, split into small parts

The NF-UNSW-NB15-v2 network-flow dataset is one 442 MB CSV file, which is too large for a normal GitHub upload. This repository holds it as 46 smaller files of 10 MB or less, plus the feature list.

## What is in `data/`

| File | Contents |
|---|---|
| `NF-UNSW-NB15-v2_part01.csv` to `NF-UNSW-NB15-v2_part46.csv` | 2,390,275 flow records in total. Every part repeats the header row, so each part opens on its own. |
| `NetFlow_v2_Features_part01.csv` | Names and descriptions of the NetFlow v2 features (small, kept as one part). |

Rows are in the original order, with no row changed, added or removed. The parts add up to exactly the original record count.

## Put the parts back together

Python with pandas:

```python
import glob, pandas as pd
parts = sorted(glob.glob("data/NF-UNSW-NB15-v2_part*.csv"))
df = pd.concat((pd.read_csv(p) for p in parts), ignore_index=True)
print(df.shape)   # (2390275, ...)
```

Windows Command Prompt, one file with a single header:

```
cd data
copy /b NF-UNSW-NB15-v2_part01.csv + NF-UNSW-NB15-v2_part02.csv ...
```

Linux or macOS:

```
head -n 1 data/NF-UNSW-NB15-v2_part01.csv > full.csv
tail -q -n +2 data/NF-UNSW-NB15-v2_part*.csv >> full.csv
```

## Source and credit

This is a re-split of a public research dataset, not original data. The flows come from the UNSW-NB15 capture (Moustafa and Slay, 2015) and the NetFlow v2 version prepared by Sarhan, Layeghy and Portmann. Please cite the original authors and check their terms before reuse or redistribution:

- Moustafa, N., Slay, J. "UNSW-NB15: a comprehensive data set for network intrusion detection systems." MilCIS, 2015.
- Sarhan, M., Layeghy, S., Portmann, M. "Towards a standard feature set for network intrusion detection system datasets." Mobile Networks and Applications, 2022.

Prepared by Fahimuddin Shaik for intrusion-detection research.
