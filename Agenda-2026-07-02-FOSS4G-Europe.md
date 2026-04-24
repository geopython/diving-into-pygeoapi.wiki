# Agenda (time zone is in CEST):

Date/time/location: [2026-07-02, 14:00-18:00 (Europe/Bucharest), Room A12](https://talks.osgeo.org/foss4g-europe-2026-workshops/talk/8TVTWR/)

> Note: first name of section is lead

- 13:30: team to convene to setup and ensure no technical issues
- **14:00: start, welcome, workshop team introductions, schedule**
- 14:10
  - introduction (@tomkralidis)
  - workshop environment setup (@justb4 all)
  - standards and building blocks (@tomkralidis @pvgenuchten)
  - data publishing
    - your first dataset (@justb4 @pvgenuchten)
- **15:45 20 minute break**
- 16:05
  - data publishing continued
    - vector data (OGR, ArcGIS, ES) (@justb4 @tomkralidis)
    - raster data (COG, GeoTIFF, GRIB2, NetCDF) (@ldesousa @tomkralidis)
    - maps (@pvgenuchten @geographika)
    - tiles (@justb4 @pvgenuchten)
    - metadata (@tomkralidis @pvgenuchten)
    - environmental data retrieval (@tomkralidis) (**optional as time permits**)
    - processes (@tomkralidis) (**optional as time permits**)
  - conclusion (@tomkralidis)
- **18:00: close**

## Team

- Tom
- Just
- Paul
- TBD

# Note to participants (sent 7 days before, after release tag)

Dear Diving into pygeoapi workshop participant:

Please consult the workshop documentation at https://dive.pygeoapi.io, and ensure you are setup accordingly (https://dive.pygeoapi.io/setup) prior to attending the workshop.

A Gitter channel exists at https://gitter.im/geopython/diving-into-pygeoapi for discussion and live support from the developers of the workshop.

As the installation of all dependencies on all platforms (Windows, Mac, Linux) can be quite involved and complex, this workshop provides all components within a Docker image.

The core requirement is to have Docker and Docker Compose installed on the system. Once you have Docker and Docker Compose installed you will be able to install the workshop without any other dependencies.

In the interest of time, and to save bandwidth, please ensure the following are complete before the workshop:

- download Docker and Docker Compose
- download the workshop zipfile from https://github.com/geopython/diving-into-pygeoapi/releases/tag/1.6.0 .

Once you have the workshop downloaded, ensure you have the required Docker images pulled to your system:

```bash
cd workshop/exercises
docker compose pull
```

Thank you and see you at the workshop!

Diving into pygeoapi workshop team FOSS4G Europe 2026