# GEOINT-framework
a ready-made methodology for searching for anything on the Internet
# GEOINT search methodology & Services
A comprehensive guide on Geospitial Intalligence techniques for open-source analysic.

##  Core GEOINT Methodology

The process of analyzing geospatial information involves several key phases:

1.  **Initial Image Triangulation:** Gathering all visual clues from a target image.
   We look at everything: shadows, angles, road signs, markings, trees, grass, clouds, and even specific clothing styles. Everything can be useful and used in further investigations.
   Also signs, special buildings, and even windows can contain useful information, particularly in their reflections. I highly recommend taking screenshots of each distinctive element and saving them.
3.  **Metadata Acquisition (if available):** Extracting embedded location and time data.
   https://www.metadata2go.com/
   It's a good site, but some social networks delete or encrypt metadata, so this site isn't always useful.
4.  **Cross-Referencing Mapping Services:** Corroborating the location using multiple sources.
   There are already places to explore here, and you can use various services. From standard Google Maps to realistic 3D maps. There are many services online, and here are links to some of them.
   https://mapsplatform.google.com/demos/3d-maps/
   https://earth.google.com
   https://arcgit.com
6.  **Shadow and Temporal Analysis:** Using light and geometry.
   To find an approximate location based on shadows and sun, we use suncalc. I'll post a separate guide a bit later.
   https://www.suncalc.org
## Extended GEOINT Service Matrix

| Category             | Service / Tool       | Key Use Cases & Practical Application                        | OpSec Profile                      |
| :------------------- | :------------------- | :-------------------------------------------                 | :--------------------------------- |
| **Standard Mapping** | Google Earth         | Historical data, 3D environment profiling.                   | Do not use personal Google accounts|
| **Standard Mapping** | Yandex Maps          | Superior coverage and alternate views of Eastern Europe/CIS. | Use via isolated VM / clean browser|
| **Standard Mapping** | Bing Maps            | High-quality "Birds Eye" aerial photography.                 | No account required.               |
| **Satellite Imagery**| Sentinel-Hub         | Recent, low-res satellite data. IR bands.                    | Requires a burner registration.    |
| **Satellite Imagery**| NASA Worldview       | Near real-time global environment snapshots.                 | Fully anonymous.                   |
| **Verification**     | InVID Plugin         | Video/image forensics, keyframe extraction.                  | Local execution (browser extension)|
| **Historical Maps**  | OldMapsOnline        | Accessing digitized archival regional maps.                  | External link tracking possible.   |

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request with new OSINT methodologies or tools.
