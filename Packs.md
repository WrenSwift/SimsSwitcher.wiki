<!--- Wiki page for the Packs page of the SimsSwitcher application. -->
# Packs
This page provides information about managing game packs in the SimsSwitcher application.
## Overview
The Packs page allows users to view and manage the game packs they load when launching The Sims 4. This includes base game, expansion packs, game packs, and stuff packs. The application detects the installed packs by reading the "ep01", "gp01", "sp01", etc. folders in the Sims 4 installation directory. Users can create presets that include specific packs and switch between them easily.
## Features
- **View Installed Packs**: The application automatically detects and lists all installed packs by reading the Sims 4 installation directory.
- **Create Pack Presets**: Users can create presets that include specific packs. This allows for easy switching between different pack configurations.
- **Load Pack Presets**: Users can select a preset from the list and click "Load" to apply the selected pack configuration. This establishes the appropriate arguments for launching The Sims 4 with the selected packs.
- **Delete Pack Presets**: Users can select a preset from the list and click "Delete" to remove it from the list. This helps manage and organize presets.
- **Launch Sims 4 with Selected Packs**: After selecting packs, users can start the game with the chosen pack configuration.
## Usage
1. Ensure that the Sims 4 installation directory is set correctly in the [Settings page](settings) of the SimsSwitcher application.
2. Navigate to the Packs page in the SimsSwitcher application.
3. View the list of installed packs detected by the application.
4. To create a new pack preset, select the desired packs from the list and enter a name in the text box, then click "Save".
5. To load a saved preset, select it from the list and click "Load". This will prepare the application to launch The Sims 4 with the selected packs.
6. To delete a preset, select it from the list and click "Delete".
7. Click the "Launch with selected packs" button to start The Sims 4 with the chosen pack configuration.
## Notes
- The application reads the Sims 4 installation directory to detect installed packs. Ensure that this directory is set correctly in the Settings page.
- Packs are converted in the background to the appropriate name based on the folder names (e.g., "ep01" is converted to Outdoor Retreat). This is done to provide a user-friendly display of pack names by referencing a predefined mapping of folder names to pack names located in the applications inc folder. This mapping should be updated from the cloud when the application starts to ensure it includes the latest packs.
- Pack presets are stored via QSettings in the application configuration file.
## Troubleshooting
### No Packs Detected
- Ensure that the Sims 4 installation directory is set correctly in the [Settings page](settings) of the SimsSwitcher application.
- Verify that the Sims 4 game is installed and that you have packs installed.
- Ensure that the application has permission to read the Sims 4 installation directory.
- If you have received a network error when starting the application, the pack mapping file may not have been downloaded. Please check your internet connection and restart the application to attempt to download the file again. Also check the inc folder in the application directory to see if the packsDil.csv file exists.
- Restart the application to refresh the list of detected packs.
### Presets Not Saving or Loading
- Ensure that you have entered a valid name in the text box before clicking "Save".
- Make sure you select a preset from the list before clicking "Load" or "Delete".
- Ensure that you have the necessary permissions to modify the application configuration file where presets are stored.
### Not all Packs are Detected
- Ensure that the packs you expect to see are installed in your Sims 4 installation.
- The application relies on a predefined mapping of folder names to pack names. If a new pack has been released, ensure that the mapping file located in the inc folder is up to date. This file should be updated from the cloud when the application starts.
- Restart the application to refresh the list of detected packs.
- Report any issues with pack detection on the [GitHub Issues page](https://github.com/WrenSwift/SimsSwitcher/issues) as the cloud file may need to be updated.