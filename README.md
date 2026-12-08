# DM2026-Kelompok 3-Idx Composite Research
Temporal Stability Analysis and Structural Dynamics of Stock Clusters on the Indonesia Stock Exchange Using Rolling-Window K-Medoids

## Anggota Kelompok
- Wunsun Tarniho (2024133006)
- Nando Agdana Syahputra (2024133008)

## Abstract
Analyzing dynamic risk regimes in emerging stock markets requires robust unsupervised learning frameworks capable of handling skewed return distributions and extreme price outliers. This study investigates the temporal stability and structural evolution of stock clusters on the Indonesia Stock Exchange using a rolling-window K-Medoids clustering approach. Daily open, high, low, and close price records from 973 listed issuers across 1,200 trading days (November 2021 to November 2026) were segmented into 229 overlapping quarterly windows. Following liquidity filtering, five statistical and intraday volatility features were extracted, winsorized, and normalized using a global robust scaler. Partitioning around medoids with Euclidean distance identified three optimal global clusters representing low volatility (54.3%), medium volatility (21.9%), and high volatility (23.9%) regimes. Temporal consistency yielded a moderate-to-high mean adjusted Rand index of 0.5521, while weekly Markov transition analysis showed high persistence in the low volatility cluster (86.3%).

## Dataset
Daily open, high, low, and close price records from 973 listed issuers across 1,200 trading days (November 2021 to November 2026). The dataset is took from yahoo finance using yfinance library in python.

## Results
- The rolling-window K-Medoids clustering approach is a robust and effective method for analyzing dynamic risk regimes in emerging stock markets.
- The approach is able to identify three optimal global clusters representing low volatility (54.3%), medium volatility (21.9%), and high volatility (23.9%) regimes.
- The approach is able to yield a moderate-to-high mean adjusted Rand index of 0.5521, while weekly Markov transition analysis showed high persistence in the low volatility cluster (86.3%).

## Methodology
- Rolling-window 
- K-Medoids clustering
- Markov transition analysis
- Global robust scaler
- Mean adjusted Rand index

## Conclusion
- The rolling-window K-Medoids clustering approach is a robust and effective method for analyzing dynamic risk regimes in emerging stock markets.
- The approach is able to identify three optimal global clusters representing low volatility (54.3%), medium volatility (21.9%), and high volatility (23.9%) regimes.
- The approach is able to yield a moderate-to-high mean adjusted Rand index of 0.5521, while weekly Markov transition analysis showed high persistence in the low volatility cluster (86.3%).

# How to Run the Code

Using google colab, you can run the code by clicking the following link: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zNMBG9-kccGXuVqB5hXsBsIlVOiRUAht?usp=sharing)

1. Upload OHLC_BEI_5_Tahun.xlsx to your file directory in google colab /content/drive/MyDrive/OHLC_BEI_5_Tahun.xlsx
2. Install dependencies kmedoids by running the following command: !pip install kmedoids in colab terminal
3. Run the code step by step

## Reference
- [K-Medoids Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMedoids.html)
- [Mean Adjusted Rand Index](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html)
- [Markov Transition Analysis](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html)
- [Global Robust Scaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.RobustScaler.html)
- [Rolling-Window](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rolling.html)
- [YFinance](https://pypi.org/project/yfinance/)
- [Pandas](https://pandas.pydata.org/)
- [Numpy](https://numpy.org/)

## Target Journal
Journal of Applied Research and Technology (JART) — Instituto de Ciencias Aplicadas y Tecnología (ICAT), Universidad Nacional Autónoma de México (UNAM) (Terindeks Scopus; e-ISSN: 2448-6736).
