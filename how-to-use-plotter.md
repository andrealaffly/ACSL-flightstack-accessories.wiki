# Flight Data Processing and Plotting Pipeline

This guide explains how to process and visualize both real flight data and simulation outputs within the ACSL workflow.

## What this guide covers
- [Flight Data Processing and Plotting Pipeline](#flight-data-processing-and-plotting-pipeline)
  - [What this guide covers](#what-this-guide-covers)
  - [1. Overview](#1-overview)
    - [Real Flight Data (Flightstack Logs)](#real-flight-data-flightstack-logs)
    - [Simulation Data (PyChrono)](#simulation-data-pychrono)
  - [2. Directory Structure](#2-directory-structure)
  - [3. Processing Script Configuration](#3-processing-script-configuration)
    - [Configuration Parameters](#configuration-parameters)
  - [4. Running the Processing Script](#4-running-the-processing-script)
    - [Execution Steps](#execution-steps)
    - [Output](#output)
  - [5. Plotting the Results](#5-plotting-the-results)
    - [Key Parameters](#key-parameters)
    - [Plot Customization](#plot-customization)
      - [Time Limits](#time-limits)
      - [Selecting Plots](#selecting-plots)
  - [6. Running Individual Plots](#6-running-individual-plots)
    - [Code Sections](#code-sections)
    - [Execution](#execution)

---

## 1. Overview

Before diving into the setup, it is important to distinguish between the two supported data pipelines.

### Real Flight Data (Flightstack Logs)

Raw data recorded by the flightstack is stored in `.log` files, which are not directly compatible with MATLAB plotting utilities.

To visualize this data:
1. Run `createWorkspace.m` to parse `.log` files into a `.mat` workspace
2. Run the plotting script `Flightstack_PLOTTER.m` to create the plots

### Simulation Data (PyChrono)

Simulation outputs generated from PyChrono are already exported in `.mat` format.

To visualize this data:
1. Skip workspace generation
2. Directly run:
   - `PyChrono_PLOTTER.m`, or
   - `PyChrono_wrapper_PLOTTER.m`

> [!NOTE]
> The processing step (`createWorkspace.m`) is **only required for real flight data**.

---

## 2. Directory Structure

Ensure your data is organized exactly as follows before running the processing script:

```text
project_root/
├── createWorkspace.m                 % Main script
├── functions/                        % Helper functions
└── 2026/                             % Year
    └── 03/                           % Month
        └── 20260325/                 % Date (YYYYMMDD)
            └── HybridTwoLayerMRAC/   % Controller name
                ├── logs/             % Raw .log files
                ├── gains/            % Gain .json files
                └── mocap/            % Mocap logs
```

> [!IMPORTANT]
> The folder hierarchy must be preserved exactly, as the script relies on this structure for file discovery.

---

## 3. Processing Script Configuration

Open `createWorkspace.m` in MATLAB and locate the **CONFIG** section at the top of the file.

```matlab
properties.date_folder = '20260325';          % Set your date folder
properties.controller_folder = 'HybridTwoLayerMRAC'; % Set controller name

processMocap = true;      % Disable if no mocap data
processDebug = false;     % Enable if debug logs are available

properties.process_only_new_data = true;
% Set to false to force reprocessing and overwrite existing workspaces
```

### Configuration Parameters

- **`date_folder`**: Specifies the dataset date (YYYYMMDD)
- **`controller_folder`**: Specifies the controller used during the experiment
- **`processMocap`**: Enables processing of motion capture data
- **`processDebug`**: Enables parsing of debug logs
- **`process_only_new_data`**:
  - `true`: Skip already processed datasets
  - `false`: Force full reprocessing and overwrite existing outputs

---

## 4. Running the Processing Script

### Execution Steps

1. Open MATLAB  
2. Set the **Current Folder** to `project_root/`  
3. Run the script:
   - Click **Run**, or  
   - Type `createWorkspace` in the Command Window  

### Output

- Progress is printed in the console  
- Successful completion is indicated by:

```text
[INFO] DONE processing data!
```

- Generated workspace files (`.mat`) are saved in:

```text
.../ControllerName/workspaces/
```

> [!NOTE]
> The `workspaces/` directory is created automatically if it does not already exist.

---

## 5. Plotting the Results

Once the workspace has been generated, you can visualize the data using the appropriate plotting script.

Open the plotting script and configure the **global properties** section:

```matlab
pp.folder_name = '20260325';
pp.folder_controller = 'HybridTwoLayerMRAC';

pp.workspace_filename = 'workspace_log_20260325_192810.mat';

pp.auto_load_last_workspace = false;
% Set to true to automatically load the most recent workspace
```

### Key Parameters

- **`folder_name`**: Target dataset folder
- **`folder_controller`**: Controller type used
- **`workspace_filename`**: Specific workspace file to load
- **`auto_load_last_workspace`**:
  - `true`: Automatically loads latest workspace
  - `false`: Requires manual filename specification

---

### Plot Customization

#### Time Limits

```matlab
pp.x_lim_min = ...;
pp.x_lim_max = ...;
```

Restrict the time axis for all generated plots.

#### Selecting Plots

Plots are enabled/disabled by commenting:

```matlab
plotPosition(log, der, pp);      % Enabled
% plotVelocity(log, der, pp);    % Disabled
```

- Remove `%` to enable a plot  
- Add `%` to disable a plot  

Run the script to generate all selected figures.

---

## 6. Running Individual Plots

For faster iteration, MATLAB supports executing individual sections of the plotting script.

### Code Sections

Each plot is defined within a section marked by:

```matlab
%% Section Name
```

Example:

```matlab
%% Plot position vs time
plotPosition(log, der, pp);
```

### Execution

1. Click inside the desired section  
2. Press:
   - `Ctrl + Enter` (Windows/Linux)  
   - `Cmd + Enter` (Mac)  

Only that section will execute.

---

> [!IMPORTANT]
> Before running individual sections, you must execute the **first section** of the script (workspace loading and `pp` initialization).

Once the workspace is loaded into memory, you can execute any plot section independently without reloading data.

---