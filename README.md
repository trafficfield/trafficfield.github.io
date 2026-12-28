[![Traffic Field](banner.svg)](https://trafficfield.github.io/)

Traffic Field is a research project on how speed, density and flow vary across road networks over time.

### Reconstruction from sparse observations

How much can a few speed sensors tell us about traffic elsewhere in the network? The first benchmark compares reconstruction methods across eight networks, five levels of sensor coverage and three layouts. Each method sees the same sensors for a given comparison.

[View benchmark](https://trafficfield.github.io/) · [Replay Athens](https://trafficfield.github.io/?view=map&site=20181101&pct=5) · [Compare networks](https://trafficfield.github.io/?view=networks)

Replays show short excerpts from Athens and Hong Kong. Scores cover the full evaluation periods, which have been examined during development.

This repository contains the website and its display data only.

### Data credits

- Data source: pNEUMA – open-traffic.epfl.ch. [Barmpounakis and Geroliminis](https://doi.org/10.1016/j.trc.2019.11.023), [dataset](https://zenodo.org/records/10491409), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Tracks were rasterized and aggregated into directional segments and time intervals.
- [Hong Kong Transport Department](https://data.gov.hk/en-data/dataset/hk-td-sm_4-traffic-data-strategic-major-roads), Government of the Hong Kong Special Administrative Region, [DATA.GOV.HK](https://data.gov.hk/en/terms-and-conditions). Readings were aggregated into five-minute intervals. The Government and relevant organisations retain intellectual property rights in their data.
- Map geometry derived from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL](https://opendatacommons.org/licenses/odbl/1-0/). See the website for the remaining benchmark sources.
