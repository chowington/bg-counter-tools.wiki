# Description
This script creates occurrence files that use Darwin Core standard terms and are adapted from the formats outlined [here](https://www.gbif.org/news/82852/new-darwin-core-spreadsheet-templates-simplify-data-preparation-and-publishing).

Specifically, the script creates two files: `sampling_events.csv` and `associated_occurrences.csv`. `sampling_events.csv` is modeled after [this format](https://github.com/gbif/ipt/wiki/samplingEventData) and is meant to record separate sampling (collection) events, while `associated_occurrences` is modeled after [this format](https://github.com/gbif/ipt/wiki/occurrenceData) and is meant to record specific species counts associated with each sampling event. However, because the smart traps we get data from cannot (currently) distinguish between different species of mosquito, each sampling event will only have one associated occurrence, which will give the number of mosquitoes counted in that sampling event.

# Data Cleaning
A large part of the functionality of this script involves cleaning the raw data obtained from the Biogents API. Specifically, this script bins captures into days and cleans the raw GPS coordinates.

## Binning into Days
The Biogents BG-Counter smart traps transmit data to the server every 15 minutes, including, among many other things, the number of mosquitoes that were captures in that 15 minutes. Each 15-minutes set of data is called a 'capture', and this is what is sent when an API request is performed. To make the data easier for many tools to utilize, this script bins captures into separate days, giving the number of mosquitoes captured each day. The raw data also contains duplicate captures, that is, captures that are over the exact same time frame and give the same information, and the script filters these out as it's binning the data.

## Cleaning GPS Coordinates
Each capture sent by the trap also records the location of the trap at the time, which is measured live by an on-board GPS device and sent as decimal latitude and longitude. This GPS data, even in the best cases, naturally contains some noise, such that even if a trap has not moved between captures, each capture reports a slightly different location.

The script attempts to clean up this data by grouping close (less than ~100 meters apart) locations together and averaging their coordinates to get a (hopefully) more accurate location. It then stores these corrected locations in the metadata file `smart-trap-metadata.json` so that future data can be compared against the previous known locations and grouped with them if appropriate, thus reducing unnecessary duplicate locations in the processed data.