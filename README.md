# Real-time sentiment analysis of Vietnamese hotel reviews

Finds which aspects of a hotel a Vietnamese review mentions and whether each is positive, neutral or negative (aspect-category sentiment analysis), then serves predictions through a Kafka and Spark streaming dashboard. Team course project.

## Results

Macro-averaged scores (%) on the VLSP 2018 hotel dataset, from Table III of [the report](ACSA%20hotel/Big_data.pdf):

| Model | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| BiLSTM + PhoW2V | 36.85 | 34.77 | 34.78 |
| Multilingual BERT | 47.09 | 47.69 | 46.08 |
| PhoBERT | 50.93 | 47.99 | 48.21 |
| XLM-RoBERTa | 53.82 | 50.73 | 50.18 |
| **PhoBERTv2 with word segmentation** | **56.81** | **53.96** | **53.48** |

With PhoBERTv2, F1 is 81.10 for positive, 61.88 for negative and only 21.43 for neutral, the rarest label.

## Files

- [`ACSA hotel/bigdata.ipynb`](ACSA%20hotel/bigdata.ipynb): preprocessing, training and streaming code
- `ACSA hotel/preprocessed_hotel/`: prepared splits in Hugging Face `datasets` format (`datasets.load_from_disk`)
- [`ACSA hotel/Big_data.pdf`](ACSA%20hotel/Big_data.pdf): report in Vietnamese

## Limitations

Neutral opinions are mostly missed. The streaming system ran as a course demo; its throughput and latency were not measured.

## Authors

Nguyễn Hoàng Quý, Trương Phước Bảo Khanh. University of Information Technology, VNU-HCM.
