Date/time/location: [2026-08-31, 14:00-17:00 (Asia/Tokyo), Room 703](https://talks.osgeo.org/foss4g-2026-workshop/me/submissions/QT3JPM)

> Note: first name of section is lead

- 13:30: team to convene to setup and ensure no technical issues
- 14:00
  - start, welcome, workshop team introductions, schedule
  - introduction: @tomkralidis
  - workshop environment setup: @pascallike / @lcalisto
  - standards and building blocks: @doublebyte1 / @tomkralidis
  - data publishing
    - your first dataset: @pascallike / @lcalisto
- **15:15 15 minute break**
- 15:30
  - data publishing continued
    - vector data (OGR, ArcGIS, ES): ~@webb-ben~ @lcalisto
    - raster data (COG, GeoTIFF, GRIB2, NetCDF): @tomkralidis
    - maps @doublebyte1, ~@webb-ben~
    - tiles: @doublebyte1, ~@webb-ben~
    - metadata: @tomkralidis, @pascallike, @lcalisto
    - environmental data retrieval: @tomkralidis (**optional as time permits**)
    - ~processes: @tomkralidis (**optional as time permits**)~
  - conclusion @tomkralidis
- **17:00: close**

## Team

- Tom
- Joana
- Luis C
- Luís S
- Jorge
- ~Ben~
- Antonio

# Note to participants (sent 7 days before, after release tag)

Dear Diving into pygeoapi workshop participant:

Please consult the workshop documentation at https://dive.pygeoapi.io, and ensure you are setup accordingly (https://dive.pygeoapi.io/setup) prior to attending the workshop.  You are also invited to take part in the pre-workshop survey at https://sn80uo0zmbg.typeform.com/to/rTG4yqOg in order for us to have a better idea of your background and workshop goals.

A Gitter channel exists at https://gitter.im/geopython/diving-into-pygeoapi for discussion and live support from the developers of the workshop.

As the installation of all dependencies on all platforms (Windows, Mac, Linux) can be quite involved and complex, this workshop provides all components within a Docker image.

The core requirement is to have Docker and Docker Compose installed on the system. Once you have Docker and Docker Compose installed you will be able to install the workshop without any other dependencies.

In the interest of time, and to save bandwidth, please ensure the following are complete before the workshop:

- download Docker and Docker Compose
- download the workshop zipfile from https://github.com/geopython/diving-into-pygeoapi/releases/tag/1.10.0

Once you have the workshop downloaded, ensure you have the required Docker images pulled to your system:

```bash
cd workshop/exercises
docker compose pull
```

Note that you can also use GitHub Codespaces as an alternative option.  More information on GitHub Codespaces can be found at https://github.com/geopython/diving-into-pygeoapi#running-from-github-codespaces

Thank you and see you at the workshop!

Diving into pygeoapi workshop team FOSS4G 2026