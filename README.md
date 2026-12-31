# 🌡️ London Urban Heat Island Analysis

**Which London boroughs are both hot and short on green space?**

Land surface temperature from Landsat 9, compared with green space cover across all 33 boroughs.

<table>
  <tr>
    <td width="50%"><img src="outputs/london_uhi_map.png" alt="Mean land surface temperature by borough"></td>
    <td width="50%"><img src="outputs/london_priority_zones_map.png" alt="Priority boroughs"></td>
  </tr>
  <tr>
    <td align="center"><em>Mean surface temperature</em></td>
    <td align="center"><em>Priority boroughs</em></td>
  </tr>
</table>

## 📊 Key results

Image date: 14 August 2026

| | Result |
|---|---|
| 🔥 Hottest borough | **Brent**, 42.33°C |
| ❄️ Coolest borough | **Waltham Forest**, 33.23°C |
| 📍 Priority boroughs | **8** |

**Priority boroughs** (above-median heat, below-median green cover):
Brent · Kingston upon Thames · Hammersmith and Fulham · Harrow · Hillingdon · Lewisham · Lambeth · City of London

[See the full borough results](outputs/borough_heat_and_green.csv)

## 🛠️ Method

1. Convert the Landsat thermal band to °C
2. Mask cloud, cirrus and cloud shadow
3. Calculate mean temperature per borough
4. Calculate green cover per borough, counting overlaps once
5. Flag and map priority boroughs

## 🗂️ Data

| Dataset | Source |
|---|---|
| Landsat 9 `ST_B10` and `QA_PIXEL` (path 201, row 024) | USGS EarthExplorer |
| London borough boundaries | London Datastore |
| OS Open Greenspace | Ordnance Survey |

The data files are not included. Download them into a `data/` folder.

## ▶️ How to run

```bash
pip install rasterio "geopandas>=1.0" rasterstats numpy pandas matplotlib

python uhi_analysis.py
python greenspace_overlay.py
python priority_zones_map.py
```

## ⚠️ Limitations

- A single image, so it may not represent a typical summer
- Surface temperature is not air temperature
- North-east London was affected by cloud, so its values are less certain
- The green space data misses most private gardens and street trees

---

<sub>Contains OS data © Crown copyright and database right 2026. Landsat data courtesy of the U.S. Geological Survey.</sub>
