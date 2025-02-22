| Modsets          | 5mins | 15 mins | Notes |
|------------------|-------|---------|-------|
| ARIMA            | Done  | Done    | NA    |
| Exponential      | Done  | Done    | Performance ain't great    |
| EGARCH           | Done    | Done    | NA    |
| GARCH            | Done   | Done    | There is one extra run for 15mins GARCH (jobId 6600)|
| HARCH            | Done    | Done    | NA    |
| ARDL (Structural)| Take forever and ran out of mem all the time    | Done    | 15mins result is not good (only one patient)     |
* 05_arch is trained in 6 batches (vol (3 params) * mean (2 params)) and the results are concat together.
* 15_arch has 2 results. One has all the vol (3 of them) and an extra one with only GARCH and larger lags.

 
## Deep Learning Models
GridSearching a deep learning model probably doesn't really make sense:
Maybe use some pre-trained models (Foundation Forecasting Model) and do fine-tuning?

benchmark: [https://github.com/Nixtla/nixtla/tree/main/experiments/foundation-time-series-arena](https://github.com/Nixtla/nixtla/tree/main/experiments/foundation-time-series-arena)

The best model is highlighted in bold and the second best is underlined for ease of reference.
![image](https://github.com/user-attachments/assets/585fc869-2c0f-4670-978a-5e345f4ef993)

1. [HFTransformersForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.hf_transformers_forecaster.HFTransformersForecaster.html)
 -  It is currently only working for Informer, Autoformer, and TimeSeriesTransformer.
2. [ChronosForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.chronos.ChronosForecaster.html#chronosforecaster)
 - From Amazon. Born in March 2024
3. [MOIRAIForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.moirai_forecaster.MOIRAIForecaster.html)
 - Adapter for using MOIRAI Forecasters. Seems like a pretty new model. Born in May 2024.
4. [TimesFMForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.timesfm_forecaster.TimesFMForecaster.html)
 - From Google, zero-shot forecasting
5. [TinyTimeMixerForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.ttm.TinyTimeMixerForecaster.html)
 - From IBM, Zero-shot and fine-tunable