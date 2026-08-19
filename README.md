# Silkroad Online Quest Experience Calculator

## Overview

A desktop application for Silkroad Online players to calculate experience gains from quests. This tool helps you plan your leveling path by allowing you to search for quests, add them to a queue, and see exactly how much experience you'll gain and what level you'll reach.

## Features

- Search and select quests from a comprehensive database
- Add multiple quests to a queue for batch calculation
- Current level input with experience progress slider
- Calculate individual quest or all queued quests at once
- Progress projection showing exact level you'll reach
- Visual progress bar with percentage display
- Supports multiple quest reward files and speech files

## How It Works

The tool parses the game's data files to build a quest cache mapping quest names to their experience rewards. You can then select quests, set your current level and progress, and calculate the total experience gain.

## Data Files Required

You need to extract the following files from the game's `media.pk2` archive using a PK2 extraction tool:

- `leveldata.txt` (contains level experience requirements)
- `textquest_speech&name.txt` (maps quest codes to display names)
- `refquestreward.txt` (contains quest reward data)

**Note:** There may be multiple files named `textquest_speech&name.txt` or `refquestreward.txt` (e.g., `textquest_speech&name1000.txt`). The tool automatically finds and processes all variations.

### Files Location
``` bash
media.pk2\server_dep\silkroad\textdata\
```

### Obtaining Files
1. Download a PK2 extraction tool (such as `pk2 extract` or `sro_client_tools`)
2. Extract `media.pk2` from your Silkroad Online installation
3. Navigate to `server_dep\silkroad\textdata\`
4. Copy the required text files to the same directory as the application

## Quest Cache

The repository includes a pre-built `quests_cache.json` file generated from PSRO-Killer Alexander quest files. This allows you to use the application immediately without needing to parse the game files yourself.

If you want to rebuild the cache with your own game files, simply delete `quests_cache.json` and run the application - it will automatically parse the files in the current directory.

## Installation

### Option 1: Download the Executable (Recommended)

Download the latest release from the Releases page and run the `.exe` file directly - no Python installation required.
https://github.com/P1sco/SROQuestExpCalculator/releases

### Option 2: Run from Source with PyInstaller

1. Clone or download this repository
2. Install Python 3.8 or higher
3. Install dependencies:
``` bash
pip install PyQt6
```
4. Run the application:
``` bash
python QuestCalculator.py
```

### Building Your Own Executable

To package the application as a standalone executable:

``` bash
pip install pyinstaller
pyinstaller --onefile --windowed --icon=icon.ico QuestCalculator.py
```


### Dependencies

- Python 3.8+
- PyQt6

## Usage

1. Launch the application
2. Select a quest from the dropdown (start typing to search)
3. Click the "+" button to add it to the queue
4. Enter your current level
5. Adjust the experience progress slider to match your current progress
6. Select a quest in the queue and click "Calculate Quest EXP %" for individual calculation, or click "Calculate ALL Quests EXP %" for the entire queue
7. View the results showing total experience and projected level
