# Introduction
The Report Task Command Line tool is a CLI application which handles the necessary requests to MDM, PDF compiliation, and upload logic needed to add a report to MDM.

For a complete overview of the Report Task CLI tool, please read its README.md [here](https://github.com/dzhw/report-task#readme)

# Setup
The Report CLI tool requires the following setup before it can run successfully.

## Basic Setup
The following environmental variables need to be added:

* **MDM_ENDPOINT**: The URL which points to the root of MDM

## Authenticating and Authorizing Setup
The "Report Task" CLI tool needs the following environmental variables to authenticate and authorize requests:

* **FDZ_ISSUER_URI**: The URI to the Drupal Identity Provider where your user is stored.
* **FDZ_CLIENT_ID**: The ID of the Client/Consumer with which you will be using to authenticate and authorize 
* **FDZ_CLIENT_SECRET**: The Secret of the Client/Consumer with which you will be used to authenticate and authorize 

**NOTE**: It is assumed that your Drupal Identity Provider is completely configured. For more info, please read [this WIKI page](https://github.com/dzhw/metadatamanagement/wiki/Drupal-Identity-Provider#setup)