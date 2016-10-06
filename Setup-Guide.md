# BLUEPRINT / EPICO data analysis portal Setup Guide

At this point, you should be inside `epico-data-analysis-portal` directory.

* Prepare a configuration profile, for instance `local-config.json`, based on next template, where it is set up the way to reach the EPICO REST API (assuming it is installed in the same Apache server):

  ```json
  {
          "epicoAPI": "/epico-api",
          "epicoDomain": "EPICO:2016-08",
          "useLocalExportServer": "http://blueprint-dev.bioinfo.cnio.es/export-server/index.php",
          "dataRelease": "August 2016",
          "dataDesc": "This release includes data from {{termNodes.length}} cell types, including {{numCellularLines}} cell lines."
  }
  ```

  Both `epicoAPI` and `epicoDomain` keys set up where the API is available, and which data release to use.

* Last, we have to build the whole project with the next sentences, telling it where the configuration profile is located. It will fetch all the Javascript dependencies and generate the BLUEPRINT / EPICO Data Analysis Portal document root:

  ```bash
  EPICO_DATAPORTAL_CONFIG=”${PWD}”/local-config.json
  export EPICO_DATAPORTAL_CONFIG
  grunt build
  ```

  The document root of the Data Analysis Portal is stored at the `dist` subdirectory, and it can be relocated to a public web location.
