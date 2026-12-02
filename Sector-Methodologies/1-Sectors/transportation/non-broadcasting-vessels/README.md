<img src="figures/logo.png" width="247" />

### Transportation sector: Emissions From Non-Broadcasting Vessels

**Gavin McDonald, Pol Carbó-Mestre, Olivier Deschenes, Jennifer Bone, E. Fernando Cagua, Anna Hughes, David Kroodsma, Fernando S. Paolo, Mark Powell, Zihan Wei, and Christopher Costello**

*All authors affiliated with Global Fishing Watch, emLab, and Climate TRACE*

V5.12.0, Nov. 2026

#### 1. Introduction

Shipping is a large and growing source of greenhouse gases and air pollutants. The Fourth IMO GHG Study estimated that total shipping—international, domestic and fishing—emitted 1,056 million tonnes of CO₂ in 2018 (1,076 million tonnes of CO₂e), about 2.9% of global anthropogenic CO₂ emissions, up from 2.76% in 2012 (Faber et al., 2020). Most bottom-up inventories behind figures like these rest on the Automatic Identification System (AIS): a vessel is included because it broadcasts its position, which allows its emissions to be estimated. However, there are cases where ships do not report their location, thereby creating gaps in emissions monitoring. Previous research has identified these gaps in shipping AIS broadcasting, where satellite imagery shows a substantial shortfall. Mapping coastal waters with Sentinel-1 (S1) Synthetic Aperture Radar (SAR) from 2017 to 2021, Paolo et al. (2024) found that 72-76% of industrial fishing vessels and 21-30% of transport and energy vessel activity did not appear in public tracking systems. Non-broadcasting vessels, often called "dark" vessels (Rowlands et al., 2019), burn fuel and emit like any other ship, but because they are invisible to AIS, their emissions are absent from published shipping inventories. The magnitude of that omission is unknown, and so is its trend: if dark vessel emissions evolve differently from those of AIS-broadcasting vessels, an inventory built on AIS alone will misstate not only the level of global shipping emissions but also how fast they are changing.

Global Fishing Watch (GFW) and the Environmental Markets Lab (emLab) team at the University of California, Santa Barbara (UCSB) are contributing new information to the shipping sector emissions estimates, in collaboration with OceanMind. This work provides emissions estimates for all vessels, as well as an emissions reduction strategy focused on port loitering and speed reduction. Vessels are grouped by how much information is available about them. 1) High-information vessels broadcast their position through the AIS and have characteristics such as size, engine power and vessel class available from commercial or official vessel registries. 2) Low-information vessels also broadcast through AIS, but have little or no registry information, so their characteristics are inferred using machine learning. 3) Very low-information vessels, those that are non-broadcasting, do not appear in AIS at all and are therefore detected using satellite imagery. Often called "dark" vessels, they go unobserved by conventional AIS-based monitoring, whether due to gaps in AIS reception, deliberate hiding of their activity, or because they are not required to carry AIS. At the time of this work, this is the first time that emissions have been estimated for the ocean-going dark fleet, allowing us to quantify a previously undisclosed source of emissions.

Here, we present a methodology that summarizes the data, approach, and resulting greenhouse gas (GHG) and non-GHG air pollutant shipping emission estimates for both broadcasting (high- and low-information) and non-broadcasting (very-low-information) vessels, as produced by the GFW and emLab team. For broadcasting vessels, our estimates are delivered to OceanMind, who uses them to add vessels missing from their own shipping dataset, mostly low-information vessels, before delivery to Climate TRACE. OceanMind's methodology "Domestic and International Shipping Emissions" (Mayes et al., 2026), hosted in the Climate TRACE [GitHub methodology repository](https://github.com/climatetracecoalition/emissions-methodology/tree/main/Sector-Methodologies/1-Sectors/transportation), describes how results from each organization were integrated to produce the AIS-based shipping sector emissions estimates. Our estimates for non-broadcasting vessels are delivered directly to Climate TRACE. Furthermore, we provide emissions reduction solutions (ERS), representing ways to mitigate emissions for the sector. For shipping, loitering outside ports was identified as a source of 'wasted' emissions, and mitigation options for this behavior were assessed. Specifically, a vessel speed reduction scenario was evaluated, in which vessels reduce cruising speed so that time otherwise spent loitering is instead absorbed into the voyage.

Please note that the methodology and results presented in this document represent emissions estimates based on the July 14, 2026 version (v20260714) of the AIS-based model and of the non-broadcasting fleet model. The GFW and UCSB team are continuously refining and improving the model’s methodology and emissions estimates. To see the most up-to-date version of the methodology and results, and also to read in more detail about the methods and data, please refer to our GitHub [notebook](https://emlab-ucsb.github.io/ocean-ghg/) (GFW and emLab, 2026) which we update regularly (please note that the methods and results in the notebook may be slightly different than what are presented in this document).

#### 2. Methodology

The following section describes the data and methods used to estimate GHG emissions from the vessel activity. It largely follows McDonald et al. (2026, under review), the associated manuscript describing this emissions inventory. The methodology here is presented in two parts (Figure 1): 1) the AIS-based emissions model and 2) the non-broadcasting fleet emissions model which uses Sentinel-1 (S1) Synthetic Aperture Radar (SAR) imagery to identify "dark" vessels.

While the focus of this methodology is to estimate emissions from non-broadcasting vessels, doing so requires four main steps: 1) modeling emissions from AIS-broadcasting vessels, 2) classifying S1 detections as broadcasting or non-broadcasting, 3) training machine learning models on the relationship between S1 detections and AIS-based emissions of broadcasting vessels, and 4) applying them to non-broadcasting detections to estimate their emissions (McDonald et al., 2026). Thus, in this document we present the methodology for modeling emissions from both AIS-broadcasting and non-broadcasting vessels, along with the results for each.

<img src="figures/figure1.png" width="624" />

**Figure 1.** GFW and emLab framework for estimating emissions using the AIS-based emissions model and the non-broadcasting emissions model.

#### 2.1 AIS-based emissions model description

The methodology uses an engineering bottom-up approach, based on vessel activity data from ships’ automatic identification system (AIS), which is required as a safety feature for most large vessels. Compliance issues and inadequate message reception can limit the availability of AIS data on vessel activity. The model also relies on vessel characteristics, such as vessel type and main engine power, compiled from a wide range of sources, as well as on a set of emission factors (Figure 1a, "Vessel characterization models"). This approach closely follows the methodology described in the 2020 International Maritime Organization’s (IMO) "Fourth Greenhouse Gas Study" (Faber et al., [2020](https://emlab-ucsb.github.io/ocean-ghg/references.html#ref-FourthIMOGHGStudy2020)) and the 2017 ICCT "Greenhouse Gas Emissions From Global Shipping" study (Olmer et al., [2017](https://emlab-ucsb.github.io/ocean-ghg/references.html#ref-Olmer2017Greenhouse)). Here we describe the model, and how it is applied to GFW activity and vessel characteristics data.

In overview, emissions are calculated from AIS data, where available, as follows:

1.  For each individual AIS message (i.e., each ping that broadcasts the vessel’s location, identity information, and a timestamp), we calculate the main engine power use and auxiliary engine power use for the time elapsed since the previous ping (Figure 1a, "Engine load", "Vessel operational mode" and "Energy use and fuel consumption").

2.  Using emissions factors (EFs) for main, auxiliary, and boiler engines for nine pollutants, including carbon dioxide (CO<sub>2</sub>), methane (CH<sub>4</sub>), nitrous oxide (N<sub>2</sub>O), nitrogen oxides (NOx), sulfur oxides (SOx), carbon monoxide (CO), particulate matter 10 (PM10), particulate matter 2.5 (PM2.5), and non-methane volatile organic compounds (NMVOC) we calculate the estimated emissions of each pollutant for each AIS ping for the main, auxiliary, and boiler engines (Figure 1a, "Emissions factors"). Emissions factors are corrected for reduced engine efficiency and increased emissions at low main engine loads, and lower sulfur fuel required by regulations after January 1, 2020.

3.  For each pollutant and each AIS ping, we sum the emissions estimate across the main, auxiliary, and boiler engines (Figure 1a, "Ping level emissions").

4.  With ping-level estimated emissions, we are then able to aggregate emissions estimates by vessel, by voyage, by port visit, by time, by space, etc (Figure 1b).

These data are then delivered to OceanMind, who integrates the low-information vessels absent from their shipping dataset before final delivery to Climate TRACE.

#### 2.2 AIS-based emissions model data

#### 2.2.1 Individual AIS messages

For AIS data, GFW relies on an automated pipeline for parsing, cleaning, augmenting, and publishing raw AIS data (Kroodsma et al., 2018), which provides a continuous record from 2015 to the present. We currently leverage the V4 version of the GFW data processing pipeline from February 2026 (GFW, [2026](https://globalfishingwatch.org/platform-update/version-4-data-pipeline-release/)). Using these data as our starting point, we are able to estimate emissions from all modeled pollutants for every single AIS message starting in 2015. These ping-level emissions can then later be aggregated as desired.

#### 2.2.2 Vessel characteristics

GFW has a comprehensive vessel characteristics database. The GFW vessel database provides metadata for all vessels detected in their AIS record. The information for each vessel is based on: 1) data purchased from S&P Global, a commercial provider of vessel registry and characteristics data; 2) where S&P Global data are not available, official registry information when available; or 3) algorithm-derived vessel characteristics such as vessel class, engine power, maximum speed, and gross tonnage, when S&P or registry data are not available (Kroodsma et al., [2018](https://emlab-ucsb.github.io/ocean-ghg/references.html#ref-kroodsma2018tracking)). The GFW vessel characteristics database leverages extensive work that has been done to scrape and aggregate many publicly available vessel registries (Park et al., [2023](https://emlab-ucsb.github.io/ocean-ghg/references.html#ref-park2023tracking)). We are currently using a cutting-edge version of this database, which uses a new random forest algorithm for inferring certain vessel characteristics when they are not available in S&P data or official vessel registries (vessel class, main engine power, maximum speed, length, gross tonnage, design speed, engine type, engine build-year).

#### 2.2.3 Voyages and port stays

GFW also produces a dataset that contains information for port-to-port voyages made by vessels. This table leverages extensive work done by the GFW team to: 1) define ports, 2) determine when vessels arrive at or depart from a port, 3) determine port stays that are defined as the period between a port arrival and port departure, and 4) determine voyages that are defined by a port departure and a port arrival (GFW, 2021). From January 2015 to September 2026, the data include 127,422,909 port visits by 789,113 vessels and 171,744,248 voyages by 792,161 vessels, across 14,703 ports. Our AIS-based emissions estimates cover a larger set of 864,738 vessels, including those whose emissions cannot be attributed to a port visit or voyage.

#### 2.3 Non-broadcasting ‘dark fleet’ emissions model

Non-broadcasting vessels have not been included in previous shipping emissions estimates, other than the earlier ratio-based estimates we delivered to Climate TRACE. This document describes an updated machine learning model, described in McDonald et al. (2026) and currently under peer review, that supersedes that approach. While growth is similar in both series, the new model's estimates are about a third lower than the ratio-based estimates previously delivered to Climate TRACE. The ratio-based approach overestimated emissions in the open ocean and was sensitive to short-term fluctuations in detection sampling and AIS matching. The new model only estimates emissions where there is detection information, either observed by S1 or inferred from it. This keeps the estimates grounded in the detection data, more conservative where satellite information is limited, and much more stable from month to month.

Throughout this document, we use "dark" or "non-broadcasting" emissions to refer to what McDonald et al. (2026) call "S1-unmatched" emissions: emissions from vessels detected by S1 that could not be matched to any AIS broadcast. This includes vessels that do not carry AIS at all, as well as vessels that do carry AIS but whose signal was not transmitted or received at the time of imaging. The term therefore describes the observational basis of the estimate rather than a distinct fleet of vessels: once a vessel adopts AIS and its signal is received, its emissions move from the dark estimate to the AIS-based estimate.

The dark vessel model uses SAR data to estimate non-broadcasting emissions from January 2017 to present. We use imagery from the European Space Agency (ESA) Copernicus Sentinel-1 (S1) mission, whose SAR instruments provide all-weather, day-and-night imagery of the Earth's surface. S1 operates as a constellation of two satellites in the same polar, sun-synchronous orbit, 180° out of phase. Each satellite repeats its ground track every 12 days, so a two-satellite constellation maps coastal waters approximately every 6 days. The satellites contributing to our record have changed over time. From 2017 to December 2021, imagery comes from Sentinel-1A (S1A) and Sentinel-1B (S1B). After S1B failed in December 2021, imagery came from S1A alone (January 2022 to June 2026). From July 2026, imagery comes from the two most recently operational satellites, Sentinel-1C (S1C) and Sentinel-1D (S1D). We use imagery from new satellites only once they are fully deployed and in routine operations within the constellation. The number of images per location therefore varies with the number of satellites in operation, as well as with mission priorities, latitude, and the overlap between adjacent passes. SAR detects vessels because it is sensitive to the metal hull of a ship, which produces a strong backscatter return against the water surface (Figure 2). Detection does not depend on AIS broadcasting: any vessel imaged during a S1 pass will backscatter the radar signal and appear in the resulting scene. At its 20 m resolution, S1 imagery allows us to detect, and estimate the length of, most vessels larger than about 15 m.

We use GFW’s S1 vessel detection dataset (Paolo et al., 2024) (Figure 1c, "S1 vessel detection model"). Before modeling, detections are filtered to remove: detections within 1 km of the shoreline, which reduces false positives from land-based objects along inaccurately defined or changing coastlines, repeated detections of likely fixed objects such as offshore infrastructure, detections in icy areas and other radar ambiguities. We also remove detections at known vessel anchorages (GFW, 2021), since vessels at anchor may not be actively emitting. These filters restrict which detections enter the models, not which emissions are estimated: the models are trained on AIS-based emissions that include activity in these areas, including vessels at berth. Detections shorter than the smallest AIS-broadcasting vessel of the same type (fishing or non-fishing) are also removed, and detections matched to vessels that are not in our AIS vessel database are treated as unmatched. The resulting dataset contains 34.2 million vessel detections from January 2017 to September 2026, from more than 990,000 S1 scenes, of which 15.8 million could not be matched to an AIS-broadcasting vessel.

S1 sampling effort varies widely across locations and months. Because S1 detections are anonymous, a vessel is detected again on every pass that images it, so raw detection counts rise with the number of overpasses. We therefore work with detection density: the number of detections in a pixel-month divided by the area of that pixel imaged by S1 that month, summed across scenes. The loss of the Sentinel-1B satellite in December 2021 provides a test of this normalization: it cut the area imaged by S1 by 39% from 2021 to 2022, but vessel detections per unit of imaged area changed by only 1.2%.

To estimate emissions from the dark fleet, we use the relationship between S1 vessel detections and our AIS-based emissions estimates. For every S1 detection, GFW has determined whether or not the vessel is matched to an AIS vessel that was broadcasting at the same location and time, using a probabilistic matching framework that considers AIS positions up to 12 hours before and after the image was acquired (Paolo et al., 2024), allowing us to determine the number of broadcasting and non-broadcasting vessels in a given location and time. In short, if an S1 vessel detection is matched to an AIS signal, it is classified as a broadcasting vessel. If it cannot be matched to an AIS signal, then it is considered a non-broadcasting vessel. We are also able to disaggregate these estimates by vessel type and size, since the GFW S1 model can determine if each dark fleet detection is a fishing or non-fishing vessel, and can also estimate the length of the detected vessel (Figure 1c, "Class model").

<img src="figures/figure2.png" width="624" />

**Figure 2.** Example of SAR scenes showing vessels as bright returns against smoother, darker water, in both open ocean and near land and port infrastructure. Image adapted from Chang et al. (2019).

Our approach for estimating emissions from the dark fleet is as follows. Rather than scaling AIS-based emissions by a dark-to-broadcasting ratio, as in our previous approach, we train random forest models that learn, from AIS-broadcasting vessels, how the density of S1 detections in a pixel-month relates to the total emissions in that pixel-month, and then apply that relationship to the density of unmatched detections:

1.  Grid the ocean to 1x1 degree pixels and use a monthly temporal aggregation unit, separately for fishing and non-fishing vessels.

2.  For each pixel-month and vessel type, count S1 detections in fixed length bins (ten 25 m bins for non-fishing vessels, from 0-25 m up to 225 m and over; five bins for fishing vessels, from 0-25 m up to 100 m and over), and convert these counts to detection densities by dividing by the S1 sampling effort (Figure 1c, "S1 detections dataset"). Length is used because it is a good proxy for main engine power, a primary determinant of emissions in the AIS-based model.

3.  Train an emissions regression random forest to predict log-transformed AIS-based CO<sub>2</sub> emissions in each pixel-month and vessel type from the density of matched S1 detections in each length bin, together with spatial features (e.g., depth, distance to shore, distance to the nearest port and to the top 20 container ports, ocean basin, pixel water area and water fraction), AIS reception features (e.g., message rates for AIS Class A and Class B transponders, and the share of messages received by terrestrial, satellite and dynamic receivers), and temporal features (month of year and the 2020 IMO sulfur cap) (Figure 1d, "Model features" and "CO2 emissions RF model"). Only pixel-months with AIS-based emissions and at least one matched detection are used for training.

4.  Train a hurdle model on S1-imaged pixel-months, consisting of a random forest classifier and a random forest regressor (Figure 1d, "S1 detections classification" and "S1 detections regression"). For each vessel type and length bin, the classifier predicts whether unmatched detections are present, and the regressor predicts their density (detections per km² imaged) where they are. Both use most of the spatial, AIS reception, and month-of-year features of the emissions regression model, along with features for the length bin, the total area of each pixel imaged by S1 over the training period (January 2017-September 2026), and the number of unique AIS-broadcasting vessels both in the pixel-month and globally, which capture trends in overall vessel activity.

5.  Direct estimation: for pixel-months imaged by S1, replace the matched detection densities with the observed unmatched detection densities, and use the emissions regression to predict dark CO<sub>2</sub> emissions (Figure 1d, "CO2 emissions RF model" with the "S1 detections dataset" input). Pixel-months that S1 imaged but in which it made no unmatched detections are assigned zero dark emissions.

6.  Indirect estimation: for pixel-months not imaged by S1 (either because no S1 scene covered them that month, or because they lie outside the S1 footprint entirely), use the detection classification and detection regression models to predict unmatched detection densities in each length bin, and pass these to the emissions regression to predict dark CO<sub>2</sub> emissions (Figure 1d, "Modeled S1 detections" input to the "CO2 emissions RF model").

7.  Convert dark CO<sub>2</sub> emissions to the other eight pollutants (CH₄, N₂O, NOx, SOx, CO, PM2.5, PM10 and NMVOC) using eight linear regressions fitted on AIS-based emissions (Figure 1d, "Regression for non-CO2 gases").

8.  This gives monthly, 1x1 degree gridded dark fleet emissions for all nine pollutants, globally, disaggregated by fishing and non-fishing vessels (Figure 1d, "S1-unmatched CO2 emissions" and "S1-unmatched non-CO2 emissions"). Adding these to the AIS-based estimates gives total emissions across the AIS-broadcasting and non-broadcasting fleets.

Most dark emissions are estimated directly from observed detections (Figure 3). Across 2017-2025, 95.2% of dark CO<sub>2</sub> emissions come from pixel-months that S1 imaged, which rely on the best-performing model (Section 3.2). A further 4.7% come from pixel-months inside the S1 footprint that were not imaged in that month, and only 0.1% from areas outside the S1 footprint entirely, since most vessels operating far offshore use AIS. This reflects the S1 observation strategy, which prioritizes coastal and shipping areas where vessel density is highest.

<img src="figures/figure3.png" width="414" />

**Figure 3.** Spatial coverage of the dark fleet emissions model, 2017-2025. Pixels are categorized by whether they fall inside or outside the S1 footprint and whether they were imaged by S1. A given pixel may be imaged in some months but not in others, while pixels outside the footprint have never been imaged. Only pixels with non-zero dark CO<sub>2</sub> emissions are shown.

The results are shared directly with Climate TRACE as a monthly global non-broadcasting emissions estimate, split into fishing and non-fishing subsectors and accompanied by monthly 1x1 degree gridded rasters, for each of our nine pollutants (unlike our AIS-broadcasting emissions estimates, which are first delivered to OceanMind who combines our estimates with theirs before delivering the final AIS-broadcasting emissions to Climate TRACE).

#### 2.4 Emissions Reduction Strategy

The emissions reduction strategy for this sector focuses on port loitering to show the potential emissions benefits of "Just in Time" arrivals. Loitering outside ports accounted for 7.15% of global shipping emissions in 2025, which sets an upper bound on what eliminating it could save. In a modeled speed reduction scenario, in which vessels slow their cruising speed so that part of the time otherwise spent loitering is absorbed into the voyage, 32.7% of loitering emissions would be avoided, equivalent to 2.34% of the sector’s total emissions. See [our methodology](https://emlab-ucsb.github.io/ocean-ghg-ct-ers/) for more details (GFW and emLab, 2026). As with our AIS-based emissions estimates, we share these results by vessel with OceanMind, who combine them with their own "Just in Time" estimates to produce the final ERS results delivered to Climate TRACE. Refer to OceanMind's methodology for the final results and further detail on the ERS applied to this sector, including their assessment of alternative fuels and energy sources (Mayes et al., 2026).

#### 2.5 Final emissions generated

We produce monthly emissions estimates for nine pollutants (CO2, CH4, N2O, NOx, SOx, CO, PM2.5, PM10 and NMVOC), along with CO2e totals, for two components:

-   AIS-broadcasting vessels (January 2015 - September 2026): Emissions are estimated for each AIS position, then aggregated by vessel, voyage and port visit. The model covers 864,738 vessels. These estimates are delivered to OceanMind, who integrate them into the domestic and international shipping dataset delivered to Climate TRACE (Section 2.1).

-   Non-broadcasting vessels (January 2017 - September 2026): Emissions are estimated on a monthly 1x1 degree grid, separately for fishing and non-fishing vessels, and delivered directly to Climate TRACE. Deliveries include monthly global totals for each subsector and monthly gridded rasters for each pollutant. They cannot be disaggregated by vessel, flag, voyage or port. Dark emissions are not estimated for 2015 and 2016, because S1constellation did not yet provide systematic coverage. Sentinel-1B was not fully operational until late 2016, and 2016 has about a third as many images as 2017. For those two years, only AIS-based emissions are available.

#### 3. Results

Both the AIS-based emissions estimates and the non-broadcasting emissions model correspond to version v20260714. An overview of our results is presented below.

#### 3.1 AIS emissions model validation

To validate the model that estimates emissions from AIS-broadcasting vessels, we used the CO<sub>2</sub> emissions data provided by the European Maritime Safety Agency (EMSA, [2025](https://data.europa.eu/data/datasets/co2-emissions-data?locale=en)), which is part of the monitoring, reporting, and verification program of carbon emissions from maritime transport (EU MRV), set by the [Regulation (EU) 2015/757](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02015R0757-20161216). Our model aligned well with the vessel-level EU validation data, achieving an R<sup>2</sup> of 0.84 across 27,657 observations (Figure 4). We also validated our model against a registered dataset of vessels' main engine fuel consumption, measured during sea trials over a 24 hour period, on a sample of 15,679 vessels, achieving an R<sup>2</sup> of 0.85. Details on this validation are presented in McDonald et al. (2026), currently under peer review.

<img src="figures/figure4.png" width="341" />

**Figure 4.** Comparison of annual vessel-level CO2 emissions estimated using our AIS-based model with published emissions from the EU MRV database (EMSA, 2025).

#### 3.2 Dark fleet emissions model validation

There is no existing dataset of measured emissions for vessels that do not use AIS, so the dark fleet model cannot be validated directly against observed dark fleet emissions. Instead, we test how well each of the three random forest models predicts out of sample using AIS-broadcasting vessels, whose emissions are known from our AIS-based model. We use two tests. The first (inside the S1 footprint) uses a stratified random 80/20 training/testing split. The second (a simulated outside-footprint test) assesses how well the models transfer to new areas, by training on pixels within 100 km of the nearest port and testing on pixels further offshore.

The emissions regression, which produces 95.2% of dark CO<sub>2</sub> emissions, performs well: inside the footprint it achieves an R<sup>2</sup> of 0.93 for CO<sub>2</sub>, with a total percent error of −8.3%, and R<sup>2</sup> between 0.87 and 0.95 across the other eight pollutants (Table 1). In the simulated outside-footprint test, R<sup>2</sup> is 0.74 for CO₂ and between 0.58 and 0.74 across pollutants. The detection models used for pixel-months not imaged by S1 perform less well, as expected: the detection classification model achieves an F1 score of 0.72 inside the footprint (0.48 in the simulated outside-footprint test), and the detection regression an R<sup>2</sup> of 0.72 (0.41). Because these models account for only 4.8% of dark emissions, their lower performance has a small effect on the totals. These metrics are for the delivered model, trained on January 2017 to September 2026 data. They differ slightly from those reported in McDonald et al. (2026), whose model was trained on 2017-2025 data.

**Table 1.** Out-of-sample performance of the dark fleet model for the delivered emissions regression, detection classification and detection regression models.

| **Model**                | **Pollutant** | **Metric**           | **Inside footprint** | **Outside footprint** |
|--------------------------|---------------|----------------------|----------------------|-----------------------|
| Emissions regression     | CO2           | R²                   | 0.93                 | 0.74                  |
| Emissions regression     | CH4           | R²                   | 0.90                 | 0.64                  |
| Emissions regression     | N2O           | R²                   | 0.94                 | 0.72                  |
| Emissions regression     | CO            | R²                   | 0.91                 | 0.64                  |
| Emissions regression     | NOx           | R²                   | 0.87                 | 0.58                  |
| Emissions regression     | SOx           | R²                   | 0.95                 | 0.74                  |
| Emissions regression     | PM2.5         | R²                   | 0.94                 | 0.66                  |
| Emissions regression     | PM10          | R²                   | 0.94                 | 0.66                  |
| Emissions regression     | NMVOC         | R²                   | 0.88                 | 0.61                  |
| Detection classification | \-            | Accuracy             | 0.92                 | 0.95                  |
| Detection classification | \-            | F1 score             | 0.72                 | 0.48                  |
| Detection classification | \-            | Precision            | 0.73                 | 0.52                  |
| Detection classification | \-            | Precision-recall AUC | 0.81                 | 0.49                  |
| Detection classification | \-            | Recall               | 0.72                 | 0.44                  |
| Detection classification | \-            | ROC AUC              | 0.95                 | 0.92                  |
| Detection regression     | \-            | R²                   | 0.72                 | 0.41                  |

The model rests on two key assumptions. First, it assumes that the relationship between S1 detections and emissions learned from broadcasting vessels also holds for non-broadcasting vessels of the same type and size, in the same place and time. This would not hold if non-broadcasting vessels use engines or fuels that differ systematically from the IMO emissions factors we use, which could bias dark emissions. Second, it assumes that non-broadcasting vessels split their activity between waters S1 observes and those it does not in the same way as broadcasting vessels.

#### 3.3 Time series of AIS-based and non-broadcasting emissions

Figure 5 shows global CO<sub>2</sub> emissions from AIS-broadcasting vessels (AIS-based) and from dark vessels detected by S1 (S1-unmatched), monthly from January 2017 to September 2026 (panel a), annually from 2017 to 2025 (panel b), and as the change in annual emissions relative to 2017 (panel c). The total CO<sub>2</sub> emissions estimate for 2025 is 1.45 billion metric tonnes, including 1.19 billion metric tonnes from AIS-broadcasting vessels and 262 million metric tonnes (Table 2) from dark vessels detected by S1. Of the AIS-based emissions, 86% (1.03 billion tonnes) can be attributed to a voyage or port visit and are included in the voyage- and port-visit-level records delivered to OceanMind. The remainder cannot be attributed, but is included in the totals reported here and in the AIS-based emissions used to train the dark fleet model. These total emissions increase over time, driven by steady growth in AIS-based emissions, while dark fleet emissions remain broadly stable, staying within about 8% of their 2017 level every year (and within 3% through 2021). Within each year, monthly emissions fluctuate in ways that reflect real changes in vessel activity, driven by factors such as holidays, seasonal weather and the timing of fishery openings, among others (Paolo et al., 2024).

<img src="figures/figure5.png" width="533" />

**Figure 5.** Global CO<sub>2</sub> emissions by data source: AIS-based (AIS-broadcasting vessels) and S1-unmatched (dark vessels detected by S1). (a) Monthly emissions, January 2017 to September 2026. (b) Annual emissions, 2017-2025. (c) Change in annual emissions relative to 2017.

**Table 2.** Summary of total global annual dark emissions estimates in tonnes (t) by pollutant.

| **year** | **CO2**     | **NOx**   | **SOx**   | **CH4** | **CO**  | **N2O** | **PM10** | **PM2.5** | **NMVOCS** |
|----------|-------------|-----------|-----------|---------|---------|---------|----------|-----------|------------|
| 2017     | 241,967,243 | 3,338,216 | 1,496,713 | 2,904   | 160,871 | 11,867  | 209,613  | 192,844   | 154,998    |
| 2018     | 238,154,419 | 3,287,447 | 1,473,082 | 2,860   | 158,373 | 11,681  | 206,346  | 189,838   | 152,691    |
| 2019     | 245,875,448 | 3,393,974 | 1,520,707 | 2,951   | 163,437 | 12,061  | 213,031  | 195,989   | 157,804    |
| 2020     | 244,961,023 | 3,087,846 | 376,783   | 2,773   | 154,778 | 11,915  | 116,153  | 106,860   | 146,698    |
| 2021     | 248,299,207 | 3,136,359 | 381,939   | 2,817   | 157,195 | 12,080  | 117,924  | 108,490   | 148,911    |
| 2022     | 260,543,999 | 3,348,796 | 400,847   | 3,007   | 167,484 | 12,701  | 125,310  | 115,285   | 158,387    |
| 2023     | 251,126,035 | 3,246,237 | 386,317   | 2,912   | 162,115 | 12,249  | 121,216  | 111,518   | 153,463    |
| 2024     | 251,690,760 | 3,260,545 | 387,096   | 2,921   | 162,593 | 12,279  | 121,575  | 111,849   | 154,249    |
| 2025     | 261,868,668 | 3,414,196 | 402,696   | 3,055   | 169,964 | 12,784  | 126,999  | 116,839   | 161,442    |

Other pollutants follow trends similar to those of CO<sub>2</sub>, with the exception of sulfur-bearing pollutants (Figure 6). SOx declines sharply in 2020 and remains well below its pre-2020 level, reflecting the IMO 2020 global sulfur cap. PM10 and PM2.5 exhibit a similar step change, although less pronounced, since only a portion of particulate matter originates from fuel sulfur. Both subsequently resume their upward trends as activity increases.

<img src="figures/figure6.png" width="418" />

**Figure 6**. Summary of total global annual emissions over time, by pollutant and fleet. All emissions units are in metric tonnes, disaggregated by AIS-based emissions (AIS-broadcasting vessels) and S1-unmatched emissions (dark vessels detected by S1), 2017-2025.

#### 3.4 Spatial maps of emissions

Figure 7 shows spatial maps of global CO2 emissions by the AIS-broadcasting fleet and by the dark fleet. For each 1x1 degree pixel (the spatial resolution of the dark fleet model), we sum CO2 emissions over 2025 and divide by the area of the pixel. AIS-based emissions follow the major shipping lanes across the open ocean and concentrate around ports and along busy coastlines. Dark emissions are concentrated in coastal waters, particularly in East and Southeast Asia, which account for nearly half (47%) of dark CO2 in 2025, followed by the Mediterranean and northern Europe, and are close to zero along the open ocean shipping lanes, where most vessels broadcast AIS. Emissions missing from AIS-based inventories are therefore concentrated in coastal waters, where they can represent a large share of the local total.

<img src="figures/figure7.png" width="457" />

**Figure 7**. Map of 2025 CO<sub>2</sub> emissions, aggregated across all vessel classes, at 1x1 degree spatial resolution, in tonnes per km², from AIS-broadcasting vessels (top) and dark vessels detected by S1 (bottom).

#### 4. Discussion and Conclusion

Our model provides unprecedented coverage of global shipping, including vessels with little information publicly available. This includes vessels that broadcast AIS but are not found in public vessel information databases, and vessels that are not detected using AIS ("dark" vessels). Our model can provide results in near real time for vessels broadcasting AIS, and our sector-leading vessel characteristics database allows maximal coverage of low information vessels. Future refinements discussed below should improve the accuracy and vessel coverage of estimated emissions.

Some of our key findings so far include:

-   Maritime vessels' CO<sub>2</sub> emissions have grown about 36% between 2017 and 2025. This is about four times faster than global CO<sub>2</sub> emissions across all sectors, and seven to nine times faster than emissions from other transportation sectors, over the years covered by the EDGAR (2017-2024) and CEDS (2017-2023) inventories (Crippa et al., 2025; Hoesly et al., 2018).

-   The broadcasting and non-broadcasting vessels we detected and modeled were responsible for about 1.45 billion tonnes of CO<sub>2</sub> emissions in 2025.

-   The vast majority of emissions were by vessels that use AIS to broadcast their positions (82% in 2025), but understanding dark vessel activity is critical to estimating the total emissions and especially to estimating the change in emissions. Emissions from dark vessels remained broadly stable over 2017-2025, staying within about 8% of their 2017 level in every year, while emissions from vessels with AIS increased by about 44% over the same time period. Because a vessel’s emissions move from the dark estimate to the AIS-based estimate once it adopts AIS, an AIS-only inventory is likely to overstate growth: AIS data alone show a 2017-2025 increase 8.2 percentage points larger than the combined series (44.3% vs. 36.1%).

-   Dark fleet emissions are concentrated in coastal waters, particularly in East and Southeast Asia (47% of dark CO2 in 2025), the Mediterranean and northern Europe, and are close to zero in the major open-ocean shipping lanes, where large AIS-broadcasting vessels dominate. In 2025, 35% of CO<sub>2</sub> emissions from fishing vessels and 17% from non-fishing vessels came from dark detections.

#### 4.1 AIS-based model: areas of potential refinement

We have identified a number of areas for potential model refinement. They are mostly related to the need for improved vessel characteristics metadata:

1.  Vessel classification: Continue to align GFW vessel classes with IHS vessel classes: Some GFW and IHS vessel classes are currently categorized slightly differently (for example, those related to passenger vessels), meaning that we need to translate and aggregate certain information that is provided by the ICCT and IMO for IHS vessel classes (i.e., auxiliary engine power by vessel type) into the GFW vessel classes.

2.  Vessel size units conversion: The inclusion of the four operational phases requires the use of auxiliary engine and boiler energy demand values by vessel size. This entails setting unit conversion expressions that can be refined to better capture energy demand, especially those for TEU, DWT, and CBM conversion.

3.  Draft correction factor: Currently, we use the same draft correction factor for all vessels. This single draft correction factor is currently an average of vessel class-specific correction factors, weighted by the total emissions by each vessel class. Future model iterations could use vessel specific draft factors.

4.  LNG-fueled vessels: No vessel is currently assigned LNG emissions factors, because the only per-vessel fuel-type field available to us is a model prediction whose performance we do not trust, and assigning LNG factors from unreliable labels risks large CH<sub>4</sub> errors (LNG-Otto methane slip is nearly three orders of magnitude above oil-engine CH<sub>4</sub>). The consequence is that the \~3,250 genuinely LNG- or boil-off-fueled vessels (\~0.4% of the fleet by count, more by activity) receive oil or turbine factors: CH<sub>4</sub> is understated (no methane slip) and CO<sub>2</sub> and SOx slightly overstated for these vessels. A registry-based fuel-type and engine-type assignment is a planned follow-up.

5.  Turbine SFC: We use the gas-turbine SFC row of Table 19 in Faber et al. (2020) for all turbine vessels, although registry turbine vessels skew toward steam turbines. Splitting steam versus gas turbines is a deferred refinement.

6.  Exotic fuels: Vessels using fuels without published factor columns (methanol, LPG, ethane, hydrogen, ammonia, nuclear; \~850 vessels) inherit standard oil or turbine factors.

7.  PM low-load treatment: PM10 and PM2.5 emissions factors are derived from fuel consumption and fuel sulfur content, like those for CO<sub>2</sub> and SOx. However, at main engine loads below 20%, they are adjusted with the US EPA's low-load correction factors rather than with the load-dependent fuel consumption correction used for CO2 and SOx. This hybrid approach follows EPA practice, but a single, fully fuel-based low-load treatment would be more consistent.

8.  Vessel-class-weighted fuel mix: The blend is applied uniformly to every oil/reciprocating vessel, from trawlers to VLCCs. A natural refinement is to weight the blend components by vessel class and size (large ocean-going classes skew residual fuel pre-2020 and VLSFO post-2020; fishing vessels and small craft skew distillate), or by a registry-based fuel-type assignment once a trusted source is available.

#### 4.2 Dark fleet model: areas of potential refinement

We have identified several areas for potential refinement of the dark fleet emissions model.

1.  Emissions factors for non-broadcasting vessels: The model assumes that non-broadcasting vessels have the same relationship between size and emissions as broadcasting vessels of the same type in the same place and time. Where vessel-level information on engine and fuel type becomes available, it could be used to test and refine this assumption.

2.  Double counting during AIS gaps: Up to 9.5% of dark CO<sub>2</sub> emissions may duplicate AIS-based emissions from broadcasting vessels missed by the detection-AIS matching during AIS gaps (about 1.9% of combined AIS-based and dark CO<sub>2</sub> emissions over 2017-2025; McDonald et al., 2026). Improving the matching, or adjusting the estimates for missed matches, would reduce this.

3.  Small and non-metal vessels: Neither AIS nor S1 observes very small vessels (under about 15 m) well, and S1 rarely detects wooden or fiberglass hulls. Vessels missed by both systems are absent from our estimates, which are therefore likely an underestimate of total emissions.

4.  Areas not imaged by S1: The detection models used for pixel-months that S1 did not image perform less well than the emissions regression, particularly offshore. These areas account for 4.8% of dark emissions, but additional imagery or model features could improve them.

5.  Sentinel-2 data: Currently, we use S1 SAR data for our dark fleet emissions estimates. We tested extending this methodology to also incorporate Sentinel-2 (S2) optical imagery data. However, differences in detection capacity, coverage and noise, prevent a direct integration of S2 with S1. Future work should focus on combining both datasets to complement each other’s strengths.

#### Supplemental Metadata

**Table 3**. General dataset information for emissions from AIS-broadcasting and dark vessels.

<table><thead><tr class="header"><th><strong>General Description</strong></th><th><em><strong>Definition</strong></em></th></tr></thead><tbody><tr class="odd"><td>Sector Definition</td><td><blockquote><p><em>Shipping</em></p></blockquote></td></tr><tr class="even"><td>UNFCCC sector equivalent</td><td><blockquote><p><em>1.A.3.d Domestic Navigation, 1.C.3 Other, International Navigation</em></p></blockquote></td></tr><tr class="odd"><td>Temporal Coverage</td><td><blockquote><p><em>AIS-based emissions: January 1, 2015 to September 30, 2026; Dark vessel emissions: Jan 1, 2017-September 30, 2026</em></p></blockquote></td></tr><tr class="even"><td>Temporal Resolution</td><td><blockquote><p><em>Monthly</em></p></blockquote></td></tr><tr class="odd"><td>Data format(s)</td><td><blockquote><p><em>CSV; GeoTIFF rasters for the gridded non-broadcasting estimates</em></p></blockquote></td></tr><tr class="even"><td>Coordinate Reference System</td><td><blockquote><p><em>EPSG:4326, decimal degrees</em></p></blockquote></td></tr><tr class="odd"><td>Number of vessels available for download and percent of global emissions (as of September 2026)</td><td><blockquote><p><em>AIS-broadcasting vessels: 864,738 unique vessels across 235 unique flags and 171,744,248 distinct trips and 127,422,909 unique port visits. Dark fleet emissions estimates are global, split into fishing and non-fishing subsectors and available as monthly 1x1 degree grids, and cannot be disaggregated by vessel, flag, trip, or port visit.</em></p></blockquote></td></tr><tr class="even"><td>What emissions factors were used?</td><td><blockquote><p><em>Faber et al., 2020; Olmer et al., 2017. Non-broadcasting emissions are predicted from AIS-based emissions</em></p></blockquote></td></tr><tr class="odd"><td>What is the difference between a "null/none/nan" vs "0" data field</td><td><blockquote><p><em>"0" values are for true non-existent emissions. If we know that the sector has emissions for that specific gas, but the gas was not modeled, this is represented by "NULL/none/nan"</em></p></blockquote></td></tr><tr class="even"><td>total_CO2e_100yrGWP and total_CO2e_20yrGWP conversions</td><td><blockquote><p><em>Climate TRACE uses IPCC AR6 CO2e GWPs.<br />
CO2e conversion guidelines are here:<br />
<a href="https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_FullReport_small.pdf">https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_FullReport_small.pdf</a></em></p></blockquote></td></tr></tbody></table>

**Table 4**. AIS-based and dark fleet estimates, confidence, and uncertainty. High- and low-information vessels are AIS-broadcasting vessels with more or less publicly available information on vessel characteristics. Very-low-information vessels are dark (non-broadcasting) vessels detected by Sentinel-1 but not matched to any AIS broadcast.

<table><thead><tr class="header"><th><strong>Data attribute</strong></th><th><strong>Confidence</strong></th><th><strong>Uncertainty</strong></th></tr></thead><tbody><tr class="odd"><td>asset_identifier</td><td>Very high</td><td>NULL</td></tr><tr class="even"><td>asset_name</td><td><p>Very high (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>NULL</td></tr><tr class="odd"><td>type</td><td><p>Very high (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>NULL</td></tr><tr class="even"><td>capacity</td><td><p>Very high (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>capacity_factor</td><td><p>Very high (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>activity</td><td>Very high</td><td>Standard deviation</td></tr><tr class="odd"><td>CO2_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>CH4_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>N2O_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>SOX_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>NOX_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>CO_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>PM2_5_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>PM10_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>NMVOC_emissions_factor</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>CO2_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>CH4_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>N2O_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>SOX_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>NOX_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>CO_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>PM2_5_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>PM10_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>NMVOC_emissions</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="odd"><td>total_CO2e_100yrGWP</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr><tr class="even"><td>total_CO2e_20yrGWP</td><td><p>Medium (high-information vessels)</p><p>Low (low-information vessels)</p><p>Very low (very-low-information vessels)</p></td><td>Standard deviation</td></tr></tbody></table>

**Permissions and Use:** All Climate TRACE data is freely available under the Creative Commons Attribution 4.0 International Public License, unless otherwise noted below.

> **Data citation format:**
>
> McDonald, G., Carbó-Mestre, P., Deschenes, O., Bone, J., Cagua, E. F., Hughes, A., Kroodsma, D., Paolo, F. S., Powell, M., Wei, Z., and Costello, C. (2026). *Transportation sector: Emissions From Non-Broadcasting Vessels.* Global Fishing Watch, USA, Climate TRACE Emissions Inventory. https://climatetrace.org \[Accessed date\]

**Geographic boundaries and names (iso3\_country data attribute):** The depiction and use of boundaries, geographic names and related data shown on maps and included in lists, tables, documents, and databases on Climate TRACE are generated from the Global Administrative Areas (GADM) project (Version 4.1 released on 16 July 2022) along with their corresponding ISO3 codes, and with the following adaptations:

-   HKG (China, Hong Kong Special Administrative Region) and MAC (China, Macao Special Administrative Region) are reported at GADM level 0 (country/national);

-   Kosovo has been assigned the ISO3 code ‘XKX’;

-   XCA (Caspian Sea) has been removed from GADM level 0 and the area assigned to countries based on the extent of their territorial waters;

-   XAD (Akrotiri and Dhekelia), XCL (Clipperton Island), XPI (Paracel Islands) and XSP (Spratly Islands) are not included in the Climate TRACE dataset;

-   ZNC name changed to ‘Turkish Republic of Northern Cyprus’ at GADM level 0;

-   The borders between India, Pakistan and China have been assigned to these countries based on GADM codes Z01 to Z09.

The above usage is not warranted to be error free and does not imply the expression of any opinion whatsoever on the part of Climate TRACE Coalition and its partners concerning the legal status of any country, area or territory or of its authorities, or concerning the delimitation of its borders.

**Disclaimer:** The emissions provided for this sector are our current best estimates of emissions, and we are committed to continually increasing the accuracy of the models on all levels. Please review our terms of use and the sector-specific methodology documentation before using the data. If you identify an error or would like to participate in our data validation process, please [contact us](mailto:coalition@climatetrace.org).

#### References

1.  Chang, Y. L., A. Anagaw, L. Chang, Y. C. Wang, C. Y. Hsiao, and W. H. Lee. 2019. "Ship detection based on YOLOv2 for SAR imagery." *Remote Sensing* 11 (7): 786. [https://doi.org/10.3390/rs11070786](https://doi.org/10.3390/rs11070786).

2.  Crippa, M., et al. 2025. *GHG Emissions of All World Countries – 2025*. JRC Science for Policy Report KJ-01-25-450-EN-N. Luxembourg: Publications Office of the European Union. [https://publications.jrc.ec.europa.eu/repository/handle/JRC143227](https://publications.jrc.ec.europa.eu/repository/handle/JRC143227).

3.  European Maritime Safety Agency (EMSA). 2025. *CO₂ Emissions Data from Maritime Transport*. [https://data.europa.eu/data/datasets/co2-emissions-data?locale=en](https://data.europa.eu/data/datasets/co2-emissions-data?locale=en).

4.  Faber, J., S. Hanayama, S. Zhang, P. Pereda, B. Comer, E. Hauerhof, et al. 2020. *Fourth IMO GHG Study 2020*. London: International Maritime Organization.

5.  Global Fishing Watch (GFW). 2021. *Anchorages, Ports and Voyages Data*. [https://globalfishingwatch.org/datasets-and-code-anchorages/](https://globalfishingwatch.org/datasets-and-code-anchorages/).

6.  Global Fishing Watch (GFW). 2026. *Version 4 Data Pipeline Release*. [https://globalfishingwatch.org/platform-update/version-4-data-pipeline-release/](https://globalfishingwatch.org/platform-update/version-4-data-pipeline-release/).

7.  Global Fishing Watch and Environmental Markets Lab. 2026. *Quantifying Ocean-Based Greenhouse Gas Emissions*. Accessed September 29, 2026. [https://emlab-ucsb.github.io/ocean-ghg/](https://emlab-ucsb.github.io/ocean-ghg/).

8.  Hoesly, R. M., et al. 2018. "Historical (1750–2014) anthropogenic emissions of reactive gases and aerosols from the Community Emissions Data System (CEDS)." *Geoscientific Model Development* 11: 369–408. [https://doi.org/10.5194/gmd-11-369-2018](https://doi.org/10.5194/gmd-11-369-2018).

9.  Kroodsma, D. A., J. Mayorga, T. Hochberg, N. A. Miller, K. Boerder, F. Ferretti, A. Wilson, et al. 2018. "Tracking the global footprint of fisheries." *Science* 359 (6378): 904–908. [https://doi.org/10.1126/science.aao5646](https://doi.org/10.1126/science.aao5646).

10. Mayes, B., T. Thomas, M. Masanova, M. Tuckerman, M. Powell, D. Knights, M. Schofield, and T. Mackereth. 2026. *Transportation Sector: Domestic and International Shipping Emissions*. OceanMind, UK, and University of Minnesota, USA. Climate TRACE Emissions Inventory. [https://climatetrace.org](https://climatetrace.org).

11. McDonald, G., P. Carbó-Mestre, O. Deschenes, J. Bone, E. F. Cagua, A. Hughes, D. Kroodsma, F. S. Paolo, M. Powell, Z. Wei, and C. Costello. 2026. "Quantifying comprehensive marine vessel emissions using satellite data fusion." Manuscript under review.

12. Olmer, N., B. Comer, B. Roy, X. Mao, and D. Rutherford. 2017. *Greenhouse Gas Emissions from Global Shipping, 2013–2015: Detailed Methodology*. Washington, DC: International Council on Clean Transportation.

13. Paolo, F. S., D. Kroodsma, J. Raynor, T. Hochberg, P. Davis, J. Cleary, L. Marsaglia, S. Orofino, C. Thomas, and P. Halpin. 2024. "Satellite mapping reveals extensive industrial activity at sea." *Nature* 625: 85–91. [https://doi.org/10.1038/s41586-023-06825-8](https://doi.org/10.1038/s41586-023-06825-8).

14. Park, J., J. Van Osdel, J. Turner, C. M. Farthing, N. A. Miller, H. L. Linder, G. O. Crespo, G. Carmine, and D. A. Kroodsma. 2023. "Tracking elusive and shifting identities of the global fishing fleet." *Science Advances* 9 (3): eabp8200. [https://doi.org/10.1126/sciadv.abp8200](https://doi.org/10.1126/sciadv.abp8200).

15. Rowlands, G., J. Brown, B. Soule, P. Trueba Boluda, and A. D. Rogers. 2019. "Satellite surveillance of fishing vessel activity in the Ascension Island exclusive economic zone and marine protected area." *Marine Policy* 101: 39–50. [https://doi.org/10.1016/j.marpol.2018.11.006](https://doi.org/10.1016/j.marpol.2018.11.006).
