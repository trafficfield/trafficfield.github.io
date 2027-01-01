[![Traffic Field](banner.svg)](https://trafficfield.github.io/)

Traffic Field is a public, interactive benchmark for reconstructing traffic from sparse observations. With only a few stations reporting, how accurately can we estimate speed, density and flow elsewhere?

[Open Traffic Field](https://trafficfield.github.io/) · [Explore eight networks](https://trafficfield.github.io/?view=networks) · [Compare methods](https://trafficfield.github.io/?view=table&site=04&pct=20)

### Explore the benchmark

- Replay [Athens](https://trafficfield.github.io/?view=map&site=20181101&pct=5), [Chicago](https://trafficfield.github.io/?view=map&site=chicago&pct=20) or [PeMS08](https://trafficfield.github.io/?view=map&site=08&pct=20). Drag along a curve to move through the clip.
- Zoom in on [I-80 in Emeryville](https://trafficfield.github.io/?view=map&site=i80&pct=20). Switch between one and two reporting zones on the same six-lane freeway. [Compare 12 methods](https://trafficfield.github.io/?view=table&site=i80&pct=20) in this separate road pilot.
- Compare [five-minute speed changes on PEMS-BAY](https://trafficfield.github.io/?view=map&site=bay&pct=20&direction=159&frame=16&trace=change). Under *Location*, step between targets or switch back to *Values*. The network charts keep their original units and levels.
- Vary coverage from 5% to 60%. Choose *Fixed targets* to follow the same unobserved locations as coverage increases.
- Explore [station placement](https://trafficfield.github.io/?view=plots&panel=design). At 20% coverage, compare five layouts on the locations all five leave unobserved.
- Compare methods on the same observations. Scores pool full reporting periods across repeated layouts and training runs. These periods were examined during development. Additional comparisons are shown separately from the ranking.
- On five networks, compare [survey length and live coverage](https://trafficfield.github.io/?view=plots&panel=history). Switch to [training region](https://trafficfield.github.io/?view=plots&panel=history&lens=transfer) to keep local observations fixed and compare models trained locally or elsewhere. Both views use a separate development period.

The website includes the protocol, full-period results and 32-frame excerpts for eight benchmark networks and the I-80 pilot. Each replay shows a single layout and run. The I-80 pilot stays outside the eight-network ranking. On the regional US freeway networks, location numbers are display indices and reference values are rounded to two decimals. We are still deciding which research tools and implementations to release.

### Data credits

- I-80 · U.S. Department of Transportation, Federal Highway Administration (2016). [Next Generation Simulation (NGSIM) Vehicle Trajectories and Supporting Data](https://doi.org/10.21949/1504477). Provided by ITS DataHub via [Data.transportation.gov](https://data.transportation.gov/d/8ect-6jqj). We rasterized vehicle positions and aggregated lanes 1–6 into ten 45 m zones at five-second intervals. The I-80 excerpts and adaptations, including the reconstructed traffic states, are shared under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Map geometry is credited separately below.
- Data source: pNEUMA – open-traffic.epfl.ch. [Barmpounakis and Geroliminis](https://doi.org/10.1016/j.trc.2019.11.023), [dataset](https://zenodo.org/records/10491409), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Tracks were rasterized and aggregated into directional segments and time intervals.
- [Hong Kong Transport Department](https://data.gov.hk/en-data/dataset/hk-td-sm_4-traffic-data-strategic-major-roads), Government of the Hong Kong Special Administrative Region, [DATA.GOV.HK](https://data.gov.hk/en/terms-and-conditions). Readings were aggregated into five-minute intervals. The Government and relevant organisations retain intellectual property rights in their data.
- [Chicago Traffic Tracker](https://data.cityofchicago.org/d/4g9f-3jbs) · Chicago Department of Transportation. Bus GPS samples were aligned by segment and time. [City data terms](https://www.chicago.gov/city/en/narr/foia/data_disclaimer.html).
- California freeway observations from [Caltrans PeMS](https://pems.dot.ca.gov/). METR-LA via [IGNNK](https://github.com/Kaimaoge/IGNNK/tree/09fbcee3789de13ff2767f7244b9dcd81db12e90/data/metr), PEMS-BAY via [DCRNN](https://github.com/liyaguang/DCRNN), PeMS04 and PeMS08 via [ASTGNN](https://github.com/guoshnBJTU/ASTGNN). PeMS04 and PeMS08 station locations were inferred using [EvoXXLTraffic](https://huggingface.co/datasets/yind7/EvoXXLTraffic) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)).
- SEA-LOOP via [KITS](https://github.com/Sam1224/KITS). [Data provided by WSDOT](https://wsdot.wa.gov/about/policies/use-travel-information). Locations are approximated from mileposts.
- Map geometry derived from © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).

These excerpts are for research visualization. For source data and terms, use the original providers above.

<details>
<summary>City of Chicago notice</summary>

This site provides applications using data that has been modified for use from its original source, www.cityofchicago.org, the official website of the City of Chicago. The City of Chicago makes no claims as to the content, accuracy, timeliness, or completeness of any of the data provided at this site. The data provided at this site is subject to change at any time. It is understood that the data provided at this site is being used at one’s own risk.

</details>
