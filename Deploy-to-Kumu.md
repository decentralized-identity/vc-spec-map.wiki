# Steps for deploying map from csv files to kumu mapping software

## Introduction
This document will outline the artifacts required to deploy to [kumu](kumu.io) and the high level steps to perform to get a new version deployed.

## Artifacts Required
* diagrams/kumu-vc-spec-map-definition.json
* diagrams/vc-spec-map-elements.csv
* diagrams/vc-spec-map-connections.csv

## Deployment Steps
1. Log into the appropriate workspace
2. Create a workspace backup by creating a .json export
3. Choose a map that contains all data elements
4. Select all elements on the map (press "A") and delete them with delete or backspace button; confirm deletion
5. Check the data tables and confirm there are no elements listed
6. If any elements remains delete the rows or find the map on which they exist and delete them the same way prior elements were deleted
7. (optional) Go into the workspace screen and delete the trash 
8. Import the kumu-vc-spec-map-definition.json file
9. Import the vc-spec-map-elements.csv file
10. Import the vc-spec-map-connections.csv file
11. Confirm that maps render and appear as expected.