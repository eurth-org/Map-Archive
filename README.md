<div align="center">

# Eurth Map Archive

**The official map archive of the planet Eurth**

Geological and geophysical map sheets of the Ionian Geological Survey (IGS), climate plates of the
Ionian Oceanic and Atmospheric Administration (IOAA) and the reference maps of Eurth

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
![IGS sheets](https://img.shields.io/badge/IGS%20sheets-17-1f4e79.svg)
![IOAA plates](https://img.shields.io/badge/IOAA%20plates-33-0b6e99.svg)
![Eurth maps](https://img.shields.io/badge/Eurth%20maps-1-2e7d32.svg)

</div>

---

## Contents

- [About](#about)
- [Repository structure](#repository-structure)
- [Ionian Geological Survey (IGS)](#ionian-geological-survey-igs)
- [Ionian Oceanic and Atmospheric Administration (IOAA)](#ionian-oceanic-and-atmospheric-administration-ioaa)
- [Eurth reference maps](#eurth-reference-maps)
- [Technical specifications](#technical-specifications)
- [Using the overlays](#using-the-overlays)
- [Source code and data](#source-code-and-data)
- [How to cite](#how-to-cite)
- [License](#license)

## About

This repository holds the published, print-ready editions of the thematic maps of Eurth. Each map
is issued in three forms:

| Form | Purpose |
|---|---|
| **Map** | The complete sheet, in the style of a national survey publication: main map, explanation, tables and title block. |
| **Overlay** | The map content alone, on a transparent background, registered to the Eurth base map so it can be laid over the political map. |
| **PSD** | Layered Photoshop files of the sheet and of the overlay, for editing and for switching single layers on and off. |

The maps are derived from physically based models (plate kinematics, heat flow, energy balance,
resource models calibrated to the Earth) and from the lore of the Eurth community. They are
fictional; any resemblance to the Earth is by design of the models.

## Repository structure

```
Map-Archive/
├── IGS/
│   ├── Map/        Map sheets (PNG)
│   ├── Overlay/    Transparent overlays (PNG)
│   └── PSD/        Layered sheets and overlays (PSD)
├── IOAA/
│   ├── Map/        Climate Atlas plates (PNG)
│   ├── Overlay/    Transparent overlays (PNG)
│   └── PSD/        Layered plates and overlays (PSD)
├── Eurth/
│   ├── Map/        Reference maps of Eurth (PNG)
│   ├── Overlay/    Transparent overlays (PNG)
│   └── PSD/        Layered maps and overlays (PSD)
├── docs/
│   └── earth_scientific_sources.md   Earth publications behind the maps' citations
├── LICENSE
└── README.md
```

## Ionian Geological Survey (IGS)

Scientific Investigations Map (SIM) series, 2026.

| Sheet | Title | Map | Overlay | PSD (sheet, overlay) |
|---|---|---|---|---|
| SIM 2026–1 | Tectonic Map of Eurth | [`igs_tectonic_map_eurth.png`](IGS/Map/igs_tectonic_map_eurth.png)<br>[`igs_tectonic_map_eurth_flat.png`](IGS/Map/igs_tectonic_map_eurth_flat.png) | [`eurth_tectonic_overlay.png`](IGS/Overlay/eurth_tectonic_overlay.png) | [`Eurth_Tectonic_Map_IGS_Relief_Flat.psd`](IGS/PSD/Eurth_Tectonic_Map_IGS_Relief_Flat.psd)<br>[`Eurth_Tectonic_Overlay.psd`](IGS/PSD/Eurth_Tectonic_Overlay.psd) |
| SIM 2026–2 | Volcanic Activity Map of Eurth | [`igs_volcanic_activity_map_eurth.png`](IGS/Map/igs_volcanic_activity_map_eurth.png) | [`eurth_volcanic_overlay.png`](IGS/Overlay/eurth_volcanic_overlay.png) | [`Eurth_Volcanic_Activity_Map_IGS.psd`](IGS/PSD/Eurth_Volcanic_Activity_Map_IGS.psd)<br>[`Eurth_Volcanic_Overlay.psd`](IGS/PSD/Eurth_Volcanic_Overlay.psd) |
| SIM 2026–3 | Heat Flow Map of Eurth | [`igs_heat_flow_map_eurth.png`](IGS/Map/igs_heat_flow_map_eurth.png) | [`eurth_heat_flow_overlay.png`](IGS/Overlay/eurth_heat_flow_overlay.png) | [`Eurth_Heat_Flow_Map_IGS.psd`](IGS/PSD/Eurth_Heat_Flow_Map_IGS.psd)<br>[`Eurth_Heat_Flow_Overlay.psd`](IGS/PSD/Eurth_Heat_Flow_Overlay.psd) |
| SIM 2026–4 | Seismicity and Seismic Hazard Map of Eurth | [`igs_seismic_hazard_map_eurth.png`](IGS/Map/igs_seismic_hazard_map_eurth.png) | [`eurth_seismic_hazard_overlay.png`](IGS/Overlay/eurth_seismic_hazard_overlay.png) | [`Eurth_Seismic_Hazard_Map_IGS.psd`](IGS/PSD/Eurth_Seismic_Hazard_Map_IGS.psd)<br>[`Eurth_Seismic_Hazard_Overlay.psd`](IGS/PSD/Eurth_Seismic_Hazard_Overlay.psd) |
| SIM 2026–5 | Age of the Ocean Floor of Eurth | [`igs_ocean_floor_age_map_eurth.png`](IGS/Map/igs_ocean_floor_age_map_eurth.png) | [`eurth_ocean_floor_age_overlay.png`](IGS/Overlay/eurth_ocean_floor_age_overlay.png) | [`Eurth_Ocean_Floor_Age_Map_IGS.psd`](IGS/PSD/Eurth_Ocean_Floor_Age_Map_IGS.psd)<br>[`Eurth_Ocean_Floor_Age_Overlay.psd`](IGS/PSD/Eurth_Ocean_Floor_Age_Overlay.psd) |
| SIM 2026–6 | Magnetic Anomaly Map of Eurth | [`igs_magnetic_anomaly_map_eurth.png`](IGS/Map/igs_magnetic_anomaly_map_eurth.png) | [`eurth_magnetic_anomaly_overlay.png`](IGS/Overlay/eurth_magnetic_anomaly_overlay.png) | [`Eurth_Magnetic_Anomaly_Map_IGS.psd`](IGS/PSD/Eurth_Magnetic_Anomaly_Map_IGS.psd)<br>[`Eurth_Magnetic_Anomaly_Overlay.psd`](IGS/PSD/Eurth_Magnetic_Anomaly_Overlay.psd) |
| SIM 2026–7 | Tsunami Hazard Map of Eurth | [`igs_tsunami_hazard_map_eurth.png`](IGS/Map/igs_tsunami_hazard_map_eurth.png) | [`eurth_tsunami_hazard_overlay.png`](IGS/Overlay/eurth_tsunami_hazard_overlay.png) | [`Eurth_Tsunami_Hazard_Map_IGS.psd`](IGS/PSD/Eurth_Tsunami_Hazard_Map_IGS.psd)<br>[`Eurth_Tsunami_Hazard_Overlay.psd`](IGS/PSD/Eurth_Tsunami_Hazard_Overlay.psd) |
| SIM 2026–8 | Geologic Map of Eurth | [`igs_geologic_map_eurth.png`](IGS/Map/igs_geologic_map_eurth.png) | [`eurth_geologic_overlay.png`](IGS/Overlay/eurth_geologic_overlay.png) | [`Eurth_Geologic_Map_IGS.psd`](IGS/PSD/Eurth_Geologic_Map_IGS.psd)<br>[`Eurth_Geologic_Overlay.psd`](IGS/PSD/Eurth_Geologic_Overlay.psd) |
| SIM 2026–9 | Geologic Provinces of Eurth | [`igs_geologic_provinces_eurth.png`](IGS/Map/igs_geologic_provinces_eurth.png) | [`eurth_geologic_provinces_overlay.png`](IGS/Overlay/eurth_geologic_provinces_overlay.png) | [`Eurth_Geologic_Provinces_Map_IGS.psd`](IGS/PSD/Eurth_Geologic_Provinces_Map_IGS.psd)<br>[`Eurth_Geologic_Provinces_Overlay.psd`](IGS/PSD/Eurth_Geologic_Provinces_Overlay.psd) |
| SIM 2026–10 | Crustal Thickness of Eurth | [`igs_crustal_thickness_map_eurth.png`](IGS/Map/igs_crustal_thickness_map_eurth.png) | [`eurth_crustal_thickness_overlay.png`](IGS/Overlay/eurth_crustal_thickness_overlay.png) | [`Eurth_Crustal_Thickness_Map_IGS.psd`](IGS/PSD/Eurth_Crustal_Thickness_Map_IGS.psd)<br>[`Eurth_Crustal_Thickness_Overlay.psd`](IGS/PSD/Eurth_Crustal_Thickness_Overlay.psd) |
| SIM 2026–11 | Gravity Anomalies of Eurth (free-air) | [`igs_gravity_anomaly_map_eurth.png`](IGS/Map/igs_gravity_anomaly_map_eurth.png) | [`eurth_gravity_anomaly_overlay.png`](IGS/Overlay/eurth_gravity_anomaly_overlay.png) | [`Eurth_Gravity_Anomaly_Map_IGS.psd`](IGS/PSD/Eurth_Gravity_Anomaly_Map_IGS.psd)<br>[`Eurth_Gravity_Anomaly_Overlay.psd`](IGS/PSD/Eurth_Gravity_Anomaly_Overlay.psd) |
| SIM 2026–12 | Sediment Thickness of Eurth | [`igs_sediment_thickness_map_eurth.png`](IGS/Map/igs_sediment_thickness_map_eurth.png) | [`eurth_sediment_thickness_overlay.png`](IGS/Overlay/eurth_sediment_thickness_overlay.png) | [`Eurth_Sediment_Thickness_Map_IGS.psd`](IGS/PSD/Eurth_Sediment_Thickness_Map_IGS.psd)<br>[`Eurth_Sediment_Thickness_Overlay.psd`](IGS/PSD/Eurth_Sediment_Thickness_Overlay.psd) |
| SIM 2026–13 | Mineral Resources of Eurth | [`igs_mineral_resources_map_eurth.png`](IGS/Map/igs_mineral_resources_map_eurth.png) | [`eurth_mineral_resources_overlay.png`](IGS/Overlay/eurth_mineral_resources_overlay.png) | [`Eurth_Mineral_Resources_Map_IGS.psd`](IGS/PSD/Eurth_Mineral_Resources_Map_IGS.psd)<br>[`Eurth_Mineral_Resources_Overlay.psd`](IGS/PSD/Eurth_Mineral_Resources_Overlay.psd) |
| SIM 2026–14a | Oil and Gas of Eurth | [`igs_oil_gas_map_eurth.png`](IGS/Map/igs_oil_gas_map_eurth.png) | [`eurth_oil_gas_overlay.png`](IGS/Overlay/eurth_oil_gas_overlay.png) | [`Eurth_Oil_Gas_Map_IGS.psd`](IGS/PSD/Eurth_Oil_Gas_Map_IGS.psd)<br>[`Eurth_Oil_Gas_Overlay.psd`](IGS/PSD/Eurth_Oil_Gas_Overlay.psd) |
| SIM 2026–14b | Coal, Uranium and Thorium of Eurth | [`igs_coal_uranium_map_eurth.png`](IGS/Map/igs_coal_uranium_map_eurth.png) | [`eurth_coal_uranium_overlay.png`](IGS/Overlay/eurth_coal_uranium_overlay.png) | [`Eurth_Coal_Uranium_Map_IGS.psd`](IGS/PSD/Eurth_Coal_Uranium_Map_IGS.psd)<br>[`Eurth_Coal_Uranium_Overlay.psd`](IGS/PSD/Eurth_Coal_Uranium_Overlay.psd) |
| SIM 2026–15 | Geothermal Resources of Eurth | [`igs_geothermal_map_eurth.png`](IGS/Map/igs_geothermal_map_eurth.png) | [`eurth_geothermal_overlay.png`](IGS/Overlay/eurth_geothermal_overlay.png) | [`Eurth_Geothermal_Map_IGS.psd`](IGS/PSD/Eurth_Geothermal_Map_IGS.psd)<br>[`Eurth_Geothermal_Overlay.psd`](IGS/PSD/Eurth_Geothermal_Overlay.psd) |
| SIM 2026–16 | Hydrogeological Map of Eurth | [`igs_hydrogeology_map_eurth.png`](IGS/Map/igs_hydrogeology_map_eurth.png) | [`eurth_hydrogeology_overlay.png`](IGS/Overlay/eurth_hydrogeology_overlay.png) | [`Eurth_Hydrogeology_Map_IGS.psd`](IGS/PSD/Eurth_Hydrogeology_Map_IGS.psd)<br>[`Eurth_Hydrogeology_Overlay.psd`](IGS/PSD/Eurth_Hydrogeology_Overlay.psd) |

SIM 2026–1 is issued with shaded relief and in a flat edition. Sheets 2026–13 to 2026–16 show
identified resources and reserves by nation, calibrated to Earth totals.

## Ionian Oceanic and Atmospheric Administration (IOAA)

*Climate Atlas of Eurth*, Department of Environment. Normals 1991–2020.

| Plate | Title | Map | Overlays | PSD (plate, overlays) |
|---|---|---|---|---|
| 1a | Temperature: annual mean and annual range | [`ioaa_plate1a_temperature_annual.png`](IOAA/Map/ioaa_plate1a_temperature_annual.png) | [`ioaa_plate1a_ann_overlay.png`](IOAA/Overlay/ioaa_plate1a_ann_overlay.png) (annual mean)<br>[`ioaa_plate1a_range_overlay.png`](IOAA/Overlay/ioaa_plate1a_range_overlay.png) (annual range) | [`IOAA_Plate_1a_Temperature_Annual_Map.psd`](IOAA/PSD/IOAA_Plate_1a_Temperature_Annual_Map.psd)<br>[`IOAA_Plate_1a_Temperature_Annual_Ann_Overlay.psd`](IOAA/PSD/IOAA_Plate_1a_Temperature_Annual_Ann_Overlay.psd)<br>[`IOAA_Plate_1a_Temperature_Annual_Range_Overlay.psd`](IOAA/PSD/IOAA_Plate_1a_Temperature_Annual_Range_Overlay.psd) |
| 1b | Temperature: January and July | [`ioaa_plate1b_temperature_jan_jul.png`](IOAA/Map/ioaa_plate1b_temperature_jan_jul.png) | [`ioaa_plate1b_jan_overlay.png`](IOAA/Overlay/ioaa_plate1b_jan_overlay.png) (January)<br>[`ioaa_plate1b_jul_overlay.png`](IOAA/Overlay/ioaa_plate1b_jul_overlay.png) (July) | [`IOAA_Plate_1b_Temperature_Jan_Jul_Map.psd`](IOAA/PSD/IOAA_Plate_1b_Temperature_Jan_Jul_Map.psd)<br>[`IOAA_Plate_1b_Temperature_Jan_Jul_Jan_Overlay.psd`](IOAA/PSD/IOAA_Plate_1b_Temperature_Jan_Jul_Jan_Overlay.psd)<br>[`IOAA_Plate_1b_Temperature_Jan_Jul_Jul_Overlay.psd`](IOAA/PSD/IOAA_Plate_1b_Temperature_Jan_Jul_Jul_Overlay.psd) |
| 1c | Temperature: extremes | [`ioaa_plate1c_temperature_extremes.png`](IOAA/Map/ioaa_plate1c_temperature_extremes.png) | [`ioaa_plate1c_tmax_overlay.png`](IOAA/Overlay/ioaa_plate1c_tmax_overlay.png) (mean daily maximum, warmest month)<br>[`ioaa_plate1c_tmin_overlay.png`](IOAA/Overlay/ioaa_plate1c_tmin_overlay.png) (mean daily minimum, coldest month) | [`IOAA_Plate_1c_Temperature_Extremes_Map.psd`](IOAA/PSD/IOAA_Plate_1c_Temperature_Extremes_Map.psd)<br>[`IOAA_Plate_1c_Temperature_Extremes_Tmax_Overlay.psd`](IOAA/PSD/IOAA_Plate_1c_Temperature_Extremes_Tmax_Overlay.psd)<br>[`IOAA_Plate_1c_Temperature_Extremes_Tmin_Overlay.psd`](IOAA/PSD/IOAA_Plate_1c_Temperature_Extremes_Tmin_Overlay.psd) |
| 2a | Precipitation: annual total | [`ioaa_plate2a_precipitation_annual.png`](IOAA/Map/ioaa_plate2a_precipitation_annual.png) | [`ioaa_plate2a_precipitation_overlay.png`](IOAA/Overlay/ioaa_plate2a_precipitation_overlay.png) (annual precipitation)<br>[`ioaa_plate2a_aridity_overlay.png`](IOAA/Overlay/ioaa_plate2a_aridity_overlay.png) (aridity) | [`IOAA_Plate_2a_Precipitation_Annual_Map.psd`](IOAA/PSD/IOAA_Plate_2a_Precipitation_Annual_Map.psd)<br>[`IOAA_Plate_2a_Precipitation_Annual_Precipitation_Overlay.psd`](IOAA/PSD/IOAA_Plate_2a_Precipitation_Annual_Precipitation_Overlay.psd)<br>[`IOAA_Plate_2a_Precipitation_Annual_Aridity_Overlay.psd`](IOAA/PSD/IOAA_Plate_2a_Precipitation_Annual_Aridity_Overlay.psd) |
| 2b | Precipitation: seasonality | [`ioaa_plate2b_precipitation_seasonality.png`](IOAA/Map/ioaa_plate2b_precipitation_seasonality.png) | [`ioaa_plate2b_si_overlay.png`](IOAA/Overlay/ioaa_plate2b_si_overlay.png) (seasonality index)<br>[`ioaa_plate2b_wet_overlay.png`](IOAA/Overlay/ioaa_plate2b_wet_overlay.png) (wettest month)<br>[`ioaa_plate2b_jan_overlay.png`](IOAA/Overlay/ioaa_plate2b_jan_overlay.png) (January)<br>[`ioaa_plate2b_jul_overlay.png`](IOAA/Overlay/ioaa_plate2b_jul_overlay.png) (July) | [`IOAA_Plate_2b_Precipitation_Seasonality_Map.psd`](IOAA/PSD/IOAA_Plate_2b_Precipitation_Seasonality_Map.psd)<br>[`IOAA_Plate_2b_Precipitation_Seasonality_Si_Overlay.psd`](IOAA/PSD/IOAA_Plate_2b_Precipitation_Seasonality_Si_Overlay.psd)<br>[`IOAA_Plate_2b_Precipitation_Seasonality_Wet_Overlay.psd`](IOAA/PSD/IOAA_Plate_2b_Precipitation_Seasonality_Wet_Overlay.psd)<br>[`IOAA_Plate_2b_Precipitation_Seasonality_Jan_Overlay.psd`](IOAA/PSD/IOAA_Plate_2b_Precipitation_Seasonality_Jan_Overlay.psd)<br>[`IOAA_Plate_2b_Precipitation_Seasonality_Jul_Overlay.psd`](IOAA/PSD/IOAA_Plate_2b_Precipitation_Seasonality_Jul_Overlay.psd) |
| 2c | Precipitation: groundwater recharge | [`ioaa_plate2c_groundwater_recharge.png`](IOAA/Map/ioaa_plate2c_groundwater_recharge.png) | [`ioaa_plate2c_recharge_overlay.png`](IOAA/Overlay/ioaa_plate2c_recharge_overlay.png) (recharge)<br>[`ioaa_plate2c_aquifers_overlay.png`](IOAA/Overlay/ioaa_plate2c_aquifers_overlay.png) (aquifer renewal) | [`IOAA_Plate_2c_Groundwater_Recharge_Map.psd`](IOAA/PSD/IOAA_Plate_2c_Groundwater_Recharge_Map.psd)<br>[`IOAA_Plate_2c_Groundwater_Recharge_Recharge_Overlay.psd`](IOAA/PSD/IOAA_Plate_2c_Groundwater_Recharge_Recharge_Overlay.psd)<br>[`IOAA_Plate_2c_Groundwater_Recharge_Aquifers_Overlay.psd`](IOAA/PSD/IOAA_Plate_2c_Groundwater_Recharge_Aquifers_Overlay.psd) |
| 3a | Pressure and winds: sea-level pressure and the ITCZ | [`ioaa_plate3a_pressure_itcz.png`](IOAA/Map/ioaa_plate3a_pressure_itcz.png) | [`ioaa_plate3a_jan_overlay.png`](IOAA/Overlay/ioaa_plate3a_jan_overlay.png) (January)<br>[`ioaa_plate3a_jul_overlay.png`](IOAA/Overlay/ioaa_plate3a_jul_overlay.png) (July) | [`IOAA_Plate_3a_Pressure_ITCZ_Map.psd`](IOAA/PSD/IOAA_Plate_3a_Pressure_ITCZ_Map.psd)<br>[`IOAA_Plate_3a_Pressure_ITCZ_Jan_Overlay.psd`](IOAA/PSD/IOAA_Plate_3a_Pressure_ITCZ_Jan_Overlay.psd)<br>[`IOAA_Plate_3a_Pressure_ITCZ_Jul_Overlay.psd`](IOAA/PSD/IOAA_Plate_3a_Pressure_ITCZ_Jul_Overlay.psd) |
| 3b | Pressure and winds: surface winds | [`ioaa_plate3b_surface_winds.png`](IOAA/Map/ioaa_plate3b_surface_winds.png) | [`ioaa_plate3b_jan_overlay.png`](IOAA/Overlay/ioaa_plate3b_jan_overlay.png) (January)<br>[`ioaa_plate3b_jul_overlay.png`](IOAA/Overlay/ioaa_plate3b_jul_overlay.png) (July) | [`IOAA_Plate_3b_Surface_Winds_Map.psd`](IOAA/PSD/IOAA_Plate_3b_Surface_Winds_Map.psd)<br>[`IOAA_Plate_3b_Surface_Winds_Jan_Overlay.psd`](IOAA/PSD/IOAA_Plate_3b_Surface_Winds_Jan_Overlay.psd)<br>[`IOAA_Plate_3b_Surface_Winds_Jul_Overlay.psd`](IOAA/PSD/IOAA_Plate_3b_Surface_Winds_Jul_Overlay.psd) |
| 3c | Pressure and winds: upper atmosphere and wind energy | [`ioaa_plate3c_upper_wind_energy.png`](IOAA/Map/ioaa_plate3c_upper_wind_energy.png) | [`ioaa_plate3c_jan_overlay.png`](IOAA/Overlay/ioaa_plate3c_jan_overlay.png) (250 hPa, January)<br>[`ioaa_plate3c_jul_overlay.png`](IOAA/Overlay/ioaa_plate3c_jul_overlay.png) (250 hPa, July)<br>[`ioaa_plate3c_wind100_overlay.png`](IOAA/Overlay/ioaa_plate3c_wind100_overlay.png) (wind at 100 m) | [`IOAA_Plate_3c_Upper_Wind_Energy_Map.psd`](IOAA/PSD/IOAA_Plate_3c_Upper_Wind_Energy_Map.psd)<br>[`IOAA_Plate_3c_Upper_Wind_Energy_Jan_Overlay.psd`](IOAA/PSD/IOAA_Plate_3c_Upper_Wind_Energy_Jan_Overlay.psd)<br>[`IOAA_Plate_3c_Upper_Wind_Energy_Jul_Overlay.psd`](IOAA/PSD/IOAA_Plate_3c_Upper_Wind_Energy_Jul_Overlay.psd)<br>[`IOAA_Plate_3c_Upper_Wind_Energy_Wind100_Overlay.psd`](IOAA/PSD/IOAA_Plate_3c_Upper_Wind_Energy_Wind100_Overlay.psd) |
| 4a | Sea temperature: sea surface temperature | [`ioaa_plate4a_sst.png`](IOAA/Map/ioaa_plate4a_sst.png) | [`ioaa_plate4a_ann_overlay.png`](IOAA/Overlay/ioaa_plate4a_ann_overlay.png) (annual)<br>[`ioaa_plate4a_feb_overlay.png`](IOAA/Overlay/ioaa_plate4a_feb_overlay.png) (February)<br>[`ioaa_plate4a_aug_overlay.png`](IOAA/Overlay/ioaa_plate4a_aug_overlay.png) (August)<br>[`ioaa_plate4a_anom_overlay.png`](IOAA/Overlay/ioaa_plate4a_anom_overlay.png) (anomaly and currents) | [`IOAA_Plate_4a_SST_Map.psd`](IOAA/PSD/IOAA_Plate_4a_SST_Map.psd)<br>[`IOAA_Plate_4a_SST_Ann_Overlay.psd`](IOAA/PSD/IOAA_Plate_4a_SST_Ann_Overlay.psd)<br>[`IOAA_Plate_4a_SST_Feb_Overlay.psd`](IOAA/PSD/IOAA_Plate_4a_SST_Feb_Overlay.psd)<br>[`IOAA_Plate_4a_SST_Aug_Overlay.psd`](IOAA/PSD/IOAA_Plate_4a_SST_Aug_Overlay.psd)<br>[`IOAA_Plate_4a_SST_Anom_Overlay.psd`](IOAA/PSD/IOAA_Plate_4a_SST_Anom_Overlay.psd) |
| 4b | Sea temperature: currents, gyres and upwelling | [`ioaa_plate4b_currents.png`](IOAA/Map/ioaa_plate4b_currents.png) | [`ioaa_plate4b_currents_overlay.png`](IOAA/Overlay/ioaa_plate4b_currents_overlay.png) (currents and gyres)<br>[`ioaa_plate4b_upwelling_overlay.png`](IOAA/Overlay/ioaa_plate4b_upwelling_overlay.png) (upwelling and fronts) | [`IOAA_Plate_4b_Currents_Map.psd`](IOAA/PSD/IOAA_Plate_4b_Currents_Map.psd)<br>[`IOAA_Plate_4b_Currents_Currents_Overlay.psd`](IOAA/PSD/IOAA_Plate_4b_Currents_Currents_Overlay.psd)<br>[`IOAA_Plate_4b_Currents_Upwelling_Overlay.psd`](IOAA/PSD/IOAA_Plate_4b_Currents_Upwelling_Overlay.psd) |
| 4c | Sea temperature: deep circulation, salinity and fisheries | [`ioaa_plate4c_deep_salinity_fisheries.png`](IOAA/Map/ioaa_plate4c_deep_salinity_fisheries.png) | [`ioaa_plate4c_salinity_overlay.png`](IOAA/Overlay/ioaa_plate4c_salinity_overlay.png) (salinity)<br>[`ioaa_plate4c_deep_overlay.png`](IOAA/Overlay/ioaa_plate4c_deep_overlay.png) (deep circulation)<br>[`ioaa_plate4c_fisheries_overlay.png`](IOAA/Overlay/ioaa_plate4c_fisheries_overlay.png) (fisheries) | [`IOAA_Plate_4c_Deep_Salinity_Fisheries_Map.psd`](IOAA/PSD/IOAA_Plate_4c_Deep_Salinity_Fisheries_Map.psd)<br>[`IOAA_Plate_4c_Deep_Salinity_Fisheries_Salinity_Overlay.psd`](IOAA/PSD/IOAA_Plate_4c_Deep_Salinity_Fisheries_Salinity_Overlay.psd)<br>[`IOAA_Plate_4c_Deep_Salinity_Fisheries_Deep_Overlay.psd`](IOAA/PSD/IOAA_Plate_4c_Deep_Salinity_Fisheries_Deep_Overlay.psd)<br>[`IOAA_Plate_4c_Deep_Salinity_Fisheries_Fisheries_Overlay.psd`](IOAA/PSD/IOAA_Plate_4c_Deep_Salinity_Fisheries_Fisheries_Overlay.psd) |
| 5a | Climate classification: Köppen–Geiger 1991–2020 | [`ioaa_plate5a_koppen_1991_2020.png`](IOAA/Map/ioaa_plate5a_koppen_1991_2020.png) | [`ioaa_plate5a_koppen_overlay.png`](IOAA/Overlay/ioaa_plate5a_koppen_overlay.png) (Köppen–Geiger) | [`IOAA_Plate_5a_Koppen_1991_2020_Map.psd`](IOAA/PSD/IOAA_Plate_5a_Koppen_1991_2020_Map.psd)<br>[`IOAA_Plate_5a_Koppen_1991_2020_Koppen_Overlay.psd`](IOAA/PSD/IOAA_Plate_5a_Koppen_1991_2020_Koppen_Overlay.psd) |
| 5b | Climate classification: main groups and transitions with +2 °C | [`ioaa_plate5b_groups_transitions.png`](IOAA/Map/ioaa_plate5b_groups_transitions.png) | [`ioaa_plate5b_groups_overlay.png`](IOAA/Overlay/ioaa_plate5b_groups_overlay.png) (main groups)<br>[`ioaa_plate5b_transitions_overlay.png`](IOAA/Overlay/ioaa_plate5b_transitions_overlay.png) (transition belts) | [`IOAA_Plate_5b_Groups_Transitions_Map.psd`](IOAA/PSD/IOAA_Plate_5b_Groups_Transitions_Map.psd)<br>[`IOAA_Plate_5b_Groups_Transitions_Groups_Overlay.psd`](IOAA/PSD/IOAA_Plate_5b_Groups_Transitions_Groups_Overlay.psd)<br>[`IOAA_Plate_5b_Groups_Transitions_Transitions_Overlay.psd`](IOAA/PSD/IOAA_Plate_5b_Groups_Transitions_Transitions_Overlay.psd) |
| 6 | Biomes and ecoregions | [`ioaa_plate6_biomes_ecoregions.png`](IOAA/Map/ioaa_plate6_biomes_ecoregions.png) | [`ioaa_plate6_biomes_overlay.png`](IOAA/Overlay/ioaa_plate6_biomes_overlay.png) (biomes)<br>[`ioaa_plate6_ecoregions_overlay.png`](IOAA/Overlay/ioaa_plate6_ecoregions_overlay.png) (ecoregions, marine biomes, protected areas) | [`IOAA_Plate_6_Biomes_Ecoregions_Map.psd`](IOAA/PSD/IOAA_Plate_6_Biomes_Ecoregions_Map.psd)<br>[`IOAA_Plate_6_Biomes_Ecoregions_Biomes_Overlay.psd`](IOAA/PSD/IOAA_Plate_6_Biomes_Ecoregions_Biomes_Overlay.psd)<br>[`IOAA_Plate_6_Biomes_Ecoregions_Ecoregions_Overlay.psd`](IOAA/PSD/IOAA_Plate_6_Biomes_Ecoregions_Ecoregions_Overlay.psd) |
| 7a | Aridity and drought: UNEP aridity index | [`ioaa_plate7a_aridity.png`](IOAA/Map/ioaa_plate7a_aridity.png) | [`ioaa_plate7a_aridity_overlay.png`](IOAA/Overlay/ioaa_plate7a_aridity_overlay.png) (aridity index)<br>[`ioaa_plate7a_risk_overlay.png`](IOAA/Overlay/ioaa_plate7a_risk_overlay.png) (desertification risk) | [`IOAA_Plate_7a_Aridity_Map.psd`](IOAA/PSD/IOAA_Plate_7a_Aridity_Map.psd)<br>[`IOAA_Plate_7a_Aridity_Aridity_Overlay.psd`](IOAA/PSD/IOAA_Plate_7a_Aridity_Aridity_Overlay.psd)<br>[`IOAA_Plate_7a_Aridity_Risk_Overlay.psd`](IOAA/PSD/IOAA_Plate_7a_Aridity_Risk_Overlay.psd) |
| 7b | Aridity and drought: drought | [`ioaa_plate7b_drought.png`](IOAA/Map/ioaa_plate7b_drought.png) | [`ioaa_plate7b_frequency_overlay.png`](IOAA/Overlay/ioaa_plate7b_frequency_overlay.png) (severe drought frequency)<br>[`ioaa_plate7b_balance_overlay.png`](IOAA/Overlay/ioaa_plate7b_balance_overlay.png) (water balance) | [`IOAA_Plate_7b_Drought_Map.psd`](IOAA/PSD/IOAA_Plate_7b_Drought_Map.psd)<br>[`IOAA_Plate_7b_Drought_Frequency_Overlay.psd`](IOAA/PSD/IOAA_Plate_7b_Drought_Frequency_Overlay.psd)<br>[`IOAA_Plate_7b_Drought_Balance_Overlay.psd`](IOAA/PSD/IOAA_Plate_7b_Drought_Balance_Overlay.psd) |
| 8a | Snow and ice: snow | [`ioaa_plate8a_snow.png`](IOAA/Map/ioaa_plate8a_snow.png) | [`ioaa_plate8a_january_overlay.png`](IOAA/Overlay/ioaa_plate8a_january_overlay.png) (snow cover in January)<br>[`ioaa_plate8a_july_overlay.png`](IOAA/Overlay/ioaa_plate8a_july_overlay.png) (snow cover in July)<br>[`ioaa_plate8a_days_overlay.png`](IOAA/Overlay/ioaa_plate8a_days_overlay.png) (days with snow on the ground)<br>[`ioaa_plate8a_depth_overlay.png`](IOAA/Overlay/ioaa_plate8a_depth_overlay.png) (mean maximum depth)<br>[`ioaa_plate8a_snowline_overlay.png`](IOAA/Overlay/ioaa_plate8a_snowline_overlay.png) (snow line) | [`IOAA_Plate_8a_Snow_Map.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_Map.psd)<br>[`IOAA_Plate_8a_Snow_January_Overlay.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_January_Overlay.psd)<br>[`IOAA_Plate_8a_Snow_July_Overlay.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_July_Overlay.psd)<br>[`IOAA_Plate_8a_Snow_Days_Overlay.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_Days_Overlay.psd)<br>[`IOAA_Plate_8a_Snow_Depth_Overlay.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_Depth_Overlay.psd)<br>[`IOAA_Plate_8a_Snow_Snowline_Overlay.psd`](IOAA/PSD/IOAA_Plate_8a_Snow_Snowline_Overlay.psd) |
| 8b | Snow and ice: ice | [`ioaa_plate8b_ice.png`](IOAA/Map/ioaa_plate8b_ice.png) | [`ioaa_plate8b_march_overlay.png`](IOAA/Overlay/ioaa_plate8b_march_overlay.png) (sea ice in March)<br>[`ioaa_plate8b_september_overlay.png`](IOAA/Overlay/ioaa_plate8b_september_overlay.png) (sea ice in September)<br>[`ioaa_plate8b_permafrost_overlay.png`](IOAA/Overlay/ioaa_plate8b_permafrost_overlay.png) (permafrost and glaciers)<br>[`ioaa_plate8b_icebergs_overlay.png`](IOAA/Overlay/ioaa_plate8b_icebergs_overlay.png) (icebergs) | [`IOAA_Plate_8b_Ice_Map.psd`](IOAA/PSD/IOAA_Plate_8b_Ice_Map.psd)<br>[`IOAA_Plate_8b_Ice_March_Overlay.psd`](IOAA/PSD/IOAA_Plate_8b_Ice_March_Overlay.psd)<br>[`IOAA_Plate_8b_Ice_September_Overlay.psd`](IOAA/PSD/IOAA_Plate_8b_Ice_September_Overlay.psd)<br>[`IOAA_Plate_8b_Ice_Permafrost_Overlay.psd`](IOAA/PSD/IOAA_Plate_8b_Ice_Permafrost_Overlay.psd)<br>[`IOAA_Plate_8b_Ice_Icebergs_Overlay.psd`](IOAA/PSD/IOAA_Plate_8b_Ice_Icebergs_Overlay.psd) |
| 9a | Severe thunderstorms: tornadoes | [`ioaa_plate9a_tornadoes.png`](IOAA/Map/ioaa_plate9a_tornadoes.png) | [`ioaa_plate9a_days_overlay.png`](IOAA/Overlay/ioaa_plate9a_days_overlay.png) (tornado days)<br>[`ioaa_plate9a_significant_overlay.png`](IOAA/Overlay/ioaa_plate9a_significant_overlay.png) (significant tornadoes)<br>[`ioaa_plate9a_alleys_overlay.png`](IOAA/Overlay/ioaa_plate9a_alleys_overlay.png) (tornado alleys) | [`IOAA_Plate_9a_Tornadoes_Map.psd`](IOAA/PSD/IOAA_Plate_9a_Tornadoes_Map.psd)<br>[`IOAA_Plate_9a_Tornadoes_Days_Overlay.psd`](IOAA/PSD/IOAA_Plate_9a_Tornadoes_Days_Overlay.psd)<br>[`IOAA_Plate_9a_Tornadoes_Significant_Overlay.psd`](IOAA/PSD/IOAA_Plate_9a_Tornadoes_Significant_Overlay.psd)<br>[`IOAA_Plate_9a_Tornadoes_Alleys_Overlay.psd`](IOAA/PSD/IOAA_Plate_9a_Tornadoes_Alleys_Overlay.psd) |
| 9b | Severe thunderstorms: hail, wind and lightning | [`ioaa_plate9b_hail_wind_lightning.png`](IOAA/Map/ioaa_plate9b_hail_wind_lightning.png) | [`ioaa_plate9b_lightning_overlay.png`](IOAA/Overlay/ioaa_plate9b_lightning_overlay.png) (lightning)<br>[`ioaa_plate9b_hail_overlay.png`](IOAA/Overlay/ioaa_plate9b_hail_overlay.png) (large hail)<br>[`ioaa_plate9b_wind_overlay.png`](IOAA/Overlay/ioaa_plate9b_wind_overlay.png) (damaging winds and derechos) | [`IOAA_Plate_9b_Hail_Wind_Lightning_Map.psd`](IOAA/PSD/IOAA_Plate_9b_Hail_Wind_Lightning_Map.psd)<br>[`IOAA_Plate_9b_Hail_Wind_Lightning_Lightning_Overlay.psd`](IOAA/PSD/IOAA_Plate_9b_Hail_Wind_Lightning_Lightning_Overlay.psd)<br>[`IOAA_Plate_9b_Hail_Wind_Lightning_Hail_Overlay.psd`](IOAA/PSD/IOAA_Plate_9b_Hail_Wind_Lightning_Hail_Overlay.psd)<br>[`IOAA_Plate_9b_Hail_Wind_Lightning_Wind_Overlay.psd`](IOAA/PSD/IOAA_Plate_9b_Hail_Wind_Lightning_Wind_Overlay.psd) |
| 10a | Tropical cyclones: basins and tracks | [`ioaa_plate10a_cyclone_basins_tracks.png`](IOAA/Map/ioaa_plate10a_cyclone_basins_tracks.png) | [`ioaa_plate10a_genesis_overlay.png`](IOAA/Overlay/ioaa_plate10a_genesis_overlay.png) (genesis and basins)<br>[`ioaa_plate10a_tracks_overlay.png`](IOAA/Overlay/ioaa_plate10a_tracks_overlay.png) (tracks and track density) | [`IOAA_Plate_10a_Cyclone_Basins_Tracks_Map.psd`](IOAA/PSD/IOAA_Plate_10a_Cyclone_Basins_Tracks_Map.psd)<br>[`IOAA_Plate_10a_Cyclone_Basins_Tracks_Genesis_Overlay.psd`](IOAA/PSD/IOAA_Plate_10a_Cyclone_Basins_Tracks_Genesis_Overlay.psd)<br>[`IOAA_Plate_10a_Cyclone_Basins_Tracks_Tracks_Overlay.psd`](IOAA/PSD/IOAA_Plate_10a_Cyclone_Basins_Tracks_Tracks_Overlay.psd) |
| 10b | Tropical cyclones: impacts and risk | [`ioaa_plate10b_cyclone_impacts_risk.png`](IOAA/Map/ioaa_plate10b_cyclone_impacts_risk.png) | [`ioaa_plate10b_hurricanes_overlay.png`](IOAA/Overlay/ioaa_plate10b_hurricanes_overlay.png) (hurricane return period)<br>[`ioaa_plate10b_major_overlay.png`](IOAA/Overlay/ioaa_plate10b_major_overlay.png) (major hurricane return period)<br>[`ioaa_plate10b_surge_overlay.png`](IOAA/Overlay/ioaa_plate10b_surge_overlay.png) (storm surge) | [`IOAA_Plate_10b_Cyclone_Impacts_Risk_Map.psd`](IOAA/PSD/IOAA_Plate_10b_Cyclone_Impacts_Risk_Map.psd)<br>[`IOAA_Plate_10b_Cyclone_Impacts_Risk_Hurricanes_Overlay.psd`](IOAA/PSD/IOAA_Plate_10b_Cyclone_Impacts_Risk_Hurricanes_Overlay.psd)<br>[`IOAA_Plate_10b_Cyclone_Impacts_Risk_Major_Overlay.psd`](IOAA/PSD/IOAA_Plate_10b_Cyclone_Impacts_Risk_Major_Overlay.psd)<br>[`IOAA_Plate_10b_Cyclone_Impacts_Risk_Surge_Overlay.psd`](IOAA/PSD/IOAA_Plate_10b_Cyclone_Impacts_Risk_Surge_Overlay.psd) |
| 13 | Solar radiation and sunshine hours | [`ioaa_plate13_solar.png`](IOAA/Map/ioaa_plate13_solar.png) | [`ioaa_plate13_irradiation_overlay.png`](IOAA/Overlay/ioaa_plate13_irradiation_overlay.png) (irradiation)<br>[`ioaa_plate13_sunshine_overlay.png`](IOAA/Overlay/ioaa_plate13_sunshine_overlay.png) (sunshine hours)<br>[`ioaa_plate13_pvout_overlay.png`](IOAA/Overlay/ioaa_plate13_pvout_overlay.png) (photovoltaic output) | [`IOAA_Plate_13_Solar_Map.psd`](IOAA/PSD/IOAA_Plate_13_Solar_Map.psd)<br>[`IOAA_Plate_13_Solar_Irradiation_Overlay.psd`](IOAA/PSD/IOAA_Plate_13_Solar_Irradiation_Overlay.psd)<br>[`IOAA_Plate_13_Solar_Sunshine_Overlay.psd`](IOAA/PSD/IOAA_Plate_13_Solar_Sunshine_Overlay.psd)<br>[`IOAA_Plate_13_Solar_Pvout_Overlay.psd`](IOAA/PSD/IOAA_Plate_13_Solar_Pvout_Overlay.psd) |
| 17 | Space weather and aurorae | [`ioaa_plate17_space_weather.png`](IOAA/Map/ioaa_plate17_space_weather.png) | [`ioaa_plate17_kp_overlay.png`](IOAA/Overlay/ioaa_plate17_kp_overlay.png) (Kp for aurora overhead)<br>[`ioaa_plate17_nights_overlay.png`](IOAA/Overlay/ioaa_plate17_nights_overlay.png) (aurora nights)<br>[`ioaa_plate17_grid_overlay.png`](IOAA/Overlay/ioaa_plate17_grid_overlay.png) (power grid risk)<br>[`ioaa_plate17_gps_overlay.png`](IOAA/Overlay/ioaa_plate17_gps_overlay.png) (GPS and radio scintillation) | [`IOAA_Plate_17_Space_Weather_Map.psd`](IOAA/PSD/IOAA_Plate_17_Space_Weather_Map.psd)<br>[`IOAA_Plate_17_Space_Weather_Kp_Overlay.psd`](IOAA/PSD/IOAA_Plate_17_Space_Weather_Kp_Overlay.psd)<br>[`IOAA_Plate_17_Space_Weather_Nights_Overlay.psd`](IOAA/PSD/IOAA_Plate_17_Space_Weather_Nights_Overlay.psd)<br>[`IOAA_Plate_17_Space_Weather_Grid_Overlay.psd`](IOAA/PSD/IOAA_Plate_17_Space_Weather_Grid_Overlay.psd)<br>[`IOAA_Plate_17_Space_Weather_Gps_Overlay.psd`](IOAA/PSD/IOAA_Plate_17_Space_Weather_Gps_Overlay.psd) |
| 18 | Ozone and UV index | [`ioaa_plate18_ozone_uv.png`](IOAA/Map/ioaa_plate18_ozone_uv.png) | [`ioaa_plate18_ozone_overlay.png`](IOAA/Overlay/ioaa_plate18_ozone_overlay.png) (total ozone)<br>[`ioaa_plate18_uv_january_overlay.png`](IOAA/Overlay/ioaa_plate18_uv_january_overlay.png) (UV index January)<br>[`ioaa_plate18_uv_july_overlay.png`](IOAA/Overlay/ioaa_plate18_uv_july_overlay.png) (UV index July) | [`IOAA_Plate_18_Ozone_UV_Map.psd`](IOAA/PSD/IOAA_Plate_18_Ozone_UV_Map.psd)<br>[`IOAA_Plate_18_Ozone_UV_Ozone_Overlay.psd`](IOAA/PSD/IOAA_Plate_18_Ozone_UV_Ozone_Overlay.psd)<br>[`IOAA_Plate_18_Ozone_UV_Uv_january_Overlay.psd`](IOAA/PSD/IOAA_Plate_18_Ozone_UV_Uv_january_Overlay.psd)<br>[`IOAA_Plate_18_Ozone_UV_Uv_july_Overlay.psd`](IOAA/PSD/IOAA_Plate_18_Ozone_UV_Uv_july_Overlay.psd) |
| 11 | Last Glacial Maximum | [`ioaa_plate11_glacial_maximum.png`](IOAA/Map/ioaa_plate11_glacial_maximum.png) | [`ioaa_plate11_paleogeography_overlay.png`](IOAA/Overlay/ioaa_plate11_paleogeography_overlay.png) (paleogeography)<br>[`ioaa_plate11_cooling_overlay.png`](IOAA/Overlay/ioaa_plate11_cooling_overlay.png) (glacial cooling) | [`IOAA_Plate_11_Glacial_Maximum_Map.psd`](IOAA/PSD/IOAA_Plate_11_Glacial_Maximum_Map.psd)<br>[`IOAA_Plate_11_Glacial_Maximum_Paleogeography_Overlay.psd`](IOAA/PSD/IOAA_Plate_11_Glacial_Maximum_Paleogeography_Overlay.psd)<br>[`IOAA_Plate_11_Glacial_Maximum_Cooling_Overlay.psd`](IOAA/PSD/IOAA_Plate_11_Glacial_Maximum_Cooling_Overlay.psd) |
| 12 | State of the Climate in 2026 | [`ioaa_plate12_state_of_climate_2026.png`](IOAA/Map/ioaa_plate12_state_of_climate_2026.png) | [`ioaa_plate12_temperature_overlay.png`](IOAA/Overlay/ioaa_plate12_temperature_overlay.png) (temperature 2026)<br>[`ioaa_plate12_precipitation_overlay.png`](IOAA/Overlay/ioaa_plate12_precipitation_overlay.png) (precipitation 2026) | [`IOAA_Plate_12_State_of_Climate_2026_Map.psd`](IOAA/PSD/IOAA_Plate_12_State_of_Climate_2026_Map.psd)<br>[`IOAA_Plate_12_State_of_Climate_2026_Temperature_Overlay.psd`](IOAA/PSD/IOAA_Plate_12_State_of_Climate_2026_Temperature_Overlay.psd)<br>[`IOAA_Plate_12_State_of_Climate_2026_Precipitation_Overlay.psd`](IOAA/PSD/IOAA_Plate_12_State_of_Climate_2026_Precipitation_Overlay.psd) |
| 14 | Degree days and growing season | [`ioaa_plate14_degree_days.png`](IOAA/Map/ioaa_plate14_degree_days.png) | [`ioaa_plate14_hdd_overlay.png`](IOAA/Overlay/ioaa_plate14_hdd_overlay.png) (heating degree days)<br>[`ioaa_plate14_cdd_overlay.png`](IOAA/Overlay/ioaa_plate14_cdd_overlay.png) (cooling degree days)<br>[`ioaa_plate14_zones_overlay.png`](IOAA/Overlay/ioaa_plate14_zones_overlay.png) (hardiness zones) | [`IOAA_Plate_14_Degree_Days_Map.psd`](IOAA/PSD/IOAA_Plate_14_Degree_Days_Map.psd)<br>[`IOAA_Plate_14_Degree_Days_Hdd_Overlay.psd`](IOAA/PSD/IOAA_Plate_14_Degree_Days_Hdd_Overlay.psd)<br>[`IOAA_Plate_14_Degree_Days_Cdd_Overlay.psd`](IOAA/PSD/IOAA_Plate_14_Degree_Days_Cdd_Overlay.psd)<br>[`IOAA_Plate_14_Degree_Days_Zones_Overlay.psd`](IOAA/PSD/IOAA_Plate_14_Degree_Days_Zones_Overlay.psd) |
| 15 | Tides | [`ioaa_plate15_tides.png`](IOAA/Map/ioaa_plate15_tides.png) | [`ioaa_plate15_m2_overlay.png`](IOAA/Overlay/ioaa_plate15_m2_overlay.png) (M2 co-tidal chart)<br>[`ioaa_plate15_range_overlay.png`](IOAA/Overlay/ioaa_plate15_range_overlay.png) (coastal tidal range) | [`IOAA_Plate_15_Tides_Map.psd`](IOAA/PSD/IOAA_Plate_15_Tides_Map.psd)<br>[`IOAA_Plate_15_Tides_M2_Overlay.psd`](IOAA/PSD/IOAA_Plate_15_Tides_M2_Overlay.psd)<br>[`IOAA_Plate_15_Tides_Range_Overlay.psd`](IOAA/PSD/IOAA_Plate_15_Tides_Range_Overlay.psd) |
| 16 | Sea level and coastal vulnerability | [`ioaa_plate16_sea_level.png`](IOAA/Map/ioaa_plate16_sea_level.png) | [`ioaa_plate16_rise_overlay.png`](IOAA/Overlay/ioaa_plate16_rise_overlay.png) (relative sea-level rise)<br>[`ioaa_plate16_flood_overlay.png`](IOAA/Overlay/ioaa_plate16_flood_overlay.png) (low coasts)<br>[`ioaa_plate16_cvi_overlay.png`](IOAA/Overlay/ioaa_plate16_cvi_overlay.png) (coastal vulnerability) | [`IOAA_Plate_16_Sea_Level_Map.psd`](IOAA/PSD/IOAA_Plate_16_Sea_Level_Map.psd)<br>[`IOAA_Plate_16_Sea_Level_Rise_Overlay.psd`](IOAA/PSD/IOAA_Plate_16_Sea_Level_Rise_Overlay.psd)<br>[`IOAA_Plate_16_Sea_Level_Flood_Overlay.psd`](IOAA/PSD/IOAA_Plate_16_Sea_Level_Flood_Overlay.psd)<br>[`IOAA_Plate_16_Sea_Level_Cvi_Overlay.psd`](IOAA/PSD/IOAA_Plate_16_Sea_Level_Cvi_Overlay.psd) |
| 19 | Dust and sandstorms | [`ioaa_plate19_dust.png`](IOAA/Map/ioaa_plate19_dust.png) | [`ioaa_plate19_storms_overlay.png`](IOAA/Overlay/ioaa_plate19_storms_overlay.png) (sandstorm days)<br>[`ioaa_plate19_aod_overlay.png`](IOAA/Overlay/ioaa_plate19_aod_overlay.png) (dust optical depth) | [`IOAA_Plate_19_Dust_Map.psd`](IOAA/PSD/IOAA_Plate_19_Dust_Map.psd)<br>[`IOAA_Plate_19_Dust_Storms_Overlay.psd`](IOAA/PSD/IOAA_Plate_19_Dust_Storms_Overlay.psd)<br>[`IOAA_Plate_19_Dust_Aod_Overlay.psd`](IOAA/PSD/IOAA_Plate_19_Dust_Aod_Overlay.psd) |
| 20 | Wildfires | [`ioaa_plate20_wildfires.png`](IOAA/Map/ioaa_plate20_wildfires.png) | [`ioaa_plate20_danger_overlay.png`](IOAA/Overlay/ioaa_plate20_danger_overlay.png) (fire weather)<br>[`ioaa_plate20_burned_overlay.png`](IOAA/Overlay/ioaa_plate20_burned_overlay.png) (burned area) | [`IOAA_Plate_20_Wildfires_Map.psd`](IOAA/PSD/IOAA_Plate_20_Wildfires_Map.psd)<br>[`IOAA_Plate_20_Wildfires_Danger_Overlay.psd`](IOAA/PSD/IOAA_Plate_20_Wildfires_Danger_Overlay.psd)<br>[`IOAA_Plate_20_Wildfires_Burned_Overlay.psd`](IOAA/PSD/IOAA_Plate_20_Wildfires_Burned_Overlay.psd) |

Plates 1a–1c form the complete temperature set. Plates 2a–2c form the complete precipitation set. Plates 3a–3c form the complete pressure and winds set. Plates 4a–4c form the complete sea temperature and currents set. Plates 5a–5b form the complete climate classification set. Plate 6 maps the biomes and ecoregions. Plates 7a–7b form the complete aridity and drought set. Plates 8a–8b form the complete snow and ice set. Plates 9a–9b form the complete severe thunderstorms set. Plates 10a–10b form the complete tropical cyclones set. Plate 13 maps solar radiation and sunshine hours. Plate 17 maps space weather and aurorae. Plate 18 maps ozone and the UV index. Plate 11 maps the Last Glacial Maximum. Plate 12 is the State of the Climate in 2026. Plate 14 maps degree days and the growing season. Plate 15 maps the tides. Plate 16 maps sea level and coastal vulnerability. Plate 19 maps dust and sandstorms. Plate 20 maps wildfires.

## Eurth reference maps

Maps of the Alemi Cartographic Society (O'polis, Orioni), the reference maps of the Eurth project
([eurth.org](https://eurth.org/)) on which the surveys' sheets and plates build.

| Map | Title | Map | Overlay | PSD (map, overlay) |
|---|---|---|---|---|
| Köppen 19-12-2026 | Köppen–Geiger Climate Map of Eurth | [`EurthKoppenMap_19122026.png`](Eurth/Map/EurthKoppenMap_19122026.png) | [`EurthKoppen_overlay_19122026.png`](Eurth/Overlay/EurthKoppen_overlay_19122026.png) | [`EurthKoppenMap_19122026.psd`](Eurth/PSD/EurthKoppenMap_19122026.psd)<br>[`EurthKoppen_overlay_19122026.psd`](Eurth/PSD/EurthKoppen_overlay_19122026.psd) |

The Köppen–Geiger map of 19 December 2026 is the classification of record of IOAA Plate 5a. It revises the
edition of 14 December 2026: specks inside other classes take the surrounding class, and about 0.8 % of the
land, where the earlier map asked for more than relief and latitude allow (extreme-cold plateaus, continental
classes on subtropical coasts, warm classes on high mountains), takes the class of the IOAA normals 1991–2020.
The PSD has one layer per class, in groups A–E.

## Technical specifications

| Item | Specification |
|---|---|
| Projection | Equirectangular (plate carrée); sphere of radius 6 371 km |
| Map sheets | 4800 × 3400 px (24 × 17 in at 200 dpi), PNG |
| Overlays | 8000 × 4000 px, PNG with transparency, origin at 180° W, 90° N |
| Overlay resolution | 0.045° per pixel, about 5 km at the equator |
| PSD files | RGB, 8 bit, named layers in groups; IGS: `*_Map_IGS.psd` (sheet), `*_Overlay.psd` (overlay); IOAA: `IOAA_Plate_*_Map.psd` (plate), `IOAA_Plate_*_*_Overlay.psd` (overlays); Eurth: `EurthKoppenMap_*.psd` (map), `EurthKoppen_overlay_*.psd` (overlay) |
| Eurth reference maps | 8000 × 4000 px, same grid as the overlays |
| Language | English |

## Using the overlays

The overlays share the pixel grid of the Eurth base map (8000 × 4000). To use one, place it as a
new layer above the political map with its top-left corner at (0, 0); no scaling or reprojection is
needed. Overlays are drawn at about 70 % opacity; layer opacity can be changed freely. The PSD
overlays keep each element (colour fill, isolines, symbols, labels, coastlines) on its own layer.

## Source code and data

The models, scripts and data that produce these maps are in
[**eurth-org/eurth-geoscience**](https://github.com/eurth-org/eurth-geoscience), which also documents
methods, calibration and lore additions. Every map in this archive can be regenerated there with
`python3 tools/run.py <pipeline>`.

## How to cite

> Ionian Geological Survey, 2026, *Geologic Map of Eurth*: IGS Scientific Investigations Map 2026–8.
> Map © Vogels & Ionio (Ulisse Wolf), CC BY-NC-ND 4.0.

> Ionian Oceanic and Atmospheric Administration, 2026, *Climate Atlas of Eurth*, Plate 1a,
> Temperature: annual mean and annual range. Map © Vogels & Ionio (Ulisse Wolf), CC BY-NC-ND 4.0.

> Alemi Cartographic Society, 2026, *Köppen–Geiger Climate Map of Eurth*, edition of 19 December 2026.
> Map © Vogels & Ionio (Ulisse Wolf), CC BY-NC-ND 4.0.

The references printed on the maps are in their Ionian form. The real (Earth) publications behind them are listed in
[`docs/earth_scientific_sources.md`](docs/earth_scientific_sources.md).

## License

<a href="https://creativecommons.org/licenses/by-nc-nd/4.0/"><img src="https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png" alt="CC BY-NC-ND 4.0" align="right"></a>

All maps in this repository are © Vogels & Ionio (Ulisse Wolf) and are licensed under the
[Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/)
(CC BY-NC-ND 4.0). The full legal text is in [`LICENSE`](LICENSE).

You may copy and redistribute the maps in any medium or format, under these terms:

- **Attribution**: give appropriate credit, link to the license and indicate whether changes were made.
- **NonCommercial**: do not use the material for commercial purposes.
- **NoDerivatives**: if you remix, transform or build upon the material, you may not distribute the modified material.

For uses beyond the license, contact the copyright holders.
