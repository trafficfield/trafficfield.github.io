[![Traffic Field](banner.svg)](https://trafficfield.github.io/)

How much can a few sensors tell us about speed, density and flow across a road network? Traffic Field starts with a benchmark for reconstructing current traffic conditions from sparse observations.

[Open Traffic Field](https://trafficfield.github.io/) · [Compare eight networks](https://trafficfield.github.io/?view=networks) · [Explore the figures](https://trafficfield.github.io/?view=plots&site=04)

### Using the benchmark

- Replay [Athens](https://trafficfield.github.io/?view=map&site=20181101&pct=5) or [Hong Kong](https://trafficfield.github.io/?view=map&site=hk&pct=20) to see where estimates differ from measurements. Each excerpt shows one sensor layout and one run.
- Compare methods on the same observations. Scores pool the full reporting periods across repeated layouts and training runs. These periods were examined during development.
- Vary coverage from 5% to 60% across random, dispersed and clustered layouts. Choose *Fixed targets* to follow the same unobserved locations as coverage increases.

This repository contains the English website and the data needed to display its results. The research code and model weights remain private.

### Data credits

- Data source: pNEUMA – open-traffic.epfl.ch. [Barmpounakis and Geroliminis](https://doi.org/10.1016/j.trc.2019.11.023), [dataset](https://zenodo.org/records/10491409), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Tracks were rasterized and aggregated into directional segments and time intervals.
- [Hong Kong Transport Department](https://data.gov.hk/en-data/dataset/hk-td-sm_4-traffic-data-strategic-major-roads), Government of the Hong Kong Special Administrative Region, [DATA.GOV.HK](https://data.gov.hk/en/terms-and-conditions). Readings were aggregated into five-minute intervals. The Government and relevant organisations retain intellectual property rights in their data.
- Map geometry derived from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL](https://opendatacommons.org/licenses/odbl/1-0/). See the website for the remaining benchmark sources.
