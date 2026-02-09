# ARENA User Manual

Welcome to the official documentation for ARENA (Advanced Research Environment for Neurological Analysis), a MATLAB-based platform for performing interactive 3D analysis of deep brain stimulation (DBS) data. ARENA offers a powerful 3D viewport user interface, advanced interaction tools, and modular support for data workflows through plug-in add-ons. This page will walk you through the installation, usage, and core components of the system. 

## Features
* MATLAB-based 3D viewport
* Support for multiple actor layers (volumes, point clouds, electrodes, fibers, etc.)
* Interactive visualization configuration tools
* Built-in and add-on analysis workflows
* Flexible data import/export pipelines

## Getting Started
ARENA is designed for researchers working with deep brain stimulation data, particularly those who need to visualize and analyze spatial 3D information, predict outcomes, or process data from commercial neuroimaging tools.

### Installation

**Prerequisites**
* MATLAB (R2019b until R2025a)
  * Image Processing toolbox
  * Statistics toolbox
* Git (for cloning the repository)
* [lead-dbs.org](https://www.lead-dbs.org/)
* [SuretuneSDK](https://github.com/JonasRoothans/SuretuneSDK)

**Step-by-step Installation**
1. Clone the ARENA repository
2. Download and install dependencies
   * Download and install Lead-DBS by following instructions at [lead-dbs.org](https://www.lead-dbs.org/)
   * Clone or download [SuretuneSDK](https://github.com/JonasRoothans/SuretuneSDK) into a known directory.
3. Add ARENA to MATLAB path
   > Browse to the ARENA folder and right click-click to add this folder and subfolders to the path.
4. Run the setup
   >`startArena`
   >During this step, you will be prompted to locate the directories of Lead-DBS and SuresuiteSDK.
5. Launch ARENA
   >`newScene`


# User Interface Overview

Once launched, ARENA displays the 3D viewport, where different actors (data layers) can be added, manipulated, and analyzed. Each actor type supports dynamic visual options such as transparency and color.

## Actor Types
ARENA visualizes data through actors—modular components that represent a specific object in 3D space. Actor types are highly flexible and support interaction, transformation, and analysis.

Actors are generally divided into two categories:
* Primitive/Basic Actors: Represent low-level geometric or imaging data
* Composite/Research-Level Actors: Aggregate multiple components for higher-level interpretation

### Basic Actors:
* VoxelData: 3D volumetric dataset
* VoxelDataStack: a set of VoxelData objects and their weights.
* Fibers: Tractography streamlines
* Electrode: DBS electrodes with contacts
* PointCloud, VectorCloud: Geometric data visualization
* Mesh: 3D shape often based on volumetric data
* ObjFile: 3D shape based on an imported .obj file
* Scene: 3D viewport

All these actors can be individually manipulated, visualized, and used in spatial analysis.

### Composite / Research-Level Actor Types

ARENA also supports composite actors that integrate multiple data types into a unified structure. These are particularly valuable for advanced research workflows.

_VTA (Volume of Tissue Activated)_
> TheVTA class models the region of brain tissue affected by a DBS setup. As it is often the core of a research question The VTA class will hold references to all relevant aspects related to the VTA for contextual metadata.








