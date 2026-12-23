# station-catalog Specification

## Purpose

Stores one receiver's radio list (folders and stations) on the NAS, so it can be changed at any time without rebuilding or reinstalling the package.

## Requirements

### Requirement: Station fields
Each station SHALL have a stable numeric id, a name and a stream URL, and SHALL support optional fields: a description, a format (for example MP3 or AAC), a bitrate, a country or location, a logo URL, and a relay setting.

#### Scenario: Minimal station
- **WHEN** a station is saved with name "Example News" and URL `http://stream.example.com/news.mp3`
- **THEN** it is stored with a new id and default values for the optional fields

### Requirement: Source of a station
A station added from the public directory SHALL keep the directory's station id, so it can be recognised and not added twice to the same list.

#### Scenario: Added twice
- **GIVEN** a directory station is already in the list
- **WHEN** the user adds it again from the directory to another folder
- **THEN** the same station is put in that folder and no duplicate is created

### Requirement: Folders with nesting and order
The catalog SHALL organise stations in folders, allow folders inside folders, allow one station to appear in more than one folder, and keep a user-defined order within each folder.

#### Scenario: Favourites by genre and by country
- **GIVEN** 50 stations in folders "Jazz", "News", "Poland" and "Germany"
- **WHEN** the receiver opens any of these folders
- **THEN** each lists its stations in the saved order

#### Scenario: Station in two folders
- **GIVEN** station "Example Jazz FM" is in "Jazz" and in "Favourites"
- **WHEN** the receiver opens either folder
- **THEN** the station is listed in both, with the same id

### Requirement: Stable ids
A station's id SHALL not change when the station is edited, moved, or when other stations are added or deleted, and SHALL not be reused after deletion.

#### Scenario: Edit keeps id
- **GIVEN** station id `1001`
- **WHEN** its name or URL is changed
- **THEN** its id is still `1001`

### Requirement: Validation on save
The system SHALL reject a station whose URL is not `http` or `https`, or whose name is empty, and SHALL report which field is wrong.

#### Scenario: Bad URL
- **WHEN** a station is saved with URL `ftp://example.com/stream`
- **THEN** the save is refused with an error on the URL field

### Requirement: Durable storage
The catalog SHALL be stored on the NAS in the package's data folder, written atomically, and SHALL survive package restart, upgrade and DSM reboot.

#### Scenario: Survives upgrade
- **GIVEN** a catalog with 20 stations
- **WHEN** the package is upgraded to a newer version
- **THEN** the same 20 stations, folders and order are served

#### Scenario: Interrupted write
- **WHEN** the NAS loses power while the catalog is being saved
- **THEN** on restart the catalog is either the old or the new version, never a corrupt file

### Requirement: Changes apply without restart
Changes to the catalog SHALL be visible to the receiver on its next request, without restarting the package.

#### Scenario: New station appears
- **WHEN** a station is added in the admin UI
- **THEN** the receiver lists it the next time it opens that folder

### Requirement: Import and export
The system SHALL export the whole catalog as one human-readable file and SHALL import such a file, either replacing the catalog or merging into it, after validating every entry.

#### Scenario: Round trip
- **WHEN** the catalog is exported and that file is imported with "replace"
- **THEN** the catalog is identical to the one exported, including ids and order

#### Scenario: Invalid import
- **WHEN** an import file holds one invalid station
- **THEN** nothing is imported and the error names the entry

### Requirement: Starter catalog
On first install the system SHALL create a small example catalog with clearly fictional placeholder entries, so the receiver shows a working menu straight away.

#### Scenario: First install
- **WHEN** the package is installed and started for the first time
- **THEN** the root menu shows at least one example folder

### Requirement: Invalid catalogs are refused whole
Validation SHALL refuse empty entries, ids below 0 or above 1073741823, a negative bitrate, fields beyond their length limit, and data after the end of the JSON document. The stored catalog SHALL stay unchanged when any of these is refused.

#### Scenario: Empty entry in an import
- **WHEN** an imported file has `null` in its list of folders
- **THEN** the import fails with an error and the receiver's list keeps working

### Requirement: Concurrent changes don't get lost
Changes to one catalog SHALL apply one at a time, so that every completed change is kept, and the file and the running service always hold the same catalog.

#### Scenario: Two imports at once
- **WHEN** two merge imports run at the same time
- **THEN** the catalog contains the stations of both

### Requirement: Virtual folders
A folder MAY hold a set of filters instead of stations, which makes it a virtual folder. The filters SHALL be country (ISO 3166-1 code), genres (up to 10), format (MP3, AAC or AAC+), text in the station name, language, minimum bitrate, sort order (`clickcount`, `votes`, `clicktrend`, `bitrate` or `name`) and maximum number of stations (up to 1000). All filters that are set SHALL match, and a station SHALL match the genres filter when it has any one of them. Blank and repeated genres SHALL be dropped on saving, ignoring case. A virtual folder SHALL set at least one of them, and SHALL hold no sub-folders and no stations. It MAY be at the top level or inside a folder. Its filters SHALL be saved, exported, imported and copied between receivers with the rest of the list, and it SHALL keep its place, id and rename and reorder behaviour like any folder.

#### Scenario: Valid virtual folder
- **WHEN** a list is saved with folder "Polish rock" and filters country `pl` and genre `rock`
- **THEN** the list is saved, with the country stored as `PL`

#### Scenario: Several genres
- **WHEN** a list is saved with folder "80s and 90s" and genres `80s`, `90s` and `80S`
- **THEN** the list is saved with genres `80s` and `90s`

#### Scenario: Too many genres
- **WHEN** a list is saved with a virtual folder with 11 genres
- **THEN** the save is refused with a message naming the folder and the field

#### Scenario: One filter is enough
- **WHEN** a list is saved with a virtual folder that sets only a language
- **THEN** the list is saved

#### Scenario: No filter that selects stations
- **WHEN** a list is saved with a virtual folder that sets no filter
- **THEN** the save is refused with a message naming the folder

#### Scenario: Value out of range
- **WHEN** a list is saved with a virtual folder with an unknown sort order, a negative minimum bitrate, or a maximum above 1000
- **THEN** the save is refused with a message naming the folder and the field

#### Scenario: Virtual folder with stations
- **WHEN** a list is saved with a virtual folder that also holds stations or sub-folders
- **THEN** the save is refused with a message naming the folder

#### Scenario: Export and import
- **GIVEN** a list with a virtual folder that sets every filter
- **WHEN** the list is exported and imported, by replacing or merging
- **THEN** the imported folder has the same filters

### Requirement: Stored data has a version
The data folder SHALL record one data version in a `schema-version` file, and each station list, including exported files, SHALL carry the same number in its `version` field. Data without a recorded version SHALL count as version 1.

#### Scenario: Data from before versions were recorded
- **GIVEN** a data folder with station lists and no `schema-version` file
- **WHEN** the app starts
- **THEN** the lists load unchanged and `schema-version` holds the current version

#### Scenario: New installation
- **GIVEN** an empty data folder
- **WHEN** the app starts
- **THEN** `schema-version` holds the current version and no copy is made

### Requirement: Older data is migrated on startup
When the stored data has an older version, the app SHALL save a copy of the station lists, receivers and settings in `backups/` before changing anything, convert the data one version at a time and record the new version, before anything else reads the data. The app SHALL keep the last 3 copies. The copies SHALL NOT contain the admin token.

#### Scenario: Update that changes the format
- **GIVEN** data at version 1 and an app at version 3
- **WHEN** the app starts
- **THEN** the data is at version 3, and `backups/` holds a copy of the version 1 data

#### Scenario: Migration fails
- **WHEN** a migration step fails
- **THEN** the app doesn't start, the log names the cause and the copy, and the next start continues from the last finished step with the same copy

### Requirement: Newer data is refused
The app SHALL NOT start on data with a newer version than it understands, and SHALL NOT change that data.

#### Scenario: Older app on newer data
- **GIVEN** data at a version newer than the app's
- **WHEN** the app starts
- **THEN** it exits with a message that says to install a newer version, and the data is unchanged

### Requirement: Import follows the data version
Importing a station list SHALL convert a file with an older version, and refuse a file with a newer version without changing the stored list.

#### Scenario: Export from a newer version
- **WHEN** the user imports a file with a newer version
- **THEN** the import is refused with a message, and the list doesn't change

#### Scenario: Export from an older version
- **WHEN** the user imports a file with an older version
- **THEN** it is converted and imported

### Requirement: Structure changes ship a migration
Every change to the structure of the stored data, including a new optional field, SHALL raise the data version and add a migration step and a sample of the previous version. The tests SHALL fail when the structure of the station lists or the receiver list changes without a new version, when a version has no step, or when a sample of an earlier version no longer loads.

#### Scenario: Field added without a migration
- **WHEN** a developer adds a stored field and leaves the data version as it is
- **THEN** `go test ./...` fails with a message that explains the procedure

### Requirement: Names can't be blank
Saving a list SHALL be refused when a folder or station name is empty or made only of spaces or invisible characters. Spaces and invisible characters at either end of a name SHALL be removed on saving.

#### Scenario: Folder with a blank name
- **WHEN** a list is saved with a folder named with only spaces, or only a zero-width space
- **THEN** the save is refused and the stored list doesn't change

#### Scenario: Invisible character before a name
- **WHEN** a list is saved with a folder whose name is a zero-width space followed by "Jazz"
- **THEN** the folder is saved as "Jazz"

### Requirement: Lists from older versions load
Catalog files from earlier versions SHALL load, whether they have no virtual folders or virtual folders that use only country, genre, format and name. Files of data version 1 SHALL be upgraded to data version 2, in the data folder and on import, and a virtual folder's genre SHALL become a list with that one genre.

#### Scenario: File without virtual folders
- **GIVEN** a catalog file saved by package 0.1.0-0003
- **WHEN** the service starts
- **THEN** the list loads and its folders and stations are unchanged

#### Scenario: File with the first virtual folders
- **GIVEN** a catalog file with a virtual folder that sets country and genre only
- **WHEN** the service starts
- **THEN** the list loads, the folder has that one genre in its list of genres, and it has no language, minimum bitrate, sort order or maximum set

#### Scenario: Upgrading the data folder
- **GIVEN** a data folder of data version 1 with a virtual folder inside a folder, filtering on genre `rock`
- **WHEN** the service starts
- **THEN** the virtual folder's genres are `rock`, the data version is 2, and a copy of the old data is in the backups folder

#### Scenario: Importing an older file
- **WHEN** a file of data version 1 with a virtual folder filtering on genre `rock` is imported
- **THEN** the imported folder's genres are `rock`
