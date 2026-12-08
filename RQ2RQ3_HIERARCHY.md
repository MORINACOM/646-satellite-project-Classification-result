# ATLAS 分类结果（分级文档）

> 语料：Selected Projects for RQ2+RQ3 (category names).xlsx  
> 仓库数 **646**，节点 **437**，层级 **6 层**，一级分支 **11** 个，叶节点 **345** 个

## 图表

### tree_00_overview

![tree_00_overview](charts/tree_00_overview.png)

### tree_01_ground_station_and_communi

![tree_01_ground_station_and_communi](charts/tree_01_ground_station_and_communi.png)

### tree_02_satellite_image_processing

![tree_02_satellite_image_processing](charts/tree_02_satellite_image_processing.png)

### tree_03_satellite_orbit_and_conste

![tree_03_satellite_orbit_and_conste](charts/tree_03_satellite_orbit_and_conste.png)

### tree_04_satellite_mission_operatio

![tree_04_satellite_mission_operatio](charts/tree_04_satellite_mission_operatio.png)

### tree_05_environmental_monitoring_a

![tree_05_environmental_monitoring_a](charts/tree_05_environmental_monitoring_a.png)

### tree_06_satellite_data_infrastruct

![tree_06_satellite_data_infrastruct](charts/tree_06_satellite_data_infrastruct.png)

### tree_07_educational_and_research_p

![tree_07_educational_and_research_p](charts/tree_07_educational_and_research_p.png)

### tree_08_space_weather_and_astronom

![tree_08_space_weather_and_astronom](charts/tree_08_space_weather_and_astronom.png)

### tree_09_satellite_hardware_and_emb

![tree_09_satellite_hardware_and_emb](charts/tree_09_satellite_hardware_and_emb.png)

### tree_10_miscellaneous

![tree_10_miscellaneous](charts/tree_10_miscellaneous.png)

### tree_11_non_satellite_non_space_so

![tree_11_non_satellite_non_space_so](charts/tree_11_non_satellite_non_space_so.png)

## 一、树形总览

```text
Software (646 repos)
  └─ Ground Station and Communication [58]
    └─ Satellite tracking and antenna pointing [10]
      └─ Orbit Prediction and Look Angle Calculation [2]
      └─ Antenna Rotator Control and Pointing Systems [4]
      └─ Integrated Tracking and Scheduling Systems [4]
    └─ Signal reception and decoding [11]
      └─ Decoder [5]
        └─ Amateur satellite protocol decoders [2]
        └─ Weather satellite decoders [1]
        └─ Specific mission or constellation decoders [2]
      └─ Demodulator [1]
      └─ Signal Correction [1]
      └─ Ground Station Automation and Management [4]
    └─ Ground station control and telemetry display [8]
      └─ Telemetry visualization and monitoring [4]
      └─ Protocol implementation and data handling [3]
      └─ Hardware control and interfacing [1]
    └─ Link budget and communication system simulation [11]
      └─ Link Budget Calculators [2]
      └─ Physical Layer Simulators [3]
      └─ System-Level Simulators [2]
      └─ Beam and Coverage Analysis Tools [2]
      └─ Protocol and Access Simulators [1]
      └─ Propagation and Geometry Calculators [1]
    └─ Network simulation and performance analysis [6]
      └─ Network Simulators [2]
      └─ Measurement Studies [3]
      └─ Algorithm Implementations [1]
    └─ Data processing and utilities [5]
      └─ GNSS signal snapshot processing [1]
      └─ Space packet header encoding/decoding [1]
      └─ GNSS observation data processing [1]
      └─ Image compression codec [1]
      └─ NMEA data parsing and visualization [1]
    └─ Documentation and educational resources [5]
      └─ Curated list [1]
      └─ Step-by-step guide [1]
      └─ Reference collection [2]
      └─ Demonstration website [1]
    └─ Hardware and embedded systems [2]
  └─ Satellite Image Processing and Analysis [193]
    └─ Image Segmentation [49]
      └─ Building and infrastructure segmentation [11]
        └─ Building and Rooftop Segmentation [6]
          └─ Deep learning with U-Net architecture [3]
          └─ Classical computer vision with OpenCV [1]
          └─ General deep learning segmentation (unspecified architecture) [2]
        └─ Road Segmentation [4]
        └─ Sports Field Segmentation [1]
      └─ Vegetation and agriculture segmentation [5]
        └─ Tree counting and localization [2]
        └─ Forest/tree cover segmentation [2]
        └─ Orchard/agricultural field segmentation [1]
      └─ Water body segmentation [2]
      └─ Cloud and atmospheric segmentation [7]
        └─ General cloud cover detection [2]
        └─ Cloud organization classification [4]
        └─ Contrail detection [1]
      └─ Land cover and land use classification [4]
      └─ General-purpose segmentation frameworks [7]
        └─ Encoder-decoder with skip connections (U-Net style) [2]
        └─ Fully convolutional network (FCN) without skip connections [2]
        └─ Instance segmentation with Mask R-CNN [1]
        └─ Segment Anything Model (SAM) based [1]
        └─ Custom PyTorch network with modular training components [1]
      └─ Solar panel and renewable energy segmentation [2]
      └─ Disaster and environmental monitoring segmentation [2]
      └─ Multi-class semantic segmentation for general land features [9]
        └─ U-Net variants [6]
          └─ Standard U-Net with basic training [1]
          └─ U-Net with modified encoder backbone [2]
          └─ U-Net with specialized loss functions [1]
          └─ U-Net variants and multi-class handling [2]
        └─ Multi-architecture and advanced models [3]
    └─ Image Classification [31]
      └─ Convolutional Neural Network (CNN) based classification [20]
        └─ Standard CNN (custom or basic architectures) [13]
          └─ Land Cover and Land Use Classification [4]
          └─ Object and Feature Detection [5]
            └─ Ship detection [2]
            └─ Coastal damage detection [1]
            └─ Iceberg detection [1]
            └─ Aircraft and watercraft detection [1]
          └─ General Purpose or Unspecified Classification [4]
        └─ ResNet and variants [6]
          └─ ResNet50 with transfer learning [3]
          └─ Custom residual network from scratch [1]
          └─ Multiple ResNet variants [1]
          └─ ResNet with flexible training strategy [1]
        └─ Model compression and benchmarking [1]
      └─ Vision Transformer (ViT) based classification [1]
      └─ Hybrid CNN-RNN classification [1]
      └─ Traditional machine learning classification [5]
        └─ Tree-based ensemble methods [2]
        └─ Clustering-based methods [2]
        └─ Linear and generalized linear models [1]
      └─ Unspecified or minimal description classification [4]
    └─ Object Detection [19]
      └─ Vehicles [7]
        └─ Supervised deep learning [4]
        └─ Specialized deep learning for satellite video [3]
      └─ Buildings and Infrastructure [6]
        └─ Swimming Pool Detection [1]
        └─ Road and Transportation Infrastructure Detection [1]
        └─ Building Footprint Detection [2]
        └─ Sports Facility Detection [1]
        └─ Energy Infrastructure Detection [1]
      └─ Natural Features and Landmarks [3]
      └─ General Object Detection [3]
    └─ Change Detection [6]
      └─ Classical image processing [2]
      └─ Machine learning / deep learning [1]
      └─ Feature-based registration and matching [1]
      └─ Platform-specific / integrated workflow [1]
      └─ Application-oriented with undefined methodology [1]
    └─ Image Enhancement and Restoration [16]
      └─ Super-Resolution [6]
        └─ Single-image super-resolution [3]
        └─ Multi-frame / video super-resolution [2]
        └─ Sensor-specific translation super-resolution [1]
      └─ Denoising [2]
      └─ Pansharpening [1]
      └─ Dehazing [1]
      └─ Missing Data Reconstruction [2]
      └─ Radiometric Correction [1]
      └─ Cloud Removal [1]
      └─ General Visual Enhancement [2]
    └─ Image-to-Image Translation [7]
      └─ GAN-based Image-to-Image Translation [4]
      └─ Diffusion Model-based Image Generation [1]
      └─ Unspecified Deep Generative Model [2]
    └─ Data Access and Retrieval [18]
      └─ Sentinel-specific (non-GEE) [5]
        └─ Copernicus SciHub API [2]
        └─ SentinelHub API [2]
        └─ Amazon Earth Search STAC API [1]
      └─ Landsat-specific (non-GEE) [2]
      └─ Other specific satellite/source [7]
        └─ Google Maps / Google APIs [1]
        └─ Bing Maps Tile System [1]
        └─ ENSAT (Himawari-8/9 AHI) [1]
        └─ PRISMA [1]
        └─ MapTiler / Generic Tile Services [1]
        └─ Himawari-8 [1]
        └─ GOES-R (GOES-16/18) [1]
      └─ Google Earth Engine-based [4]
    └─ Image Stitching and Mosaicking [2]
    └─ Visualization and Interactive Tools [13]
      └─ Web Applications [6]
        └─ Interactive imagery exploration and manipulation [3]
        └─ Spectral response visualization and analysis [1]
        └─ Time-lapse generation and temporal visualization [1]
        └─ Imagery retrieval and analysis platform [1]
      └─ Desktop Applications [2]
      └─ Notebooks and Scripts [3]
      └─ Libraries and Packages [1]
      └─ System Utilities and Daemons [1]
    └─ Specialized Analysis and Prediction [27]
      └─ Forecasting and temporal prediction [3]
      └─ Regression for continuous variable estimation [5]
        └─ Meteorological variable estimation [1]
        └─ Biophysical and ecological variable estimation [3]
        └─ Image value mapping and transformation [1]
      └─ Domain-specific feature extraction [3]
      └─ Image matching and retrieval [4]
      └─ Specialized geospatial analysis [3]
      └─ Utility and general-purpose analysis [9]
        └─ General-purpose geospatial analysis toolkits [3]
        └─ Specialized index or metric calculators [2]
        └─ Platform-specific processing scripts [1]
        └─ Domain-specific validation and extraction tools [2]
        └─ Exploratory data analysis scripts [1]
    └─ Dataset and Benchmark [4]
    └─ General Processing Pipeline [1]
  └─ Satellite Orbit and Constellation Simulation [117]
    └─ Orbit Propagation and Determination [22]
      └─ Analytical propagation using SGP4/TLE [5]
        └─ Core propagation library [1]
        └─ Orbit computation utility [2]
        └─ Satellite tracking and visualization tool [1]
        └─ Integrated simulation framework [1]
      └─ Numerical propagation from orbital elements [7]
        └─ Keplerian two-body only [4]
        └─ Two-body with J2 perturbation [3]
      └─ Orbit determination from observations [5]
        └─ Classical geometric methods [2]
        └─ Statistical estimation and filtering [2]
        └─ TLE generation and update [1]
      └─ Ephemeris-based position and Doppler calculation [3]
      └─ General satellite analysis and utilities [2]
    └─ Visualization and 3D Rendering [32]
      └─ 2D Map and Chart Visualization [8]
        └─ Static charts and plots [3]
        └─ Interactive map overlays [3]
        └─ Live/real-time visual dashboards [2]
      └─ 3D Globe and Scene Visualization [12]
        └─ Web-based with Three.js [4]
        └─ Web-based with Cesium [2]
        └─ Web-based with other JavaScript 3D libraries [2]
        └─ Desktop or native application [1]
        └─ Unspecified or minimal rendering technology [3]
      └─ Augmented Reality and Physical Overlay [3]
      └─ Dashboard and Data-Driven Application [9]
        └─ Web-based Interactive Visualization [6]
          └─ Solar System Visualization [1]
          └─ Earth Satellite Constellation Visualization [5]
            └─ Trajectory path rendering [1]
            └─ Dashboard with multiple views [4]
        └─ Mobile Application [1]
        └─ Analysis and ETL Workspace [2]
    └─ Real-Time Tracking and Pass Prediction [17]
      └─ Live Position Tracking [4]
      └─ Pass Prediction [4]
      └─ Overhead Notification and Alerting [2]
      └─ Integrated Tracking and Prediction Suites [4]
      └─ Web Scraping and Data Retrieval [3]
    └─ Constellation and Network Simulation [14]
      └─ Coverage and visibility analysis [3]
      └─ Constellation design and visualization [3]
      └─ Network simulation and protocol evaluation [5]
        └─ Custom-built simulators [2]
        └─ Framework-based network simulators [2]
        └─ Emulation and testbed environments [1]
      └─ Mission-level analysis and specialized applications [3]
    └─ Attitude Control and Dynamics [7]
      └─ Mathematical and Computational Foundations [1]
      └─ Numerical Integration Methods [1]
      └─ Closed-Loop Attitude Control Simulation [3]
      └─ Closed-Loop Orbit Control Simulation [2]
    └─ Mission Analysis and Planning [13]
      └─ Conjunction and collision risk assessment [4]
      └─ Intercept and rendezvous planning [1]
      └─ Observation scheduling and coverage planning [2]
      └─ Orbital lifetime and decay analysis [1]
      └─ Mission simulation and visualization [4]
      └─ Satellite maneuver and anomaly detection [1]
    └─ Data Services and Libraries [9]
      └─ TLE Data Retrieval [2]
      └─ Orbit Propagation Library [3]
      └─ Backend Service with Propagation [2]
      └─ Coverage Calculation Utility [1]
      └─ Orbit Data Scraper and Metrics Generator [1]
    └─ Educational and Experimental [3]
  └─ Satellite Mission Operations and Control [23]
    └─ Flight Software [7]
      └─ On-Board Data Handling (OBDH) [1]
      └─ Attitude Determination and Control System (ADCS) [2]
      └─ Payload Control and Data Processing [2]
      └─ Subsystem Control (e.g., Power, Thermal) [1]
      └─ General Flight Software Framework [1]
    └─ Ground Control and Operations [5]
      └─ Mission Planning and Scheduling [1]
      └─ Event Management and Tracking [1]
      └─ Mission Control and Command [1]
      └─ Integrated Operations Framework [2]
    └─ Simulation and Modeling [6]
      └─ Thermal Simulation [1]
      └─ Mission Design and Analysis [1]
      └─ Attitude and Orbit Control System Design [2]
      └─ Mission Scheduling Simulation [1]
      └─ Reinforcement Learning for Control [1]
    └─ Data Analysis and Processing [2]
    └─ Development Tools and Frameworks [3]
  └─ Environmental Monitoring and Earth Observation Applications [74]
    └─ Vegetation and Agriculture [20]
      └─ Crop Type Mapping and Classification [5]
        └─ General Crop Type Classification [2]
        └─ Oil Palm Detection [1]
        └─ Cotton Field Detection [1]
        └─ Early Crop Detection (Crop-Agnostic) [1]
      └─ Vegetation Index Analysis and Monitoring [6]
        └─ Vegetation index mapping and visualization [1]
        └─ Vegetation index time series analysis and resilience metrics [2]
        └─ Vegetation index change detection between two dates [1]
        └─ General-purpose vegetation index exploration systems [1]
        └─ Vegetation index phenology analysis [1]
      └─ Agricultural Land Use and Database Management [3]
      └─ Crop Yield Prediction and Estimation [2]
      └─ Invasive Species Detection and Forest Health Assessment [3]
      └─ Data Access and API Tools for Agricultural Applications [1]
    └─ Water Resources [10]
      └─ Flood and inundation monitoring [3]
      └─ Water quality assessment [2]
      └─ Water level and extent estimation [3]
      └─ Wave and coastal dynamics [1]
      └─ Hydrological model calibration [1]
    └─ Air Quality and Atmospheric Composition [10]
      └─ Nitrogen Dioxide (NO2) Monitoring and Analysis [3]
      └─ Methane (CH4) Detection and Quantification [1]
      └─ Carbon Dioxide (CO2) Retrieval [1]
      └─ Multi-Pollutant Data Pipelines and Dashboards [1]
      └─ Atmospheric Constituent Modeling and Climatology [1]
      └─ Greenhouse Gas Retrieval from Spectrometer Data [1]
      └─ Air Quality Impact Studies and Multivariate Analysis [1]
      └─ Emission Source Tracking and Atmospheric Transport [1]
    └─ Fire Detection and Monitoring [9]
      └─ Deep Learning Based Detection and Segmentation [4]
      └─ Geospatial Data Visualization and Mapping [2]
      └─ Integrated Systems and Notification Platforms [2]
      └─ Data Analysis and Algorithm Exploration [1]
    └─ Weather and Climate [9]
      └─ Satellite simulator integration and evaluation [2]
      └─ Machine learning-based forecasting [4]
      └─ Precipitation data blending and statistical analysis [2]
      └─ Application development for weather alerts [1]
    └─ Land Cover and Land Use [6]
      └─ Urban land cover and growth mapping [1]
      └─ Land surface temperature estimation [1]
      └─ Forest cover and deforestation monitoring [4]
    └─ Cryosphere and Polar Science [1]
    └─ Wildlife and Ecology [2]
    └─ Disaster Response and Risk Assessment [3]
    └─ General Environmental Indicators and Tools [4]
  └─ Satellite Data Infrastructure and Management [36]
    └─ Data Acquisition and Download [7]
      └─ Direct API and archive access [3]
      └─ Web scraping and HTML parsing [1]
      └─ Geospatial processing and subsetting [1]
      └─ Decentralized and IPFS-based acquisition [1]
      └─ Undefined or minimal functionality [1]
    └─ Data Management and Storage [5]
      └─ Frontend/Interface Systems [2]
      └─ Data Acquisition/Ingestion Systems [2]
      └─ Monitoring/Status Tracking Systems [1]
    └─ Data Processing and Analysis [12]
      └─ Data Access and Extraction [1]
      └─ Data Transformation and Preprocessing [3]
      └─ Data Analysis and Computation [2]
      └─ Data Packaging and Distribution [1]
      └─ Pipeline Orchestration and Automation [2]
      └─ Metadata and Filename Handling [2]
      └─ General Geoprocessing Utilities [1]
    └─ Data Distribution and Serving [4]
    └─ Data Cataloging and Discovery [4]
    └─ Data Visualization and Exploration [3]
    └─ Datasets and Benchmarks [1]
  └─ Educational and Research Projects [41]
    └─ Thesis/dissertation research [4]
    └─ Course assignments and projects [8]
      └─ Satellite Control and Simulation [2]
      └─ Data Science and Machine Learning [3]
      └─ Software Development and Data Structures [1]
      └─ Web Development and Visualization [2]
    └─ Workshop and tutorial materials [7]
      └─ Remote sensing and geospatial analysis [5]
        └─ Cloud-based processing and data cubes [1]
        └─ Python ecosystem for satellite imagery [1]
        └─ Hybrid local and cloud raster processing [2]
        └─ Deep learning for land use/land cover classification [1]
      └─ Environmental monitoring with satellite data [1]
      └─ Medical imaging analysis [1]
    └─ Learning experiments and personal exploration [6]
      └─ Generative Models and Image Transformation [1]
      └─ Image Classification with Deep Learning [2]
      └─ Semantic Segmentation [1]
      └─ GPS Simulation and Positioning [1]
      └─ Hackathon and Exploratory Prototypes [1]
    └─ Curated literature collections and bibliographies [2]
    └─ Replication and reproducibility packages [4]
    └─ Educational hardware/software kits and simulations [3]
    └─ Data analysis and visualization projects [5]
      └─ Statistical modeling [2]
      └─ Deep learning [1]
      └─ Descriptive visualization and analysis [2]
    └─ Satellite communications exercises and calculations [1]
    └─ Research software and tools [1]
  └─ Space Weather and Astronomy [12]
    └─ Data acquisition and access [2]
    └─ Data analysis and processing [5]
      └─ Cross-mission event correlation [1]
      └─ Machine learning classification [1]
      └─ Data visualization and interpretation [1]
      └─ Statistical analysis [1]
      └─ Predictive modeling [1]
    └─ Simulation and modeling [2]
    └─ Observation planning and scheduling [1]
    └─ Instrumentation and calibration [1]
    └─ Image detection and object identification [1]
  └─ Satellite Hardware and Embedded Systems [22]
    └─ On-Board Computer and Core Avionics Software [5]
      └─ Operating system image builders and provisioning tools [1]
      └─ Real-time operating system (RTOS) based flight software [1]
      └─ Bare-metal system software [1]
      └─ Hardware abstraction and API frameworks [1]
      └─ OBC hardware design files [1]
    └─ Payload Software [2]
    └─ Communication Subsystem Software [4]
    └─ Power Subsystem Software [2]
    └─ Tracking, Pointing, and Ground Support Hardware Software [3]
    └─ Hardware Design and Datasets [4]
    └─ Educational CanSat and Small Satellite Projects [1]
    └─ Propulsion Subsystem Software [1]
  └─ Miscellaneous [59]
    └─ Configuration and Deployment [8]
      └─ Deployment Automation [3]
      └─ Configuration Management [2]
      └─ Environment Setup for Specific Use Cases [2]
      └─ Personal Infrastructure Configuration [1]
    └─ Visualization and Mapping [9]
      └─ Web-based interactive mapping [3]
      └─ Desktop or native application [2]
      └─ Simple or static web display [3]
      └─ Automated retrieval and posting [1]
    └─ Communication and Networking [7]
      └─ Messaging and chat systems [2]
      └─ Network libraries and protocol toolkits [1]
      └─ Mesh and ad-hoc networking [1]
      └─ Conditional access and security modules [1]
      └─ Satellite-based timing and synchronization [1]
      └─ Geolocation and scanning [1]
    └─ Data Analysis and Processing [3]
    └─ Simulation and Modeling [3]
    └─ Information and Reference [4]
    └─ Application and Service [9]
      └─ Space and Satellite Information [2]
      └─ Navigation and Location Services [1]
      └─ Content Aggregation and Personal Publishing [1]
      └─ Environmental and Resource Assessment [2]
      └─ Safety and Monitoring [2]
      └─ Instrument Control and Laboratory Automation [1]
    └─ Game and Entertainment [3]
    └─ Plugin and Extension [3]
    └─ Unclassified or Insufficient Information [10]
      └─ No documentation [4]
      └─ Minimal metadata only [4]
      └─ Generic template documentation [1]
      └─ Adequate documentation [1]
  └─ Non-Satellite/Non-Space Software [11]
    └─ Development Tools and Libraries [3]
    └─ Observability and Monitoring [1]
    └─ Infrastructure Automation and Management [1]
    └─ End-User Applications [5]
      └─ Utility and Diagnostic Tools [2]
      └─ Business and Operations Management [2]
      └─ Game Client Modifications [1]
    └─ Non-Software Artifacts [1]
```

## 二、逐级明细

每个节点：仓库数 · 分类维度 · 定义 · 判定标准；叶子后面列出其包含的仓库。

### **Ground Station and Communication** —— 58 个仓库

- **分类维度**：Ground station and communication software functional role
- **定义**：Software for communicating with satellites, receiving telemetry, and managing ground-based equipment.
- **判定标准**：Includes ground station applications, antenna tracking, packet decoding, and communication protocol implementations.
- **下级**：8 个

#### **Satellite tracking and antenna pointing** —— 10 个仓库

- **分类维度**：Primary functional role in satellite tracking and antenna pointing
- **定义**：Software and hardware designs for predicting satellite orbits, calculating look angles, and controlling antenna rotators or pointing systems.
- **判定标准**：Repository primarily focuses on orbit prediction, pass scheduling, azimuth/elevation calculation, or rotator control. Examples include TLE-based tracking, antenna controllers, and pass schedulers.
- **下级**：3 个

##### Orbit Prediction and Look Angle Calculation —— 2 个仓库

- **分类维度**：Primary functional role in satellite tracking and antenna pointing
- **定义**：Repositories that focus on computing satellite positions, look angles (azimuth, elevation), Doppler shift, and related parameters from orbital data such as TLEs.
- **判定标准**：The repository's primary output is numeric or derived data about satellite passes, without directly controlling hardware. It typically uses algorithms like SGP4 and provides an API or command-line interface for calculations.
- **仓库**（2）：

  - `cubehub/pysattracker` — calculating azimuth, elevation, doppler shift etc for satellite overflights.
  - `pcabreracamara/QTrigdoppler` — communication frequency correction

##### Antenna Rotator Control and Pointing Systems —— 4 个仓库

- **分类维度**：Primary functional role in satellite tracking and antenna pointing
- **定义**：Repositories that implement hardware control for antenna rotators or pointing mechanisms, including embedded software for microcontrollers and interfaces to commercial rotators.
- **判定标准**：The repository directly drives motors, sends commands to rotators, or implements control loops (e.g., PID) for azimuth/elevation. It often targets specific hardware (Arduino, ESP32, Icom rigs) and may include sensor integration (GPS, IMU).
- **仓库**（4）：

  - `AmrHammdalla/pointing_satellites` — an automatic pointing system for a satellite antenna using an Arduino.
  - `grinje/AutoSatTracker` — tracks satellites with custom hardware based on stepper motors.
  - `kfnx/Chinasat11-auto-tracking` — a course over ground of GPS to sensor Antenna orientation.
  - `W8LID/LID-Track` — based on TLE orbital data to real-time calculate and drive the Antenna to point satellite

##### Integrated Tracking and Scheduling Systems —— 4 个仓库

- **分类维度**：Primary functional role in satellite tracking and antenna pointing
- **定义**：Repositories that combine orbit prediction, scheduling, and often rotator control into a complete system for automated satellite tracking and data reception.
- **判定标准**：The repository provides an end-to-end solution: it calculates passes, schedules observations, and optionally controls rotators and radios. It often includes a server component, GUI, or automation scripts.
- **仓库**（4）：

  - `Mephiro/ARTSystem` — Call the n2yo API, which indirectly uses the SGP4 algorithm for orbit prediction.
  - `tomvdb/satellite-server` — a satellite tracking system
  - `radio-satellites/auto-scheduler` — Automatically schedule satellite passes!
  - `CommissaireMagret/avoid_leosar` — schedule satellite passes

#### **Signal reception and decoding** —— 11 个仓库

- **分类维度**：Functional role in signal reception and decoding pipeline
- **定义**：Software that receives, demodulates, decodes, or processes raw satellite signals into usable data such as images, telemetry, or packets.
- **判定标准**：Repository implements or supports signal acquisition, demodulation, decoding, or post-processing of satellite downlinks. Includes SDR-based receivers, decoders for specific protocols, and tools for extracting information from raw IQ or audio.
- **下级**：4 个

##### **Decoder** —— 5 个仓库

- **分类维度**：By satellite protocol or mission family
- **定义**：Software that converts demodulated or raw digital data into usable information such as images, telemetry, or packets by interpreting specific satellite protocols.
- **判定标准**：Repository primarily focuses on decoding a particular satellite's downlink format (e.g., FUNcube, S-VISSR, HADES-D, ORBCOMM) after demodulation has already occurred or as part of an integrated pipeline. It includes protocol-specific parsing, error checking, and data extraction.
- **下级**：3 个

###### Amateur satellite protocol decoders —— 2 个仓库

- **分类维度**：By satellite protocol or mission family
- **定义**：Decoders for protocols used by amateur radio satellites, often with open standards and community-driven development.
- **判定标准**：Repository decodes data from satellites designed for amateur radio use, typically using AX.25, CSP, or custom amateur protocols.
- **仓库**（2）：

  - `baskiton/SatsDecoder` — image decoding
  - `AMSAT-EA/HADES-D-decoder` — decode the incoming packet (checking CRC and doing the descrambling). It a bit is not received in time, it ab…

###### Weather satellite decoders —— 1 个仓库

- **分类维度**：By satellite protocol or mission family
- **定义**：Decoders for meteorological satellites that transmit imagery and telemetry, often in specific formats like S-VISSR.
- **判定标准**：Repository decodes signals from weather satellites, focusing on image data such as visible or infrared channels.
- **仓库**（1）：

  - `Foxiks/gr-FengYun2` — image decoding

###### Specific mission or constellation decoders —— 2 个仓库

- **分类维度**：By satellite protocol or mission family
- **定义**：Decoders tailored to a particular satellite or constellation, such as FUNcube or ORBCOMM, with specialized frame formats.
- **判定标准**：Repository is explicitly designed for one satellite or constellation, implementing its unique protocol stack (e.g., FUNcube frames, ORBCOMM packets).
- **仓库**（2）：

  - `funcube-dev/go` — decodes FUNcube formated (AO40) satellite transimissions into 256 byte frames, tracks peaks, tunes an FC dong…
  - `fbieberly/ORBCOMM-receiver` — signal decode

##### Demodulator —— 1 个仓库

- **分类维度**：Functional role in signal reception and decoding pipeline
- **定义**：Software that extracts digital symbols or bits from raw radio frequency (RF) or intermediate frequency (IF) signals, often using software-defined radio techniques.
- **判定标准**：Repository primarily implements the physical layer processing needed to recover digital data from analog signals (e.g., using GNU Radio blocks or custom DSP). It may include filtering, synchronization, and symbol recovery, but stops short of protocol decoding.
- **仓库**（1）：

  - `Blockstream/gr-blocksat` — contains GNU Radio out-of-tree OOT module

##### Signal Correction —— 1 个仓库

- **分类维度**：Functional role in signal reception and decoding pipeline
- **定义**：Software that pre-processes received signals to correct for impairments such as Doppler shift before further processing.
- **判定标准**：Repository's primary purpose is to correct a known signal impairment (e.g., Doppler shift) on raw IQ data. It operates on recorded or streaming samples and outputs corrected samples, without performing demodulation or decoding itself.
- **仓库**（1）：

  - `RYNEQ/dopplerfix` — signal correction for fixing Doppler shift on satellite signals

##### Ground Station Automation and Management —— 4 个仓库

- **分类维度**：Functional role in signal reception and decoding pipeline
- **定义**：Software that automates the overall process of satellite signal reception, including pass scheduling, recording, and coordination of multiple components.
- **判定标准**：Repository focuses on orchestrating the reception pipeline: tracking satellites using TLE data, scheduling observations, managing recordings, and possibly distributing decoded data. It may include decoding but its primary contribution is automation and management of the ground station.
- **仓库**（4）：

  - `dernasherbrezon/r2cloud` — receives and decodes various radio signals from satellites using software-defined radio (SDR) technology. It …
  - `va7eex/Pi_WXRX` — Receive and decode NOAA satellites with a Raspberry Pi.
  - `hazcoper/distributed_ground_station` — Satellite signal reception, scheduling, orbit prediction and data storage at distributed earth stations
  - `darkiron71/GOES-SATELLITE-IMAGES-RASPBERRYPI` — Raspberry Pi

#### **Ground station control and telemetry display** —— 8 个仓库

- **分类维度**：Primary functional role of ground station software
- **定义**：Software that manages ground station hardware, displays telemetry, or provides interfaces for monitoring and commanding satellites.
- **判定标准**：Repository focuses on ground station operations: telemetry visualization, serial communication with spacecraft, hardware control (e.g., TNC, rotator), or user interfaces for monitoring. Includes dashboards, mission control software, and protocol implementations for ground-to-satellite links.
- **下级**：3 个

##### Telemetry visualization and monitoring —— 4 个仓库

- **分类维度**：Primary functional role of ground station software
- **定义**：Software primarily focused on displaying and monitoring telemetry data from satellites or rovers.
- **判定标准**：The main purpose is to present telemetry data (e.g., sensor readings, status, position) in a user interface, often with charts, maps, or dashboards. It may receive data from serial ports, network, or files, but its core is visualization.
- **仓库**（4）：

  - `rai-shi/NEILA-Ground_Station` — telemetry data from satellites
  - `JVital2013/vitality-goes` — showcasing Geostationary Weather Satellite Data
  - `BerraUrhan/GroundStation` — telemetry data from satellites
  - `crapbagaah/cubesat_varc` — show satellite trajectory

##### Protocol implementation and data handling —— 3 个仓库

- **分类维度**：Primary functional role of ground station software
- **定义**：Software that defines, implements, or processes communication protocols for satellite or rover links, including packet parsing, serialization, and validation.
- **判定标准**：The primary focus is on the protocol layer: message framing, encoding/decoding, error checking, or protocol state machines. It may be a library, sample code, or a protocol specification with code.
- **仓库**（3）：

  - `DoctorEngineer/Satellite-Communication-Subsystem` — link protocol simulation uses Simple Serial Protocol (SSP) for the physical connections and AX.25 protocol fo…
  - `anatolianroverchallenge/rscp` — Provides a standardized, cross-language communication protocol interface.
  - `shrhrw/CommunicationsProtocol` — A sample Satellite Communications Protocol. This project parses a known packet of size 12 byes, verifies the …

##### Hardware control and interfacing —— 1 个仓库

- **分类维度**：Primary functional role of ground station software
- **定义**：Software that directly controls or interfaces with ground station hardware such as radios, rotors, or other equipment.
- **判定标准**：The main purpose is to send commands to hardware, manage hardware connections, or bridge between different hardware/software systems. It often deals with device-specific protocols or inter-process communication.
- **仓库**（1）：

  - `sachatholl/MyDDENet` — Implemented a network encapsulation and forwarding mechanism for a communication protocol.

#### **Link budget and communication system simulation** —— 11 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Tools for calculating link budgets, simulating satellite communication links, or analyzing physical layer performance.
- **判定标准**：Repository performs mathematical analysis or simulation of satellite communication links, including link budget calculations, BER analysis, modulation/coding simulations, or network simulations. Often uses MATLAB, Python, or specialized simulation frameworks.
- **下级**：6 个

##### Link Budget Calculators —— 2 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Tools specifically designed to compute link budgets for satellite communication links, including parameters like signal-to-noise ratio, atmospheric attenuation, and antenna size.
- **判定标准**：The repository's primary purpose is to calculate link budget parameters. It may include user interfaces, input/output handling, and use of propagation models, but does not simulate the full communication chain or physical layer waveforms.
- **仓库**（2）：

  - `cfragoas/SatLink` — satellite downlink link budget calculations.
  - `vahidjfr/Satellite-Link-Budget-Beamforming-and-Multi-beam-Coverage` — link budget calculations with and without atmospheric impairments

##### Physical Layer Simulators —— 3 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Simulators that model the physical layer of satellite communication systems, including modulation, coding, filtering, synchronization, and channel effects.
- **判定标准**：The repository focuses on simulating the transmission and reception of signals at the waveform level. It typically implements digital communication components such as modulators, demodulators, error correction, and channel models.
- **仓库**（3）：

  - `aditya2331/Satellite-Modem-Project` — implements data sending and receiving of the physical layer for satellite communication links.
  - `Ayan-Biswas-Pranta/Modeling-Performance-Analysis-of-RF-Satellite-Downlink` — analyzes the performance of a satellite communication downlink system by varying antenna diameter, carrier fr…
  - `youneselha/OFDM` — Implement an OFDM transmission in a frequency selective channel context

##### System-Level Simulators —— 2 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Simulators that model entire satellite communication systems or subsystems, including multiple components like transmitters, channels, and receivers, often to evaluate overall performance metrics such as bit error rate or coverage.
- **判定标准**：The repository provides a simulation of a satellite communication system or a significant part of it, integrating multiple blocks. It may include standards compliance (e.g., DVB-S2) and allow parameter variation to study system behavior.
- **仓库**（2）：

  - `OrlandoYan/Satellite-communication-system-project` — link budget calculation, baseband simulation, modulation
  - `motapaolla/satellite-communication-simulator` — link budget analysis

##### Beam and Coverage Analysis Tools —— 2 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Tools focused on analyzing or planning satellite beams, including beam assignment, beamforming, and coverage area calculations.
- **判定标准**：The repository's primary function is to handle beam-related aspects: assigning beams to users, computing beam patterns, or evaluating multi-beam coverage. It may involve geometric calculations, interference analysis, and user distribution modeling.
- **仓库**（2）：

  - `ybenkaci/Multibeam-satellite-system-simulator` — Multibeam Simulation, satellite link performance, Co-channel Interference calculation
  - `rludwick/Starlink` — Communication beam resource allocation

##### Protocol and Access Simulators —— 1 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Simulators or analysis tools for medium access control (MAC) or other communication protocols in satellite networks, focusing on aspects like reservation, contention, and success rates.
- **判定标准**：The repository simulates or analyzes protocol behavior, such as dispute resolution in reservation protocols. It emphasizes logical channel access and conflict handling rather than physical layer details.
- **仓库**（1）：

  - `tomasferrerb/SatelliteProtocol` — implements a success rate analysis tool for the dispute resolution process in the satellite reservation proto…

##### Propagation and Geometry Calculators —— 1 个仓库

- **分类维度**：Simulation and analysis focus in satellite link and communication systems
- **定义**：Tools that compute radiowave propagation parameters and satellite link geometry, such as elevation angles, path lengths, and atmospheric effects based on ITU recommendations.
- **判定标准**：The repository provides functions or modules for calculating propagation-related quantities, often for educational or research purposes. It focuses on the space-earth path and environmental effects, not on full link budgets or system simulations.
- **仓库**（1）：

  - `pge679/Satellite_Calculations` — Calculate key parameters (e.g., satellite elevation angle and slant path range) related to satellite link geo…

#### **Network simulation and performance analysis** —— 6 个仓库

- **分类维度**：Functional purpose of satellite network research tool
- **定义**：Simulators and analysis tools for satellite networks, including routing, latency, and quality of service studies.
- **判定标准**：Repository models satellite network behavior, such as constellation routing, link performance, or comparison with terrestrial networks. Includes simulation frameworks, measurement studies, and caching or resource allocation algorithms.
- **下级**：3 个

##### Network Simulators —— 2 个仓库

- **分类维度**：Functional purpose of satellite network research tool
- **定义**：Software that models satellite network behavior by simulating nodes, links, and protocols, allowing users to configure scenarios and observe outcomes.
- **判定标准**：Repository provides a simulation environment or framework for satellite networks, where users can set up topologies, traffic patterns, or algorithms and run experiments. The core output is simulation results, not real-world measurements or a specific algorithm proposal.
- **仓库**（2）：

  - `arjnklc/D2D-Caching-Simulation` — hybrid network simulation enables comparing different Device to Device caching algorithms, such as LRU (Least…
  - `n0ahds/satellite-network-sim` — network status simulation of LEO and MEO satellites

##### Measurement Studies —— 3 个仓库

- **分类维度**：Functional purpose of satellite network research tool
- **定义**：Repositories that collect, process, and analyze data from real-world satellite network deployments (e.g., Starlink) to characterize performance, latency, or other metrics.
- **判定标准**：Repository includes data collection scripts, datasets, or analysis tools that use empirical data from actual satellite networks. The primary contribution is measurement results and insights, often tied to a publication. The tool is not a general-purpose simulator but rather a means to reproduce or extend a specific study.
- **仓库**（3）：

  - `hgreenstein/Starlink-Latency-Analysis` — analyze the variability in the latency of Starlink's satellite network across different times and locations.
  - `clarkzjw/mmsys24-starlink-livestreaming` — measurement study on the Starlink access network, examining its performance across different protocol layers
  - `Starlink-Project/Satellite-vs-Cellular` — a measurement study of the Starlink LEO satellite network in comparison with cellular networks, aiming to ide…

##### Algorithm Implementations —— 1 个仓库

- **分类维度**：Functional purpose of satellite network research tool
- **定义**：Implementations of specific routing, caching, or other algorithms intended for satellite networks, often accompanied by simulation setups to evaluate their performance.
- **判定标准**：Repository centers on a particular algorithm or method proposed for satellite networks. While it may include simulation code, the focus is on demonstrating the algorithm's behavior and performance, typically in comparison to baselines. The algorithm is the primary artifact.
- **仓库**（1）：

  - `silent-rookie/Dynamic_Load_Balancing_Routing_Algorithm` — implements the congestion prediction algorithm for network

#### **Data processing and utilities** —— 5 个仓库

- **分类维度**：Data type and processing function
- **定义**：Tools for processing, converting, or managing satellite-related data, including GNSS data, telemetry formats, and image compression.
- **判定标准**：Repository provides utilities for data manipulation, format conversion, or specialized processing not directly tied to signal reception or simulation. Includes GNSS data processing, image codecs, and visualization tools.
- **下级**：5 个

##### GNSS signal snapshot processing —— 1 个仓库

- **分类维度**：Data type and processing function
- **定义**：Tools for handling raw GNSS signal snapshots, including acquisition, positioning algorithm development, and dataset provision.
- **判定标准**：Repository provides or processes raw GNSS signal snapshots (e.g., one-bit samples) or datasets of such snapshots for algorithm development or testing.
- **仓库**（1）：

  - `JonasBchrt/snapshot-gnss-data-2` — Positioning Data

##### Space packet header encoding/decoding —— 1 个仓库

- **分类维度**：Data type and processing function
- **定义**：Libraries for encoding and decoding standardized space packet headers, such as CCSDS SpacePacket headers.
- **判定标准**：Repository implements encoding/decoding of space communication packet headers following standards like CCSDS.
- **仓库**（1）：

  - `mzakocs/libspacepacket` — encoding and decoding CCSDS SpacePacket headers

##### GNSS observation data processing —— 1 个仓库

- **分类维度**：Data type and processing function
- **定义**：Code for processing GNSS logger or receiver output (e.g., RINEX files) to extract position, satellite coordinates, carrier phase, and other observables.
- **判定标准**：Repository processes GNSS observation data (e.g., RINEX, raw logger output) to derive quantities like position, satellite coordinates, or carrier phase.
- **仓库**（1）：

  - `Rango-T10000/GNSS_logger_data_processing` — process the data receiving via GNSS_logger

##### Image compression codec —— 1 个仓库

- **分类维度**：Data type and processing function
- **定义**：Compression systems for satellite imagery, including lossless, lossy, and near-lossless compression tailored for Earth observation data.
- **判定标准**：Repository implements or provides a codec for compressing satellite images, often focusing on efficiency for satellite-to-ground communication.
- **仓库**（1）：

  - `gici-uab/v2f_codec` — Image compression

##### NMEA data parsing and visualization —— 1 个仓库

- **分类维度**：Data type and processing function
- **定义**：Tools for parsing NMEA sentences from GPS receivers and converting them to visualization formats like KML for geographic display.
- **判定标准**：Repository parses NMEA-format GPS data and/or converts it to KML or similar formats for visualization in mapping tools.
- **仓库**（1）：

  - `msacwendychan/NMEAtoKML` — data parse, data format transformation

#### **Documentation and educational resources** —— 5 个仓库

- **分类维度**：Type of informational content provided
- **定义**：Repositories that primarily provide guides, lists, or informational websites rather than executable software.
- **判定标准**：Repository content is predominantly documentation, tutorials, or curated lists. May include some code but the main purpose is informational.
- **下级**：4 个

##### Curated list —— 1 个仓库

- **分类维度**：Type of informational content provided
- **定义**：A repository that aggregates and organizes links, tools, or resources on a specific topic.
- **判定标准**：Contains a structured list of external resources, often with descriptions and categorization; the repository itself is not the primary source of the information but points to other sources.
- **仓库**（1）：

  - `barbeau/awesome-gnss` — This repository is a community-maintained list of open-source Global Navigation Satellite System (GNSS) softw…

##### Step-by-step guide —— 1 个仓库

- **分类维度**：Type of informational content provided
- **定义**：A repository that provides detailed instructions or procedures to accomplish a specific task or setup.
- **判定标准**：Content is instructional, with sequential steps, configuration details, and troubleshooting; often includes personal experience and specific hardware/software recommendations.
- **仓库**（1）：

  - `nelinory/WMC7-DishNetwork-Guide` — satellite receiver Dish Network VIP 211K

##### Reference collection —— 2 个仓库

- **分类维度**：Type of informational content provided
- **定义**：A repository that serves as a central repository of factual information, often presented as a website for quick lookup.
- **判定标准**：Content is primarily informational, static, and organized for reference; may include data, tables, or summaries; not necessarily instructional or list-based.
- **仓库**（2）：

  - `radio-satellites/radio-satellites.github.io` — collection of amateur radio satellite information
  - `aosterwyk/satellite-shortcuts` — viewing FM satellite information

##### Demonstration website —— 1 个仓库

- **分类维度**：Type of informational content provided
- **定义**：A repository that hosts a website to showcase or visualize the results of a project or system.
- **判定标准**：The main purpose is to present outcomes or demonstrations, often with interactive or visual elements; the repository may contain code for the website itself but the focus is on displaying results.
- **仓库**（1）：

  - `Fan-Yiheng/audio-image-demo` — Visualization of results

#### Hardware and embedded systems —— 2 个仓库

- **分类维度**：Ground station and communication software functional role
- **定义**：Hardware designs, embedded firmware, or integrated hardware-software solutions for satellite communication and ground station equipment.
- **判定标准**：Repository provides hardware schematics, PCB layouts, RF components, or embedded code that runs on dedicated hardware (e.g., microcontrollers, single-board computers) for satellite communication purposes. Includes RF filters, transceivers, and custom gateways that combine hardware and software.
- **仓库**（2）：

  - `DarylWM/PnP-Satellite-Gateway` — Raspberry Pi
  - `cernohorsky/137MHz-BandPassFilter` — 137 MHz bandpass filter

### **Satellite Image Processing and Analysis** —— 193 个仓库

- **分类维度**：Primary functional purpose of satellite image processing and analysis tools
- **定义**：Tools and libraries for processing, analyzing, and visualizing satellite imagery.
- **判定标准**：Includes image download, preprocessing, segmentation, classification, change detection, and feature extraction from optical, radar, or hyperspectral data.
- **下级**：12 个

#### **Image Segmentation** —— 49 个仓库

- **分类维度**：Segmentation target or application focus
- **定义**：Tools that partition satellite images into meaningful regions or assign class labels to each pixel.
- **判定标准**：The repository's primary function is to perform semantic, instance, or panoptic segmentation of satellite imagery, producing pixel-level masks or region boundaries.
- **下级**：9 个

##### **Building and infrastructure segmentation** —— 11 个仓库

- **分类维度**：Specific infrastructure element targeted for segmentation
- **定义**：Repositories that focus on segmenting or extracting man-made structures such as buildings, rooftops, roads, and other infrastructure.
- **判定标准**：The primary target of segmentation is built environment features (e.g., buildings, rooftops, roads, parking lots, solar panels, sports fields).
- **下级**：3 个

###### **Building and Rooftop Segmentation** —— 6 个仓库

- **分类维度**：Specific technical approach or methodology for building/rooftop segmentation
- **定义**：Repositories that segment buildings, rooftops, or building footprints from satellite or aerial imagery.
- **判定标准**：The primary target is man-made building structures, including rooftops, building footprints, or individual buildings. May involve counting buildings or extracting their outlines.
- **下级**：3 个

###### Deep learning with U-Net architecture —— 3 个仓库

- **分类维度**：Specific technical approach or methodology for building/rooftop segmentation
- **定义**：Repositories that employ the U-Net neural network architecture or its variants for segmentation.
- **判定标准**：The repository explicitly mentions using U-Net, custom U-Net, or a U-Net-based model. This includes modifications like depthwise separable convolutions or custom layers.
- **仓库**（3）：

  - `khorrami1/Deep-Learning-for-segmentation-with-application-to-roof-detection-from-satellite-images` — roof detection
  - `joyce0803/Satellite-Image-Segmentation` — Detecting Buildings And Non Buildings
  - `sukeshan/Satellite-Image-Segmentaion` — counting number of buildings

###### Classical computer vision with OpenCV —— 1 个仓库

- **分类维度**：Specific technical approach or methodology for building/rooftop segmentation
- **定义**：Repositories that use traditional image processing and segmentation techniques implemented with the OpenCV library, without deep learning.
- **判定标准**：The repository's primary method is based on classical image processing algorithms (e.g., thresholding, morphological operations, contour detection) using OpenCV, and does not involve neural networks.
- **仓库**（1）：

  - `HPYC1305KABU/Image_Segmentation_using_opencv` — Building detection

###### General deep learning segmentation (unspecified architecture) —— 2 个仓库

- **分类维度**：Specific technical approach or methodology for building/rooftop segmentation
- **定义**：Repositories that apply deep learning for segmentation but do not specify a particular architecture in the provided description.
- **判定标准**：The repository uses deep learning for segmentation, but the architecture is not explicitly named (e.g., no mention of U-Net, FCN, etc.). It may provide pretrained models and inference notebooks.
- **仓库**（2）：

  - `finnthedawg/DeepRoofs` — rooftop extraction
  - `Kohli25/Satellite-Image-Analysis` — Building Footprint Extraction

###### Road Segmentation —— 4 个仓库

- **分类维度**：Specific infrastructure element targeted for segmentation
- **定义**：Repositories that segment roads or road networks from satellite or aerial imagery.
- **判定标准**：The primary target is road infrastructure, including road pixels, road networks, or road surfaces. May involve extracting road masks or road centerlines.
- **仓库**（4）：

  - `Abhigyan126/Road-Segmentation` — road segmentation
  - `MrMayank28/Road_Network_Extraction_from_Satellite_Imagery` — road extraction
  - `AJAY-VENICHARLA/RoadExtraction` — road extraction
  - `dariopavllo/road-segmentation` — road classification

###### Sports Field Segmentation —— 1 个仓库

- **分类维度**：Specific infrastructure element targeted for segmentation
- **定义**：Repositories that segment sports fields (e.g., tennis courts, basketball courts, baseball fields) from satellite imagery.
- **判定标准**：The primary target is sports fields or specific court types, often for mapping or updating OpenStreetMap.
- **仓库**（1）：

  - `jremillard/images-to-osm` — detecting instance segmentation using CNN

##### **Vegetation and agriculture segmentation** —— 5 个仓库

- **分类维度**：Segmentation target specificity
- **定义**：Repositories that segment vegetation, trees, crops, orchards, or agricultural fields.
- **判定标准**：The primary target is plant life, forests, agricultural land, or green cover.
- **下级**：3 个

###### Tree counting and localization —— 2 个仓库

- **分类维度**：Segmentation target specificity
- **定义**：Repositories that segment individual trees to count and locate them, often in dense forests or orchards.
- **判定标准**：The primary goal is to count trees or delineate individual tree crowns; output typically includes tree counts or tree location masks.
- **仓库**（2）：

  - `Rdehbozorgi/Counting-trees-of-satellite-images-using-DL` — tree count calculation
  - `PopoolaIbrahim/Tree-Counting-Model-using-Deep-Learning--Satellite-Imagery` — Counting Trees

###### Forest/tree cover segmentation —— 2 个仓库

- **分类维度**：Segmentation target specificity
- **定义**：Repositories that segment areas covered by trees or forests, focusing on mapping tree cover extent rather than individual trees.
- **判定标准**：The output is a binary or multi-class mask indicating tree-covered regions; used for deforestation monitoring, forest health assessment, or general green cover estimation.
- **仓库**（2）：

  - `anirudh458/DIP_project_Greenery_Cover` — identify the amount of greenery and urban cover
  - `Rohit8y/Semantic-Segmentation-Forestry` — semantic segmentation of trees from satellite imagery of forestry areas.

###### Orchard/agricultural field segmentation —— 1 个仓库

- **分类维度**：Segmentation target specificity
- **定义**：Repositories that segment man-made agricultural fields, such as orchards, focusing on delineating field boundaries.
- **判定标准**：The target is agricultural field parcels, often with structured planting patterns; used for precision agriculture or land management.
- **仓库**（1）：

  - `yashvakil/orchard-segmentation` — Segmentation of man made fields

##### Water body segmentation —— 2 个仓库

- **分类维度**：Segmentation target or application focus
- **定义**：Repositories that identify and segment water bodies such as rivers, lakes, and oceans.
- **判定标准**：The primary target is water surfaces.
- **仓库**（2）：

  - `akhilchibber/Water-Segmentation` — Deep Learning based Water Segmentation in Satellite Imagery
  - `salmamuhammede/Water-Segmentation-of-Satellite-images-U-NET-Cellula-computer-vision-task-` — identify and segment water bodies in satellite imagery

##### **Cloud and atmospheric segmentation** —— 7 个仓库

- **分类维度**：Target atmospheric phenomenon or cloud type
- **定义**：Repositories that detect and segment cloud cover or atmospheric phenomena in satellite imagery.
- **判定标准**：The primary target is clouds or atmospheric features.
- **下级**：3 个

###### General cloud cover detection —— 2 个仓库

- **分类维度**：Target atmospheric phenomenon or cloud type
- **定义**：Repositories that segment or classify all types of clouds in satellite images, typically to produce cloud masks for preprocessing or general cloud analysis.
- **判定标准**：The repository's goal is to detect cloud pixels regardless of cloud type or organization; often used as a preprocessing step for other remote sensing tasks.
- **仓库**（2）：

  - `kenzaxtazi/cloud-id` — Cloud Identification in Satellite Images
  - `adodangeh/CloudPee-Net` — cloud detection from satellite images.

###### Cloud organization classification —— 4 个仓库

- **分类维度**：Target atmospheric phenomenon or cloud type
- **定义**：Repositories focused on classifying or segmenting cloud patterns based on their organization (e.g., sugar, flower, fish, gravel) as in the Kaggle 'Understanding Clouds from Satellite Images' competition.
- **判定标准**：The repository is explicitly linked to the Kaggle competition or aims to categorize cloud formations by their organizational patterns, often using segmentation or classification models.
- **仓库**（4）：

  - `kakirastern/Kaggle-Clouds-Classification-2019` — cloud identification to understand cloud organization
  - `Erlemar/Understanding-Clouds-from-Satellite-Images` — cloud identification to understand image
  - `liuminghao0830/understanding-cloud-organization` — cloud identification to understand cloud organization
  - `Tez01/Understanding-clouds-from-satellite-images` — cloud identification to understand image

###### Contrail detection —— 1 个仓库

- **分类维度**：Target atmospheric phenomenon or cloud type
- **定义**：Repositories that detect and segment contrails (condensation trails from aircraft) in satellite imagery.
- **判定标准**：The repository specifically targets linear cloud-like features caused by aircraft, often using specialized loss functions or models to handle line structures.
- **仓库**（1）：

  - `patmejia/resunet-contrail` — ResUNet for Contrail Detection

##### Land cover and land use classification —— 4 个仓库

- **分类维度**：Segmentation target or application focus
- **定义**：Repositories that perform pixel-level classification of land cover types (e.g., urban, forest, water, bare soil) or land use categories.
- **判定标准**：The primary goal is to assign each pixel to a land cover or land use class, often for mapping or monitoring.
- **仓库**（4）：

  - `association-rosia/flair-2` — Land Cover/Land use applications
  - `Pratham082/Computer-Vision` — classification of land cover types
  - `ICTD-IITD/IndiaSAT` — Land-Cover Classification
  - `kprimetis/Large_Scale_Land_Cover_Mapping_with_Satellite_Imagery_and_CNN` — land cover mapping

##### **General-purpose segmentation frameworks** —— 7 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Repositories that provide flexible pipelines or frameworks for segmentation of arbitrary features in satellite imagery, not tied to a specific object class.
- **判定标准**：The tool is designed to be trained or configured for various segmentation targets (e.g., buildings, roads, cars) rather than a single pre-defined class.
- **下级**：5 个

###### Encoder-decoder with skip connections (U-Net style) —— 2 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Frameworks that use a symmetric encoder-decoder architecture with skip connections to combine high-level semantic information with fine spatial details, commonly known as U-Net or similar variants.
- **判定标准**：The repository's primary segmentation model is based on an encoder-decoder structure with lateral skip connections, often implemented with convolutional and deconvolutional layers.
- **仓库**（2）：

  - `ptalon91/cnn-for-satellite-data` — conv-deconv neural network for semantic segmentation
  - `rkcosmos/Satellite-Kaggle` — conv-deconv neural network for semantic segmentation

###### Fully convolutional network (FCN) without skip connections —— 2 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Frameworks that employ a fully convolutional network architecture that progressively downsamples and then upsamples feature maps without explicit skip connections, relying on learned upsampling to recover resolution.
- **判定标准**：The segmentation model is a fully convolutional network that does not use skip connections between encoder and decoder stages; upsampling is achieved through transposed convolutions or interpolation.
- **仓库**（2）：

  - `mapbox/robosat` — fully convolutional neural nets for segmentation
  - `eric-erki/robosat` — fully convolutional neural nets for segmentation

###### Instance segmentation with Mask R-CNN —— 1 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Frameworks that perform instance segmentation using a Mask R-CNN architecture, which extends Faster R-CNN with a branch for predicting segmentation masks on each region of interest.
- **判定标准**：The repository is built around Mask R-CNN or a variant, providing separate masks for each object instance rather than a single semantic label per pixel.
- **仓库**（1）：

  - `Lynchez/Satellite-Image-Segmentation` — CNN to image segmentation

###### Segment Anything Model (SAM) based —— 1 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Frameworks that leverage the Segment Anything Model (SAM) or its variants (e.g., FastSAM) for promptable or automatic segmentation of arbitrary objects.
- **判定标准**：The repository uses SAM or a derivative model as the core segmentation engine, often with a user interface for interactive or automatic segmentation.
- **仓库**（1）：

  - `Kirouane-Ayoub/Satellite-Imagery-Segmentation-with-Fast-SAM` — convolutional neural network (CNN)-based model designed for the Segment Anything task.

###### Custom PyTorch network with modular training components —— 1 个仓库

- **分类维度**：Model architecture and training approach
- **定义**：Frameworks that provide a customizable neural network implemented in PyTorch, with modular components for loss functions, optimizers, and schedulers, allowing users to adapt the architecture to their needs.
- **判定标准**：The repository offers a PyTorch-based segmentation network with a structured training pipeline and explicit customization options, but does not adhere to a widely recognized architecture like U-Net or Mask R-CNN.
- **仓库**（1）：

  - `Dynamical-LR/Satellite-Segmentation` — Object detection

##### Solar panel and renewable energy segmentation —— 2 个仓库

- **分类维度**：Segmentation target or application focus
- **定义**：Repositories that specifically segment solar panels or solar farms.
- **判定标准**：The primary target is photovoltaic installations.
- **仓库**（2）：

  - `dframirez-usmc/solar-segmentation` — detect solar panels
  - `yzyly1992/SSSwin` — detect solar panels

##### Disaster and environmental monitoring segmentation —— 2 个仓库

- **分类维度**：Segmentation target or application focus
- **定义**：Repositories that segment features related to disaster assessment or environmental monitoring, such as erosion, urban heat islands, or flood damage.
- **判定标准**：The segmentation target is tied to a specific environmental or disaster-related phenomenon.
- **仓库**（2）：

  - `puria-radmard/satellite` — Identifying urban heat islands
  - `Andrii-Radyhin/Erosion-detection` — soil erosion detection

##### **Multi-class semantic segmentation for general land features** —— 9 个仓库

- **分类维度**：Model architecture and training strategy
- **定义**：Repositories that segment multiple land feature classes (e.g., buildings, roads, vegetation, water) in a single model, often using datasets like DeepGlobe or ISPRS.
- **判定标准**：The model is trained to output multiple classes covering diverse land features, not just a single target.
- **下级**：2 个

###### **U-Net variants** —— 6 个仓库

- **分类维度**：Model architecture variants and training strategies
- **定义**：Repositories that use a U-Net or closely related encoder-decoder architecture as the core segmentation model.
- **判定标准**：The model is described as U-Net, a modification of U-Net (e.g., U-Net2), or a U-Net with a specific backbone (e.g., ResNet, InceptionResNetV2).
- **下级**：4 个

###### Standard U-Net with basic training —— 1 个仓库

- **分类维度**：Model architecture variants and training strategies
- **定义**：Repositories that implement a standard U-Net architecture without significant modifications to the encoder backbone or loss functions, and use straightforward training procedures.
- **判定标准**：Uses vanilla U-Net (or minor modifications) with common loss functions like cross-entropy or Dice loss; no custom encoder or advanced loss; training on standard datasets with basic preprocessing.
- **仓库**（1）：

  - `rijul10/Semantic-Segmentation-of-Satellite-Images` — semantic segmentation based on UNet

###### U-Net with modified encoder backbone —— 2 个仓库

- **分类维度**：Model architecture variants and training strategies
- **定义**：Repositories that replace the standard U-Net encoder with a pre-trained or custom backbone (e.g., ResNet, InceptionResNetV2) to leverage transfer learning or improve feature extraction.
- **判定标准**：Uses a non-default encoder (e.g., ResNet, InceptionResNetV2) integrated into the U-Net architecture; may involve transfer learning from ImageNet or other datasets.
- **仓库**（2）：

  - `jayrajsinh255/Satellite_Image_segmentation` — Satellite Image segmentation using u-net based model
  - `ayushdabra/dubai-satellite-imagery-segmentation` — semantic segment based on a InceptionResNetV2 encoder based UNet CNN model

###### U-Net with specialized loss functions —— 1 个仓库

- **分类维度**：Model architecture variants and training strategies
- **定义**：Repositories that employ custom or combined loss functions (e.g., Dice Loss, Focal Loss, Jaccard loss) to address class imbalance or improve segmentation quality.
- **判定标准**：Uses loss functions beyond standard cross-entropy, such as Dice loss, focal loss, or a combination; may explicitly mention handling class imbalance.
- **仓库**（1）：

  - `trishla18/Satellite-imagery-using-U-Net` — a deep learning-based image segmentation system using a U-Net model.

###### U-Net variants and multi-class handling —— 2 个仓库

- **分类维度**：Model architecture variants and training strategies
- **定义**：Repositories that use modified U-Net architectures (e.g., U-Net2) or implement multi-class segmentation with separate binary models per class.
- **判定标准**：Uses a U-Net variant (like U-Net2) or trains separate binary classifiers for each class; may handle overlapping classes or complex label structures.
- **仓库**（2）：

  - `uditsangule/Building_Car_Detector_ISPRS` — detect Cars and Building
  - `rogerxujiang/dstl_unet` — Object detection

###### Multi-architecture and advanced models —— 3 个仓库

- **分类维度**：Model architecture and training strategy
- **定义**：Repositories that implement or compare multiple architectures beyond U-Net, or use a specialized network designed for joint tasks.
- **判定标准**：The repository includes models such as DeepLabv3+, PSPNet, or a custom single-branch network for stereo matching and segmentation; or explicitly compares multiple architectures.
- **仓库**（3）：

  - `CVEO/S3Net` — Semantic Segmentation with a Single-Branch Semantic Stereo Network
  - `chengduzhusiyu/Deep-Satellite-Image-Segmentation` — Satellite Image Segmentation using Deep Learning techniques
  - `JenAlchimowicz/Semantic-segmentation-with-PyTorch-Satellite-Imagery` — semantic segmentation based on UNet

#### **Image Classification** —— 31 个仓库

- **分类维度**：Classification approach and model architecture
- **定义**：Tools that assign a single label to an entire satellite image or patch, such as land cover type or presence of an object.
- **判定标准**：The repository's primary function is to classify whole images or patches into predefined categories, outputting a class label rather than pixel-level masks.
- **下级**：5 个

##### **Convolutional Neural Network (CNN) based classification** —— 20 个仓库

- **分类维度**：CNN architecture and training strategy
- **定义**：Repositories that use convolutional neural networks as the primary model for image classification, including architectures like standard CNNs, ResNet, VGG, EfficientNet, MobileNet, and custom CNN designs.
- **判定标准**：The repository explicitly mentions using a CNN or a variant (e.g., ResNet, VGG, EfficientNet) for classification. This includes transfer learning with CNN backbones, custom CNN architectures, and hybrid models where CNN is the main component.
- **下级**：3 个

###### **Standard CNN (custom or basic architectures)** —— 13 个仓库

- **分类维度**：Application domain of satellite image classification tasks
- **定义**：Repositories that use a standard convolutional neural network architecture, either custom-built or a basic CNN without a specific well-known architectural name like ResNet or VGG.
- **判定标准**：The repository's primary model is a CNN that is not a specific named architecture such as ResNet, VGG, EfficientNet, MobileNet, etc. The architecture may be defined from scratch or be a simple sequential CNN.
- **下级**：3 个

###### Land Cover and Land Use Classification —— 4 个仓库

- **分类维度**：Application domain of satellite image classification tasks
- **定义**：Repositories that classify satellite images into land cover or land use categories, such as forests, urban areas, agricultural land, or specific zoning types.
- **判定标准**：The primary task is to assign a label indicating the type of land surface or human use of the land from satellite imagery.
- **仓库**（4）：

  - `CoyoteColt/Image-Classification` — image classification convolutional neural networks (CNNs)
  - `SamirSuhib/Python_TensorFlow_satellite_image` — image classification convolutional neural networks (CNNs)
  - `shakasom/Deep-Learning-for-Satellite-Imagery` — Land Cover/Land use applications
  - `HarshSingh2009/Landscape-Satellite-Image-detection` — Object detection

###### **Object and Feature Detection** —— 5 个仓库

- **分类维度**：Target object or feature type detected in satellite images
- **定义**：Repositories that focus on detecting the presence of specific objects or features in satellite images, such as ships, aircraft, icebergs, or coastal damage.
- **判定标准**：The primary task is binary or multi-class classification for the presence/absence or type of a particular object or feature, rather than broad land cover categorization.
- **下级**：4 个

###### Ship detection —— 2 个仓库

- **分类维度**：Target object or feature type detected in satellite images
- **定义**：Repositories focused on identifying ships in satellite images.
- **判定标准**：The repository's primary task is binary or multi-class classification to determine whether an image contains a ship or to detect ship presence.
- **仓库**（2）：

  - `banthia-pooja/Image_Processing_CNN` — image classification based on Deep Neural Network
  - `jkleiber/ship-identification` — analyze ship

###### Coastal damage detection —— 1 个仓库

- **分类维度**：Target object or feature type detected in satellite images
- **定义**：Repositories focused on identifying damage to coastal areas, such as erosion or infrastructure harm, in satellite images.
- **判定标准**：The repository's primary task is to classify or detect coastal damage using satellite imagery, often for disaster response.
- **仓库**（1）：

  - `Aryan-Jadhav3009/Coastal-Damage-detection-from-satellite-images` — detect coastal damage in satellite images

###### Iceberg detection —— 1 个仓库

- **分类维度**：Target object or feature type detected in satellite images
- **定义**：Repositories focused on distinguishing icebergs from other objects (e.g., ships) in satellite images.
- **判定标准**：The repository's primary task is binary classification of images as iceberg or non-iceberg, typically for environmental monitoring or navigation safety.
- **仓库**（1）：

  - `Logeshwari0809/Iceberg-Detection-in-Satellite-Images` — leverages Convolutional Neural Networks (CNN) to detect icebergs in satellite images

###### Aircraft and watercraft detection —— 1 个仓库

- **分类维度**：Target object or feature type detected in satellite images
- **定义**：Repositories focused on detecting both aircraft and watercraft in satellite images, often as a multi-class classification task.
- **判定标准**：The repository's primary task is to classify satellite images into categories including aircraft and watercraft, typically using a CNN with multiple output classes.
- **仓库**（1）：

  - `sthompson717/Classification-of-Aircraft-and-Watercraft-in-Satellite-Images` — Classification of Aircraft and Watercraft

###### General Purpose or Unspecified Classification —— 4 个仓库

- **分类维度**：Application domain of satellite image classification tasks
- **定义**：Repositories that implement generic CNN-based satellite image classification without a clearly specified application domain or with a focus on methodology rather than a specific task.
- **判定标准**：The repository's description does not indicate a particular application (e.g., land cover, object detection) or presents the work as a general framework for satellite image classification.
- **仓库**（4）：

  - `prathamesh223/Satellite-Image-Classification-Using-CNN` — image classification convolutional neural networks (CNNs)
  - `PavanMutyla/Satellite_image_classifier` — image classification convolutional neural networks (CNNs)
  - `Ehab311/satellite-image-classification` — image classification convolutional neural networks (CNNs)
  - `ayushk7102/CNN-Satellite-Image-Classifier` — Image classification via convolutional neural network (CNN)

###### **ResNet and variants** —— 6 个仓库

- **分类维度**：ResNet variant and training strategy
- **定义**：Repositories that use ResNet (Residual Network) architectures, including ResNet50, ResNet50V2, or custom residual networks, as the primary model for classification.
- **判定标准**：The repository explicitly mentions using ResNet or a residual network architecture, either as a pre-trained model or built from scratch.
- **下级**：4 个

###### ResNet50 with transfer learning —— 3 个仓库

- **分类维度**：ResNet variant and training strategy
- **定义**：Repositories that employ the ResNet50 architecture with pre-trained weights (typically from ImageNet) and fine-tune on satellite imagery.
- **判定标准**：Uses ResNet50 as the backbone; initializes with pre-trained weights; fine-tunes on the target satellite dataset.
- **仓库**（3）：

  - `OedoSoldier/Landuse-ResNet` — land use classification
  - `Aayushi-2808/Classifying_Buildings_Post_Hurricane_using_Satellite_Imagery` — classify damaged and undamaged buildings
  - `efejzo20/CNN-Satellite-Image-Classification` — image classification convolutional neural networks (CNNs)

###### Custom residual network from scratch —— 1 个仓库

- **分类维度**：ResNet variant and training strategy
- **定义**：Repositories that build a residual network (ResNet-like) from scratch using basic building blocks, without using a pre-trained standard ResNet.
- **判定标准**：Defines custom residual blocks; trains the network from random initialization; does not rely on pre-trained ImageNet weights.
- **仓库**（1）：

  - `Rumeysakeskin/EuroSat-Satellite-CNN-and-ResNet` — image classification convolutional neural networks (CNNs)

###### Multiple ResNet variants —— 1 个仓库

- **分类维度**：ResNet variant and training strategy
- **定义**：Repositories that experiment with or compare multiple ResNet variants (e.g., ResNet50 and ResNet50V2) for classification.
- **判定标准**：Includes at least two different ResNet architectures (e.g., ResNet50, ResNet50V2) as part of the model evaluation; may also include other CNN architectures.
- **仓库**（1）：

  - `Suddha-Abhitej/DEEP-LEARNING-BASED-OBJECT-RECOGNITION-IN-MULTISPECTRAL-SATELLITE-IMAGERY-FOR-REAL-TIME-APPLICATION` — Object detection

###### ResNet with flexible training strategy —— 1 个仓库

- **分类维度**：ResNet variant and training strategy
- **定义**：Repositories that use ResNet50 but allow for both training from scratch and transfer learning, or do not specify the initialization method.
- **判定标准**：Uses ResNet50; training strategy is not explicitly fixed to transfer learning or from scratch; may provide options for both.
- **仓库**（1）：

  - `shrey423/Land-Use-and-Land-Cover-LULC-Classification-Using-Deep-Learning` — Land Use and Land Cover (LULC) classification using satellite imagery and deep learning techniques

###### Model compression and benchmarking —— 1 个仓库

- **分类维度**：CNN architecture and training strategy
- **定义**：Repositories that focus on benchmarking multiple CNN architectures or applying model compression techniques (e.g., pruning, quantization) to reduce model size and inference time for satellite image classification.
- **判定标准**：The repository's primary goal is to compare different models or to compress a trained model, rather than just building a single classifier.
- **仓库**（1）：

  - `sadique-adnan/Benchmarking-and-DNN-compression-on-Satellite-Images` — image classification based on variants of ResNets

##### Vision Transformer (ViT) based classification —— 1 个仓库

- **分类维度**：Classification approach and model architecture
- **定义**：Repositories that employ Vision Transformer architectures for image classification, leveraging self-attention mechanisms instead of convolutional layers.
- **判定标准**：The repository explicitly uses a Vision Transformer (ViT) or transformer-based model for classification.
- **仓库**（1）：

  - `ArjunAnil-17/Influence-of-Spectral-Bands-on-Satellite-Image-Classification-using-Vision-Transformers` — image classification using the Vision Transformer

##### Hybrid CNN-RNN classification —— 1 个仓库

- **分类维度**：Classification approach and model architecture
- **定义**：Repositories that combine convolutional neural networks with recurrent neural networks (e.g., LSTM, GRU) for classification, often to capture spatial-spectral or sequential dependencies.
- **判定标准**：The repository uses a hybrid model that integrates both CNN and RNN components for classification.
- **仓库**（1）：

  - `AlanMorningLight/Hybrid-CNN-RNN-Model-for-Hyperspectral-Satellite-Image-Classification` — Land cover type classification

##### **Traditional machine learning classification** —— 5 个仓库

- **分类维度**：Classification algorithm family
- **定义**：Repositories that use classical machine learning algorithms (e.g., Random Forest, logistic regression, Gaussian Mixture Models, K-means) for classification, either directly on features or on features extracted by deep models.
- **判定标准**：The repository uses non-deep learning classifiers such as Random Forest, SVM, logistic regression, Gaussian Mixture Models, or unsupervised clustering algorithms like K-means/ISODATA for classification. This includes hybrid approaches where deep features are extracted but classification is done by a traditional ML algorithm.
- **下级**：3 个

###### Tree-based ensemble methods —— 2 个仓库

- **分类维度**：Classification algorithm family
- **定义**：Repositories that use decision tree ensembles, such as Random Forest, for classification.
- **判定标准**：The primary classification algorithm is a tree-based ensemble (e.g., Random Forest).
- **仓库**（2）：

  - `CHARLESJEYASEELAN/Ship_Classification_using_DL_and_ML` — Ship Classification
  - `Provincie-Zuid-Holland/satellite-images-nso-datascience` — monitoring of land distribution across various (nature) types

###### Clustering-based methods —— 2 个仓库

- **分类维度**：Classification algorithm family
- **定义**：Repositories that employ clustering algorithms (e.g., K-means, ISODATA, Gaussian Mixture Models) for classification, typically in an unsupervised or semi-supervised manner.
- **判定标准**：The classification is performed by clustering pixels or features without requiring labeled training data, or by using clustering as the core mechanism.
- **仓库**（2）：

  - `Mirjan-Ali-Sha/unsupervised_classifier` — classification of satellite images using unsupervised learning algorithms
  - `kgurlaga/Satellite_classification` — land use classifications

###### Linear and generalized linear models —— 1 个仓库

- **分类维度**：Classification algorithm family
- **定义**：Repositories that use linear models such as logistic regression for classification.
- **判定标准**：The primary classification algorithm is a linear model (e.g., logistic regression).
- **仓库**（1）：

  - `ManoharVit/Crowd-Sourced-Mapping` — classify land cover categories

##### Unspecified or minimal description classification —— 4 个仓库

- **分类维度**：Classification approach and model architecture
- **定义**：Repositories where the classification approach is not clearly specified in the provided material, often due to missing or truncated README files. These may still be classification projects but lack sufficient detail to assign to a specific model category.
- **判定标准**：The repository description or README does not mention the model architecture or algorithm used for classification, making it impossible to categorize into the other groups.
- **仓库**（4）：

  - `sefalab/Spatial_Project` — Land cover type classification
  - `Paulledermann/Satellite_Image_Classification` — classification of satellite images using deep learning techniques
  - `SujayGS/Land-Cover-Classification-Using-Satellite-Images` — Land-Cover Classification
  - `sandhintivr/planet-amazon` — Land cover type classification

#### **Object Detection** —— 19 个仓库

- **分类维度**：Target object type for detection
- **定义**：Tools that locate and identify specific objects within satellite images, typically providing bounding boxes.
- **判定标准**：The repository's primary function is to detect instances of objects (e.g., buildings, ships, aircraft, solar panels) in satellite imagery, outputting bounding boxes or similar localizations.
- **下级**：4 个

##### **Vehicles** —— 7 个仓库

- **分类维度**：Detection approach
- **定义**：Detection of cars, ships, aircraft, or other vehicles in satellite or aerial imagery.
- **判定标准**：Repository's primary task is to locate and/or count vehicles (cars, ships, aircraft, etc.) in overhead images or videos. Includes both static imagery and video sequences.
- **下级**：2 个

###### Supervised deep learning —— 4 个仓库

- **分类维度**：Detection approach
- **定义**：Repositories that use fully supervised deep learning models trained on annotated data to detect vehicles.
- **判定标准**：The repository's primary detection method is a deep neural network trained with labeled examples, requiring ground truth annotations for training.
- **仓库**（4）：

  - `sarachaourar/YOLOv8-Based-Car-Detection-on-Satellite-Images` — detect cars
  - `NeeteshDadwariya/satellite-image-ship-detection` — analyze ship
  - `shrutimary15/Ship-detection-in-satellite-images` — analyze ship
  - `UKMIITB/CNN_AircraftDetection` — aircraft detection

###### Specialized deep learning for satellite video —— 3 个仓库

- **分类维度**：Detection approach
- **定义**：Repositories that employ deep learning models specifically designed for detecting moving vehicles in satellite video, often incorporating temporal or spatio-temporal information and addressing challenges like small object size and dense clustering.
- **判定标准**：The repository targets satellite video as the primary data modality and utilizes recurrent, spatio-temporal, or other specialized architectures to handle motion and small targets; may include weakly supervised or unsupervised components.
- **仓库**（3）：

  - `XinyiYing/RFR` — multi-frame infrared small target (MIRST) detection
  - `jiefeng0109/SDANet` — vehicle detection
  - `ChaoXiao12/Moving-object-detection-in-satellite-videos-HiEUM` — Object detection

##### **Buildings and Infrastructure** —— 6 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Detection of man-made structures such as buildings, houses, or specific facility types.
- **判定标准**：Repository focuses on identifying building footprints, specific building types (e.g., tin houses), or infrastructure like tennis courts, pools, or solar arrays.
- **下级**：5 个

###### Swimming Pool Detection —— 1 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Tools for detecting and segmenting swimming pools in aerial or satellite imagery.
- **判定标准**：Repository's primary purpose is to locate swimming pools, often using segmentation or machine learning on overhead images.
- **仓库**（1）：

  - `AlexisBaladon/Pool-Analyzer` — swimming pool detction

###### Road and Transportation Infrastructure Detection —— 1 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Tools for detecting roads, highways, and related transportation features in satellite imagery.
- **判定标准**：Repository focuses on identifying road networks or transportation infrastructure, often using deep learning with OSM data.
- **仓库**（1）：

  - `trailbehind/DeepOSM` — Classify roads and features in satellite imagery,

###### Building Footprint Detection —— 2 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Tools for extracting building outlines or footprints from satellite and aerial imagery.
- **判定标准**：Repository aims to delineate building boundaries, often using instance segmentation or matting techniques.
- **仓库**（2）：

  - `chenzhaiyu/footprint-detection` — Building Footprint Detection
  - `yasserius/satellite_image_tinhouse_detector` — Detection of tin houses

###### Sports Facility Detection —— 1 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Tools for detecting sports-related facilities, such as tennis courts, in overhead imagery.
- **判定标准**：Repository targets specific sports infrastructure, leveraging geometric or machine learning methods.
- **仓库**（1）：

  - `jerdavies/Tennis-Court-Detection` — detect tennis courts

###### Energy Infrastructure Detection —— 1 个仓库

- **分类维度**：Specific man-made structure type detected
- **定义**：Tools for detecting energy-related installations, such as solar panels, in satellite imagery.
- **判定标准**：Repository focuses on identifying energy infrastructure, often using specialized datasets.
- **仓库**（1）：

  - `DeathTost/solar-detection` — detect solar panels

##### Natural Features and Landmarks —— 3 个仓库

- **分类维度**：Target object type for detection
- **定义**：Detection of natural objects or terrain features, such as trees, burial mounds, or landmines.
- **判定标准**：Repository's target objects are natural or semi-natural features (trees, archaeological mounds) or hazards (landmines) rather than vehicles or buildings.
- **仓库**（3）：

  - `Ajitesh72/Gmap-satellite` — tree detection
  - `centre-for-humanities-computing/MoundDetection` — identify potential burrial mounds
  - `apurv9468/Sentinal-2-a-Code` — Detecting Landmines

##### General Object Detection —— 3 个仓库

- **分类维度**：Target object type for detection
- **定义**：Frameworks or projects not specialized to a single object type, applicable to multiple or unspecified objects.
- **判定标准**：Repository provides general-purpose object detection capabilities for satellite imagery, often focusing on model adaptation or framework integration without a single target object class.
- **仓库**（3）：

  - `paulinhacnn/Satellite_Image_Object_Detection` — Object detection
  - `EdwardSimpson/Object_Detection_In_Satellites` — Object detection
  - `wri/mmdetection-satellite-dinov2` — Object detection

#### **Change Detection** —— 6 个仓库

- **分类维度**：Change detection methodology
- **定义**：Tools that identify differences between satellite images taken at different times or under different conditions.
- **判定标准**：The repository's primary function is to detect changes over time or between images, such as environmental changes, damage assessment, or temporal anomalies.
- **下级**：5 个

##### Classical image processing —— 2 个仓库

- **分类维度**：Change detection methodology
- **定义**：Uses traditional image processing techniques such as edge detection, thresholding, image differencing, and structural similarity indices to identify changes.
- **判定标准**：Repository primarily employs non-machine-learning image processing algorithms like Roberts cross, SSIM, absolute difference, contour detection, or similar pixel/feature-based methods.
- **仓库**（2）：

  - `kunanba/damage-from-satellite-images` — Satellite images for damage identification
  - `mapbox/satellite-change-detect` — change detection in satellite image time-series

##### Machine learning / deep learning —— 1 个仓库

- **分类维度**：Change detection methodology
- **定义**：Employs machine learning or deep learning models, such as convolutional neural networks, LSTMs, or self-supervised learning, to detect changes.
- **判定标准**：Repository uses supervised, unsupervised, or self-supervised learning approaches for change detection, including but not limited to CNNs, ConvLSTM, contrastive learning, or feature extraction with learned models.
- **仓库**（1）：

  - `Yusin2Chen/Time-series_SSL_CD` — change detection in satellite image time-series

##### Feature-based registration and matching —— 1 个仓库

- **分类维度**：Change detection methodology
- **定义**：Focuses on aligning images through feature detection and matching (e.g., ORB) to enable change detection, often as a preliminary step.
- **判定标准**：Repository's primary contribution is image registration or feature matching to align multi-temporal images, with change detection as a downstream application.
- **仓库**（1）：

  - `kggreene/remote-sensing` — Image Registration

##### Platform-specific / integrated workflow —— 1 个仓库

- **分类维度**：Change detection methodology
- **定义**：Leverages specific platforms or cloud services like Google Earth Engine for change detection, often integrating multiple data sources and exporting results.
- **判定标准**：Repository is built around a specific platform (e.g., GEE) and uses its APIs and data catalog for change detection, possibly combining SAR, optical, and vector data.
- **仓库**（1）：

  - `hermanmitish/satellite-analysis` — change detection in satellite image time-series

##### Application-oriented with undefined methodology —— 1 个仓库

- **分类维度**：Change detection methodology
- **定义**：Aims to derive domain-specific insights (e.g., economic) from satellite change detection, but the technical methodology is not clearly specified in the repository.
- **判定标准**：Repository's primary focus is on applying change detection to a particular domain, but the underlying algorithm or approach is not described or is minimal.
- **仓库**（1）：

  - `dagoPA/change_detection` — changes in satellite images

#### **Image Enhancement and Restoration** —— 16 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Tools that improve the quality of satellite images, including denoising, super-resolution, pansharpening, and reconstruction of missing data.
- **判定标准**：The repository's primary function is to enhance image quality by reducing noise, increasing resolution, fusing bands, or filling in missing regions.
- **下级**：8 个

##### **Super-Resolution** —— 6 个仓库

- **分类维度**：Data type and processing domain of super-resolution
- **定义**：Techniques that increase the spatial resolution of satellite imagery, generating high-resolution images from low-resolution inputs, often using deep learning models.
- **判定标准**：Repository implements or applies methods to upscale satellite images, such as SRGAN, ESRGAN, transformer-based GANs, or multi-frame fusion for super-resolution.
- **下级**：3 个

###### Single-image super-resolution —— 3 个仓库

- **分类维度**：Data type and processing domain of super-resolution
- **定义**：Repositories that perform super-resolution on individual satellite images without utilizing temporal or multi-frame information.
- **判定标准**：Input is a single low-resolution image; output is a high-resolution version of that same image; no fusion of multiple frames or time series.
- **仓库**（3）：

  - `lheitman0/mining_SRGANs` — Super-Resolution GANs Transforming Satellite Imagery
  - `sbera7/SRGAN-for-enhancing-satellite-images` — enhancing satellite images using Super-Resolution Generative Adversarial Network (SRGAN)
  - `abhipavi/Quality-Enhancement-of-Aerial-Remote-Sensing-Images` — Super-Resolution Enhancement

###### Multi-frame / video super-resolution —— 2 个仓库

- **分类维度**：Data type and processing domain of super-resolution
- **定义**：Repositories that exploit multiple frames of the same scene (including video sequences) to produce a super-resolved image or video.
- **判定标准**：Input consists of multiple images (e.g., multiple acquisitions of the same location, video frames) that are fused or processed jointly to enhance resolution.
- **仓库**（2）：

  - `lfsimoes/probav` — Super-Resolution Enhancement
  - `kuijiang94/PECNN` — Super-Resolution Enhancement

###### Sensor-specific translation super-resolution —— 1 个仓库

- **分类维度**：Data type and processing domain of super-resolution
- **定义**：Repositories that focus on translating imagery from one specific satellite sensor to another with higher resolution, often using paired datasets.
- **判定标准**：The method is explicitly designed for a particular sensor pair (e.g., Landsat-8 to Sentinel-2) and involves learning a mapping between them, rather than generic single-image enhancement.
- **仓库**（1）：

  - `zxyl1003/dtgan` — Super-Resolution Enhancement

##### Denoising —— 2 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that remove noise from satellite imagery, including sensor noise, transmission noise, or artifacts like vertical lines.
- **判定标准**：Repository focuses on reducing noise or artifacts in satellite images, using methods such as non-local means, column-based noise removal, or GPU-accelerated filtering.
- **仓库**（2）：

  - `firasjlassi/Accelerated-Satellite-image-denoising` — image denoising
  - `Crosswalkersam/ASCATdenoise` — Image Denoising

##### Pansharpening —— 1 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that fuse a high-resolution panchromatic image with lower-resolution multispectral imagery to produce a high-resolution multispectral image.
- **判定标准**：Repository implements or applies pansharpening methods, often using GANs or other deep learning approaches to combine panchromatic and multispectral data.
- **仓库**（1）：

  - `esertel/PanColorGAN-VHR-Satellite-Images` — image pansharpening

##### Dehazing —— 1 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that remove atmospheric haze from satellite images to improve clarity and visibility.
- **判定标准**：Repository focuses on haze removal, typically using deep learning models like DehazeNet, for applications such as environmental monitoring or disaster management.
- **仓库**（1）：

  - `AyeshaIrshad1337/image-dehazing` — image dehazing

##### Missing Data Reconstruction —— 2 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that fill in missing or corrupted regions in satellite imagery, such as dropouts or gaps caused by sensor failures.
- **判定标准**：Repository addresses reconstruction of missing data, often using GANs or other inpainting methods to make reconstructed areas indistinguishable from the original.
- **仓库**（2）：

  - `its-charan-here/SWIR---Satellite-Image-Reconstruction` — Super-Resolution Enhancement
  - `PoojanPanchal/SWIR---Satellite-Image-Reconstruction` — Super-Resolution Enhancement

##### Radiometric Correction —— 1 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that correct radiometric distortions in satellite imagery, such as altitude, aspect, and slope effects in thermal infrared data.
- **判定标准**：Repository applies image-based correction methods to adjust radiometric values, often using polynomial regression or similar approaches.
- **仓库**（1）：

  - `inanulusoy/STcorr` — Image Calibration

##### Cloud Removal —— 1 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that remove clouds and their shadows from satellite image time series to reveal the underlying surface.
- **判定标准**：Repository implements cloud detection and removal, often using deep learning models like U-Net for segmentation and subsequent reconstruction.
- **仓库**（1）：

  - `caoymg/Clear-Vision` — cloud removal for satellite images.

##### General Visual Enhancement —— 2 个仓库

- **分类维度**：Specific enhancement/restoration technique or task
- **定义**：Techniques that improve the visual quality of satellite imagery through operations like RGB compositing, brightening, or artifact hiding without fitting into more specific categories.
- **判定标准**：Repository performs general enhancement tasks such as creating RGB composites, adjusting brightness, or masking nodata artifacts, often for visualization purposes.
- **仓库**（2）：

  - `mapbox/nodata` — Image Denoising
  - `EthanGlenn/GOES-Satellite-RGB` — Adding RGB and enhancing your area of interest to become bright

#### **Image-to-Image Translation** —— 7 个仓库

- **分类维度**：Image-to-Image Translation Method
- **定义**：Tools that transform satellite images from one representation to another, such as converting satellite photos to maps or stylistic renderings.
- **判定标准**：The repository's primary function is to perform paired image-to-image translation, often using generative models like GANs, to convert between different visual domains.
- **下级**：3 个

##### GAN-based Image-to-Image Translation —— 4 个仓库

- **分类维度**：Image-to-Image Translation Method
- **定义**：Repositories that use Generative Adversarial Networks (GANs) to translate satellite images from one representation to another. This includes vanilla GANs, conditional GANs (cGANs), and specific architectures like Pix2Pix.
- **判定标准**：The repository explicitly uses a GAN or conditional GAN as the core model for image-to-image translation. Keywords include GAN, cGAN, Pix2Pix, adversarial training.
- **仓库**（4）：

  - `romajoshi17/Satellite_Images_to_Maps` — Image Translation from satellite images to maps
  - `fares-soliman/sat2map` — output Google Maps-esque images from satellite image
  - `Prasuna10/Transforming-Satellite-Views-To-Google-Maps-Using-GANs` — Conversion Of Satellite Images to Google Maps
  - `ammyjutt/Aerial_Image_Segmentation` — satellite photos into segmented maps

##### Diffusion Model-based Image Generation —— 1 个仓库

- **分类维度**：Image-to-Image Translation Method
- **定义**：Repositories that employ diffusion models, such as Stable Diffusion with ControlNet, for conditional image generation from satellite-related inputs.
- **判定标准**：The repository uses a diffusion model as the generative backbone. Keywords include diffusion, Stable Diffusion, ControlNet, denoising.
- **仓库**（1）：

  - `sumedh-shenoy/road-satellite-image-generation` — road segmentation

##### Unspecified Deep Generative Model —— 2 个仓库

- **分类维度**：Image-to-Image Translation Method
- **定义**：Repositories that apply deep generative models for image-to-image translation but do not specify the exact architecture or method in the available documentation.
- **判定标准**：The repository mentions deep learning or generative models for image translation but lacks details on whether it is GAN, diffusion, VAE, etc. Keywords include deep learning, generative models, but no specific architecture named.
- **仓库**（2）：

  - `RamaneekGill/MapGen` — Generating maps from satellite imagery
  - `gershfeld/DisasterGAN` — Image Synthesis

#### **Data Access and Retrieval** —— 18 个仓库

- **分类维度**：Data source/API used for satellite imagery retrieval
- **定义**：Tools that facilitate downloading, fetching, or accessing satellite imagery from various sources or APIs.
- **判定标准**：The repository's primary function is to retrieve satellite data from providers, manage downloads, or convert data formats for further processing.
- **下级**：4 个

##### **Sentinel-specific (non-GEE)** —— 5 个仓库

- **分类维度**：Sentinel data access method/provider
- **定义**：Tools that retrieve or process Sentinel satellite data (Sentinel-1, Sentinel-2, etc.) from official or dedicated sources other than Google Earth Engine, such as Copernicus SciHub, SentinelHub, or Amazon Earth Search STAC.
- **判定标准**：Repository explicitly targets Sentinel missions, using APIs like Copernicus SciHub, SentinelHub, or Amazon Earth Search STAC, or handles Sentinel-specific file formats.
- **下级**：3 个

###### Copernicus SciHub API —— 2 个仓库

- **分类维度**：Sentinel data access method/provider
- **定义**：Tools that use the Copernicus Open Access Hub (SciHub) API to query and download Sentinel products.
- **判定标准**：Repository directly interacts with the SciHub API (e.g., via sentinelsat or custom HTTP requests).
- **仓库**（2）：

  - `Oussamaaat/sentinel-down-clip` — image clipping
  - `qqq3/sensat2` — provides a way of downloading Sentinel-2 satellite imagery from the SciHub API.

###### SentinelHub API —— 2 个仓库

- **分类维度**：Sentinel data access method/provider
- **定义**：Tools that use the SentinelHub service (including WMS, WCS, Processing API) for satellite imagery retrieval and processing.
- **判定标准**：Repository uses SentinelHub API endpoints or libraries like sentinelhub-py or sentinelhub-js.
- **仓库**（2）：

  - `iamMihirT/mpi-satellite` — uses the SentinelHub API to scrape Images for a given location and date.
  - `sentinel-hub/sentinelhub-js` — uses the SentinelHub API to scrape Images for a given location and date.

###### Amazon Earth Search STAC API —— 1 个仓库

- **分类维度**：Sentinel data access method/provider
- **定义**：Tools that query and retrieve Sentinel data from the Amazon Earth Search STAC API.
- **判定标准**：Repository uses the Earth Search STAC endpoint (e.g., https://earth-search.aws.element84.com/v0) for discovery and download.
- **仓库**（1）：

  - `ben-oxley/satellite-detect` — downloading Sentinel-2 satellite imagery from the Amazon Earth Search STAC API

##### Landsat-specific (non-GEE) —— 2 个仓库

- **分类维度**：Data source/API used for satellite imagery retrieval
- **定义**：Tools that retrieve Landsat satellite imagery from sources other than Google Earth Engine, such as USGS or other Landsat-specific archives.
- **判定标准**：Repository explicitly targets Landsat missions, using platforms like Google Earth Engine, USGS, or other Landsat-specific APIs, or handles Landsat-specific file formats.
- **仓库**（2）：

  - `KAB47/Open-Source-NASA-API-Satellite-Imagery-Retrieval-App` — drive the API provided by satellites.io
  - `Xeraoo/landsat_cloud_mosaic_processing_download` — select images with the least cloud cover

##### **Other specific satellite/source** —— 7 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that retrieve imagery from a specific satellite or source other than Sentinel or Landsat, such as GOES, Himawari, PRISMA, ENSAT, or generic tile services.
- **判定标准**：Repository targets a specific satellite mission (e.g., GOES-R, Himawari-8, PRISMA) or a generic tile service (e.g., Bing Maps, MapTiler) not covered by Sentinel or Landsat.
- **下级**：7 个

###### Google Maps / Google APIs —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that retrieve imagery or geographical data from Google Maps or other Google APIs (e.g., Street View, Places).
- **判定标准**：The repository's primary function is to fetch data from Google's mapping services, typically requiring a Google API key.
- **仓库**（1）：

  - `dsgelab/gmap-retrieval` — retrieve geographical data using the Google API based on a list of locations specified by latitudes and longi…

###### Bing Maps Tile System —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that retrieve aerial or satellite imagery using the Bing Map Tile System (quadkey-based tile retrieval).
- **判定标准**：The repository implements the Bing Maps tile scheme, converting coordinates to quadkeys and fetching tiles from Bing's servers.
- **仓库**（1）：

  - `chiragkhandhar/Aerial-Satellite-Imagery-Retrieval` — Bing Map API

###### ENSAT (Himawari-8/9 AHI) —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that process or retrieve imagery from the ENSAT system, which is based on the Advanced Himawari Imager (AHI) on Himawari-8/9.
- **判定标准**：The repository specifically handles ENSAT-generated products, often involving reprojection or format conversion of AHI data.
- **仓库**（1）：

  - `yzhan-met/ensat_reproj` — image reprojecting to another coordinate

###### PRISMA —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that handle data from the PRISMA hyperspectral satellite mission.
- **判定标准**：The repository is designed to open, convert, or process PRISMA HDF5 files.
- **仓库**（1）：

  - `LarpUnina/PrismaTool` — Image format transformation

###### MapTiler / Generic Tile Services —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that retrieve satellite imagery from MapTiler or other configurable tile providers using REST APIs.
- **判定标准**：The repository fetches map tiles from a REST API (often MapTiler) and assembles them into images; the tile source may be configurable.
- **仓库**（1）：

  - `BFavier/satellite-images-query` — queried from the MapTiler rest API,

###### Himawari-8 —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that download real-time images from the Himawari-8 geostationary weather satellite directly from JMA.
- **判定标准**：The repository specifically targets Himawari-8 imagery, typically downloading tiles from the JMA server and stitching them.
- **仓库**（1）：

  - `jakiestfu/himawari.js` — download real-time images of Earth from the Himawari-8 satellite

###### GOES-R (GOES-16/18) —— 1 个仓库

- **分类维度**：Specific satellite or tile service source for imagery retrieval
- **定义**：Tools that download and process GOES-R series satellite data, especially from Google Cloud Platform.
- **判定标准**：The repository retrieves GOES-R products (e.g., ABI L2) from GCP and may reproject/crop them.
- **仓库**（1）：

  - `helvecioneto/goesgcp` — downloads GOES-R satellite data from GOES satellites operated in geostationary orbit (GEO) using Google Cloud…

##### Google Earth Engine-based —— 4 个仓库

- **分类维度**：Data source/API used for satellite imagery retrieval
- **定义**：Tools that retrieve satellite imagery through Google Earth Engine, irrespective of the specific satellite mission, leveraging GEE's API and platform.
- **判定标准**：Repository uses Google Earth Engine as the primary retrieval mechanism, often with JavaScript or Python API, and may support multiple satellite datasets available in GEE.
- **仓库**（4）：

  - `mkap007/GEE-Satellite_Imagery_Extraction` — downloading Sentinel-2 satellite imagery from  Google Earth Engine.
  - `vdevauxchupin/Satellite_Downloader` — downloading Sentinel satellite imagery from the  Google Earth Engine
  - `cran/satres` — Satellite Band classification
  - `julianManning/SatDataRetriever` — Python-based tool designed to simplify the process of downloading public satellite imagery from various sourc…

#### Image Stitching and Mosaicking —— 2 个仓库

- **分类维度**：Primary functional purpose of satellite image processing and analysis tools
- **定义**：Tools that combine multiple satellite image tiles or patches into a single, larger composite image.
- **判定标准**：The repository's primary function is to stitch or mosaic overlapping satellite images to create seamless, high-resolution composites.
- **仓库**（2）：

  - `andrewhsu/satellite-stitcher` — Image Translation from satellite images to maps
  - `webrian/CloudlessAtlas` — Remove clouds from a bunch of satellite images to create a cloudless view

#### **Visualization and Interactive Tools** —— 13 个仓库

- **分类维度**：Primary interaction paradigm and target user environment
- **定义**：Tools that provide visualization of satellite imagery or interactive exploration, including desktop globes, web applications, and plugins for GIS software.
- **判定标准**：The repository's primary function is to display satellite imagery in an interactive or visual manner, often for exploration, education, or presentation.
- **下级**：5 个

##### **Web Applications** —— 6 个仓库

- **分类维度**：Primary functional purpose of the web application
- **定义**：Browser-based applications that provide interactive visualization, typically served over HTTP and requiring a web browser to use.
- **判定标准**：Repository's main component is a web application (frontend/backend) that runs in a browser; user interacts via web UI.
- **下级**：4 个

###### Interactive imagery exploration and manipulation —— 3 个仓库

- **分类维度**：Primary functional purpose of the web application
- **定义**：Applications that allow users to browse, view, and interact with satellite imagery through map controls, zooming, panning, and sometimes cropping or selecting areas.
- **判定标准**：The primary purpose is to let users explore satellite images in a map interface, often with controls for navigation and data selection. The application may also allow basic manipulation like cropping or drawing, but the core is interactive viewing of geospatial imagery.
- **仓库**（3）：

  - `brunokam/act-in-space` — Explorer of archival satellite snapshots of Toulouse
  - `sbh2ch/GOCI_Observation_Application` — displaying pictures captured by satellites
  - `lucasnapomucena/satellite-draw` — facilitate the visualization and manipulation of satellite images.

###### Spectral response visualization and analysis —— 1 个仓库

- **分类维度**：Primary functional purpose of the web application
- **定义**：Applications focused on plotting and comparing spectral response curves of satellite sensors against ground target reflectances, enabling detailed examination of spectral characteristics.
- **判定标准**：The main functionality is to display and interact with spectral data (e.g., RSR curves) in chart form, allowing toggling of bands, adding sensors, and zooming for comparison. The output is typically publication-grade figures.
- **仓库**（1）：

  - `stevefoga/satellite-rsr` — Spectral Response information

###### Time-lapse generation and temporal visualization —— 1 个仓库

- **分类维度**：Primary functional purpose of the web application
- **定义**：Applications that create animated time-lapses from satellite imagery over a user-defined area and time range, often with playback controls and export options.
- **判定标准**：The application's core purpose is to generate a sequence of images over time and present it as an animation or scrubbable timeline. Users specify location and date range, and the app produces a time-lapse (e.g., GIF) for viewing or download.
- **仓库**（1）：

  - `ryankemmer/Landsat-TimeLapser` — Visualization of results

###### Imagery retrieval and analysis platform —— 1 个仓库

- **分类维度**：Primary functional purpose of the web application
- **定义**：Applications that integrate with backend services (e.g., Google Earth Engine) to retrieve satellite imagery based on user requests, often with a database for user data and planned features for analysis and management.
- **判定标准**：The primary function is to serve as a platform for requesting and analyzing satellite imagery, with a frontend for user interaction, a backend for data retrieval, and a database for persistence. The emphasis is on the end-to-end workflow of fetching and potentially analyzing images, rather than just viewing a fixed dataset.
- **仓库**（1）：

  - `tatooin6/geo-imagery` — visualizing the analysis process for images

##### Desktop Applications —— 2 个仓库

- **分类维度**：Primary interaction paradigm and target user environment
- **定义**：Standalone applications that run natively on a desktop operating system (e.g., Windows, macOS) and provide interactive visualization, often with 3D capabilities.
- **判定标准**：Repository is primarily a desktop application (e.g., .exe, macOS app) that requires installation and runs outside a browser.
- **仓库**（2）：

  - `LiquidGalaxyLAB/image-satellite-visualizer` — image visualization
  - `jason-jxc/NASA-WorldWind` — image visualization

##### Notebooks and Scripts —— 3 个仓库

- **分类维度**：Primary interaction paradigm and target user environment
- **定义**：Jupyter notebooks or standalone scripts that generate visualizations as part of a data processing workflow, typically run by the user in a computational environment.
- **判定标准**：Repository consists of Jupyter notebooks or scripts (Python, shell) that produce static or interactive plots, often requiring the user to execute code.
- **仓库**（3）：

  - `computational-sediment-hyd/ProcessingSatelliteData-on-JupyterNotebook` — image clipping
  - `Manuelch94/Meteosat_seasons_satellite_img_video` — show solstices and equinoxes
  - `eyeabhi/SatelliteDataPlot` — A basic script to read data from NetCDF-4 files and generate a contour plot. It builds a 2-D histogram of tem…

##### Libraries and Packages —— 1 个仓库

- **分类维度**：Primary interaction paradigm and target user environment
- **定义**：Reusable software libraries or packages that provide functions for visualization, intended to be imported and used within other programs.
- **判定标准**：Repository is an R package, Python library, or similar that offers a set of functions for plotting or mapping, not a standalone application.
- **仓库**（1）：

  - `rkbauer/R_Package_oceanmap` — providing advanced plot tools for spatial (satellite, bathymetric and topographic) data

##### System Utilities and Daemons —— 1 个仓库

- **分类维度**：Primary interaction paradigm and target user environment
- **定义**：Background processes or utilities that automatically update visualizations (e.g., desktop wallpaper) without direct user interaction beyond setup.
- **判定标准**：Repository is a script or daemon that runs periodically to fetch and display satellite imagery, often integrated into the OS environment.
- **仓库**（1）：

  - `christian-korneck/livewallpaper_meteosat` — This project is a small macOS launch daemon that periodically updates the desktop wallpaper with a near-live …

#### **Specialized Analysis and Prediction** —— 27 个仓库

- **分类维度**：By specific analytical task
- **定义**：Tools that perform specific analytical tasks on satellite imagery beyond standard segmentation/classification, such as forecasting, regression, or domain-specific feature extraction.
- **判定标准**：The repository's primary function is to derive specific quantitative information from satellite images, such as wind speed estimation, cloud forecasting, or spectral analysis.
- **下级**：6 个

##### Forecasting and temporal prediction —— 3 个仓库

- **分类维度**：By specific analytical task
- **定义**：Tools that predict future states or values from satellite imagery, including time-series forecasting and future image generation.
- **判定标准**：Repository's main purpose is to predict future imagery, values, or events based on past satellite data.
- **仓库**（3）：

  - `hibajamal/Futuristic_LANDSTAT_View` — predict what a certain piece of land will look like in a 10 years
  - `NameeraAzim/predicting-UK-satellite-imagery` — next two hours of satellite imagery given twelve images from the previous hour
  - `holmdk/CloudCast` — Cloud Identification in Satellite Images

##### **Regression for continuous variable estimation** —— 5 个仓库

- **分类维度**：By target variable domain in continuous estimation from satellite imagery
- **定义**：Tools that estimate continuous variables (e.g., wind speed, biophysical parameters, pixel value mapping) from satellite imagery using regression techniques.
- **判定标准**：Repository's main purpose is to estimate continuous numerical outputs from imagery, such as intensity, reflectance, or biophysical variables.
- **下级**：3 个

###### Meteorological variable estimation —— 1 个仓库

- **分类维度**：By target variable domain in continuous estimation from satellite imagery
- **定义**：Tools that estimate atmospheric or weather-related continuous variables from satellite imagery.
- **判定标准**：The output variable is a meteorological quantity such as wind speed, temperature, or precipitation intensity.
- **仓库**（1）：

  - `melissa135/deep_typhoon` — Analysis satellite images of typhoons in deep-learning (CNN).

###### Biophysical and ecological variable estimation —— 3 个仓库

- **分类维度**：By target variable domain in continuous estimation from satellite imagery
- **定义**：Tools that estimate continuous biophysical or ecological variables related to vegetation, water bodies, or ecosystems from satellite imagery.
- **判定标准**：The output variable represents a physical or biological property of the Earth's surface, such as leaf area index, chlorophyll content, benthic reflectance, or poverty level (as a proxy for socioeconomic conditions).
- **仓库**（3）：

  - `eatlas/CS_NESP-MaC-2-3_AIMS_Benth-Reflect` — estimate benthic reflectance from Sentinel 2 satellite imagery
  - `manavkaushik/Poverty-Estimation-using-Satellite-Imagery-through-Deep-Learning-and-Transfer-Learning` — estimating the poverty of a given region
  - `rfernand387/SL2P-CCRS` — vegetated land cover

###### Image value mapping and transformation —— 1 个仓库

- **分类维度**：By target variable domain in continuous estimation from satellite imagery
- **定义**：Tools that map satellite image pixel values from one representation to another, such as precision reduction or color space transformation.
- **判定标准**：The output is a transformed version of the input image values, typically for visualization or compression purposes.
- **仓库**（1）：

  - `yigithanks/Satellite-Imagery-Regression-Precision-Mapping-with-Machine-Learning` — image regression

##### Domain-specific feature extraction —— 3 个仓库

- **分类维度**：By specific analytical task
- **定义**：Tools that extract specialized features or metrics for particular domains (e.g., geology, urban, ocean, vegetation) beyond standard indices.
- **判定标准**：Repository's main purpose is to extract domain-specific features or metrics (e.g., mineral indices, housing sub-market features, shoreline metrics) from satellite imagery.
- **仓库**（3）：

  - `ActiveMargins/ASTERSatelliteProcessing` — Image rock mineral identification
  - `gladyskenyon/Satellite-Feature-Extraction-for-Housing-Sub-markets` — the size and scale of housing sub-markets
  - `mcuttler/CoastSat.islands` — island morphology detection

##### Image matching and retrieval —— 4 个仓库

- **分类维度**：By specific analytical task
- **定义**：Tools that perform similarity-based matching or retrieval of satellite images, including content-based retrieval and cross-view geolocalization.
- **判定标准**：Repository's main purpose is to match or retrieve similar images, either within a dataset or between different sources (e.g., UAV and satellite).
- **仓库**（4）：

  - `pikvic/pyvecplotter_torch` — Performance testing of several versions of the localized image block matching algorithm (Vecplotter).
  - `livcristi/CVDL_project` — achieve satellite image retrieval using Siamese Neural Networks, which constructs a model that performs simil…
  - `agemcipe/irei_image_search` — Given a query image, this app returns other images from a directory that are similar. "Similarity" is either …
  - `abhinavtripathi95/geolocalization` — Image Registration

##### Specialized geospatial analysis —— 3 个仓库

- **分类维度**：By specific analytical task
- **定义**：Tools that perform specialized geospatial analysis tasks such as connectivity planning, urban area delineation, or image registration.
- **判定标准**：Repository's main purpose is to solve a specific geospatial problem beyond standard processing, such as bridge site selection, metropolitan area construction, or image alignment.
- **仓库**（3）：

  - `sanjay-mc21/Region-Connectivity` — identifying optimal bridge construction sites
  - `KThoney/UAV_coarse_to_fine_image_registration` — image registration
  - `jdingel/lights_to_cities` — construct metropolitan areas by aggregating finer geographic units on the basis of contiguous areas

##### **Utility and general-purpose analysis** —— 9 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Tools that provide a collection of analysis functions or utilities for satellite imagery without a single dominant specialized task.
- **判定标准**：Repository's main purpose is to offer a toolbox or library with multiple analysis functions, such as statistical analysis, data extraction, or general processing.
- **下级**：5 个

###### General-purpose geospatial analysis toolkits —— 3 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Comprehensive libraries or toolboxes offering a wide range of processing and analysis functions across multiple data types and workflows.
- **判定标准**：Repository provides multiple analysis capabilities (e.g., I/O, reprojection, indices, classification) and supports various sensors or data formats, not limited to a single task.
- **仓库**（3）：

  - `jgrss/geowombat` — comprehensive image processing
  - `shixi2ng/Satellite_RS_process_module` — a comprehensive analysis process for different earth observation data.
  - `SubhadipDatta/SatIOpsT` — Satellite Image Operations Toolbox

###### Specialized index or metric calculators —— 2 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Tools focused on computing specific spectral indices or metrics, such as NDVI, or performing targeted statistical analyses.
- **判定标准**：Repository's primary function is to calculate a particular index or perform a specific statistical analysis on satellite imagery.
- **仓库**（2）：

  - `Junaid-6/QGIS_Plugin_NDVI` — quantifies vegetation health and density
  - `kofes/satellite_image_analyze` — comprehensive image processing

###### Platform-specific processing scripts —— 1 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Scripts or code designed to run within a specific platform or environment, such as Google Earth Engine, for a particular analysis task.
- **判定标准**：Repository consists of scripts or code that require a specific platform and are tailored to that platform's APIs and workflows.
- **仓库**（1）：

  - `rtculberg/GEEImageProcessing` — Water Body Analysis

###### Domain-specific validation and extraction tools —— 2 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Tools for specific validation or extraction tasks in a particular domain, such as ocean color match-up validation or aerosol simulation.
- **判定标准**：Repository focuses on a narrow domain-specific task, often involving matching in-situ data with satellite observations or simulating atmospheric parameters.
- **仓库**（2）：

  - `manhtranduy/OC-Matchup-Extraction` — Ocean color Match-Up Validation
  - `bishun945/rsutils` — data extraction from images

###### Exploratory data analysis scripts —— 1 个仓库

- **分类维度**：Primary type of analysis utility provided
- **定义**：Simple scripts or notebooks for performing initial exploration and basic analysis on satellite imagery, often for a specific purpose like vegetation cover estimation.
- **判定标准**：Repository provides a basic script or notebook that performs exploratory analysis without extensive features or reusability.
- **仓库**（1）：

  - `MatiasLoiseau/satellite-image-analytics` — green cover eatimation

#### Dataset and Benchmark —— 4 个仓库

- **分类维度**：Primary functional purpose of satellite image processing and analysis tools
- **定义**：Repositories that provide datasets, benchmarks, or curated lists of satellite imagery resources for research and development.
- **判定标准**：The repository's primary function is to supply data or references rather than processing code; includes synthetic datasets and lists of datasets.
- **仓库**（4）：

  - `SatelliteShorelines/SDS_Benchmark` — provides a testbed for comparing and evaluating different satellite-derived shoreline mapping algorithms
  - `huazai2023/awesome-satellite-imagery-datasets` — Satellite Imagery Dataset
  - `corentin-dfg/Satellite-Image-Time-Series-Datasets` — satellite imagery dataset
  - `jiupinjia/gtav-sattellite-imagery-dataset` — A synthetic satellite imagery dataset from the GTAV for semantic segmentation and domain adaptation.

#### General Processing Pipeline —— 1 个仓库

- **分类维度**：Primary functional purpose of satellite image processing and analysis tools
- **定义**：Tools that provide an end-to-end satellite image processing pipeline integrating multiple stages such as preprocessing, analysis, and postprocessing without a single dominant function.
- **判定标准**：The repository is described as a general pipeline or framework for satellite image processing, but lacks specific details on the primary processing task. It may chain multiple operations and does not fit neatly into other functional categories.
- **仓库**（1）：

  - `aubravo/earthgazer-old` — Satellite image processing pipeline

### **Satellite Orbit and Constellation Simulation** —— 117 个仓库

- **分类维度**：Primary functional purpose of the satellite orbit and constellation simulation software
- **定义**：Software for predicting, simulating, and visualizing satellite orbits and constellations.
- **判定标准**：Includes orbital mechanics, TLE processing, constellation visualization, and pass prediction.
- **下级**：8 个

#### **Orbit Propagation and Determination** —— 22 个仓库

- **分类维度**：Primary computational approach for orbit propagation and determination
- **定义**：Software focused on computing satellite orbits from orbital elements or observations, including numerical propagation, orbit determination, and comparison of propagation methods.
- **判定标准**：Repository's core functionality is to calculate satellite position/velocity over time, often using TLEs, SGP4, Keplerian dynamics, or numerical integration. May include orbit determination from measurement data or comparison of propagation algorithms.
- **下级**：5 个

##### **Analytical propagation using SGP4/TLE** —— 5 个仓库

- **分类维度**：Primary function or application purpose of the SGP4/TLE-based analytical propagation software
- **定义**：Software that computes satellite positions and velocities using the Simplified General Perturbations (SGP4) model or similar analytical propagation based on Two-Line Element (TLE) sets.
- **判定标准**：The repository's primary function is to propagate orbits from TLE data using SGP4 or a related analytical model. It may include TLE parsing, SGP4 implementation, or tools built on such propagation.
- **下级**：4 个

###### Core propagation library —— 1 个仓库

- **分类维度**：Primary function or application purpose of the SGP4/TLE-based analytical propagation software
- **定义**：Software that provides the core SGP4 propagation algorithm as a reusable library or module, without additional application-specific features.
- **判定标准**：The repository's main purpose is to implement the SGP4 model itself, exposing functions or classes for computing position and velocity from TLEs. It does not include higher-level applications like tracking, visualization, or sensor integration. Examples include ports of the algorithm to different languages or optimized implementations.
- **仓库**（1）：

  - `koansys/sgp4` — compute the position and velocity of an earth-orbiting satellite, given the satellite's TLE orbital elements

###### Orbit computation utility —— 2 个仓库

- **分类维度**：Primary function or application purpose of the SGP4/TLE-based analytical propagation software
- **定义**：Software that uses SGP4/TLE to compute satellite orbits as a standalone utility or package, often providing a simple interface for users to get orbital data without extensive additional features.
- **判定标准**：The repository focuses on computing satellite orbits from TLEs, offering a straightforward way to obtain orbital positions. It may be a package or script that wraps SGP4 for easy use, but does not include complex visualization, sensor integration, or extensive simulation capabilities. The primary output is orbital data.
- **仓库**（2）：

  - `gcgbarbosa/satellite-exploration` — computes the satellite's position through its TLE data or sgp4 algorithm.
  - `dfjustforfun/OrbitTLE` — used to calculate the satellite orbit with two-line elements.

###### Satellite tracking and visualization tool —— 1 个仓库

- **分类维度**：Primary function or application purpose of the SGP4/TLE-based analytical propagation software
- **定义**：Software that not only propagates orbits but also provides tracking capabilities, often including user interfaces, visualization, or integration with hardware sensors for real-time or interactive tracking.
- **判定标准**：The repository combines SGP4 propagation with features for tracking satellites, such as GUI, command-line interfaces for user input, output to displays or serial devices, or sensor integration (e.g., magnetometer, accelerometer). It is intended for users who want to track satellites in real-time or visualize their positions.
- **仓库**（1）：

  - `xjx00/sgp4_sat_tracker` — Use SGP4 model

###### Integrated simulation framework —— 1 个仓库

- **分类维度**：Primary function or application purpose of the SGP4/TLE-based analytical propagation software
- **定义**：Software that incorporates SGP4-based orbit propagation as part of a broader simulation environment, often including other models like attitude dynamics, geomagnetic fields, or sensor simulations.
- **判定标准**：The repository uses SGP4 as one component within a larger simulation system. It may combine orbit propagation with other physical models (e.g., attitude, magnetic field) and provide visualization or analysis tools for satellite behavior. The focus is on simulating the satellite's overall state, not just orbital position.
- **仓库**（1）：

  - `spacemig/satellite-simulator` — Orbit Propagation Simulation

##### **Numerical propagation from orbital elements** —— 7 个仓库

- **分类维度**：Orbital dynamics modeling approach
- **定义**：Software that propagates satellite orbits by numerically integrating the equations of motion, often starting from classical orbital elements or state vectors, and may include perturbations like J2.
- **判定标准**：The repository uses numerical integration (e.g., Runge-Kutta, ode solvers) to propagate orbits, typically from Keplerian elements or initial conditions, and may include additional forces beyond two-body.
- **下级**：2 个

###### Keplerian two-body only —— 4 个仓库

- **分类维度**：Orbital dynamics modeling approach
- **定义**：Propagation based solely on the ideal two-body problem, considering only the central body's point-mass gravity and no perturbations.
- **判定标准**：The software uses Kepler's laws or solves the two-body equations of motion without additional perturbing accelerations (e.g., J2, drag, third-body effects).
- **仓库**（4）：

  - `Samanvay96/keplerian_orbit_simulator` — Keplerian two-body dynamics
  - `syedmisbah/Satellite-Orbit-Simulator` — Keplerian two-body dynamics
  - `Zorana-V/Apoapsis-Dwell` — based on satellite ephemeris to perform orbit propagation. Specifically, input data includes eccentricity, or…
  - `lizajka/Sattelite-communication` — Keplerian parameters to orbit

###### Two-body with J2 perturbation —— 3 个仓库

- **分类维度**：Orbital dynamics modeling approach
- **定义**：Propagation that includes the J2 zonal harmonic term to model Earth's oblateness in addition to the central gravity.
- **判定标准**：The software explicitly incorporates the J2 perturbation acceleration in the equations of motion or uses a model that accounts for Earth's oblateness (e.g., SGP4).
- **仓库**（3）：

  - `nauaneed/OrbitPropagator` — Keplerian two-body dynamics with J2 perturbation
  - `BeritSyltebo/Satellite-Orbit-Sim` — Keplerian two-body dynamics with J2 perturbation
  - `bozso/orb_prop` — SGP4

##### **Orbit determination from observations** —— 5 个仓库

- **分类维度**：Primary method or algorithm used for orbit determination
- **定义**：Software that determines orbital elements or state vectors from observational data (e.g., angles, ranges) using methods like Gibbs, Gauss, or filtering algorithms.
- **判定标准**：The repository's main purpose is to estimate orbits from measurements, not merely propagate known orbits. It may implement initial orbit determination, batch least squares, or sequential filtering.
- **下级**：3 个

###### Classical geometric methods —— 2 个仓库

- **分类维度**：Primary method or algorithm used for orbit determination
- **定义**：Repositories that use traditional geometric algorithms such as Gibbs or Gauss methods to determine orbits from a small set of observations (e.g., three position vectors or angles).
- **判定标准**：The software explicitly implements or relies on classical geometric orbit determination techniques like Gibbs method, Gauss method, or similar, typically requiring a minimal number of observations.
- **仓库**（2）：

  - `cooliscool/orbit-interpolator` — different position coordinates, to infer the orbital state of a satellite
  - `sunrise125/Satellites-Orbits` — compute sats orbital elements from 3 observed positions

###### Statistical estimation and filtering —— 2 个仓库

- **分类维度**：Primary method or algorithm used for orbit determination
- **定义**：Repositories that employ statistical estimation or filtering algorithms (e.g., least squares, Kalman filters, batch estimators) to determine orbits, often processing multiple observations or noisy data.
- **判定标准**：The software uses statistical or filtering approaches to estimate orbital parameters, handling measurement noise and potentially large datasets.
- **仓库**（2）：

  - `aerospaceresearch/orbitdeterminator` — calculate satellite position and Doppler shift to obtain orbit elements to support precise orbit determinatio…
  - `PyGNC/OrbitalEstimationPlayground` — investigates the performance of user-defined orbital estimation algorithms under realistic sensor noise condi…

###### TLE generation and update —— 1 个仓库

- **分类维度**：Primary method or algorithm used for orbit determination
- **定义**：Repositories focused on generating or updating Two-Line Element (TLE) sets from observational data, often using specialized fitting routines.
- **判定标准**：The software's primary purpose is to produce TLEs from observations, typically using methods like differential correction or ported legacy code.
- **仓库**（1）：

  - `TruSat/trusat-orbit` — reading visual observations and updating TLEs

##### Ephemeris-based position and Doppler calculation —— 3 个仓库

- **分类维度**：Primary computational approach for orbit propagation and determination
- **定义**：Software that computes satellite position and/or Doppler shift directly from ephemeris data, without performing propagation or determination.
- **判定标准**：The repository uses provided ephemeris (e.g., precise ephemeris files) to calculate instantaneous position and possibly Doppler shift, but does not propagate orbits over time or estimate orbital parameters.
- **仓库**（3）：

  - `zplzmzmpl/satellite-position-and-doppler-shift-calculation-through-satellite-ephemeris` — Calculate satellite position and Doppler shift through satellite ephemeris
  - `VeronicaArias/AriasStream` — are based on satellite ephemeris to perform orbit propagation
  - `jacksparrow61/gps_location_from_ephemerisdata` — Calculation of gps user position from ephemeris data received from satellites

##### General satellite analysis and utilities —— 2 个仓库

- **分类维度**：Primary computational approach for orbit propagation and determination
- **定义**：Miscellaneous scripts, notebooks, or tools for satellite-related analysis that may include orbit computations as part of broader functionality.
- **判定标准**：The repository is a collection of various scripts or notebooks not solely focused on a single propagation or determination method; it may include position computations among other analyses.
- **仓库**（2）：

  - `egemenimre/satstuff` — Compute SGP4 Satellite Propagator
  - `cbassa/satellite_analysis` — compute the satellite's position

#### **Visualization and 3D Rendering** —— 32 个仓库

- **分类维度**：Rendering paradigm and interaction style
- **定义**：Software whose main purpose is to visually represent satellite orbits, positions, or constellations, often in 2D or 3D, using tools like WebGL, Three.js, Cesium, or custom renderers.
- **判定标准**：Repository emphasizes graphical display of satellites, orbits, ground tracks, or constellations. May include interactive controls, map overlays, or augmented reality, but computation is secondary to presentation.
- **下级**：4 个

##### **2D Map and Chart Visualization** —— 8 个仓库

- **分类维度**：Visualization medium and output format
- **定义**：Visualizations that render satellite positions, ground tracks, or orbital parameters on a flat 2D map (e.g., world map, polar plot) or as static charts/plots.
- **判定标准**：Uses a 2D projection or plot; no 3D globe or scene; typically displays ground tracks, sky plots, or orbital scatter plots; may be interactive but the view is fundamentally two-dimensional.
- **下级**：3 个

###### Static charts and plots —— 3 个仓库

- **分类维度**：Visualization medium and output format
- **定义**：Repositories that generate non-interactive, static visualizations such as scatter plots, line charts, or polar plots, typically saved as image files or displayed in a figure window.
- **判定标准**：The primary output is a static image (e.g., PNG, PDF, GIF) or a non-interactive plot window. No dynamic map panning/zooming or real-time updates. Examples include scatter plots of orbital parameters, polar elevation/azimuth plots, and GPS position solution plots.
- **仓库**（3）：

  - `jhuang97/starlink-constellation-animation` — Animated scatter plots of Starlink satellite orbital parameters
  - `nmerlene/satmap` — Plots the current locations of GNSS satellites in the sky.
  - `tralie/GPStracks` — create a visual representation of satellite tracks and the solution to the GPS receiver position location

###### Interactive map overlays —— 3 个仓库

- **分类维度**：Visualization medium and output format
- **定义**：Repositories that overlay satellite tracks or positions on an interactive 2D map, allowing user interaction such as panning, zooming, or clicking for details.
- **判定标准**：The visualization is rendered on an interactive map (e.g., Google Maps, Leaflet, OpenStreetMap) or as an interactive web-based plot. The user can manipulate the view. Examples include KML files for Google Earth, HTML5/JavaScript map overlays, and Android map-based apps.
- **仓库**（3）：

  - `scivision/satkml` — show satellite trajectory
  - `KyubiSystems/Groundtrack` — display realtime satellite groundtracks
  - `akaratakan/SatelliteHub` — show satellite trajectory

###### Live/real-time visual dashboards —— 2 个仓库

- **分类维度**：Visualization medium and output format
- **定义**：Repositories that provide a dynamic, continuously updating visual display of satellite positions or ground tracks, often in a GUI or web interface, reflecting current or near-real-time data.
- **判定标准**：The visualization updates automatically with new data (e.g., via timers, AJAX calls, or real-time data feeds) and is intended for monitoring. The user may or may not interact with the map, but the key feature is live updates. Examples include GUI applications showing live ground tracks and web dashboards with real-time updates.
- **仓库**（2）：

  - `wx3eng/dotlookup` — A visual application system that enables satellite tracking by displaying satellite orbit data.
  - `Abinay-Brown/Satellite-Ground-Track-GUI` — Satellite Location Information visualization

##### **3D Globe and Scene Visualization** —— 12 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Visualizations that render satellites and their orbits on a 3D Earth globe or in a 3D space scene, often using WebGL, Three.js, Cesium, or OpenGL.
- **判定标准**：Uses a 3D rendering engine; provides a 3D view of Earth or orbital space; typically interactive with rotation, zoom, or pan; may include realistic Earth textures or starfield backgrounds.
- **下级**：5 个

###### Web-based with Three.js —— 4 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Repositories that use the Three.js JavaScript library for 3D rendering in a web browser.
- **判定标准**：The repository explicitly mentions Three.js as the rendering engine, or the code is primarily JavaScript/TypeScript with Three.js dependencies.
- **仓库**（4）：

  - `sctlcd/threejs-first-app` — show satellite trajectory
  - `EvanMPutnam/Space-Junk-Visualization` — show satellite trajectory
  - `jackiryan/satellite_viewer` — multiple satellite track show from all satellites in the SATCAT database provided by space-track.org in real …
  - `dsuarezv/satellite-tracker` — Starlink Satellite Trajectory Visualization

###### Web-based with Cesium —— 2 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Repositories that use the CesiumJS library for 3D geospatial visualization in a web browser.
- **判定标准**：The repository explicitly mentions Cesium or CesiumJS as the rendering engine.
- **仓库**（2）：

  - `przemas11/Sat-Track` — displaying the location of selected satellites.
  - `hwzhang2010/satellite_cesium` — show satellite trajectory

###### Web-based with other JavaScript 3D libraries —— 2 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Repositories that use a JavaScript 3D library other than Three.js or Cesium, such as Babylon.js, or use raw WebGL.
- **判定标准**：The repository uses Babylon.js, raw WebGL, or another JS-based 3D rendering approach not covered by Three.js or Cesium.
- **仓库**（2）：

  - `carolhmj/satvis` — show satellite trajectory
  - `joshcroad/webgl-earth` — Satellite Information Visualization

###### Desktop or native application —— 1 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Repositories that are not web-based and instead run as desktop or native applications, often using OpenGL or other native graphics APIs.
- **判定标准**：The repository is written in a non-web language (e.g., Python) and uses a native rendering library like OpenGL, or is a standalone application.
- **仓库**（1）：

  - `EnguerranVidal/PySatTracker` — SGP4 estimator algorithm.

###### Unspecified or minimal rendering technology —— 3 个仓库

- **分类维度**：Rendering technology and platform
- **定义**：Repositories that do not specify the rendering technology in the provided information, or use a minimal/unspecified approach.
- **判定标准**：The repository description does not mention a specific rendering library or framework, and the implementation details are insufficient to classify otherwise.
- **仓库**（3）：

  - `maitreyakv/satellite-constellation-demo` — Satellite Constellation visualzation
  - `Joshimello/STPurattofomu` — 3D realtime
  - `salbaroudi/SatelliteOrbitVisualizer` — show satellite orbits

##### Augmented Reality and Physical Overlay —— 3 个仓库

- **分类维度**：Rendering paradigm and interaction style
- **定义**：Visualizations that overlay satellite positions onto a physical object or real-world view, such as projecting onto a physical globe or using mobile AR.
- **判定标准**：Uses augmented reality techniques; aligns digital satellite data with a physical reference (globe, camera view); may require special hardware or markers; often mobile-based.
- **仓库**（3）：

  - `savitore/STEAM-Celestial-Satellite-tracker-in-real-time` — visualize satellite orbits using the Liquid Galaxy rig (Google Earth)
  - `atqlong/sat-map` — show satellite trajectory
  - `tytrusty/AR-Satellite` — show satellite trajectory

##### **Dashboard and Data-Driven Application** —— 9 个仓库

- **分类维度**：Primary presentation and interaction paradigm of the dashboard or data-driven application
- **定义**：Visualizations presented as dashboards or data analysis applications, often combining multiple views (maps, charts, tables) and interactive data exploration.
- **判定标准**：Focuses on data exploration and analysis; may include multiple linked visualizations; typically includes filtering, sorting, or querying capabilities; often built with frameworks like React, D3, or Svelte.
- **下级**：3 个

###### **Web-based Interactive Visualization** —— 6 个仓库

- **分类维度**：Primary visualization content and target celestial objects
- **定义**：Browser-based applications that render satellite trajectories or related data using web technologies (e.g., React, D3.js) with interactive features such as hover, click, filtering, or real-time updates.
- **判定标准**：Repository is a web application (React, D3.js, plain JavaScript) that runs in a browser and provides interactive visualization of satellite data. Examples include dashboards with maps, charts, or linked views.
- **下级**：2 个

###### Solar System Visualization —— 1 个仓库

- **分类维度**：Primary visualization content and target celestial objects
- **定义**：Visualizations that focus on the Sun, planets, and their natural satellites within the solar system.
- **判定标准**：Repository renders planetary orbits, planetary data, or natural satellites of planets; typically includes multiple celestial bodies in a heliocentric or planet-centric view.
- **仓库**（1）：

  - `Bea2000/Planet-and-Satellite-Visualization` — provides interactive visualizations of the solar system, displaying the planets and their satellites.

###### **Earth Satellite Constellation Visualization** —— 5 个仓库

- **分类维度**：Primary visualization technique and data representation method
- **定义**：Visualizations that focus on artificial satellites orbiting Earth, particularly large constellations such as Starlink.
- **判定标准**：Repository tracks or visualizes trajectories of man-made satellites around Earth; may include real-time tracking, orbital paths, and constellation-specific data.
- **下级**：2 个

###### Trajectory path rendering —— 1 个仓库

- **分类维度**：Primary visualization technique and data representation method
- **定义**：Visualizations that render satellite orbits as continuous lines or curves on a map or 3D globe, emphasizing the path itself.
- **判定标准**：The repository's primary visual element is the trajectory line; data is represented as a path; interactive features may include animation along the path or highlighting.
- **仓库**（1）：

  - `jylu2020/StarlinkTrajectoryVisualization` — visualized starlink satellite

###### Dashboard with multiple views —— 4 个仓库

- **分类维度**：Primary visualization technique and data representation method
- **定义**：Visualizations that combine multiple views (e.g., map, charts, tables) into a dashboard interface, providing a comprehensive overview.
- **判定标准**：The repository presents data through several coordinated views; includes elements like stats, lists, or charts alongside a map; interaction allows switching or filtering.
- **仓库**（4）：

  - `Tzzziqi/starlink` — A real-time visualization dashboard using React to track Starlink satellite trajectories
  - `angelinawan/star_tracker` — Starlink Satellite Trajectory Visualization
  - `ralphgutz/satellite-tracker` — show satellite trajectory
  - `ziyuwangg/Starlink` — show satellite trajectory

###### Mobile Application —— 1 个仓库

- **分类维度**：Primary presentation and interaction paradigm of the dashboard or data-driven application
- **定义**：Native or cross-platform mobile applications designed for satellite tracking or visualization, typically with offline-first behavior, local database, and mobile-specific UI patterns.
- **判定标准**：Repository is an Android or iOS app (e.g., Kotlin, Swift) that provides satellite tracking features, often with local data storage and network synchronization.
- **仓库**（1）：

  - `efendioglu/SatelliteTracker` — show satellite trajectory

###### Analysis and ETL Workspace —— 2 个仓库

- **分类维度**：Primary presentation and interaction paradigm of the dashboard or data-driven application
- **定义**：Repositories focused on data processing, exploration, and analysis of satellite data, typically using Jupyter notebooks or analysis scripts. Visualization may be produced as part of the analysis, but the primary deliverable is the analytical work, not a standalone interactive application.
- **判定标准**：Repository primarily consists of Jupyter notebooks or analysis scripts that perform data extraction, transformation, exploration, and visualization. The output may include static charts or a simple website, but the core is analysis.
- **仓库**（2）：

  - `3vil-M0rty/Analyzing-Earth-Orbiting-Satellites` — Satellite trajectory Visualization
  - `dirac-institute/starlink` — Starlink Satellite Trajectory Visualization

#### **Real-Time Tracking and Pass Prediction** —— 17 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software designed to track live satellite positions, predict passes over a location, or provide notifications/alerts for satellite visibility, often using TLE data and user location.
- **判定标准**：Repository focuses on real-time or near-real-time satellite tracking, pass prediction, overhead alerts, or conjunction finding. Typically uses current TLE data and may include user location input.
- **下级**：5 个

##### Live Position Tracking —— 4 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software focused on continuously determining and displaying the current position of satellites in real time.
- **判定标准**：The primary function is to provide real-time coordinates, often on a map or textual output, without emphasis on future pass prediction or user notifications. May fetch data from APIs or compute from TLEs, but the core output is the current location.
- **仓库**（4）：

  - `nfischer/satelliteTracker` — determines the satellite geolocation when the satellite is overhead the user's current position.
  - `imen-cherif/Satellite-Tracking` — multiple satellite track show from database
  - `trebonian/track` — makes a container environment for satellite location tracking.
  - `francisphamsd/satellite-tracker` — The Satellite Tracker app track the I.S.S and other satelites by fetching the latitude and longitude api from…

##### Pass Prediction —— 4 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software that computes future satellite passes over a specified observer location, often producing schedules or lists of upcoming passes.
- **判定标准**：The primary output is a prediction of when a satellite will be overhead or within a defined range, including times and sometimes visibility details. May use TLEs and orbital propagation, but the emphasis is on future events rather than current position.
- **仓库**（4）：

  - `Matt-Hornsby/satelliteEx` — gives the satellite geolocation for any given time and location
  - `cbassa/apertif_satellites` — geolocation computation, including the use of TLE data
  - `kd2bd/predict` — Satellite tracking, orbital prediction, open-source software
  - `gtrainar/findStarlink` — computes the satellite's position through its TLE data

##### Overhead Notification and Alerting —— 2 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software that monitors satellite positions and alerts users when a satellite is overhead or within a specified proximity, often in real time.
- **判定标准**：The core feature is a notification mechanism (console message, browser notification, etc.) triggered when a satellite's position matches user-defined criteria. May combine tracking and pass prediction but the primary value is the alert.
- **仓库**（2）：

  - `ResoluteSatyr/Sunrise_Sunset` — determines the satellite location when the satellite is overhead the user's current position.
  - `carter383/Satellites_Overhead` — Utilizes up-to-date TLE data from Space-Track.org to monitor satellite positions.

##### Integrated Tracking and Prediction Suites —— 4 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software that provides comprehensive capabilities including real-time tracking, pass prediction, and often additional features like antenna control or visualization, serving as a multi-purpose tool.
- **判定标准**：The software offers a combination of tracking, prediction, and possibly other functions (e.g., antenna pointing, radio reception) in a single package. It is not limited to a single primary function but aims to be a complete solution for satellite observers.
- **仓库**（4）：

  - `hazrmard/SatTrack` — Load satellite TLE data from file / parse web sources for it Track satellite position in real or sped up time…
  - `shiroinekotfs/SatelliteTracker` — Based on the TLE parameters of satellites, predict the future pass path / Satellite trajectory Visualization
  - `mgrinstein/STOP` — use TLEs to calculate the satellite orbit.
  - `JKamue/SatWatcher` — computes the satellite's position through its TLE data. /show satellite trajectory

##### Web Scraping and Data Retrieval —— 3 个仓库

- **分类维度**：Primary functional focus of real-time tracking and pass prediction software
- **定义**：Software whose primary purpose is to obtain satellite position or pass data from web sources, often by scraping or API consumption, with minimal processing or display.
- **判定标准**：The main functionality is retrieving data from external services (e.g., N2YO, Celestrak) and presenting it in a basic form, without advanced computation or prediction. The focus is on data acquisition rather than analysis.
- **仓库**（3）：

  - `IntelligentFunction/satellite_finder` — finds satellites passing over a specific location on Google Maps.
  - `Zhen-Shin/n2yo-tracker` — satellite tracking
  - `pradakev/SatelliteScout` — show satellite trajectory

#### **Constellation and Network Simulation** —— 14 个仓库

- **分类维度**：Primary simulation focus within constellation/network simulation
- **定义**：Software for simulating entire satellite constellations or networks, including coverage analysis, routing, inter-satellite links, and system-level performance evaluation.
- **判定标准**：Repository models multiple satellites as a system, focusing on coverage, connectivity, routing, or constellation design. May use network simulators like ns-3 or OMNeT++ or custom coverage analysis.
- **下级**：4 个

##### Coverage and visibility analysis —— 3 个仓库

- **分类维度**：Primary simulation focus within constellation/network simulation
- **定义**：Repositories focused on computing and analyzing satellite coverage of ground points, regions, or other satellites, including visibility windows, access intervals, and coverage statistics.
- **判定标准**：Primary functionality involves determining when and where satellites can see or communicate with ground targets, often using geometric models, field-of-view constraints, and propagation to compute access times or coverage probabilities.
- **仓库**（3）：

  - `EarthObservationSimulator/orbitpy` — compute the coverage for accessed ground locations under the pointing options of satellites, specifically, th…
  - `brosenthal140/satellite-coverage-tracker` — computes the coverage for accessed ground locations under the pointing options of satellites, specifically, t…
  - `lalligagger/leo-coverage` — SGP4

##### Constellation design and visualization —— 3 个仓库

- **分类维度**：Primary simulation focus within constellation/network simulation
- **定义**：Repositories that enable the creation, modeling, and interactive visualization of satellite constellation geometries, often with a focus on orbital arrangement and visual representation of coverage zones or links.
- **判定标准**：Primary functionality involves defining constellation parameters (e.g., Walker, Flower, custom) and providing visual or interactive tools to explore constellation behavior, without necessarily computing detailed network metrics.
- **仓库**（3）：

  - `ec429/constellation` — designing satellite constellations & visualising
  - `AlexRogalskiy/satellite` — simulates the TLE orbit of  Starlink constellations and visualizes its link coverage maps.
  - `SaberAidan/SatelliteConstellationCreator` — the modeling and generation of different types of satellite constellations, such as the Walker constellation,…

##### **Network simulation and protocol evaluation** —— 5 个仓库

- **分类维度**：Simulation approach and tooling
- **定义**：Repositories that simulate the communication network formed by satellites, including routing, inter-satellite links, handovers, and protocol performance, often using discrete-event or packet-level simulation frameworks.
- **判定标准**：Primary functionality involves modeling data flow between satellites and ground stations, implementing or evaluating routing algorithms, and analyzing network metrics such as latency, throughput, or reliability under dynamic topologies.
- **下级**：3 个

###### Custom-built simulators —— 2 个仓库

- **分类维度**：Simulation approach and tooling
- **定义**：Repositories that implement their own simulation logic from scratch, typically in a high-level language, without relying on a dedicated network simulation framework.
- **判定标准**：The repository contains custom code for simulating satellite dynamics and communication, often using direct mathematical models (e.g., Keplerian mechanics) and simple message passing. No external network simulation engine (like ns-3, OMNeT++, or INET) is used.
- **仓库**（2）：

  - `Brusa99/OrbitSimulation` — Keplerian dynamics
  - `GuilhemHnr/constellation-simulator` — message collaboration within a constellation containing multiple satellites

###### Framework-based network simulators —— 2 个仓库

- **分类维度**：Simulation approach and tooling
- **定义**：Repositories that build upon existing discrete-event or packet-level network simulation frameworks to model satellite networks, leveraging their protocol stacks and event scheduling.
- **判定标准**：The repository extends or uses a well-known network simulation framework (e.g., OMNeT++/INET, ns-3) to simulate satellite communication, including routing, handovers, and packet-level behavior.
- **仓库**（2）：

  - `Avian688/leosatellites` — contellation modeling
  - `Aqib-Mushtaq-Khan/LEO-Satellite-Network-Simulation` — simulate and pre-calculate network state over time

###### Emulation and testbed environments —— 1 个仓库

- **分类维度**：Simulation approach and tooling
- **定义**：Repositories that provide a containerized or virtualized environment to emulate satellite network conditions and test distributed algorithms, rather than simulating the entire network stack.
- **判定标准**：The repository uses containerization (e.g., Docker) and network emulation tools (e.g., Linux NetEm) to create a realistic testbed where each satellite runs as an independent process, focusing on algorithm behavior under controlled network conditions.
- **仓库**（1）：

  - `smzk20000601-pixel/ConSwarm` — network performance testing

##### Mission-level analysis and specialized applications —— 3 个仓库

- **分类维度**：Primary simulation focus within constellation/network simulation
- **定义**：Repositories that perform higher-level analyses or simulations for specific mission objectives, such as data delivery probability, federated learning over satellite swarms, or constellation performance metrics beyond basic coverage.
- **判定标准**：Primary functionality involves domain-specific computations or simulations that go beyond generic coverage or network simulation, often integrating additional models (e.g., cloud cover, processing delays, machine learning) to assess mission outcomes.
- **仓库**（3）：

  - `manweichan/SatLib` — satellite ephemeris to perform orbit propagation
  - `ApSTL/satelliteCoverage` — gets coverage statistics for satellite-location pairs, over some time horizon.
  - `Connor-bett-swin/i54SatelliteSwarms` — a space simulation suite intending to validate a concept, i.e., federated learning for satellite swarms.

#### **Attitude Control and Dynamics** —— 7 个仓库

- **分类维度**：Primary functional focus within attitude control and dynamics
- **定义**：Software focused on simulating or controlling satellite attitude, including quaternion-based controllers, attitude dynamics integration, and closed-loop control systems.
- **判定标准**：Repository's core functionality is attitude determination/control, not orbit propagation. May include quaternion math, variational integrators, or control loop implementations.
- **下级**：4 个

##### Mathematical and Computational Foundations —— 1 个仓库

- **分类维度**：Primary functional focus within attitude control and dynamics
- **定义**：Repositories that provide core mathematical or computational building blocks for attitude dynamics, such as matrix and quaternion libraries, without implementing full control loops or simulations.
- **判定标准**：The repository primarily offers reusable components (e.g., classes, functions) for mathematical operations related to attitude representation and dynamics. It does not include a complete simulation or control system.
- **仓库**（1）：

  - `Chenchunxuan/Simulation` — Quaternions

##### Numerical Integration Methods —— 1 个仓库

- **分类维度**：Primary functional focus within attitude control and dynamics
- **定义**：Repositories that focus on algorithms for numerically integrating attitude dynamics equations, often emphasizing structure-preserving or specialized integrators.
- **判定标准**：The repository's main contribution is a numerical integration scheme for attitude dynamics, rather than a full simulation or control system. It may be implemented as a standalone integrator or library.
- **仓库**（1）：

  - `NikhilPS1995/AttitudeDynamics` — variational integrator for numerical integration

##### Closed-Loop Attitude Control Simulation —— 3 个仓库

- **分类维度**：Primary functional focus within attitude control and dynamics
- **定义**：Repositories that simulate closed-loop attitude control systems, typically involving a controller (e.g., PD, quaternion feedback) and a satellite dynamics model, with the goal of stabilizing or tracking a desired attitude.
- **判定标准**：The repository includes both a control law and a dynamics model, and simulates their interaction over time. The output is typically attitude response or error plots.
- **仓库**（3）：

  - `NicolaZappacosta/Satellite_Simulator` — closed-loop controller, calculates errors based on quaternion feedback
  - `ashollister/AttitudeSimulator` — closed-loop controller, calculates errors based on quaternion feedback
  - `Natsoulas/SatelliteSim` — Attitude Propagation based on Quaternions/orbit control simulation

##### Closed-Loop Orbit Control Simulation —— 2 个仓库

- **分类维度**：Primary functional focus within attitude control and dynamics
- **定义**：Repositories that simulate closed-loop orbit control systems, where the focus is on maintaining or adjusting the satellite's orbital trajectory rather than its attitude.
- **判定标准**：The repository includes a control law and an orbital dynamics model, and simulates the satellite's position/velocity response to control inputs. Attitude may be ignored or simplified.
- **仓库**（2）：

  - `sohaila-ahmed3011/Artificial-Satellite-Stabilization` — Closed-Loop Orbit Control Simulation
  - `shobhan-dash/SmartOrbit` — Orbit Control Simulation

#### **Mission Analysis and Planning** —— 13 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software for mission-level analysis such as collision avoidance, intercept/rendezvous planning, observation scheduling, or coverage planning for specific mission objectives.
- **判定标准**：Repository addresses mission-specific problems like collision risk prediction, intercept trajectory computation, or scheduling observations with satellites, often incorporating orbital mechanics but with a higher-level goal.
- **下级**：6 个

##### Conjunction and collision risk assessment —— 4 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that evaluates the risk of collisions between satellites or other space objects, typically by analyzing orbital data and computing close approaches.
- **判定标准**：The repository's primary purpose is to detect potential collisions, compute conjunction events, or assess collision probability/risk.
- **仓库**（4）：

  - `davpayne/SatOrbitParallel` — Based on the TLE parameters of two satellites, assess whether there is a potential orbital collision risk bet…
  - `JVital2013/WxSatConjunctionFinder` — satellite tracking
  - `serhatcanaerospace/satellite-orbit-simulation` — Orbit Propagation Simulation
  - `cohensh96/Satellite-s-project` — Space Situational Awareness Algorithm Testing

##### Intercept and rendezvous planning —— 1 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that plans trajectories for a satellite to intercept or rendezvous with another satellite or target, often involving orbital maneuver calculations.
- **判定标准**：The repository focuses on computing impulsive maneuvers, intercept trajectories, or rendezvous plans for satellites.
- **仓库**（1）：

  - `Ofredy/Satellite-Intercept-And-Rendezvous` — Keplerian two-body dynamics

##### Observation scheduling and coverage planning —— 2 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that schedules satellite observations, coordinates ground-based activities with satellite passes, or plans coverage for specific mission objectives.
- **判定标准**：The repository's primary function is to plan or schedule observations, field campaigns, or data acquisition based on satellite passes or coverage requirements.
- **仓库**（2）：

  - `yhhjo/OverpassR` — telemetry data from various satellites
  - `joonne/reaktor-orbital-challenge` — schedule satellite passes and consider certain constraints such as path accessibility

##### Orbital lifetime and decay analysis —— 1 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that analyzes or predicts the orbital lifetime of satellites, including orbital decay modeling and reentry analysis.
- **判定标准**：The repository focuses on estimating how long a satellite will remain in orbit, modeling decay, or producing lifetime diagrams.
- **仓库**（1）：

  - `aretselis/satellite-orbital-lifetime-diagrams-with-drama` — Lifetime Analysis combined with Orbital decay model

##### Mission simulation and visualization —— 4 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that simulates satellite missions, trajectories, or specific mission scenarios (e.g., lunar impact) for analysis or visualization purposes.
- **判定标准**：The repository provides a simulation environment or visualization tool for mission scenarios, often including orbital mechanics and perturbation modeling.
- **仓库**（4）：

  - `yusuke-takase/Falcons.jl` — detector pointing information
  - `yoachim/satellite_collisions` — Satellite trajectory Visualization
  - `r-medina/lunarImpact` — Keplerian dynamics
  - `arda-guler/orbitSim3D` — Keplerian two-body dynamics

##### Satellite maneuver and anomaly detection —— 1 个仓库

- **分类维度**：Mission analysis and planning task type
- **定义**：Software that detects or classifies satellite maneuvers or anomalies from orbital data, often using machine learning or pattern recognition.
- **判定标准**：The repository's main goal is to identify, label, or predict satellite movements or anomalies, such as longitudinal shifts or unexpected behavior.
- **仓库**（1）：

  - `DaLawnChair/Detection-and-Prediction-of-Satellite-Anomalies` — satellite tracking

#### **Data Services and Libraries** —— 9 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Software that provides APIs, libraries, or data access services for satellite orbital data, such as TLE retrieval, propagation libraries, or backend services for other applications.
- **判定标准**：Repository is primarily a service or library offering programmatic access to satellite data or propagation functions, often with a focus on reusability and integration.
- **下级**：5 个

##### TLE Data Retrieval —— 2 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Repositories that provide APIs or scripts for fetching or serving Two-Line Element (TLE) data from external sources.
- **判定标准**：The repository's primary function is to retrieve TLE data from sources like CelesTrak, space-track.org, or N2YO, and expose it to users via an API or command-line tool.
- **仓库**（2）：

  - `ivanstan/tle-api` — Satellite Location Information
  - `Engineero/spacetracktool` — A Python API for making queries to space-track.org. To install:  pip install spacetracktool

##### Orbit Propagation Library —— 3 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Libraries that implement orbit propagation algorithms, typically SGP4/SDP4, to compute satellite positions and velocities from TLE data.
- **判定标准**：The repository is a reusable library or package that provides functions to propagate satellite orbits based on TLEs, often returning position, velocity, or state vectors.
- **仓库**（3）：

  - `JuliaSpace/SatelliteToolbox.jl` — Creating, fetching, and parsing and updating TLEs /uses SGP4/SDP4 orbit propagator
  - `csanfilippo/swift-sgp4` — Compute SGP4 Satellite Propagator
  - `njueyupeng/satellite` — Compute SGP4 Satellite Propagator based on TLEs

##### Backend Service with Propagation —— 2 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Backend applications that combine TLE retrieval and propagation to serve computed satellite data (e.g., positions, visibility) through HTTP endpoints.
- **判定标准**：The repository is a server-side application that fetches TLE data, performs propagation or other calculations, and exposes results via a web API.
- **仓库**（2）：

  - `PI2-sunflower/sunflower_server` — SGP4 and TLE to satellite track
  - `tarunkatariaonline/SatelliteLocationTracker-TLELocationTracker-Backend` — Visualization of Track Data System

##### Coverage Calculation Utility —— 1 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Utilities focused on geometric calculations related to satellite coverage, such as footprint area and coverage rate.
- **判定标准**：The repository provides functions or objects to compute coverage-related metrics (e.g., horizon, visible surface area) based on satellite altitude and period.
- **仓库**（1）：

  - `SgiobairOg/satelliteMath` — calculate a satellite's coverage footprint

##### Orbit Data Scraper and Metrics Generator —— 1 个仓库

- **分类维度**：Primary service type provided by the data service or library
- **定义**：Scripts that scrape orbital data and produce time-series metrics for satellite positions.
- **判定标准**：The repository is a command-line tool that retrieves TLE data, computes positions over time, and outputs metrics in a specific format (e.g., Sensision metrics).
- **仓库**（1）：

  - `FlorentinDUBOIS/satellite` — use TLEs to calculate the satellite orbit.

#### Educational and Experimental —— 3 个仓库

- **分类维度**：Primary functional purpose of the satellite orbit and constellation simulation software
- **定义**：Software created for learning, teaching, or experimenting with orbital mechanics, often with simple models, tutorials, or hackathon projects.
- **判定标准**：Repository is primarily educational, with a focus on demonstrating concepts or providing a learning tool. May be a simple simulator, tutorial code, or experimental prototype.
- **仓库**（3）：

  - `folkenberg00/Simple-Orbital-Mechanical-System-Simulation-SOMSS` — Keplerian two-body dynamics
  - `sophia-kyr/PHYSHackthon2023` — Keplerian two-body dynamics
  - `NohaFathy/Satellite_orbit` — Keplerian two-body dynamics

### **Satellite Mission Operations and Control** —— 23 个仓库

- **分类维度**：Function within satellite mission operations and control
- **定义**：Software for managing satellite missions, including scheduling, tasking, and flight software.
- **判定标准**：Includes mission planning, command and control, flight software, and satellite health monitoring.
- **下级**：5 个

#### **Flight Software** —— 7 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software that runs onboard the satellite or its deployable components (e.g., payloads) to control hardware, manage subsystems, and execute mission tasks.
- **判定标准**：Repository contains code intended for execution on satellite hardware, including microcontrollers, onboard computers, or payloads. Examples include attitude control, data handling, power management, and payload control software.
- **下级**：5 个

##### On-Board Data Handling (OBDH) —— 1 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software responsible for managing data flow between subsystems, storing telemetry, and handling commands from the ground.
- **判定标准**：Repositories that focus on data synchronization, command routing, telemetry packaging, and storage. Examples include modules that interface with EPS, payloads, and communication systems.
- **仓库**（1）：

  - `spacelab-ufsc/obdh2` — a service module that synchronizes operations and data exchange among various system modules

##### Attitude Determination and Control System (ADCS) —— 2 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software that determines and controls the spacecraft's orientation using sensors and actuators.
- **判定标准**：Repositories implementing attitude estimation, control algorithms (e.g., PID, quaternion-based), or actuator management (e.g., magnetorquers, reaction wheels).
- **仓库**（2）：

  - `oygx210/openSatCon` — quaternion differences+PD control
  - `PyCubed-Mini/MagnetorquerGNC` — Attitude Propagation based on Quaternions

##### Payload Control and Data Processing —— 2 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software that manages payload operations, including data acquisition, processing, and instrument-specific tasks.
- **判定标准**：Repositories that handle payload-specific functions such as image acquisition, sensor data processing, or payload deployment mechanisms (e.g., CanSat payload release).
- **仓库**（2）：

  - `maanuluque/CansatSoftware2022` — CanSat Flight Control Software
  - `Bensas/CanSatSoftware` — run on a laptop representing ground module to communicate with the Container of flight software, issuing comm…

##### Subsystem Control (e.g., Power, Thermal) —— 1 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software dedicated to controlling a specific satellite subsystem, such as electrical power or thermal regulation.
- **判定标准**：Repositories that focus on a single subsystem's control logic, monitoring, and management, often with minimal cross-subsystem interaction.
- **仓库**（1）：

  - `reututy/SatelliteCSharp` — Electrical Power Control System

##### General Flight Software Framework —— 1 个仓库

- **分类维度**：Primary function within flight software
- **定义**：Software that provides a broad set of flight software functions or serves as a framework for mission-specific development.
- **判定标准**：Repositories that implement multiple functionalities (e.g., telemetry, telecommand, fault tolerance) in a modular or reusable manner, often based on a middleware like ROS2.
- **仓库**（1）：

  - `MessiXiang/SR-flight-software` — implement mission-level functions, including image acquisition and processing, mission scheduling, telemetry …

#### **Ground Control and Operations** —— 5 个仓库

- **分类维度**：Primary functionality within ground control and operations
- **定义**：Software used on the ground to command, monitor, and manage satellites or constellations. This includes mission control systems, scheduling tools, telemetry processing, and ground station interfaces.
- **判定标准**：Repository provides tools for ground-based operators to interact with spacecraft, such as sending commands, receiving telemetry, planning operations, or managing ground station hardware.
- **下级**：4 个

##### Mission Planning and Scheduling —— 1 个仓库

- **分类维度**：Primary functionality within ground control and operations
- **定义**：Software that focuses on planning, scheduling, and tasking satellite activities and resources.
- **判定标准**：Repository's primary purpose is to create, manage, or optimize schedules for satellite operations, including activity planning, resource allocation, or task sequencing.
- **仓库**（1）：

  - `Atemmuda/satellite-scheduler` — collaborative operation

##### Event Management and Tracking —— 1 个仓库

- **分类维度**：Primary functionality within ground control and operations
- **定义**：Software that manages and tracks discrete events or occurrences related to satellite operations.
- **判定标准**：Repository's primary purpose is to record, retrieve, or analyze satellite events, such as anomalies, passes, or mission milestones.
- **仓库**（1）：

  - `Samiys/Satellite-Event-Tracker` — satellite event data tracking

##### Mission Control and Command —— 1 个仓库

- **分类维度**：Primary functionality within ground control and operations
- **定义**：Software that provides command and control capabilities for satellites, including sending commands and monitoring telemetry.
- **判定标准**：Repository's primary purpose is to enable operators to command satellites, monitor their status in real-time, or manage mission operations.
- **仓库**（1）：

  - `marini-rahumath/MCTS` — Mission Control and Tasking Software - Ground Station Software

##### Integrated Operations Framework —— 2 个仓库

- **分类维度**：Primary functionality within ground control and operations
- **定义**：Software that provides a comprehensive, multi-functional framework for ground operations, often spanning multiple aspects such as command, telemetry, and ground station management.
- **判定标准**：Repository offers a broad set of integrated tools or a framework that covers multiple ground operations functions, not limited to a single function.
- **仓库**（2）：

  - `foxrip1/SatelliteSystem` — Satellite Management System
  - `hsfl/cosmos` — It is a software ecosystem with various applications from the embedded flight software to ground station mana…

#### **Simulation and Modeling** —— 6 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Software that simulates satellite dynamics, environment, or mission scenarios for analysis, design, testing, or training purposes.
- **判定标准**：Repository implements mathematical models or simulations of satellite behavior, such as orbital mechanics, thermal, power, or attitude dynamics, without directly controlling hardware.
- **下级**：5 个

##### Thermal Simulation —— 1 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Simulation focused on predicting thermal behavior of spacecraft components or surfaces.
- **判定标准**：Repository primarily simulates temperatures, heat transfer, or thermal environments for satellites.
- **仓库**（1）：

  - `TyeD/CubeSatThermal_Simulator` — thermal simulations of the CubeSat surface throughout its orbital trajectory,

##### Mission Design and Analysis —— 1 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Tools for overall satellite mission design, including orbit modeling, subsystem sizing, and trade studies.
- **判定标准**：Repository provides a general design environment for satellite missions, often with MATLAB-based tools for modeling and analysis.
- **仓库**（1）：

  - `seakers/matlab-spacecraft-design` — Satellite Mission Management

##### Attitude and Orbit Control System Design —— 2 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Simulation and analysis for designing control laws for satellite attitude and/or orbit, including classical and modern control approaches.
- **判定标准**：Repository focuses on control system design, analysis, or simulation for satellite dynamics, often including linearization, controllability analysis, or controller synthesis.
- **仓库**（2）：

  - `micuami/SatelliteTuning` — quaternion differences+PD control
  - `shivangi013/Satellite-Control-System` — Orbit Control Simulation

##### Mission Scheduling Simulation —— 1 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Simulation of satellite tasking and scheduling, including orbit propagation, coverage analysis, and task assignment.
- **判定标准**：Repository simulates the scheduling of satellite operations, often with visualization of orbits and ground coverage.
- **仓库**（1）：

  - `logangutknecht/LEO-Sat-Scheduling-System` — Addresses mission planning and the related scheduling within satellite system

##### Reinforcement Learning for Control —— 1 个仓库

- **分类维度**：Simulation purpose and application focus within satellite modeling
- **定义**：Use of reinforcement learning techniques to develop control policies for satellite attitude or other subsystems.
- **判定标准**：Repository implements RL algorithms and provides simulation environments for training and evaluating learning-based controllers.
- **仓库**（1）：

  - `shroglck/Rl-for-satellite-control` — reinforcement learning (RL)

#### Data Analysis and Processing —— 2 个仓库

- **分类维度**：Function within satellite mission operations and control
- **定义**：Software focused on analyzing satellite data, such as telemetry, sensor readings, or mission products, to extract insights, detect anomalies, or support decision-making.
- **判定标准**：Repository primarily processes or analyzes data from satellites or related systems, often using machine learning, statistical methods, or visualization.
- **仓库**（2）：

  - `yihsuancheng/HRVIP_InspectionSatelliteSoftware` — Attitude Estimation Algorithm Testing
  - `sarahcd7/satellite-anomaly-detection` — spatio-temporal analysis of satellite data

#### Development Tools and Frameworks —— 3 个仓库

- **分类维度**：Function within satellite mission operations and control
- **定义**：Software that provides infrastructure, libraries, or environments to support the development, testing, or integration of satellite mission software.
- **判定标准**：Repository offers reusable components, frameworks, or platforms that facilitate building satellite software, such as flight software frameworks, simulation environments, or benchmark sets.
- **仓库**（3）：

  - `ssquilla/Earth_Observing_Satellites_benchmarks` — This repository provides generated benchmark files for Earth Observing Satellites Problems (EOSP), specifical…
  - `cherry6804/Autonomous_Satellite_Navigation` — accelerometer sensors with deep reinforcement learning algorithms to obstacle avoidance
  - `OpenSatKit/OpenSatKit` — develop cFS-based mission flight software (FSW)

### **Environmental Monitoring and Earth Observation Applications** —— 74 个仓库

- **分类维度**：Environmental monitoring application domain
- **定义**：Applications using satellite data for environmental monitoring, including air quality, vegetation, water, and fire detection.
- **判定标准**：Includes specific use cases like deforestation detection, wildfire mapping, crop monitoring, and pollution analysis.
- **下级**：10 个

#### **Vegetation and Agriculture** —— 20 个仓库

- **分类维度**：By primary application focus within vegetation and agriculture
- **定义**：Repositories that monitor vegetation health, crop type, crop yield, agricultural land use, or plant-related parameters using satellite data.
- **判定标准**：The repository's main focus is on vegetation indices (e.g., NDVI, EVI), crop classification, yield prediction, agricultural monitoring, or vegetation change detection.
- **下级**：6 个

##### **Crop Type Mapping and Classification** —— 5 个仓库

- **分类维度**：By specific crop type targeted for detection or mapping
- **定义**：Repositories focused on identifying and mapping crop types or specific crop species from satellite imagery.
- **判定标准**：The repository's main goal is to classify crop types or detect specific crops (e.g., oil palm, cotton, sugarcane) using remote sensing data. It may involve machine learning models trained on labeled crop data.
- **下级**：4 个

###### General Crop Type Classification —— 2 个仓库

- **分类维度**：By specific crop type targeted for detection or mapping
- **定义**：Repositories that classify multiple crop types or perform generic crop type mapping without focusing on a single crop species.
- **判定标准**：The repository's model is trained to distinguish among various crop types or to map crop types in general, not limited to one specific crop. Examples include multi-class classification tasks covering several crops or generic crop mapping approaches.
- **仓库**（2）：

  - `Sina-Mohammadi/3DFCNwithIOUlossforCropMapping` — Crop Type Classification
  - `koleshjr/AgriFieldNet-India-Challenge` — Crop Type Classification

###### Oil Palm Detection —— 1 个仓库

- **分类维度**：By specific crop type targeted for detection or mapping
- **定义**：Repositories specifically designed to detect oil palm plantations or oil palm trees from satellite imagery.
- **判定标准**：The repository's primary purpose is to identify oil palm presence, typically for plantation monitoring or management.
- **仓库**（1）：

  - `Adeola-Adesoba/Oil-Palm-Plantation-Detection-via-Satellite-Images` — tree detection

###### Cotton Field Detection —— 1 个仓库

- **分类维度**：By specific crop type targeted for detection or mapping
- **定义**：Repositories focused on detecting cotton fields or cotton crops in satellite imagery.
- **判定标准**：The repository is specifically tailored to identify cotton fields, often for agricultural monitoring in cotton-growing regions.
- **仓库**（1）：

  - `Archan6el/lamassu-satellite` — detect cotton fields

###### Early Crop Detection (Crop-Agnostic) —— 1 个仓库

- **分类维度**：By specific crop type targeted for detection or mapping
- **定义**：Repositories that aim to detect crops early in the growing season without specifying a particular crop type, focusing on general crop emergence or presence.
- **判定标准**：The repository's goal is early detection of crops in general, using time-series data, without targeting a specific crop species. The emphasis is on timeliness rather than crop specificity.
- **仓库**（1）：

  - `Ashish2628/Early-Crop-Detection-Using-Satellite-Timeseries-Data-` — Crop-Detection

##### **Vegetation Index Analysis and Monitoring** —— 6 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories that compute, analyze, or visualize vegetation indices (e.g., NDVI, EVI) to monitor vegetation health, change, or trends over time.
- **判定标准**：The repository's primary focus is on deriving or analyzing vegetation indices from satellite data, often for monitoring vegetation condition, change detection, or phenology.
- **下级**：5 个

###### Vegetation index mapping and visualization —— 1 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories focused on generating static maps or visual representations of vegetation indices for a specific region and time period, often as a composite or average.
- **判定标准**：The repository's main output is a map or image of a vegetation index (e.g., NDVI) over an area, typically using a single time period or a composite of multiple scenes. The emphasis is on spatial distribution and visual representation rather than temporal analysis or change detection.
- **仓库**（1）：

  - `Jkboafo22/Ghana-NDVI-2023` — varying vegetation density

###### Vegetation index time series analysis and resilience metrics —— 2 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories that analyze vegetation index time series to quantify ecosystem dynamics, resilience, stability, or trends over multiple time points.
- **判定标准**：The repository processes temporal sequences of vegetation indices (e.g., MODIS EVI) to compute metrics such as resistance, recovery time, variability, or trends. The analysis involves multiple dates and often includes statistical or graphical investigation of temporal patterns.
- **仓库**（2）：

  - `HannahWhite/StabilityMetrics` — Spatial-temporal resilience of ecosystems
  - `sunmck/kruger_eia` — Analyzing Changes of Vegetation

###### Vegetation index change detection between two dates —— 1 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories that compare vegetation index values between two specific dates to identify changes, often focusing on specific areas like forests or impacted zones.
- **判定标准**：The repository's primary function is to detect differences in a vegetation index between two acquisitions, typically producing change maps or binary change rasters. The analysis is limited to two time points and may include masking or thresholding to highlight significant changes.
- **仓库**（1）：

  - `RaffiBienz/ndvi_analyst` — Analyse NDVI changes

###### General-purpose vegetation index exploration systems —— 1 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories that provide a system or platform for computing and studying multiple vegetation indices, often with a broader research or educational purpose.
- **判定标准**：The repository offers a framework or application for exploring various vegetation indices (e.g., NDVI, DVI, RMI) from satellite data. It is not limited to a single index or a specific analysis type; instead, it enables users to perform different analyses or extract multiple indices.
- **仓库**（1）：

  - `aosivt/satellite-system` — Vegetation Index extraction

###### Vegetation index phenology analysis —— 1 个仓库

- **分类维度**：Primary analytical approach for vegetation index studies
- **定义**：Repositories that use vegetation indices to study plant phenology, i.e., seasonal timing of vegetation events, often in relation to environmental factors.
- **判定标准**：The repository focuses on relating vegetation index time series to phenological patterns, such as green-up, senescence, or seasonal cycles. The analysis aims to understand how vegetation timing changes over time or in response to conditions.
- **仓库**（1）：

  - `kkelwood/nwt-landsat` — long-term patterns of plant phenology of alpine plant

##### Agricultural Land Use and Database Management —— 3 个仓库

- **分类维度**：By primary application focus within vegetation and agriculture
- **定义**：Repositories that involve spatial databases, SQL queries, or workflows for managing and analyzing agricultural land use and vegetation cover data.
- **判定标准**：The repository's main purpose is to design, implement, or use spatial databases, SQL queries, or automated workflows for storing, querying, and analyzing agricultural land use or vegetation cover information.
- **仓库**（3）：

  - `SAliHossaini/Spatial-database-and-SQL-query-statements-of-vegetation-land-cover` — vegetation land use change
  - `DimRS/RemoteSensing_automated_workflow_agriculture` — crop-related characteristics
  - `TriesteM/CropGIS` — crop type extraction

##### Crop Yield Prediction and Estimation —— 2 个仓库

- **分类维度**：By primary application focus within vegetation and agriculture
- **定义**：Repositories that focus on predicting or estimating crop yield using satellite data, often combined with other data sources like weather or soil parameters.
- **判定标准**：The repository's main objective is to predict crop yield or production, typically using machine learning or statistical models that integrate satellite-derived vegetation indices with other environmental data.
- **仓库**（2）：

  - `DLR-MF-DAS/hyperview_eagleeyes` — Soil paramter estimation
  - `abhiwagh95/Crop-yield-prediction-using-weather-data-and-NDVI-time-series` — predict the crop yield production

##### Invasive Species Detection and Forest Health Assessment —— 3 个仓库

- **分类维度**：By primary application focus within vegetation and agriculture
- **定义**：Repositories that detect invasive plant species or assess forest health, including tree detection and defoliation classification, using satellite imagery.
- **判定标准**：The repository focuses on identifying invasive species, detecting trees, or classifying forest health (e.g., healthy vs. defoliated) using remote sensing data.
- **仓库**（3）：

  - `IbrahimEEE/Tree-Detection-from-Satellite-Images-via-Merged-CNN-Models` — Tree Detection
  - `o-b-p/bracken-bashers` — detect invasive species
  - `jorag/deadwood` — classification of forest structure (healthy vs. defoliated trees)

##### Data Access and API Tools for Agricultural Applications —— 1 个仓库

- **分类维度**：By primary application focus within vegetation and agriculture
- **定义**：Repositories that provide tools, collections, or interfaces for accessing agricultural data or APIs, rather than performing direct analysis.
- **判定标准**：The repository's main purpose is to facilitate access to agricultural data through APIs, Postman collections, or similar tools, rather than implementing analysis algorithms.
- **仓库**（1）：

  - `Leaf-Agriculture/Leaf-API-Postman-Collection` — get started with Leaf and explore our API.

#### **Water Resources** —— 10 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that monitor water bodies, water quality, water levels, floods, inundation, or hydrological parameters using satellite data.
- **判定标准**：The repository's main focus is on surface water extent, water quality parameters (e.g., turbidity, chlorophyll, pH), water level changes, flood detection, or hydrological modeling.
- **下级**：5 个

##### Flood and inundation monitoring —— 3 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that detect, map, or analyze flood events and inundation extents using satellite imagery.
- **判定标准**：The repository focuses on identifying flooded areas, predicting inundation, or processing flood-related imagery (e.g., cloud removal for flood scenes).
- **仓库**（3）：

  - `hoangtv1899/Flood_innudation` — remove cloud from flood satellite images
  - `kohlivrinda/Flood-detection` — flood detection
  - `vibes0408/SIH-Project` — river inundation prediction

##### Water quality assessment —— 2 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that derive water quality parameters (e.g., turbidity, chlorophyll, pH, dissolved oxygen) from satellite data.
- **判定标准**：The repository computes or monitors water quality indicators for lakes, rivers, or reservoirs using remote sensing.
- **仓库**（2）：

  - `wallacegferreira/omdena_bhopal_satellite` — Monitoring the Water Quality in Bhopal Region using Satellite Imagery and GIS Techniques
  - `IEEE-GRSS-GTSD-Hackathon/9-GeoRaZu` — Spatial-temporal analysis of surface water quality parameters using satellite imagery.

##### Water level and extent estimation —— 3 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that estimate water levels, surface water extent, or reservoir storage changes from satellite imagery.
- **判定标准**：The repository tracks changes in water area or level over time for a water body, often using segmentation or index-based methods.
- **仓库**（3）：

  - `fescobar96/Tracking-Water-Levels-in-Satellite-Images` — tracking changes in water levels based on a U-Net model
  - `earth-genome/water-service` — The objective of this repository is to provision global data on surface water from Landsat 7 satellite imager…
  - `Akselivv/Reservoir-levels-from-satellite-imagery` — Detecting the amount of water in reservoirs from satellite imagery

##### Wave and coastal dynamics —— 1 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that analyze wave conditions or coastal processes using satellite altimetry or other remote sensing data.
- **判定标准**：The repository focuses on significant wave height, wave energy, or coastal wave climate derived from satellite radar altimeters.
- **仓库**（1）：

  - `pyReef-model/RADWave` — Wave analysis from satellite altimeter data

##### Hydrological model calibration —— 1 个仓库

- **分类维度**：Hydrological application type
- **定义**：Repositories that use satellite-derived data to calibrate or improve hydrological models.
- **判定标准**：The repository provides tools or workflows for parameter calibration of models like SWAT using satellite observations (e.g., evapotranspiration).
- **仓库**（1）：

  - `WillemVervoort/SatelliteCalibration` — Calibration of hydrological models using satellite data

#### **Air Quality and Atmospheric Composition** —— 10 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that monitor air pollutants (e.g., NO2, methane, CO, ozone, particulate matter), greenhouse gases, or atmospheric composition using satellite data.
- **判定标准**：The repository's main focus is on retrieving, analyzing, or mapping atmospheric constituents, including trace gases, aerosols, or pollutants.
- **下级**：8 个

##### Nitrogen Dioxide (NO2) Monitoring and Analysis —— 3 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories focused on measuring, retrieving, predicting, or analyzing nitrogen dioxide (NO2) concentrations from satellite data.
- **判定标准**：The repository's primary objective involves NO2 as the target pollutant. This includes direct retrieval from satellite instruments, translation of satellite data to ground-level values, prediction using machine learning, or integration with ground measurements.
- **仓库**（3）：

  - `annapav7/NO2-tropomi_prediction_analysis` — Air Pollutant Prediction
  - `Jakolien/DeltaNOx` — ranslating satellite-based pollution data to ground-level values. NO2 has been monitored by satellites
  - `neelblabla/satellite_data_for_sustainable_consulting` — checking NO2 emission values at production facilities using satellite data

##### Methane (CH4) Detection and Quantification —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories centered on detecting, quantifying, or analyzing methane plumes or concentrations using satellite imagery.
- **判定标准**：The repository's main goal is to identify methane emissions, often using computer vision or other detection algorithms on satellite data. May include quantification or risk assessment.
- **仓库**（1）：

  - `mat10599/QB_hackaton` — methane (CH4)  gas detection

##### Carbon Dioxide (CO2) Retrieval —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that focus on retrieving carbon dioxide (CO2) concentrations from satellite spectral measurements, often using advanced machine learning or inversion techniques.
- **判定标准**：The repository's primary purpose is to estimate CO2 levels from satellite spectra, typically employing methods like invertible neural networks or radiative transfer models.
- **仓库**（1）：

  - `kleinicke/cINN_on_OCO2` — Conditional invertible neural networks in the freia framework were used to dertermine the CO2 concentration u…

##### Multi-Pollutant Data Pipelines and Dashboards —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that build data pipelines, dashboards, or integrated platforms for exploring multiple air pollutants simultaneously.
- **判定标准**：The repository handles more than one pollutant (e.g., methane, CO, ozone, NO2) and provides tools for data collection, processing, visualization, or user interaction. Often includes web dashboards or cloud storage.
- **仓库**（1）：

  - `braden-taack/Metis_Engineering_Project` — Created a data pipeline to organize satellite-based air quality data into an easy to use streamlit dashboard.

##### Atmospheric Constituent Modeling and Climatology —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that model atmospheric constituents other than NO2, CH4, or CO2, such as dimethyl sulfide (DMS), or produce climatological datasets.
- **判定标准**：The repository focuses on modeling or generating climatologies for specific atmospheric species (e.g., DMS) or general atmospheric composition, often involving radiative transfer or statistical analysis.
- **仓库**（1）：

  - `bjmcnabb/DMS_Climatology` — Modelling of DMS concentrations

##### Greenhouse Gas Retrieval from Spectrometer Data —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that retrieve greenhouse gas mixing ratios or concentrations from satellite spectrometer raw data using radiative transfer codes.
- **判定标准**：The repository processes spectrometer count data to derive atmospheric gas mixing ratios, typically for greenhouse gases, using line-by-line radiative transfer models. May involve batch processing and error analysis.
- **仓库**（1）：

  - `lmartinp/Spectrometer-GenSpect` — a green house gas monitoring satellite equipped with an Argus-2000 spectrometer and an RGB camera

##### Air Quality Impact Studies and Multivariate Analysis —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that investigate relationships between air quality and other factors (e.g., green areas, urbanization) using multivariate statistical methods and satellite data.
- **判定标准**：The repository combines air quality measurements with other datasets (e.g., vegetation indices) and applies statistical models (mixed-effects, regression) to study impacts or correlations. Often includes multiple pollutants.
- **仓库**（1）：

  - `Mariolandaf/Multivariate-Study-Impact-of-Green-Areas-on-Air-Quality-in-Monterrey` — urban vegetation

##### Emission Source Tracking and Atmospheric Transport —— 1 个仓库

- **分类维度**：Atmospheric constituent focus and analysis type
- **定义**：Repositories that track emission sources (e.g., ships) and model their atmospheric transport to link emissions with satellite observations.
- **判定标准**：The repository integrates emission location data, atmospheric transport models (e.g., HYSPLIT), and satellite data to connect sources to observed features. May involve trajectory advection and collocation.
- **仓库**（1）：

  - `ManshaP/invisible_tracks` — track ship trajectories

#### **Fire Detection and Monitoring** —— 9 个仓库

- **分类维度**：Primary technical approach for fire detection and monitoring
- **定义**：Repositories that detect, monitor, or analyze wildfires, fire scars, or fire risk using satellite data.
- **判定标准**：The repository's main focus is on active fire detection, burned area mapping, fire risk assessment, or fire-related vegetation changes.
- **下级**：4 个

##### Deep Learning Based Detection and Segmentation —— 4 个仓库

- **分类维度**：Primary technical approach for fire detection and monitoring
- **定义**：Repositories that apply deep neural networks to automatically detect fires, smoke, or burned areas from satellite or aerial imagery.
- **判定标准**：Uses convolutional neural networks (e.g., U-Net, EfficientNet, ResNet, DeepLabV3) for classification, segmentation, or object detection tasks on imagery. Typically involves training models on labeled datasets.
- **仓库**（4）：

  - `chinglamchoi/sunflower_team` — chinglamchoi/sunflower_team
  - `boroju/aidl-upc-winter2024-satellite-imagery` — Wildfire Prediction Using Satellite Images
  - `fire2a/FireScars` — automatic recognition of fire scars in LANDSAT satellite imagery using the U-Net model
  - `czaloumi/fire-risk-analysis` — Fire Risk Analysis

##### Geospatial Data Visualization and Mapping —— 2 个仓库

- **分类维度**：Primary technical approach for fire detection and monitoring
- **定义**：Repositories that focus on visualizing fire-related satellite data on maps or as animations to communicate spatial and temporal patterns.
- **判定标准**：Primary output is a visual representation (e.g., interactive heatmap, animated GIF) using satellite fire products. Emphasis is on data fetching, processing for display, and user interaction rather than predictive modeling.
- **仓库**（2）：

  - `benbarsdell/burned-area-viz` — Visualization of burned area satellite data
  - `JoramMillenaar/CaliFire-GeoScope` — Generate a heat map of satellite data on recent forest fires in California

##### Integrated Systems and Notification Platforms —— 2 个仓库

- **分类维度**：Primary technical approach for fire detection and monitoring
- **定义**：Repositories that build end-to-end systems combining multiple data sources (satellite, weather, crowdsourcing) to predict, monitor, and alert users about wildfires.
- **判定标准**：Includes backend/frontend components for real-time data integration, user interaction, and alerting (e.g., SMS notifications, evacuation routes). Often involves server-side processing and multiple APIs.
- **仓库**（2）：

  - `agoncecelia/FireFightingEagleBackend` — wildfire prediction and monitoring
  - `KellyP5/Bushfire-Notifier` — satellite wildfire detection based on wavelength technology

##### Data Analysis and Algorithm Exploration —— 1 个仓库

- **分类维度**：Primary technical approach for fire detection and monitoring
- **定义**：Repositories that primarily explore satellite data and algorithms for wildfire analysis, often in notebook form, without a complete application or trained model deployment.
- **判定标准**：Focus on data processing, feature engineering, or experimentation with algorithms (e.g., signal processing, simple classifiers) for understanding fire patterns or risk. May include notebooks and scripts for analysis.
- **仓库**（1）：

  - `muchemicarol/satellite-image-data` — wildfire analysis which is capable of handling changing urban dynamics and climate

#### **Weather and Climate** —— 9 个仓库

- **分类维度**：Weather and climate analysis method
- **定义**：Repositories that focus on weather forecasting, precipitation, climate patterns, or atmospheric dynamics using satellite data.
- **判定标准**：The repository's main focus is on short-term weather prediction, rainfall estimation, climate model analysis, or meteorological parameter retrieval.
- **下级**：4 个

##### Satellite simulator integration and evaluation —— 2 个仓库

- **分类维度**：Weather and climate analysis method
- **定义**：Tools that integrate or use satellite simulators (e.g., COSP) to emulate satellite observations from model output for evaluating climate or weather models.
- **判定标准**：Repository implements or analyzes satellite simulator output, often for model-observation comparison.
- **仓库**（2）：

  - `genna-clow/cesm_cosp_chlor` — Calculate climatologies patterns
  - `bethanwhite/wrf-cosp` — Atmospheric observations

##### Machine learning-based forecasting —— 4 个仓库

- **分类维度**：Weather and climate analysis method
- **定义**：Projects that apply machine learning or deep learning techniques to predict weather variables (e.g., precipitation, temperature) using satellite and other data.
- **判定标准**：Repository uses neural networks or other ML models for weather prediction or nowcasting.
- **仓库**（4）：

  - `vishalvrv9/multi-modal-weather-forecasting` — precipitation prediction
  - `roshantariq/Nowcasting-Convective-Rainfall-in-West-Africa-using-ConvLSTM` — predict convective rainfall events
  - `philippmwirth/Predicting-Rain-from-Satellite-Images` — Predicting Rain from Satellite Images
  - `jacobbieker/goes-gpm-weather-forecasting` — precipication data to forecast

##### Precipitation data blending and statistical analysis —— 2 个仓库

- **分类维度**：Weather and climate analysis method
- **定义**：Tools that combine satellite precipitation estimates with ground observations or perform statistical analysis of rainfall data.
- **判定标准**：Repository focuses on merging, interpolating, or statistically analyzing precipitation datasets.
- **仓库**（2）：

  - `gitter-badger/TRMM_blend` — precipitation retreivals
  - `frydolin/r-sat-rain` — Precipitation Estimates for Kapuas river

##### Application development for weather alerts —— 1 个仓库

- **分类维度**：Weather and climate analysis method
- **定义**：Software applications designed for end-user weather alerts or forecasting, often with a frontend component.
- **判定标准**：Repository is an application (e.g., mobile app) intended for operational use or user interaction.
- **仓库**（1）：

  - `TheBenedict09/NimbusCast` — precise forecasts for cloudburst events using satellite, radar, and sensor data to prevent catastrophic flood…

#### **Land Cover and Land Use** —— 6 个仓库

- **分类维度**：Specific land cover/land use application focus
- **定义**：Repositories that classify, map, or monitor land cover types (e.g., urban, forest, water, agriculture) or land use changes using satellite data.
- **判定标准**：The repository's main focus is on land cover classification, land use change detection, urban expansion, or general land surface characterization.
- **下级**：3 个

##### Urban land cover and growth mapping —— 1 个仓库

- **分类维度**：Specific land cover/land use application focus
- **定义**：Repositories focused on mapping urban areas, built-up land, and urban expansion using satellite imagery.
- **判定标准**：The repository's primary objective is to classify, map, or predict urban land cover or urban growth. It may use indices like NDBI, classification algorithms, or change detection to distinguish urban from non-urban land.
- **仓库**（1）：

  - `Rehaaaan/Remote-sensing-and-GIS-for-Urban-Area-Extension` — predict urban area growth

##### Land surface temperature estimation —— 1 个仓库

- **分类维度**：Specific land cover/land use application focus
- **定义**：Repositories that estimate land surface temperature from thermal satellite bands.
- **判定标准**：The core purpose is to derive temperature values from thermal infrared data (e.g., Landsat thermal bands) and may involve processing workflows, visualization, or analysis of temperature distributions.
- **仓库**（1）：

  - `Aman95495/Thermal_Temperature_Estimation_in_GEE` — thermal temperature estimation of land surface

##### Forest cover and deforestation monitoring —— 4 个仓库

- **分类维度**：Specific land cover/land use application focus
- **定义**：Repositories dedicated to detecting forest cover, forest loss, or deforestation using satellite imagery.
- **判定标准**：The repository's main goal is to identify forested areas, detect changes in forest cover, or classify deforestation events. It may target specific tree types (e.g., oil palm), use vegetation indices like NDVI, or apply deep learning for classification.
- **仓库**（4）：

  - `chiragsamal/Understanding-Forest-from-Space` — Deforestation Detection
  - `agustinapesce/deforestation_project_DLSS` — deforestation detection
  - `s17465ravindu/Detect_deforestation_using_satellite_images` — detect deforestation.
  - `axellre/deforestation` — detecting deforestation on satellite images

#### Cryosphere and Polar Science —— 1 个仓库

- **分类维度**：Environmental monitoring application domain
- **定义**：Repositories that monitor ice, snow, or polar regions using satellite data.
- **判定标准**：The repository's main focus is on sea ice, ice sheets, snow cover, or polar environmental parameters.
- **仓库**（1）：

  - `Elierb/Bayesian-trans-dimensional-inversion-from-satellite-altimeters-for-Arctic-ice-and-snow-retrievals` — Cryosphere Monitoring

#### Wildlife and Ecology —— 2 个仓库

- **分类维度**：Environmental monitoring application domain
- **定义**：Repositories that use satellite data for animal tracking, habitat monitoring, or ecological studies.
- **判定标准**：The repository's main focus is on wildlife telemetry, species distribution modeling, or ecological applications of remote sensing.
- **仓库**（2）：

  - `agaos1/R_for_sea_turtle_spatial_analysis` — processing sea turtle satellite telemetry position data
  - `modhd/macroecology_DeepLearning-treemodels` — predict tree species distribution

#### Disaster Response and Risk Assessment —— 3 个仓库

- **分类维度**：Environmental monitoring application domain
- **定义**：Repositories that monitor or assess natural disasters (other than floods and fires, which have dedicated categories) or provide decision support for disaster management.
- **判定标准**：The repository's main focus is on disaster risk monitoring, early warning systems, or post-disaster assessment using satellite data.
- **仓库**（3）：

  - `vaishalis27/Disaster-Risk-Monitoring-Using-Satellite-Imagery` — Disaster Risk Monitoring Using Satellite Imagery, to build and deploy a flood detection segmentation model
  - `PatrickESA/StormSurgeCastNet` — global storm surge forecasting
  - `yash3972/Warning_System` — Visualization of results

#### General Environmental Indicators and Tools —— 4 个仓库

- **分类维度**：Environmental monitoring application domain
- **定义**：Repositories that provide tools, workflows, or multi-purpose environmental monitoring capabilities not specific to a single phenomenon.
- **判定标准**：The repository's main focus is on general environmental data access, processing, visualization, or multi-parameter monitoring.
- **仓库**（4）：

  - `kamanberr/Ocean-Data-Download` — download oceanographic data (Observation data or Numerical Model outputs)
  - `diegormsouza/automet` — visualization of satellite imagery and products
  - `3bdillahiomar/drought_monitoring` — drought monitoring by integrating in-situ and satellite data
  - `MattCallahan-NOAA/ESR-ESP` — satellite derived environmental indicator extraction

### **Satellite Data Infrastructure and Management** —— 36 个仓库

- **分类维度**：Primary function in satellite data lifecycle
- **定义**：Tools and systems for storing, distributing, and managing satellite data.
- **判定标准**：Includes data pipelines, databases, APIs, and server-side components for satellite data.
- **下级**：7 个

#### **Data Acquisition and Download** —— 7 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Tools and scripts for retrieving satellite data from various sources.
- **判定标准**：Repository primarily focuses on downloading, fetching, or scraping satellite data from APIs, archives, or web sources.
- **下级**：5 个

##### Direct API and archive access —— 3 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Tools that retrieve satellite data directly from official or public data providers via their APIs, web services, or cloud archives, often with additional processing like spatial/temporal subsetting.
- **判定标准**：Repository provides functionality to query and download data from known satellite data providers (e.g., NOAA, NASA, Copernicus, AWS) using provider-specific APIs or protocols; may include features like area-of-interest clipping, variable selection, or format conversion.
- **仓库**（3）：

  - `SEE-GEO/pansat` — provide user-friendly download functionalities for different dataset formats and different data providers. Th…
  - `wvenialbo/GOES-DL` — provide a unified interface to simplify the process of downloading satellite-related datasets (such as imager…
  - `HeQinWill/SentinelStream` — downloading Sentinel satellite imagery from the Copernicus Data Space Ecosystem API

##### Web scraping and HTML parsing —— 1 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Tools that extract satellite-related information from websites by automating browser interactions and parsing HTML content, rather than using official data APIs.
- **判定标准**：Repository uses web scraping techniques (e.g., Selenium, BeautifulSoup) to collect data from web pages; data may be satellite metadata, status, or links, not necessarily raw imagery.
- **仓库**（1）：

  - `emmanuel-londono/sat-beams-satellite-crawler` — design a selenium and bs4-based web crawler that fetches active-satellite information from sat-beams.

##### Geospatial processing and subsetting —— 1 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Tools that focus on fetching and processing remote imagery by performing windowed reads, clipping to an area of interest, and stacking bands, often working with STAC metadata and requiring GDAL.
- **判定标准**：Repository's primary function is to retrieve specific subsets of satellite imagery based on user-defined spatial boundaries, using geospatial libraries for warping and clipping; may rely on STAC catalogs.
- **仓库**（1）：

  - `sat-utils/sat-fetch` — image clipping

##### Decentralized and IPFS-based acquisition —— 1 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Tools that integrate satellite data acquisition with decentralized storage systems like IPFS, ensuring permanent and content-addressed access to imagery.
- **判定标准**：Repository fetches satellite data and uploads it to IPFS or similar decentralized networks, returning permanent links; may involve pipelines triggered by geospatial boundaries.
- **仓库**（1）：

  - `GainForest/estuary-bridge` — data acquisition

##### Undefined or minimal functionality —— 1 个仓库

- **分类维度**：Data access and retrieval method
- **定义**：Repositories with insufficient documentation to determine their data access method, or that appear to be placeholders or incomplete projects.
- **判定标准**：Repository description is extremely brief or absent, and the code (if any) does not clearly implement a specific data retrieval method; may have misleading language tags (e.g., CSS) indicating lack of substantive code.
- **仓库**（1）：

  - `SanjibanRoy/satellite_data_download` — downloading satellite dataset

#### **Data Management and Storage** —— 5 个仓库

- **分类维度**：System type in satellite data management
- **定义**：Systems for storing, organizing, and managing satellite data and metadata.
- **判定标准**：Repository provides database management, data persistence, or structured storage solutions for satellite-related records.
- **下级**：3 个

##### Frontend/Interface Systems —— 2 个仓库

- **分类维度**：System type in satellite data management
- **定义**：Systems that provide user interfaces for interacting with satellite data, often including authentication and role-based access.
- **判定标准**：Repository emphasizes graphical or web user interface for viewing, adding, updating, or deleting satellite data; may include login/signup functionality.
- **仓库**（2）：

  - `siddarth99/Satellite-Database-Management-System` — Data Storage System
  - `RAJATPRAKASH123/CosMos` — satellite Database Management

##### Data Acquisition/Ingestion Systems —— 2 个仓库

- **分类维度**：System type in satellite data management
- **定义**：Systems that collect or ingest satellite data from external sources, such as APIs or files, and often store it in databases.
- **判定标准**：Repository's primary function is to fetch or receive satellite data from external sources (e.g., APIs, CSV files) and persist it; may include scheduling or looping for continuous collection.
- **仓库**（2）：

  - `Rohit-Tambavekar/Satellite-Location-Tracker` — gives a trigger for determining the satellite geolocation
  - `thaspius/satellite-data` — data acquisition

##### Monitoring/Status Tracking Systems —— 1 个仓库

- **分类维度**：System type in satellite data management
- **定义**：Systems that monitor satellite status or historical changes, often generating alerts or feeds based on data changes.
- **判定标准**：Repository focuses on tracking changes in satellite status over time, possibly using web scraping or periodic checks, and may produce notifications or feeds.
- **仓库**（1）：

  - `pwalck/positioning_satellites` — satellite geolocation monitoring

#### **Data Processing and Analysis** —— 12 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools for transforming, analyzing, or extracting information from satellite data.
- **判定标准**：Repository includes algorithms, pipelines, or utilities for processing satellite imagery or measurements into derived products.
- **下级**：7 个

##### Data Access and Extraction —— 1 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools focused on retrieving, reading, or extracting satellite data from various sources or formats.
- **判定标准**：Repository provides functionality to access, download, read, or extract satellite data, including APIs, readers, or specialized parsers.
- **仓库**（1）：

  - `ContinuumIO/earthio` — comprehensive image processing

##### Data Transformation and Preprocessing —— 3 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools that convert, clean, or preprocess satellite data into a more usable form, including format conversion, gridding, resampling, or applying corrections.
- **判定标准**：Repository performs operations that alter the data representation or structure to prepare it for analysis, such as format conversion, gridding, subsetting, or applying calibration.
- **仓库**（3）：

  - `RubenImhoff/Radar-to-Catchment` — river precipitation analysis
  - `pyroscopegridding/pyroscopegridding.github.io` — Data fusion package for transforming L2 satellite to L3 spatial-temporal gridded data
  - `tobyweed/satellite_data` — satellite reconnaissance data Analysis

##### Data Analysis and Computation —— 2 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools that perform analytical computations on satellite data, such as statistical analysis, index calculation, or model-based processing.
- **判定标准**：Repository includes algorithms or functions that derive new information from satellite data, such as computing indices, statistics, or applying models.
- **仓库**（2）：

  - `haighr/pbs-satellite` — Spatio-temporal analysis of satellite data
  - `simonpf/speed` — precipitation estimation

##### Data Packaging and Distribution —— 1 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools that package, containerize, or provide deployment mechanisms for satellite data processing software.
- **判定标准**：Repository primarily focuses on creating reproducible environments, containers, or deployment configurations for satellite data processing tools.
- **仓库**（1）：

  - `fmidev/weather-satellites-nwp-saf-aapp` — containerization processing for collected raw satellite data

##### Pipeline Orchestration and Automation —— 2 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools that manage, schedule, or automate multi-step satellite data processing workflows.
- **判定标准**：Repository includes workflow management, scheduling, or automation components that coordinate multiple processing steps.
- **仓库**（2）：

  - `annanyavedala/Satellite-image-processing-Data-pipeline` — a comprehensive image analysis pipeline
  - `nhatrinh-269/Automated_ETL_pipeline` — ETL pipline

##### Metadata and Filename Handling —— 2 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Tools that parse, construct, or manage metadata or filenames associated with satellite data.
- **判定标准**：Repository focuses on handling satellite data metadata or filename conventions, including parsing, validation, or generation.
- **仓库**（2）：

  - `pbrotoisworo/py-beam-dimap` — satellite file Data parse
  - `MatMatt/filenaming` — data preprocessing

##### General Geoprocessing Utilities —— 1 个仓库

- **分类维度**：Primary function in satellite data processing workflow
- **定义**：Libraries or suites providing a broad range of geoprocessing functions for Earth science applications, not specialized to a single task.
- **判定标准**：Repository offers a collection of diverse geoprocessing routines, often covering multiple tasks like downloading, preprocessing, and analysis.
- **仓库**（1）：

  - `nasa-nccs-hpda/ilab-geoproc` — downloading satellite-related datasets from different satellite constellations

#### Data Distribution and Serving —— 4 个仓库

- **分类维度**：Primary function in satellite data lifecycle
- **定义**：Platforms and services for making satellite data accessible to users.
- **判定标准**：Repository focuses on serving data through APIs, tile servers, or web interfaces.
- **仓库**（4）：

  - `mapbox/sentinel-tiler` — base64 encoded image PNG or JPEG (string)
  - `fredliporace/cbers-on-aws` — This repository documents and provides supporting data and tools for the China-Brazil Earth Resources Satelli…
  - `ErikJP/satellite-api` — telemetry data from satellites
  - `ztubb/sat_telem_project` — Signal Processing

#### Data Cataloging and Discovery —— 4 个仓库

- **分类维度**：Primary function in satellite data lifecycle
- **定义**：Resources for indexing, listing, or curating satellite datasets and metadata.
- **判定标准**：Repository provides catalogs, lists, or search tools to help users find relevant satellite data.
- **仓库**（4）：

  - `chrieke/awesome-satellite-imagery-datasets` — Satellite Imagery Dataset
  - `satellite-image-deep-learning/datasets` — Observation Data
  - `Iconem/search-satellite-imagery` — satellite Imagery Archive on aggregators
  - `Seyed-Ali-Ahmadi/Awesome_Satellite_Benchmark_Datasets` — Comprehensive Satellite Imagery Dataset

#### Data Visualization and Exploration —— 3 个仓库

- **分类维度**：Primary function in satellite data lifecycle
- **定义**：Tools for visualizing or interactively exploring satellite data.
- **判定标准**：Repository primarily offers visualization interfaces, mapping tools, or exploratory notebooks.
- **仓库**（3）：

  - `NASA-AMMOS/MGViz` — showing geographic information GNSS via a 2D slippy map and a 3D globe with tiled height data
  - `Shashank761/Geospatial-Data-Science` — obtains the dataset from different open-source remote sensing satellites for geospatial analysis
  - `irr-github/sat-data` — assess the relative merits of the pystac/AWS and new copernicus data hub/sentinelhub api.

#### Datasets and Benchmarks —— 1 个仓库

- **分类维度**：Primary function in satellite data lifecycle
- **定义**：Repositories that primarily provide datasets or benchmarks for satellite-related research, including raw or processed data collections.
- **判定标准**：Repository consists mainly of data files, with minimal or no processing tools, intended for use as input to analyses or machine learning models.
- **仓库**（1）：

  - `kun9717/STIN-data-set` — This repository is a data set of flow-based network security data extracted from satellite networks and terre…

### **Educational and Research Projects** —— 41 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Projects primarily for learning, teaching, or academic research in satellite-related fields.
- **判定标准**：Includes coursework, theses, tutorials, and studies that may not be production-ready.
- **下级**：10 个

#### Thesis/dissertation research —— 4 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories containing code, data, or documentation produced as part of a bachelor's, master's, or doctoral thesis or dissertation.
- **判定标准**：Repository explicitly identifies itself as thesis/dissertation work, or is clearly a formal academic research project leading to a degree.
- **仓库**（4）：

  - `ConstanceDeer/Bachelor` — Analyzing Iceberg Movement and Wave Generation
  - `mar-koz22/Park-NET-identifying-Urban-parks-using-multi-source-spatial-data-and-Geo-AI` — identify urban greenspace from Satellite images
  - `dentistporkchop/GY7720_dissertation` — scene classification via burn feature
  - `apekshaBudhkar/satellite-pose-estimation-pytorch` — pose estimation via image regression

#### **Course assignments and projects** —— 8 个仓库

- **分类维度**：By technical domain or application area
- **定义**：Repositories created as part of a university course, including homework, final projects, or capstone projects.
- **判定标准**：Repository mentions a course code/name, is described as an assignment or final project, or is clearly tied to a specific academic course.
- **下级**：4 个

##### Satellite Control and Simulation —— 2 个仓库

- **分类维度**：By technical domain or application area
- **定义**：Projects focused on modeling, simulating, or controlling satellite attitude, orbit, or dynamics.
- **判定标准**：Repository involves spacecraft dynamics, attitude control, orbital mechanics, or related simulation/control algorithms.
- **仓库**（2）：

  - `SungwooPark/QEA2-Attitude-Control` — Satellite Attitude Control
  - `Altaffer/ECE163_FinalProject_OrbitingSatellite` — closed-loop controller, calculates errors based on quaternion feedback

##### Data Science and Machine Learning —— 3 个仓库

- **分类维度**：By technical domain or application area
- **定义**：Projects applying data science, machine learning, or statistical analysis to space-related or other datasets.
- **判定标准**：Repository uses data analysis, predictive modeling, or machine learning techniques; often implemented in Jupyter notebooks or Python.
- **仓库**（3）：

  - `clementjue/Capstone-SpaceX_jue` — predict landing outcomes
  - `itsDaiton/eurosat-image-classification` — image classification convolutional neural networks (CNNs)
  - `Dhruvvvx17/Capstone-Project` — Crop Detection

##### Software Development and Data Structures —— 1 个仓库

- **分类维度**：By technical domain or application area
- **定义**：Projects focused on implementing software applications, algorithms, or data structures, often with a user interface.
- **判定标准**：Repository emphasizes programming constructs, application development, or algorithm implementation, possibly with a GUI or specific data structures.
- **仓库**（1）：

  - `kkurniadi/ComplexDataStructures-ProjectOne` — telemetry data from satellites

##### Web Development and Visualization —— 2 个仓库

- **分类维度**：By technical domain or application area
- **定义**：Projects that build web-based interfaces to display or interact with satellite or space-related data.
- **判定标准**：Repository uses web technologies (HTML, CSS, JavaScript) to create a user-facing application for data visualization or interaction.
- **仓库**（2）：

  - `Cyril1743/GPS-Satellite` — Visualization of results
  - `zac717/Phase_1_idependent_project` — show satellite trajectory

#### **Workshop and tutorial materials** —— 7 个仓库

- **分类维度**：Primary technical focus or domain of the tutorial content
- **定义**：Repositories containing educational materials such as slides, notebooks, or code for workshops, tutorials, or short courses.
- **判定标准**：Repository is explicitly designed to teach a concept or tool, often with step-by-step instructions and examples.
- **下级**：3 个

##### **Remote sensing and geospatial analysis** —— 5 个仓库

- **分类维度**：Primary technical focus of the tutorial content
- **定义**：Tutorials focused on processing, analyzing, and visualizing satellite or aerial imagery for Earth observation, including techniques like image classification, time series analysis, and cloud-based processing.
- **判定标准**：Repository content primarily teaches methods for working with remote sensing data, such as satellite imagery, rasters, or geospatial datasets, using tools like R, Python, or cloud platforms.
- **下级**：4 个

###### Cloud-based processing and data cubes —— 1 个仓库

- **分类维度**：Primary technical focus of the tutorial content
- **定义**：Tutorials that focus on processing satellite imagery using cloud platforms and on-demand data cubes, often leveraging STAC, COGs, and specialized packages like gdalcubes.
- **判定标准**：The tutorial's primary emphasis is on cloud-native geospatial processing, data cube construction, and time series analysis in cloud environments.
- **仓库**（1）：

  - `appelmar/CONAE_2022` — access and process satellite image

###### Python ecosystem for satellite imagery —— 1 个仓库

- **分类维度**：Primary technical focus of the tutorial content
- **定义**：Tutorials that introduce the general Python ecosystem for satellite data analysis, covering tools like GDAL, rasterio, OpenCV, and NumPy for local processing and basic visualization.
- **判定标准**：The tutorial covers a broad range of Python tools for satellite imagery, including local processing and visualization, without specializing in deep learning or cloud-native data cubes.
- **仓库**（1）：

  - `nneupane1/Satellite_data_python_remote_sensing` — Analyzing Open Satellite Imagery Using the Python Ecosystem

###### Hybrid local and cloud raster processing —— 2 个仓库

- **分类维度**：Primary technical focus of the tutorial content
- **定义**：Tutorials that combine local raster processing using libraries like rasterio with cloud-based processing using Google Earth Engine.
- **判定标准**：The tutorial explicitly covers both local file-based raster operations and cloud-based analysis with Google Earth Engine, providing a dual approach.
- **仓库**（2）：

  - `bwsi-hadr/05-Rasters-and-satellite-imagery` — comprehensive image processing
  - `bwsi-hadr-2024/05-Rasters-and-satellite-imagery` — comprehensive image processing

###### Deep learning for land use/land cover classification —— 1 个仓库

- **分类维度**：Primary technical focus of the tutorial content
- **定义**：Tutorials that focus on applying deep learning algorithms to classify land use and land cover from satellite imagery.
- **判定标准**：The tutorial's primary focus is on deep learning techniques for LULC classification, often using Jupyter notebooks and possibly linked to video content.
- **仓库**（1）：

  - `BEEILAB/LULC-Classification-Using-Deep-learning` — land use land cover classification

##### Environmental monitoring with satellite data —— 1 个仓库

- **分类维度**：Primary technical focus or domain of the tutorial content
- **定义**：Tutorials that apply satellite data specifically to environmental monitoring, often in an academic course context, covering topics like real-time observation of Earth systems, climate, or ecology.
- **判定标准**：Repository content is designed for a course or program focused on environmental science, using satellite data as a tool for monitoring environmental parameters, and may include NASA mission data or similar.
- **仓库**（1）：

  - `JeremyDForsythe/icecream-tutorials` — comprehensive image processing

##### Medical imaging analysis —— 1 个仓库

- **分类维度**：Primary technical focus or domain of the tutorial content
- **定义**：Tutorials that teach machine learning or image processing techniques for medical imaging, such as MRI or CT analysis, often in a workshop setting.
- **判定标准**：Repository content focuses on medical image datasets and tasks like segmentation or classification, using deep learning frameworks, and is intended for learners in medical AI or related fields.
- **仓库**（1）：

  - `laurencejackson/NeuralNets_MRAI` — This repository contains TensorFlow implementations of neural networks developed for the Magnetic Resonance A…

#### **Learning experiments and personal exploration** —— 6 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories where the primary purpose is self-learning or exploration of a technology or technique, often by an individual.
- **判定标准**：Repository is described as a learning exercise, exploration, or personal project, without formal academic or course context.
- **下级**：5 个

##### Generative Models and Image Transformation —— 1 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories focused on studying or implementing generative models, such as GANs, for image transformation tasks.
- **判定标准**：The repository's primary purpose is to explore generative adversarial networks or similar generative techniques, often involving image-to-image translation or synthesis. The work is learning-oriented and may use satellite imagery as a test case.
- **仓库**（1）：

  - `astrogeek2506/study_on_GAN` — image transformation

##### Image Classification with Deep Learning —— 2 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories that apply convolutional neural networks or transfer learning to classify satellite or related imagery, often as an initial exploration of deep learning frameworks.
- **判定标准**：The repository's core activity is building or experimenting with image classification models, typically CNNs, and may include transfer learning. The focus is on learning computer vision techniques and neural network libraries.
- **仓库**（2）：

  - `BradAJ/satclass` — image classification convolutional neural networks (CNNs)
  - `dstolbert/CNNs-for-classifying-satellite-images-of-crops` — Crop Type Classification

##### Semantic Segmentation —— 1 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories dedicated to studying or implementing semantic segmentation of satellite imagery using deep learning.
- **判定标准**：The repository's main goal is to perform pixel-level classification (semantic segmentation) on satellite images. It may reference established datasets or prior work and is often associated with a study or paper submission.
- **仓库**（1）：

  - `junha1125/Segmentation-for-satellite` — semantic segment based on deep learning

##### GPS Simulation and Positioning —— 1 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories that simulate GPS systems or compute receiver positions from satellite coordinates, focusing on navigation algorithms.
- **判定标准**：The repository involves simulating satellite and receiver behavior or implementing positioning algorithms like Newton's method. It is typically a small project for learning satellite navigation concepts.
- **仓库**（1）：

  - `nathanv221/basicGPS` — simple GPS that is fed coordinates of 4-6 satellites from the terminal, uses newton's method to estimate deri…

##### Hackathon and Exploratory Prototypes —— 1 个仓库

- **分类维度**：Specific technique or application focus within satellite image learning projects
- **定义**：Repositories created during hackathons or as quick exploratory prototypes, often with minimal documentation and a focus on demonstrating a concept with satellite imagery.
- **判定标准**：The repository is a product of a hackathon or similar event, with a simple goal such as displaying satellite images. It may lack detailed technical specifications and serves as a starting point for further development.
- **仓库**（1）：

  - `a-doering/satellite-makeathon` — show satellite image

#### Curated literature collections and bibliographies —— 2 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories that primarily aggregate references, papers, or links to other resources on a specific topic.
- **判定标准**：Repository consists mainly of bibliographic entries, links, or lists of papers, without substantial original code or analysis.
- **仓库**（2）：

  - `jwwthu/Satellite-Network-Simulators` — This repository is a curated literature collection of satellite network simulators, emulators, and testbeds r…
  - `jwwthu/SDN-Satellite` — paper collection of software-defined satellite networks

#### Replication and reproducibility packages —— 4 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories that provide code and data to reproduce results from a published paper or study.
- **判定标准**：Repository explicitly states its purpose as replication or reproducibility of published research.
- **仓库**（4）：

  - `apasto/PaBr19Accompanying` — This repository is the accompanying data set for a 2019 Geophysical Journal International paper applying GOCE…
  - `carlesmila/SEP-Mozambique` — Predicting household socioeconomic position
  - `darribas/region_satellite` — Urban Area detection
  - `emilylaiken/satellite-fairness-replication` — urban-rural disparities

#### Educational hardware/software kits and simulations —— 3 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories that provide complete educational kits, simulations, or interactive tools designed for hands-on learning.
- **判定标准**：Repository includes hardware designs, software, documentation, and aims to teach through building or simulating a system.
- **仓库**（3）：

  - `chompskigg/iSpace` — Satellite Information Visualization
  - `mirai-innovation/JCansat` — integrates various components such as PCB boards, sensors, communication modules, and data storage to CanSat
  - `virtual-labs/Virtual-Satellite-Image-Processing-and-Analysis-Laboratory` — comprehensive image processing

#### **Data analysis and visualization projects** —— 5 个仓库

- **分类维度**：By analytical approach
- **定义**：Repositories focused on analyzing and visualizing datasets, often for research or educational purposes, but not necessarily tied to a formal academic program.
- **判定标准**：Repository presents an analysis workflow, typically in notebooks, with visualizations and insights derived from data.
- **下级**：3 个

##### Statistical modeling —— 2 个仓库

- **分类维度**：By analytical approach
- **定义**：Projects that apply statistical models to satellite data for inference or risk assessment.
- **判定标准**：Repository uses statistical techniques (e.g., Bayesian mixture models, econometric models) to analyze satellite-related datasets and derive insights or predictions.
- **仓库**（2）：

  - `iullah1980/Bayesian-mixture-models` — Application of Bayesian mixture models to satellite images and estimating the risk of fire-ant incursion
  - `hollydinkel/space_econometrics` — Satellite Economic Analysis

##### Deep learning —— 1 个仓库

- **分类维度**：By analytical approach
- **定义**：Projects that employ deep learning models, often with domain adaptation, for satellite data processing tasks such as cloud retrieval.
- **判定标准**：Repository focuses on neural network-based approaches, including domain adaptation, for satellite imagery or data analysis.
- **仓库**（1）：

  - `big-data-lab-umbc/big-data-deep-learning-4-satellite-data` — comprehensive image processing

##### Descriptive visualization and analysis —— 2 个仓库

- **分类维度**：By analytical approach
- **定义**：Projects that primarily create visualizations and basic analyses to present satellite launch or mission data.
- **判定标准**：Repository's main output is visualizations or descriptive statistics of satellite datasets (e.g., launch records, mission outcomes) without advanced modeling.
- **仓库**（2）：

  - `Ajinkya70/isro-satellite-launched-till-2022` — This repository provides a dataset and visualizations covering satellites launched by ISRO, the Indian Space …
  - `JayShekhavat/ISRO-Satellite-Analysis-Project` — a comprehensive analysis process for different satellite-related data

#### Satellite communications exercises and calculations —— 1 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories containing exercises or scripts for satellite communications calculations, often for educational purposes.
- **判定标准**：Repository focuses on link budgets, system temperature, or other satellite communication engineering calculations.
- **仓库**（1）：

  - `IoannisKyriazis/Satellite-Communications-Exercises` — link budget calculation

#### Research software and tools —— 1 个仓库

- **分类维度**：By educational/research activity type
- **定义**：Repositories that provide software packages, libraries, or tools intended for use by researchers or practitioners in a specific domain, not necessarily tied to a single publication or educational context.
- **判定标准**：Repository is a reusable software package with documentation and installation instructions, often hosted on package repositories (e.g., CRAN, PyPI) or installable via standard tools.
- **仓库**（1）：

  - `SWotherspoon/SGAT` — determines animal tracking.

### **Space Weather and Astronomy** —— 12 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software related to space weather, solar activity, and astronomical observations from satellites.
- **判定标准**：Includes space weather data distribution, solar intensity calculations, and astrophysical simulations.
- **下级**：6 个

#### Data acquisition and access —— 2 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software for downloading, retrieving, or distributing space weather and astronomical data from specific sources or instruments.
- **判定标准**：Repository's main purpose is to fetch or provide access to data files, often from a specific satellite or network, with minimal processing beyond decompression or local storage.
- **仓库**（2）：

  - `craam/RSTNPy` — rovide a unified interface to simplify the process of downloading satellite-related datasets any of the RSTN …
  - `5tefan/dscovrportal` — distribute space weather data from the DSCOVR satellite.

#### **Data analysis and processing** —— 5 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Software for analyzing, interpreting, or statistically processing space weather and astronomical data, often including visualization or model fitting.
- **判定标准**：Repository focuses on transforming raw or pre-processed data into insights, such as light curve analysis, coincidence detection, or statistical comparisons. May include machine learning models for classification or prediction.
- **下级**：5 个

##### Cross-mission event correlation —— 1 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Repositories that search for and visualize coincidences between data from multiple missions or catalogs.
- **判定标准**：The repository's main functionality is to identify events that occur in two or more datasets and produce combined visualizations or analyses of these coincident events.
- **仓库**（1）：

  - `justgameartik/Data-cross-with-gcn` — Visualization of results

##### Machine learning classification —— 1 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Repositories that apply machine learning algorithms to classify astronomical objects or events based on their features.
- **判定标准**：The repository trains and evaluates machine learning models (e.g., neural networks) to assign discrete categories to data instances, with emphasis on classification accuracy and model performance.
- **仓库**（1）：

  - `jduffy93/Gaia_variable_star_classification` — variable star type classification

##### Data visualization and interpretation —— 1 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Repositories focused on reading, plotting, and visually interpreting observational data without advanced statistical modeling.
- **判定标准**：The repository primarily provides tools or notebooks for basic data handling, plotting light curves or other time series, and qualitative interpretation, with no complex statistical or machine learning analysis.
- **仓库**（1）：

  - `alexsavino/kepler-satellite-lc-data` — Kepler Light Curve Interpreting

##### Statistical analysis —— 1 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Repositories that perform rigorous statistical analyses (e.g., clustering, correlation, resampling) to characterize and compare datasets.
- **判定标准**：The repository applies classical or multivariate statistical methods to test hypotheses, estimate parameters, or explore data structure, often for research publication support.
- **仓库**（1）：

  - `sanya008/fermi-swift-comp` — Gamma-Ray Burst (GRB) Data Analysis

##### Predictive modeling —— 1 个仓库

- **分类维度**：Specific analytical approach or technique
- **定义**：Repositories that develop and evaluate predictive models (e.g., deep neural networks) to estimate physical quantities or forecast space weather phenomena.
- **判定标准**：The repository builds regression or forecasting models that output continuous or probabilistic predictions, with emphasis on error reduction, model tuning, and comparison with existing models.
- **仓库**（1）：

  - `shirsh10mall/Defense-Meteorological-Satellite-Program-DMSP---Particle-Precipitate-Flux-Prediction-Mesoscale-` — Space Weather & Ionospheric Particle Flux Estimation

#### Simulation and modeling —— 2 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software that computes physical quantities or ephemerides based on astronomical models, without necessarily involving real observational data.
- **判定标准**：Repository implements algorithms to calculate positions, intensities, or other physical parameters from theoretical models or orbital mechanics.
- **仓库**（2）：

  - `jdrag/astronomy` — uses ring position angle and distance from satellite to ground
  - `George5610/Solar_Intensity_on_Satellites` — satellite location analysis

#### Observation planning and scheduling —— 1 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software that helps plan or schedule astronomical observations, particularly for satellite tracking or telescope operations.
- **判定标准**：Repository generates plans, schedules, or instructions for telescopes or other instruments to observe specific targets, often involving orbital tracking.
- **仓库**（1）：

  - `pmonta/iTelescope-satellite-planner` — satellite tracking

#### Instrumentation and calibration —— 1 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software for measuring, testing, or calibrating astronomical instruments using satellite signals or other known sources.
- **判定标准**：Repository focuses on characterizing telescope beam patterns, antenna responses, or similar instrument properties through measurements or simulations.
- **仓库**（1）：

  - `amanchokshi/EMBERS` — the polarization response characteristics of radio telescope antenna beams can be accurately tested and deter…

#### Image detection and object identification —— 1 个仓库

- **分类维度**：Primary function or task performed by the software
- **定义**：Software that applies object detection or image classification to astronomical images, often to identify specific features like satellite trails or variable stars.
- **判定标准**：Repository uses computer vision or machine learning on image data to detect or classify objects, with a focus on automated detection rather than general analysis.
- **仓库**（1）：

  - `Pablo-GRC/AH-Satellite_Trails` — Object detection

### **Satellite Hardware and Embedded Systems** —— 22 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software for satellite hardware, embedded systems, and device drivers.
- **判定标准**：Includes firmware, microcontroller code, and drivers for satellite components.
- **下级**：8 个

#### **On-Board Computer and Core Avionics Software** —— 5 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Software that runs on the main processing unit of the satellite, managing overall operations, data handling, and often providing a real-time operating system or bare-metal environment.
- **判定标准**：Repository targets the satellite's central processor (e.g., CubeSat OBC, microcontroller running flight software) and includes OS images, RTOS-based firmware, or bare-metal control software. Examples include CubeSat OBC hardware/software, FreeRTOS-based CDH software, and rudimentary RTOS for satellite control.
- **下级**：5 个

##### Operating system image builders and provisioning tools —— 1 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Tools and utilities for creating, flashing, and managing full operating system images (e.g., Linux) for satellite on-board computers.
- **判定标准**：Repository's primary purpose is to build or provision OS images; includes image builders, flashers, or related scripts.
- **仓库**（1）：

  - `oresat/oresat-linux` — develops Linux system on CubeSat board

##### Real-time operating system (RTOS) based flight software —— 1 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Flight software built on a real-time operating system kernel (e.g., FreeRTOS), providing deterministic scheduling and task management.
- **判定标准**：Uses an RTOS as the core; includes task scheduling, inter-task communication, and integration with GNC algorithms and hardware interfaces.
- **仓库**（1）：

  - `AA-CubeSat-Team/soci_cdh_rtos` — embedding development

##### Bare-metal system software —— 1 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Software that runs directly on hardware without an operating system, often including custom schedulers, drivers, and low-level routines.
- **判定标准**：No OS or RTOS; implements its own boot code, exception handling, and possibly a rudimentary scheduler; targets bare-metal execution.
- **仓库**（1）：

  - `embeddednirvana/A-Rudimentary-RTOS-for-Satellite-Control` — integrated system software for the control of a small satellite

##### Hardware abstraction and API frameworks —— 1 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Libraries or SDKs that provide a programming interface to onboard hardware resources and peripherals, abstracting low-level details.
- **判定标准**：Provides an API layer (e.g., C++ classes) for accessing memory, sensors, actuators, and peripherals; may run on top of an OS or bare metal.
- **仓库**（1）：

  - `ARTSAT/MorikawaSDK` — mission programming environment

##### OBC hardware design files —— 1 个仓库

- **分类维度**：Operating environment / platform foundation
- **定义**：Hardware design files (schematics, PCB layouts, etc.) for the on-board computer module itself, often accompanied by documentation.
- **判定标准**：Repository contains primarily hardware design artifacts (e.g., KiCad files, Gerber) rather than software; may include firmware examples but focus is hardware.
- **仓库**（1）：

  - `BHDynamics/dynossat-edu-obc` — hardware files for the OBC (On-Board Computer), the module responsible for managing the satellite and process…

#### Payload Software —— 2 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software that operates the satellite's mission-specific payload instruments or experiments, such as sensors, cameras, or scientific data collection.
- **判定标准**：Repository focuses on the code running on payload hardware (e.g., Raspberry Pi payload, Arduino-based sensor payload) to collect, process, or store mission data. Examples include temperature control payload, data handling payload, and environmental data collection.
- **仓库**（2）：

  - `stanford-ssi/samwise-payload-software` — Payload software for the RPi 4B, payload can handle data
  - `emurray99/Ciabatta` — designs satellite temperature control system based on Arduino Nano Every, a small microcontroller development…

#### Communication Subsystem Software —— 4 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software that handles satellite communication, including radio transceivers, modulation/demodulation, and ground-station packet reception.
- **判定标准**：Repository implements or supports communication protocols (e.g., LoRa, XBee, DVB-S) for satellite links. Includes drivers for satellite TV cards, LoRa receivers, and Arduino-based wireless communication systems.
- **仓库**（4）：

  - `marakew/skystar2` — use DVB-S card to support the reception and analysis of satellite data flow.
  - `UPIMAN73/LCC-Arduino-Code` — signal processing to connect the client
  - `Mdanyalk22/LEO-Satellite-Receiver-LoRaEsp32` — use SX1278 modules to data packets
  - `CalibreXx/xbeedestroyer9000` — This is an Arduino-based wireless communication system that sends and receives data through the XBee module, …

#### Power Subsystem Software —— 2 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software that manages the satellite's electrical power system, including power generation, storage, and distribution.
- **判定标准**：Repository contains control software for power boards, power adapters, or power management hardware in satellites.
- **仓库**（2）：

  - `UMSATS/power-tsat6` — developed Power System board, which uses an STM32 microcontroller.
  - `spacelab-ufsc/edc-power-adapter` — EDC power adapter board

#### Tracking, Pointing, and Ground Support Hardware Software —— 3 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software for ground-based or onboard systems that track satellites, point antennas, or support satellite operations from the ground.
- **判定标准**：Repository includes satellite tracking algorithms, antenna rotator control, or ground station receiver utilities. Often uses SGP4/TLE, GPS, or motor control.
- **仓库**（3）：

  - `aume1/SatelliteTracker` — SGP4 and TLE to satellite track
  - `NSV47/satelliteHunter` — use antenna pointing devices
  - `Sachin-296k/Location_Tracking_8051` — embedding development

#### Hardware Design and Datasets —— 4 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Repositories that contain hardware design files (CAD, schematics, board layouts) or datasets collected from satellite hardware, rather than executable software.
- **判定标准**：Repository primarily provides design artifacts (Eagle files, OpenSCAD models) or experimental data from satellite computing devices. May include documentation for hardware modules.
- **仓库**（4）：

  - `hsfl/artemis-hardware` — involves eagle design, satellite structure design, thermal analysis to construct an affordable CubeSat
  - `qinglibupt/Satellite-computing-dataset` — This repository is a dataset of experimental data collected from Commercial Off-The-Shelf (COTS) computing de…
  - `KN4KNG/Starlink2Mount` — Starlink pole base mount
  - `BHDynamics/dynossat-edu-header-adapter` — interface adapter module for a smaller satellite called PocketQube

#### Educational CanSat and Small Satellite Projects —— 1 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software and firmware for educational satellite analogues like CanSats or small student-built satellites, often integrating multiple sensors and subsystems.
- **判定标准**：Repository is part of an educational or student project (e.g., CanSat, PocketQube) that involves embedded programming for a small satellite or satellite-like device, typically with a focus on teaching and hands-on learning.
- **仓库**（1）：

  - `Ahmed-Arab95734/CanSat-Project` — This project is an educational CanSat—a small satellite analogue—built to apply parts of the space mission co…

#### Propulsion Subsystem Software —— 1 个仓库

- **分类维度**：Specific subsystem or component within satellite hardware and embedded systems
- **定义**：Software that controls or supports satellite propulsion systems, such as thrusters, propellant management, and related hardware.
- **判定标准**：Repository contains control software, firmware, or design files for satellite propulsion components (e.g., plasma thrusters, ion engines, cold gas thrusters). May include simulation, control algorithms, or hardware abstraction layers.
- **仓库**（1）：

  - `shoebahmedadeel/Design-of-Plasma-Thruster` — Satellite Propulsion Control System

### **Miscellaneous** —— 59 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories that do not fit into the above categories or have insufficient information for classification.
- **判定标准**：Includes unclear projects, client modifications, and repositories with minimal documentation.
- **下级**：10 个

#### **Configuration and Deployment** —— 8 个仓库

- **分类维度**：Primary functional role in configuration and deployment contexts
- **定义**：Repositories that provide automation, templates, or instructions for setting up, cloning, or configuring software systems, especially Red Hat Satellite and related infrastructure.
- **判定标准**：Primary purpose is to automate installation, configuration, or cloning of servers or services; includes Ansible roles, playbooks, provisioning templates, and setup scripts.
- **下级**：4 个

##### Deployment Automation —— 3 个仓库

- **分类维度**：Primary functional role in configuration and deployment contexts
- **定义**：Repositories that automate the initial installation or creation of a system or environment from scratch or from a base state.
- **判定标准**：The repository's main purpose is to bring up a new instance or environment, often using scripts, playbooks, or templates. It focuses on the initial setup process, possibly including provisioning and configuration as part of deployment.
- **仓库**（3）：

  - `RedHatSatellite/satellite-clone` — The satellite-clone repository provides tooling to set up a Red Hat Satellite server on a new target machine …
  - `phess/satellite6-deploy-ansible-role` — This repository provides an Ansible role and playbook for installing Red Hat Satellite on a target machine. I…
  - `scdaniels/vbox-kickstart` — vbox-kickstart is a collection of simple playbooks for creating VirtualBox virtual machines and preparing the…

##### Configuration Management —— 2 个仓库

- **分类维度**：Primary functional role in configuration and deployment contexts
- **定义**：Repositories that configure or customize an already-deployed system or service to meet specific requirements.
- **判定标准**：The repository assumes a base system exists and applies settings, installs software, or adjusts parameters. It focuses on post-installation configuration, often using automation tools like Ansible roles.
- **仓库**（2）：

  - `jayharper77/clamav-on-satellite6` — The repository jayharper77/clamav-on-satellite6 provides configuration and installation material for running …
  - `JasonN3/satellite_configure` — This repository contains an Ansible role that configures an already-installed Satellite server, addressing th…

##### Environment Setup for Specific Use Cases —— 2 个仓库

- **分类维度**：Primary functional role in configuration and deployment contexts
- **定义**：Repositories that provide instructions, patterns, or code for setting up a specialized environment or solution that combines multiple components for a particular scenario, often involving cloud or edge computing.
- **判定标准**：The repository documents or automates the setup of a complex, multi-component system tailored to a specific use case (e.g., IoT monitoring, voice assistant satellite). It may include configuration, deployment, and integration steps as part of a larger solution.
- **仓库**（2）：

  - `rhasspy/rhasspy-satellite` — The repository rhasspy-satellite is a deprecated project that has been superseded by a custom virtual environ…
  - `IBM/satellite-iot` — telemetry data from satellites

##### Personal Infrastructure Configuration —— 1 个仓库

- **分类维度**：Primary functional role in configuration and deployment contexts
- **定义**：Repositories that configure personal or small-scale infrastructure, such as a personal website or domain routing.
- **判定标准**：The repository is focused on configuring a personal domain, website, or similar individual infrastructure, often using web server configuration (e.g., nginx) to route traffic or proxy requests.
- **仓库**（1）：

  - `zackhsi/zackhsi` — This repository configures the website zackhsi.com and its subdomains, with routing managed through nginx. It…

#### **Visualization and Mapping** —— 9 个仓库

- **分类维度**：Visualization interface type
- **定义**：Repositories focused on displaying satellite imagery, maps, or geospatial data, often through web or desktop interfaces.
- **判定标准**：Core functionality involves rendering satellite images, interactive maps, or geospatial visualizations; may include APIs for map layers, image viewers, or dashboard displays.
- **下级**：4 个

##### Web-based interactive mapping —— 3 个仓库

- **分类维度**：Visualization interface type
- **定义**：Repositories that provide interactive web-based mapping or visualization interfaces, typically using JavaScript libraries or frameworks.
- **判定标准**：Uses web technologies (HTML, JavaScript, CSS) to create interactive maps or visualizations; often involves libraries like Leaflet, OpenLayers, Mapbox, Google Maps API, or ArcGIS SDK; may include features like pan, zoom, layer control, animation, or user input.
- **仓库**（3）：

  - `sjmalice/Satellites` — Satellite Information Visualization
  - `aerisweather/aerismaps-visualizer` — displaying and animating Aeris Maps (AMP) imagery.
  - `RalucaNicola/live-satellites` — image visualization

##### Desktop or native application —— 2 个仓库

- **分类维度**：Visualization interface type
- **定义**：Repositories that are desktop or native applications for visualization, typically written in languages like C++, Python, or using non-web runtimes.
- **判定标准**：Primarily a desktop or command-line application; may use native GUI toolkits or produce output without requiring a web browser; often written in languages like C++, Python, Java, or C#.
- **仓库**（2）：

  - `vitesh-2002/Google-Earth-Maps` — geolocation to map view transformation
  - `Shahad-b/Rocket` — Satellite Information Visualization of the transformation of a rocket into a satellite.

##### Simple or static web display —— 3 个仓库

- **分类维度**：Visualization interface type
- **定义**：Repositories that display satellite imagery or maps in a basic or static manner without rich interactivity, often as a simple web page or embedded image.
- **判定标准**：Focuses on displaying a single image or map without advanced interactive features; may be a simple HTML page, a basic JavaScript script, or a minimal client; often educational or experimental.
- **仓库**（3）：

  - `abaer/zoom-satellite-4` — show satellite image
  - `james1236/satellite` — show satellite image
  - `Ugdigitals/google-map` — geospatial data visualization

##### Automated retrieval and posting —— 1 个仓库

- **分类维度**：Visualization interface type
- **定义**：Repositories that automatically fetch satellite imagery or maps and post or use them in some automated way, often as a bot or script.
- **判定标准**：Includes automation to retrieve imagery from web services and post to social media or other platforms; typically runs as a script or bot without user interaction; may involve random selection or scheduled tasks.
- **仓库**（1）：

  - `txpost/mapshot` — uses Google Maps to get a random satellite image

#### **Communication and Networking** —— 7 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories dealing with data transmission, protocols, or network infrastructure, including satellite communication, mesh networks, and messaging systems.
- **判定标准**：Focus on sending, receiving, or routing data over networks; includes socket programming, LoRa, SMPP, blockchain protocols, or satellite IP networking.
- **下级**：6 个

##### Messaging and chat systems —— 2 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories focused on enabling direct text or file exchange between users or applications through client-server or peer-to-peer architectures.
- **判定标准**：Includes chat applications, message transmission via protocols like SMPP, or any system primarily designed for user-to-user or application-to-application messaging.
- **仓库**（2）：

  - `arashkhavari/iot_communication` — implements peer-to-peer data communication over TCP sockets for message transmission. It integrates the Short…
  - `TechieMeSB/chat_application` — The repository describes a client-server chat application built with a Tkinter graphical user interface that …

##### Network libraries and protocol toolkits —— 1 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories providing reusable libraries or frameworks for network programming, packet capture, or protocol manipulation.
- **判定标准**：Offers APIs or tools for handling network traffic, sockets, or protocol parsing/generation, often used by developers to build network applications.
- **仓库**（1）：

  - `jacopodl/Spark` — Spark is a small network library written in C that supports raw sockets and pcap files and provides an API fo…

##### Mesh and ad-hoc networking —— 1 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories implementing decentralized, self-organizing networks, typically for scenarios where traditional infrastructure is unavailable.
- **判定标准**：Focuses on multi-node communication, often using low-power wireless technologies (e.g., LoRa), with emphasis on resilience and coverage extension.
- **仓库**（1）：

  - `alice-cai/lifeline` — IoT sensors

##### Conditional access and security modules —— 1 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories dealing with access control, encryption, or conditional access for broadcast or communication systems.
- **判定标准**：Involves smart card handling, CAM emulation, or security mechanisms for content protection in broadcasting or networking.
- **仓库**（1）：

  - `oscam-emu/oscam-gx` — OSCam is an open source conditional access module (CAM) derived from the Streamboard mp-cardserver 0.9d by du…

##### Satellite-based timing and synchronization —— 1 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories that leverage satellite signals (e.g., GNSS) for precise timing, synchronization, or as a trust anchor for protocols.
- **判定标准**：Uses satellite navigation timing signals for applications like blockchain timestamping or other distributed systems requiring synchronized clocks.
- **仓库**（1）：

  - `Shankar034/a-Blockchain-Protocol-Based-on-Synchronous-Timestamps-of-Compass-Satellite` — Protocol design

##### Geolocation and scanning —— 1 个仓库

- **分类维度**：Primary communication paradigm or networking function
- **定义**：Repositories focused on determining device location using wireless signals (WiFi, GNSS) or scanning for nearby networks.
- **判定标准**：Implements trackers, scanners, or geolocation algorithms that aggregate or process wireless signal data for positioning.
- **仓库**（1）：

  - `MagnusErler/WiFi_and_Satellite_Scanner_for_Geolocation` — WiFi and Satellite Scanner for Geolocation

#### Data Analysis and Processing —— 3 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories that perform analysis, processing, or extraction of information from satellite or sensor data, often using notebooks or data science tooling.
- **判定标准**：Involves data cleaning, feature extraction, statistical analysis, or machine learning on satellite or geospatial datasets; often Python/Jupyter based.
- **仓库**（3）：

  - `chrestomanci/TV-Humax-Foxsat` — transimission signal encoding
  - `hahnchuljung/satellite-geosciences` — comprehensive image processing
  - `AlexLyash/satellite-signals-optimization` — signal optimization for signal feature extraction

#### Simulation and Modeling —— 3 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories that simulate physical or engineering systems related to satellites, including orbital mechanics, electric fields, or spacecraft design.
- **判定标准**：Purpose is to model or simulate satellite-related phenomena; includes solving equations, 3D design, or physics-based simulations.
- **仓库**（3）：

  - `TEJASsKoundinya/Project-HEX` — Project-HEX is a space module design created with SketchUp 3D modeling software, intended for sending a compl…
  - `Cursed-Mountain-Rave-Cave/Project-Moon` — performs the simulation of the electric field distribution surrounding a satellite in vacuum by solving the L…
  - `prashantssingh/launchpad` — collaborative operation

#### Information and Reference —— 4 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories that serve as documentation, reference tables, or knowledge bases about satellites, bands, or space-related topics.
- **判定标准**：Content is primarily informational, such as tables of satellite characteristics, whitepapers, or curated lists; no executable code or minimal code.
- **仓库**（4）：

  - `IETF-Satellite-Networks/side-meeting-IETF121` — Network Resource Dataset
  - `AtikulRahi/Satellite-bands` — The repository AtikulRahi/Satellite-bands is a reference resource that presents a table of satellite names to…
  - `SOILSAT/Sat_Info` — a comprehensive analysis process for data.
  - `Constellation-Labs/whitepaper-technical` — This repository contains the technically oriented whitepaper for the constellation protocol project, version …

#### **Application and Service** —— 9 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Repositories that implement end-user applications or services, including web apps, mobile apps, or desktop tools, often with specific user-facing functionality.
- **判定标准**：Provides a complete application for users, such as blogs, chat apps, control panels, or community platforms; may integrate satellite data but not exclusively.
- **下级**：6 个

##### Space and Satellite Information —— 2 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications focused on providing or visualizing space-related data, such as satellite imagery, astronaut status, ISS location, or solar system information.
- **判定标准**：Repository's primary function is to display, track, or educate users about space or satellite-related information.
- **仓库**（2）：

  - `Edomiyas888/Infinity` — displaying pictures captured by satellites
  - `ankurhalder/spaceotaku` — Satellite Loacation Information

##### Navigation and Location Services —— 1 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications that assist users in determining their position or navigating within a physical space, using indoor or outdoor positioning technologies.
- **判定标准**：Repository's primary function is to provide wayfinding, positioning, or location-based services.
- **仓库**（1）：

  - `Nadheedha/HuffDuff` — utilizes a combination of indoor maps, real-time location tracking, and personalized routing algorithms to gu…

##### Content Aggregation and Personal Publishing —— 1 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications that collect and present content from multiple sources, often for personal use, such as blogs or news aggregators.
- **判定标准**：Repository's primary function is to aggregate and display content from various sources for a single user or audience.
- **仓库**（1）：

  - `Roliver-Javier/blogyager` — Blogyager is a personal blog application that aggregates the author's posts from different sources into a sin…

##### Environmental and Resource Assessment —— 2 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications that help users assess environmental conditions or resource potential, such as solar energy, rainwater harvesting, or wildfire detection.
- **判定标准**：Repository's primary function is to provide analysis or recommendations related to environmental factors or resource conservation.
- **仓库**（2）：

  - `chandradeoarya/checkroof` — detect solar panels
  - `SludyAsh/Helios-Aerodesign_FireWatch-SpaceApps2023-` — satellite wildfire detection and notification

##### Safety and Monitoring —— 2 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications that monitor conditions or events to enhance safety, such as drone telemetry for flight safety or community awareness of hazards.
- **判定标准**：Repository's primary function is to collect and display data for safety decision-making or alerting users to potential dangers.
- **仓库**（2）：

  - `mpmontesb/SafeWay` — telemetry data from satellites
  - `Nisbij/Team-Phoenix---Resident-App` — flooded area identification

##### Instrument Control and Laboratory Automation —— 1 个仓库

- **分类维度**：Application domain or primary user-facing function
- **定义**：Applications that provide a user interface for controlling laboratory equipment or instruments, often via a web or desktop interface.
- **判定标准**：Repository's primary function is to enable users to control or communicate with hardware devices in a laboratory setting.
- **仓库**（1）：

  - `Rogozin-high-school/lab_control_panel` — controls and communicates with power supplies that drive Helmholtz coils, and provides the interaction with t…

#### Game and Entertainment —— 3 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories whose primary purpose is entertainment, including games, playful visualizations, or interactive experiences with a space or satellite theme.
- **判定标准**：Designed for fun or casual use; often includes retro games, browser toys, or wallpapers.
- **仓库**（3）：

  - `Akshayadeveloper/Space-satellite-float` — This repository, Space-satellite-float, is a small browser-based project presenting space and satellite float…
  - `RandtechSolutionsLtd/Password-Generator` — The repository, titled Password-Generator, contains a game rather than a password utility: its README describ…
  - `colemanm/orbit` — image visualization

#### Plugin and Extension —— 3 个仓库

- **分类维度**：Functional purpose of the repository within satellite-related contexts
- **定义**：Repositories that extend or modify existing software platforms, such as browser extensions, GNOME Shell extensions, or game server plugins.
- **判定标准**：Code is designed to be integrated into another application to add features; includes SourceMod plugins, Chrome extensions, and WordPress themes.
- **仓库**（3）：

  - `ateshuseyin/freeuamap-extension` — Image Translation from satellite images to maps
  - `mnofresno/url-scrapper-extension` — The URL Scrapper GNOME Shell Extension is a GNOME Shell extension that lets users configure multiple URLs fro…
  - `fltuna/sm-l4d2-satellite-cannon` — This repository is a fork of the Satellite Cannon plugin for SourceMod, a server-side scripting system for So…

#### **Unclassified or Insufficient Information** —— 10 个仓库

- **分类维度**：Repository documentation and metadata completeness
- **定义**：Repositories with no README, insufficient description, or unclear purpose, preventing reliable categorization.
- **判定标准**：Lack of documentation or metadata; cannot determine functional purpose from available material.
- **下级**：4 个

##### No documentation —— 4 个仓库

- **分类维度**：Repository documentation and metadata completeness
- **定义**：Repository has no README, no description, and no meaningful metadata; only the repository name is available.
- **判定标准**：README is empty or absent; description is missing; no primary language listed or language is None; no other textual content in repository metadata.
- **仓库**（4）：

  - `mobikom/xn--90aogfdid.xn--90ae` — The repository mobikom/xn--90aogfdid.xn--90ae contains no README content and no stated primary language, so t…
  - `Ayziik/wp-satellite-theme` — The repository Ayziik/wp-satellite-theme contains no README content, description, or stated primary language,…
  - `mihirlele/satellite_provisioning_templates` — The provided material contains only the repository name, mihirlele/satellite_provisioning_templates, and a no…
  - `ClouD-161803/CubeSat_project` — The provided material contains only the repository name, CubeSat_project, and the note that its primary langu…

##### Minimal metadata only —— 4 个仓库

- **分类维度**：Repository documentation and metadata completeness
- **定义**：Repository has a short description or primary language but lacks a README or any detailed documentation.
- **判定标准**：Has a brief description (e.g., a few words) or a primary language listed, but README is empty or absent; insufficient information to determine purpose or functionality.
- **仓库**（4）：

  - `Sean-Donnelly/cartogra` — data access
  - `saif-sohail/curly-succotash` — Urban Area detection
  - `RomainHugues/CitySat` — observation condition
  - `HollyBakez/Satellite-Decryption-Project` — Satellite-Decryption

##### Generic template documentation —— 1 个仓库

- **分类维度**：Repository documentation and metadata completeness
- **定义**：Repository contains only default or boilerplate documentation from a framework or tool, not specific to the project's actual purpose.
- **判定标准**：README is present but is a standard template (e.g., Create React App default README); no project-specific description; repository name may hint at purpose but is not elaborated.
- **仓库**（1）：

  - `TheHaymaker/four-satellites` — This repository is a project bootstrapped with Create React App, a toolchain for generating React-based web a…

##### Adequate documentation —— 1 个仓库

- **分类维度**：Repository documentation and metadata completeness
- **定义**：Repository has a README or other documentation that sufficiently describes the project's purpose, functionality, and usage.
- **判定标准**：README contains substantive information about the project's goals, features, components, or usage; enough to understand what the repository does.
- **仓库**（1）：

  - `reizio/source` — This repository is a multi-platform, multi-protocol source code tracking system, as described in its own READ…

### **Non-Satellite/Non-Space Software** —— 11 个仓库

- **分类维度**：Primary software purpose or domain
- **定义**：Repositories that are unrelated to satellite or space software, despite potentially misleading names or keywords.
- **判定标准**：Any software that does not perform satellite or space-related functions, such as web frameworks, game tools, blockchain, systems management, etc. Use this category when the repository's primary purpose is outside the satellite/space domain.
- **下级**：5 个

#### Development Tools and Libraries —— 3 个仓库

- **分类维度**：Primary software purpose or domain
- **定义**：Repositories that provide reusable components, frameworks, bindings, or utilities intended to be integrated into or support the development of other software applications.
- **判定标准**：The repository is primarily a library, SDK, API client, middleware, or developer utility; it is distributed as a package or module and intended for use by developers in their own projects.
- **仓库**（3）：

  - `amandahagy/angular-ssl` — This repository hosts a sample Angular single-page application built by following the Auth0 "Complete Guide t…
  - `a4649/spacewalk-api-python-client` — This repository provides a Python client for the Spacewalk (RedHat Satellite) API, targeting Spacewalk versio…
  - `tinajs/tina-redux` — This repository provides Tina.js bindings for Redux, connecting the Tina.js framework with the Redux state ma…

#### Observability and Monitoring —— 1 个仓库

- **分类维度**：Primary software purpose or domain
- **定义**：Repositories focused on collecting, processing, or managing telemetry data such as metrics, traces, and logs for system or application monitoring.
- **判定标准**：The software's core function is to gather observability data, often acting as an agent, collector, or sidecar, and is typically part of a larger monitoring ecosystem.
- **仓库**（1）：

  - `apache/skywalking-satellite` — Apache SkyWalking Satellite is a lightweight collector and sidecar intended to be deployed close to the monit…

#### Infrastructure Automation and Management —— 1 个仓库

- **分类维度**：Primary software purpose or domain
- **定义**：Repositories that provide automation, configuration, or lifecycle management for servers, networks, or other infrastructure components.
- **判定标准**：The repository contains playbooks, scripts, or tools primarily aimed at provisioning, configuring, updating, or decommissioning infrastructure resources, often integrating with management platforms.
- **仓库**（1）：

  - `qpe-y9d37y/awx_linux-lifecycle` — This repository provides Ansible playbooks for managing the lifecycle of Linux servers through AWX Project or…

#### **End-User Applications** —— 5 个仓库

- **分类维度**：Application domain or primary user task
- **定义**：Repositories that implement standalone applications or tools intended for direct use by end users to accomplish specific tasks, without requiring integration into another software system.
- **判定标准**：The software provides a user-facing interface (GUI, CLI, or web) and serves a concrete, domain-specific purpose for individuals or organizations, such as inventory management, auction platforms, or client modifications.
- **下级**：3 个

##### Utility and Diagnostic Tools —— 2 个仓库

- **分类维度**：Application domain or primary user task
- **定义**：Applications that provide a specific utility function, often for measuring, testing, or simplifying a common task.
- **判定标准**：The repository's main purpose is to offer a standalone tool that assists users with a particular technical task, such as hardware testing or network diagnostics, without modifying another application.
- **仓库**（2）：

  - `WyvernIXTL/gamepadla-plus` — Gamepadla+ is a tool for measuring the polling rate and synthetic latency of gamepads (controllers), addressi…
  - `mdminhazulhaque/uping` — uping (URL Ping) is a small utility that automatically extracts the hostname from HTTP, HTTPS, FTP, and SSH U…

##### Business and Operations Management —— 2 个仓库

- **分类维度**：Application domain or primary user task
- **定义**：Applications designed to manage business or operational resources, such as inventory or auctions.
- **判定标准**：The repository implements a system for tracking, managing, or transacting business resources, typically involving data entry, workflow, or transaction handling.
- **仓库**（2）：

  - `Ava33343/brokerless-satellite` — The Brokerless Market repository contains an online auction system intended for the NYC rental marketplace, w…
  - `nowshadhossian/inventoryGWT` — The repository inventoryGWT is an inventory management application created for a TV station in 2012, built wi…

##### Game Client Modifications —— 1 个仓库

- **分类维度**：Application domain or primary user task
- **定义**：Modifications or enhancements to game clients that add features or alter behavior.
- **判定标准**：The repository provides a client-side modification for a game or server, distributed as an add-on (e.g., a Jar file) and accessed through an in-game interface.
- **仓库**（1）：

  - `SatelliteClient/Satellite` — Satellite is a client modification developed for use with 2b2t.jp and other servers, distributed as a downloa…

#### Non-Software Artifacts —— 1 个仓库

- **分类维度**：Primary software purpose or domain
- **定义**：Repositories that do not contain functional software but rather textual or creative works, such as poetry, documentation, or other non-executable content.
- **判定标准**：The repository's primary content is not code or executable software; it may be a literary piece, a dataset, or other non-software artifact, and its description does not indicate any software functionality.
- **仓库**（1）：

  - `Sparklenymph/Poem-1--Satellite` — This repository, titled "Poem-1--Satellite," is described by its author as a found poem "from some time ago."…

## 三、仓库 → 分类路径 总表

| # | 仓库 | 一级 | 二级 | 三级 | 四级 | 手动分类（原表） |
|---|---|---|---|---|---|---|
| 1 | `3bdillahiomar/drought_monitoring` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 2 | `3vil-M0rty/Analyzing-Earth-Orbiting-Satellites` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application |  | Tool > Visualization > Satellite Trajectory Visualization |
| 3 | `5tefan/dscovrportal` | Space Weather and Astronomy |  |  |  | Tool > Visualization > Satellite Data Visualization |
| 4 | `AA-CubeSat-Team/soci_cdh_rtos` | Satellite Hardware and Embedded Systems | On-Board Computer and Core Avionics Software |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 5 | `AJAY-VENICHARLA/RoadExtraction` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 6 | `AMSAT-EA/HADES-D-decoder` | Ground Station and Communication | Signal reception and decoding | Decoder |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 7 | `ARTSAT/MorikawaSDK` | Satellite Hardware and Embedded Systems | On-Board Computer and Core Avionics Software |  |  | System Implementation > Hardware-related Systems > Onboard Data Handling Systems |
| 8 | `Aayushi-2808/Classifying_Buildings_Post_Hurricane_using_Satellite_Imagery` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 9 | `Abhigyan126/Road-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 10 | `Abinay-Brown/Satellite-Ground-Track-GUI` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 11 | `ActiveMargins/ASTERSatelliteProcessing` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 12 | `Adeola-Adesoba/Oil-Palm-Plantation-Detection-via-Satellite-Images` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Crop Type Mapping and Classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 13 | `Ahmed-Arab95734/CanSat-Project` | Satellite Hardware and Embedded Systems |  |  |  | Conceptual Design |
| 14 | `Ajinkya70/isro-satellite-launched-till-2022` | Educational and Research Projects | Data analysis and visualization projects |  |  | Dataset > Satellite Mission Data |
| 15 | `Ajitesh72/Gmap-satellite` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 16 | `Akselivv/Reservoir-levels-from-satellite-imagery` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 17 | `Akshayadeveloper/Space-satellite-float` | Miscellaneous |  |  |  |  |
| 18 | `AlanMorningLight/Hybrid-CNN-RNN-Model-for-Hyperspectral-Satellite-Image-Classification` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 19 | `AlexLyash/satellite-signals-optimization` | Miscellaneous |  |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 20 | `AlexRogalskiy/satellite` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Simulation > Constellation Simulation
/ Tool > Visualization > Satellite Trajectory Visualization |
| 21 | `AlexisBaladon/Pool-Analyzer` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 22 | `Altaffer/ECE163_FinalProject_OrbitingSatellite` | Educational and Research Projects | Course assignments and projects |  |  | Simulation > Satellite Attitude Simulation |
| 23 | `Aman95495/Thermal_Temperature_Estimation_in_GEE` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 24 | `AmrHammdalla/pointing_satellites` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 25 | `Andrii-Radyhin/Erosion-detection` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 26 | `ApSTL/satelliteCoverage` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Coverage Analysis |
| 27 | `Aqib-Mushtaq-Khan/LEO-Satellite-Network-Simulation` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation | Network simulation and protocol evaluation |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 28 | `Archan6el/lamassu-satellite` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Crop Type Mapping and Classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 29 | `ArjunAnil-17/Influence-of-Spectral-Bands-on-Satellite-Image-Classification-using-Vision-Transformers` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 30 | `Aryan-Jadhav3009/Coastal-Damage-detection-from-satellite-images` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 31 | `Ashish2628/Early-Crop-Detection-Using-Satellite-Timeseries-Data-` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Crop Type Mapping and Classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 32 | `Atemmuda/satellite-scheduler` | Satellite Mission Operations and Control | Ground Control and Operations |  |  | Simulation > Constellation Simulation |
| 33 | `AtikulRahi/Satellite-bands` | Miscellaneous |  |  |  | Dataset > Communication and Network Data > Communication Specification Data |
| 34 | `Ava33343/brokerless-satellite` | Non-Satellite/Non-Space Software | End-User Applications |  |  |  |
| 35 | `Avian688/leosatellites` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation | Network simulation and protocol evaluation |  | Simulation > Constellation Simulation |
| 36 | `Ayan-Biswas-Pranta/Modeling-Performance-Analysis-of-RF-Satellite-Downlink` | Ground Station and Communication | Link budget and communication system simulation |  |  | Testing > System Performance Testing |
| 37 | `AyeshaIrshad1337/image-dehazing` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 38 | `Ayziik/wp-satellite-theme` | Miscellaneous | Unclassified or Insufficient Information |  |  |  |
| 39 | `BEEILAB/LULC-Classification-Using-Deep-learning` | Educational and Research Projects | Workshop and tutorial materials | Remote sensing and geospatial analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 40 | `BFavier/satellite-images-query` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 41 | `BHDynamics/dynossat-edu-header-adapter` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 42 | `BHDynamics/dynossat-edu-obc` | Satellite Hardware and Embedded Systems | On-Board Computer and Core Avionics Software |  |  | System Implementation > Hardware-related Systems > Onboard Data Handling Systems |
| 43 | `Bea2000/Planet-and-Satellite-Visualization` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 44 | `Bensas/CanSatSoftware` | Satellite Mission Operations and Control | Flight Software |  |  | Testing > Stability Testing |
| 45 | `BeritSyltebo/Satellite-Orbit-Sim` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Simulation > Satellite Orbit Simulation |
| 46 | `BerraUrhan/GroundStation` | Ground Station and Communication | Ground station control and telemetry display |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 47 | `Blockstream/gr-blocksat` | Ground Station and Communication | Signal reception and decoding |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 48 | `BradAJ/satclass` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 49 | `Brusa99/OrbitSimulation` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation | Network simulation and protocol evaluation |  | Simulation > Satellite Orbit Simulation |
| 50 | `CHARLESJEYASEELAN/Ship_Classification_using_DL_and_ML` | Satellite Image Processing and Analysis | Image Classification | Traditional machine learning classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 51 | `CVEO/S3Net` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 52 | `CalibreXx/xbeedestroyer9000` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 53 | `ChaoXiao12/Moving-object-detection-in-satellite-videos-HiEUM` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 54 | `Chenchunxuan/Simulation` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Attitude Simulation |
| 55 | `ClouD-161803/CubeSat_project` | Miscellaneous | Unclassified or Insufficient Information |  |  | Conceptual Design |
| 56 | `CommissaireMagret/avoid_leosar` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Scheduling |
| 57 | `Connor-bett-swin/i54SatelliteSwarms` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Simulation > Constellation Simulation |
| 58 | `ConstanceDeer/Bachelor` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 59 | `Constellation-Labs/whitepaper-technical` | Miscellaneous |  |  |  |  |
| 60 | `ContinuumIO/earthio` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 61 | `CoyoteColt/Image-Classification` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 62 | `Crosswalkersam/ASCATdenoise` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 63 | `Cursed-Mountain-Rave-Cave/Project-Moon` | Miscellaneous |  |  |  | Simulation > Satellite Environment Simulation |
| 64 | `Cyril1743/GPS-Satellite` | Educational and Research Projects | Course assignments and projects |  |  | Tool > Visualization > Satellite Data Visualization |
| 65 | `DLR-MF-DAS/hyperview_eagleeyes` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 66 | `DaLawnChair/Detection-and-Prediction-of-Satellite-Anomalies` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 67 | `DarylWM/PnP-Satellite-Gateway` | Ground Station and Communication |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 68 | `DeathTost/solar-detection` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 69 | `Dhruvvvx17/Capstone-Project` | Educational and Research Projects | Course assignments and projects |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 70 | `DimRS/RemoteSensing_automated_workflow_agriculture` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 71 | `DoctorEngineer/Satellite-Communication-Subsystem` | Ground Station and Communication | Ground station control and telemetry display |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 72 | `Dynamical-LR/Satellite-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 73 | `EarthObservationSimulator/orbitpy` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Coverage Analysis
/ Tool > Orbit Computation Tool > Orbit Propagation |
| 74 | `Edomiyas888/Infinity` | Miscellaneous | Application and Service |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 75 | `EdwardSimpson/Object_Detection_In_Satellites` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 76 | `Ehab311/satellite-image-classification` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 77 | `Elierb/Bayesian-trans-dimensional-inversion-from-satellite-altimeters-for-Arctic-ice-and-snow-retrievals` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 78 | `Engineero/spacetracktool` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 79 | `EnguerranVidal/PySatTracker` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 80 | `ErikJP/satellite-api` | Satellite Data Infrastructure and Management |  |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 81 | `Erlemar/Understanding-Clouds-from-Satellite-Images` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 82 | `EthanGlenn/GOES-Satellite-RGB` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 83 | `EvanMPutnam/Space-Junk-Visualization` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 84 | `Fan-Yiheng/audio-image-demo` | Ground Station and Communication | Documentation and educational resources |  |  | Tool > Visualization > Satellite Data Visualization |
| 85 | `FlorentinDUBOIS/satellite` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 86 | `Foxiks/gr-FengYun2` | Ground Station and Communication | Signal reception and decoding | Decoder |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 87 | `GainForest/estuary-bridge` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 88 | `George5610/Solar_Intensity_on_Satellites` | Space Weather and Astronomy |  |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 89 | `GuilhemHnr/constellation-simulator` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation | Network simulation and protocol evaluation |  | Simulation > Constellation Simulation |
| 90 | `HPYC1305KABU/Image_Segmentation_using_opencv` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 91 | `HannahWhite/StabilityMetrics` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 92 | `HarshSingh2009/Landscape-Satellite-Image-detection` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 93 | `HeQinWill/SentinelStream` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Collection > Data Download |
| 94 | `HollyBakez/Satellite-Decryption-Project` | Miscellaneous | Unclassified or Insufficient Information |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 95 | `IBM/satellite-iot` | Miscellaneous | Configuration and Deployment |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 96 | `ICTD-IITD/IndiaSAT` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing
/ Dataset > Observation Data |
| 97 | `IEEE-GRSS-GTSD-Hackathon/9-GeoRaZu` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 98 | `IETF-Satellite-Networks/side-meeting-IETF121` | Miscellaneous |  |  |  | Dataset > Communication and Network Data > Network Operation Data |
| 99 | `IbrahimEEE/Tree-Detection-from-Satellite-Images-via-Merged-CNN-Models` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 100 | `Iconem/search-satellite-imagery` | Satellite Data Infrastructure and Management |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 101 | `IntelligentFunction/satellite_finder` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 102 | `IoannisKyriazis/Satellite-Communications-Exercises` | Educational and Research Projects |  |  |  | Tool > Satellite Communication Management Tool > Link Analysis |
| 103 | `JKamue/SatWatcher` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis
/ Tool > Visualization > Satellite Trajectory Visualization |
| 104 | `JVital2013/WxSatConjunctionFinder` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 105 | `JVital2013/vitality-goes` | Ground Station and Communication | Ground station control and telemetry display |  |  | Tool > Visualization > Satellite Data Visualization |
| 106 | `Jakolien/DeltaNOx` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 107 | `JasonN3/satellite_configure` | Miscellaneous | Configuration and Deployment |  |  |  |
| 108 | `JayShekhavat/ISRO-Satellite-Analysis-Project` | Educational and Research Projects | Data analysis and visualization projects |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 109 | `JenAlchimowicz/Semantic-segmentation-with-PyTorch-Satellite-Imagery` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 110 | `JeremyDForsythe/icecream-tutorials` | Educational and Research Projects | Workshop and tutorial materials |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 111 | `Jkboafo22/Ghana-NDVI-2023` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 112 | `JonasBchrt/snapshot-gnss-data-2` | Ground Station and Communication | Data processing and utilities |  |  | Dataset > Positioning Data |
| 113 | `JoramMillenaar/CaliFire-GeoScope` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 114 | `Joshimello/STPurattofomu` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 115 | `JuliaSpace/SatelliteToolbox.jl` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 116 | `Junaid-6/QGIS_Plugin_NDVI` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 117 | `KAB47/Open-Source-NASA-API-Satellite-Imagery-Retrieval-App` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 118 | `KN4KNG/Starlink2Mount` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 119 | `KThoney/UAV_coarse_to_fine_image_registration` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 120 | `KellyP5/Bushfire-Notifier` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 121 | `Kirouane-Ayoub/Satellite-Imagery-Segmentation-with-Fast-SAM` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 122 | `Kohli25/Satellite-Image-Analysis` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 123 | `KyubiSystems/Groundtrack` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 124 | `LarpUnina/PrismaTool` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 125 | `Leaf-Agriculture/Leaf-API-Postman-Collection` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 126 | `LiquidGalaxyLAB/image-satellite-visualizer` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 127 | `Logeshwari0809/Iceberg-Detection-in-Satellite-Images` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 128 | `Lynchez/Satellite-Image-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 129 | `MagnusErler/WiFi_and_Satellite_Scanner_for_Geolocation` | Miscellaneous | Communication and Networking |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 130 | `ManoharVit/Crowd-Sourced-Mapping` | Satellite Image Processing and Analysis | Image Classification | Traditional machine learning classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 131 | `ManshaP/invisible_tracks` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 132 | `Manuelch94/Meteosat_seasons_satellite_img_video` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 133 | `Mariolandaf/Multivariate-Study-Impact-of-Green-Areas-on-Air-Quality-in-Monterrey` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 134 | `MatMatt/filenaming` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 135 | `MatiasLoiseau/satellite-image-analytics` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 136 | `Matt-Hornsby/satelliteEx` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 137 | `MattCallahan-NOAA/ESR-ESP` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 138 | `Mdanyalk22/LEO-Satellite-Receiver-LoRaEsp32` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 139 | `Mephiro/ARTSystem` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 140 | `MessiXiang/SR-flight-software` | Satellite Mission Operations and Control | Flight Software |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 141 | `Mirjan-Ali-Sha/unsupervised_classifier` | Satellite Image Processing and Analysis | Image Classification | Traditional machine learning classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 142 | `MrMayank28/Road_Network_Extraction_from_Satellite_Imagery` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 143 | `NASA-AMMOS/MGViz` | Satellite Data Infrastructure and Management |  |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 144 | `NSV47/satelliteHunter` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 145 | `Nadheedha/HuffDuff` | Miscellaneous | Application and Service |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 146 | `NameeraAzim/predicting-UK-satellite-imagery` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 147 | `Natsoulas/SatelliteSim` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Attitude Simulation
/ Simulation > Satellite Orbit Simulation |
| 148 | `NeeteshDadwariya/satellite-image-ship-detection` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 149 | `NicolaZappacosta/Satellite_Simulator` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Attitude Simulation |
| 150 | `NikhilPS1995/AttitudeDynamics` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Attitude Simulation |
| 151 | `Nisbij/Team-Phoenix---Resident-App` | Miscellaneous | Application and Service |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 152 | `NohaFathy/Satellite_orbit` | Satellite Orbit and Constellation Simulation |  |  |  | Simulation > Satellite Orbit Simulation |
| 153 | `OedoSoldier/Landuse-ResNet` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 154 | `Ofredy/Satellite-Intercept-And-Rendezvous` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Simulation > Satellite Orbit Simulation |
| 155 | `OpenSatKit/OpenSatKit` | Satellite Mission Operations and Control |  |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 156 | `OrlandoYan/Satellite-communication-system-project` | Ground Station and Communication | Link budget and communication system simulation |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 157 | `Oussamaaat/sentinel-down-clip` | Satellite Image Processing and Analysis | Data Access and Retrieval | Sentinel-specific (non-GEE) |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 158 | `PI2-sunflower/sunflower_server` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 159 | `Pablo-GRC/AH-Satellite_Trails` | Space Weather and Astronomy |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 160 | `PatrickESA/StormSurgeCastNet` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 161 | `Paulledermann/Satellite_Image_Classification` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 162 | `PavanMutyla/Satellite_image_classifier` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 163 | `PoojanPanchal/SWIR---Satellite-Image-Reconstruction` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 164 | `PopoolaIbrahim/Tree-Counting-Model-using-Deep-Learning--Satellite-Imagery` | Satellite Image Processing and Analysis | Image Segmentation | Vegetation and agriculture segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 165 | `Prasuna10/Transforming-Satellite-Views-To-Google-Maps-Using-GANs` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 166 | `Pratham082/Computer-Vision` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 167 | `Provincie-Zuid-Holland/satellite-images-nso-datascience` | Satellite Image Processing and Analysis | Image Classification | Traditional machine learning classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 168 | `PyCubed-Mini/MagnetorquerGNC` | Satellite Mission Operations and Control | Flight Software |  |  | Simulation > Satellite Attitude Simulation |
| 169 | `PyGNC/OrbitalEstimationPlayground` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Orbit determination from observations |  | Testing > Algorithm Effectiveness Testing |
| 170 | `RAJATPRAKASH123/CosMos` | Satellite Data Infrastructure and Management | Data Management and Storage |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 171 | `RYNEQ/dopplerfix` | Ground Station and Communication | Signal reception and decoding |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 172 | `RaffiBienz/ndvi_analyst` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 173 | `RalucaNicola/live-satellites` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 174 | `RamaneekGill/MapGen` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 175 | `RandtechSolutionsLtd/Password-Generator` | Miscellaneous |  |  |  |  |
| 176 | `Rango-T10000/GNSS_logger_data_processing` | Ground Station and Communication | Data processing and utilities |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 177 | `Rdehbozorgi/Counting-trees-of-satellite-images-using-DL` | Satellite Image Processing and Analysis | Image Segmentation | Vegetation and agriculture segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 178 | `RedHatSatellite/satellite-clone` | Miscellaneous | Configuration and Deployment |  |  |  |
| 179 | `Rehaaaan/Remote-sensing-and-GIS-for-Urban-Area-Extension` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 180 | `ResoluteSatyr/Sunrise_Sunset` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 181 | `Rogozin-high-school/lab_control_panel` | Miscellaneous | Application and Service |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 182 | `Rohit-Tambavekar/Satellite-Location-Tracker` | Satellite Data Infrastructure and Management | Data Management and Storage |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 183 | `Rohit8y/Semantic-Segmentation-Forestry` | Satellite Image Processing and Analysis | Image Segmentation | Vegetation and agriculture segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 184 | `Roliver-Javier/blogyager` | Miscellaneous | Application and Service |  |  |  |
| 185 | `RomainHugues/CitySat` | Miscellaneous | Unclassified or Insufficient Information |  |  | Simulation > Satellite System Simulation > External Interaction Simulation |
| 186 | `RubenImhoff/Radar-to-Catchment` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 187 | `Rumeysakeskin/EuroSat-Satellite-CNN-and-ResNet` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 188 | `SAliHossaini/Spatial-database-and-SQL-query-statements-of-vegetation-land-cover` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 189 | `SEE-GEO/pansat` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Collection > Data Download |
| 190 | `SOILSAT/Sat_Info` | Miscellaneous |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 191 | `SWotherspoon/SGAT` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 192 | `SaberAidan/SatelliteConstellationCreator` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Simulation > Constellation Simulation |
| 193 | `Sachin-296k/Location_Tracking_8051` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 194 | `Samanvay96/keplerian_orbit_simulator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Simulation > Satellite Orbit Simulation |
| 195 | `SamirSuhib/Python_TensorFlow_satellite_image` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 196 | `Samiys/Satellite-Event-Tracker` | Satellite Mission Operations and Control | Ground Control and Operations |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 197 | `SanjibanRoy/satellite_data_download` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Collection > Data Download |
| 198 | `SatelliteClient/Satellite` | Non-Satellite/Non-Space Software | End-User Applications |  |  |  |
| 199 | `SatelliteShorelines/SDS_Benchmark` | Satellite Image Processing and Analysis |  |  |  | Testing > Algorithm Effectiveness Testing |
| 200 | `Sean-Donnelly/cartogra` | Miscellaneous | Unclassified or Insufficient Information |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 201 | `Seyed-Ali-Ahmadi/Awesome_Satellite_Benchmark_Datasets` | Satellite Data Infrastructure and Management |  |  |  | Dataset > Observation Data |
| 202 | `SgiobairOg/satelliteMath` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Coverage Analysis |
| 203 | `Shahad-b/Rocket` | Miscellaneous | Visualization and Mapping |  |  | Tool > Visualization > Satellite Data Visualization |
| 204 | `Shankar034/a-Blockchain-Protocol-Based-on-Synchronous-Timestamps-of-Compass-Satellite` | Miscellaneous | Communication and Networking |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Communication Transmission |
| 205 | `Shashank761/Geospatial-Data-Science` | Satellite Data Infrastructure and Management |  |  |  | Tool > Data Utility > Data Collection > Data Download |
| 206 | `Sina-Mohammadi/3DFCNwithIOUlossforCropMapping` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Crop Type Mapping and Classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 207 | `SludyAsh/Helios-Aerodesign_FireWatch-SpaceApps2023-` | Miscellaneous | Application and Service |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 208 | `Sparklenymph/Poem-1--Satellite` | Non-Satellite/Non-Space Software |  |  |  |  |
| 209 | `Starlink-Project/Satellite-vs-Cellular` | Ground Station and Communication | Network simulation and performance analysis |  |  | Testing > System Performance Testing |
| 210 | `SubhadipDatta/SatIOpsT` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 211 | `Suddha-Abhitej/DEEP-LEARNING-BASED-OBJECT-RECOGNITION-IN-MULTISPECTRAL-SATELLITE-IMAGERY-FOR-REAL-TIME-APPLICATION` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 212 | `SujayGS/Land-Cover-Classification-Using-Satellite-Images` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 213 | `SungwooPark/QEA2-Attitude-Control` | Educational and Research Projects | Course assignments and projects |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Attitude Control |
| 214 | `TEJASsKoundinya/Project-HEX` | Miscellaneous |  |  |  | Conceptual Design |
| 215 | `TechieMeSB/chat_application` | Miscellaneous | Communication and Networking |  |  |  |
| 216 | `Tez01/Understanding-clouds-from-satellite-images` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 217 | `TheBenedict09/NimbusCast` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 218 | `TheHaymaker/four-satellites` | Miscellaneous | Unclassified or Insufficient Information |  |  |  |
| 219 | `TriesteM/CropGIS` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 220 | `TruSat/trusat-orbit` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Orbit determination from observations |  | Tool > Orbit Computation Tool > Orbit Determination |
| 221 | `TyeD/CubeSatThermal_Simulator` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | Simulation > Satellite Environment Simulation |
| 222 | `Tzzziqi/starlink` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 223 | `UKMIITB/CNN_AircraftDetection` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 224 | `UMSATS/power-tsat6` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 225 | `UPIMAN73/LCC-Arduino-Code` | Satellite Hardware and Embedded Systems |  |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 226 | `Ugdigitals/google-map` | Miscellaneous | Visualization and Mapping |  |  | Tool > Visualization > Satellite Data Visualization |
| 227 | `VeronicaArias/AriasStream` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 228 | `W8LID/LID-Track` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 229 | `WillemVervoort/SatelliteCalibration` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 230 | `WyvernIXTL/gamepadla-plus` | Non-Satellite/Non-Space Software | End-User Applications |  |  |  |
| 231 | `Xeraoo/landsat_cloud_mosaic_processing_download` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 232 | `XinyiYing/RFR` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 233 | `Yusin2Chen/Time-series_SSL_CD` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 234 | `Zhen-Shin/n2yo-tracker` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 235 | `Zorana-V/Apoapsis-Dwell` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 236 | `a-doering/satellite-makeathon` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 237 | `a4649/spacewalk-api-python-client` | Non-Satellite/Non-Space Software |  |  |  |  |
| 238 | `abaer/zoom-satellite-4` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 239 | `abhinavtripathi95/geolocalization` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 240 | `abhipavi/Quality-Enhancement-of-Aerial-Remote-Sensing-Images` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 241 | `abhiwagh95/Crop-yield-prediction-using-weather-data-and-NDVI-time-series` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 242 | `aditya2331/Satellite-Modem-Project` | Ground Station and Communication | Link budget and communication system simulation |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 243 | `adodangeh/CloudPee-Net` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 244 | `aerisweather/aerismaps-visualizer` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 245 | `aerospaceresearch/orbitdeterminator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Orbit determination from observations |  | Tool > Orbit Computation Tool > Orbit Determination |
| 246 | `agaos1/R_for_sea_turtle_spatial_analysis` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 247 | `agemcipe/irei_image_search` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 248 | `agoncecelia/FireFightingEagleBackend` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 249 | `agustinapesce/deforestation_project_DLSS` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 250 | `akaratakan/SatelliteHub` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 251 | `akhilchibber/Water-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 252 | `alexsavino/kepler-satellite-lc-data` | Space Weather and Astronomy | Data analysis and processing |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 253 | `alice-cai/lifeline` | Miscellaneous | Communication and Networking |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 254 | `amanchokshi/EMBERS` | Space Weather and Astronomy |  |  |  | Testing > Calibration Testing |
| 255 | `amandahagy/angular-ssl` | Non-Satellite/Non-Space Software |  |  |  |  |
| 256 | `ammyjutt/Aerial_Image_Segmentation` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 257 | `anatolianroverchallenge/rscp` | Ground Station and Communication | Ground station control and telemetry display |  |  | Tool > Satellite Communication Management Tool > Protocol Analysis |
| 258 | `andrewhsu/satellite-stitcher` | Satellite Image Processing and Analysis |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 259 | `angelinawan/star_tracker` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 260 | `anirudh458/DIP_project_Greenery_Cover` | Satellite Image Processing and Analysis | Image Segmentation | Vegetation and agriculture segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 261 | `ankurhalder/spaceotaku` | Miscellaneous | Application and Service |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 262 | `annanyavedala/Satellite-image-processing-Data-pipeline` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 263 | `annapav7/NO2-tropomi_prediction_analysis` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 264 | `aosivt/satellite-system` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 265 | `aosterwyk/satellite-shortcuts` | Ground Station and Communication | Documentation and educational resources |  |  | Tool > Visualization > Satellite Data Visualization |
| 266 | `apache/skywalking-satellite` | Non-Satellite/Non-Space Software |  |  |  |  |
| 267 | `apasto/PaBr19Accompanying` | Educational and Research Projects |  |  |  |  |
| 268 | `apekshaBudhkar/satellite-pose-estimation-pytorch` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 269 | `appelmar/CONAE_2022` | Educational and Research Projects | Workshop and tutorial materials | Remote sensing and geospatial analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 270 | `apurv9468/Sentinal-2-a-Code` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 271 | `arashkhavari/iot_communication` | Miscellaneous | Communication and Networking |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Communication Transmission |
| 272 | `arda-guler/orbitSim3D` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Simulation > Satellite Orbit Simulation |
| 273 | `aretselis/satellite-orbital-lifetime-diagrams-with-drama` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 274 | `arjnklc/D2D-Caching-Simulation` | Ground Station and Communication | Network simulation and performance analysis |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 275 | `ashollister/AttitudeSimulator` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Attitude Simulation |
| 276 | `association-rosia/flair-2` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 277 | `astrogeek2506/study_on_GAN` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 278 | `ateshuseyin/freeuamap-extension` | Miscellaneous |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 279 | `atqlong/sat-map` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 280 | `aubravo/earthgazer-old` | Satellite Image Processing and Analysis |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 281 | `aume1/SatelliteTracker` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 282 | `axellre/deforestation` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 283 | `ayushdabra/dubai-satellite-imagery-segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 284 | `ayushk7102/CNN-Satellite-Image-Classifier` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 285 | `banthia-pooja/Image_Processing_CNN` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 286 | `barbeau/awesome-gnss` | Ground Station and Communication | Documentation and educational resources |  |  | Dataset > Positioning Data |
| 287 | `baskiton/SatsDecoder` | Ground Station and Communication | Signal reception and decoding | Decoder |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 288 | `ben-oxley/satellite-detect` | Satellite Image Processing and Analysis | Data Access and Retrieval | Sentinel-specific (non-GEE) |  | Tool > Data Utility > Data Collection > Data Download |
| 289 | `benbarsdell/burned-area-viz` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 290 | `bethanwhite/wrf-cosp` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Simulation > Satellite System Simulation > External Interaction Simulation |
| 291 | `big-data-lab-umbc/big-data-deep-learning-4-satellite-data` | Educational and Research Projects | Data analysis and visualization projects |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 292 | `bishun945/rsutils` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 293 | `bjmcnabb/DMS_Climatology` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 294 | `boroju/aidl-upc-winter2024-satellite-imagery` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 295 | `bozso/orb_prop` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Simulation > Satellite Orbit Simulation |
| 296 | `braden-taack/Metis_Engineering_Project` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 297 | `brosenthal140/satellite-coverage-tracker` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Coverage Analysis |
| 298 | `brunokam/act-in-space` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 299 | `bwsi-hadr-2024/05-Rasters-and-satellite-imagery` | Educational and Research Projects | Workshop and tutorial materials | Remote sensing and geospatial analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 300 | `bwsi-hadr/05-Rasters-and-satellite-imagery` | Educational and Research Projects | Workshop and tutorial materials | Remote sensing and geospatial analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 301 | `caoymg/Clear-Vision` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 302 | `carlesmila/SEP-Mozambique` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 303 | `carolhmj/satvis` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 304 | `carter383/Satellites_Overhead` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 305 | `cbassa/apertif_satellites` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 306 | `cbassa/satellite_analysis` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 307 | `centre-for-humanities-computing/MoundDetection` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 308 | `cernohorsky/137MHz-BandPassFilter` | Ground Station and Communication |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 309 | `cfragoas/SatLink` | Ground Station and Communication | Link budget and communication system simulation |  |  | Tool > Satellite Communication Management Tool > Link Analysis |
| 310 | `chandradeoarya/checkroof` | Miscellaneous | Application and Service |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 311 | `chengduzhusiyu/Deep-Satellite-Image-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 312 | `chenzhaiyu/footprint-detection` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 313 | `cherry6804/Autonomous_Satellite_Navigation` | Satellite Mission Operations and Control |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 314 | `chinglamchoi/sunflower_team` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 315 | `chiragkhandhar/Aerial-Satellite-Imagery-Retrieval` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 316 | `chiragsamal/Understanding-Forest-from-Space` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 317 | `chompskigg/iSpace` | Educational and Research Projects |  |  |  | Tool > Visualization > Satellite Data Visualization |
| 318 | `chrestomanci/TV-Humax-Foxsat` | Miscellaneous |  |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 319 | `chrieke/awesome-satellite-imagery-datasets` | Satellite Data Infrastructure and Management |  |  |  | Dataset > Observation Data |
| 320 | `christian-korneck/livewallpaper_meteosat` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  |  |
| 321 | `clarkzjw/mmsys24-starlink-livestreaming` | Ground Station and Communication | Network simulation and performance analysis |  |  | Testing > System Performance Testing |
| 322 | `clementjue/Capstone-SpaceX_jue` | Educational and Research Projects | Course assignments and projects |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Scheduling |
| 323 | `cohensh96/Satellite-s-project` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Testing > Algorithm Effectiveness Testing |
| 324 | `colemanm/orbit` | Miscellaneous |  |  |  | Tool > Visualization > Satellite Data Visualization |
| 325 | `computational-sediment-hyd/ProcessingSatelliteData-on-JupyterNotebook` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 326 | `cooliscool/orbit-interpolator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Orbit determination from observations |  | Tool > Orbit Computation Tool > Orbit Determination |
| 327 | `corentin-dfg/Satellite-Image-Time-Series-Datasets` | Satellite Image Processing and Analysis |  |  |  | Dataset > Observation Data |
| 328 | `craam/RSTNPy` | Space Weather and Astronomy |  |  |  | Tool > Data Utility > Data Collection > Data Download |
| 329 | `cran/satres` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 330 | `crapbagaah/cubesat_varc` | Ground Station and Communication | Ground station control and telemetry display |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 331 | `csanfilippo/swift-sgp4` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 332 | `cubehub/pysattracker` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 333 | `czaloumi/fire-risk-analysis` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 334 | `dagoPA/change_detection` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 335 | `dariopavllo/road-segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 336 | `darkiron71/GOES-SATELLITE-IMAGES-RASPBERRYPI` | Ground Station and Communication | Signal reception and decoding |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 337 | `darribas/region_satellite` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 338 | `davpayne/SatOrbitParallel` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 339 | `dentistporkchop/GY7720_dissertation` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 340 | `dernasherbrezon/r2cloud` | Ground Station and Communication | Signal reception and decoding |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 341 | `dfjustforfun/OrbitTLE` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Analytical propagation using SGP4/TLE |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 342 | `dframirez-usmc/solar-segmentation` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 343 | `diegormsouza/automet` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 344 | `dirac-institute/starlink` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application |  | Tool > Visualization > Satellite Trajectory Visualization |
| 345 | `dsgelab/gmap-retrieval` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 346 | `dstolbert/CNNs-for-classifying-satellite-images-of-crops` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 347 | `dsuarezv/satellite-tracker` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 348 | `earth-genome/water-service` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 349 | `eatlas/CS_NESP-MaC-2-3_AIMS_Benth-Reflect` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Regression for continuous variable estimation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 350 | `ec429/constellation` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 351 | `efejzo20/CNN-Satellite-Image-Classification` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 352 | `efendioglu/SatelliteTracker` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application |  | Tool > Visualization > Satellite Trajectory Visualization |
| 353 | `egemenimre/satstuff` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 354 | `embeddednirvana/A-Rudimentary-RTOS-for-Satellite-Control` | Satellite Hardware and Embedded Systems | On-Board Computer and Core Avionics Software |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 355 | `emilylaiken/satellite-fairness-replication` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 356 | `emmanuel-londono/sat-beams-satellite-crawler` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 357 | `emurray99/Ciabatta` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 358 | `eric-erki/robosat` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 359 | `esertel/PanColorGAN-VHR-Satellite-Images` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 360 | `eyeabhi/SatelliteDataPlot` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Visualization > Satellite Data Visualization |
| 361 | `fares-soliman/sat2map` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 362 | `fbieberly/ORBCOMM-receiver` | Ground Station and Communication | Signal reception and decoding | Decoder |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 363 | `fescobar96/Tracking-Water-Levels-in-Satellite-Images` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 364 | `finnthedawg/DeepRoofs` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 365 | `firasjlassi/Accelerated-Satellite-image-denoising` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 366 | `fire2a/FireScars` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 367 | `fltuna/sm-l4d2-satellite-cannon` | Miscellaneous |  |  |  |  |
| 368 | `fmidev/weather-satellites-nwp-saf-aapp` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 369 | `folkenberg00/Simple-Orbital-Mechanical-System-Simulation-SOMSS` | Satellite Orbit and Constellation Simulation |  |  |  | Simulation > Satellite Orbit Simulation |
| 370 | `foxrip1/SatelliteSystem` | Satellite Mission Operations and Control | Ground Control and Operations |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 371 | `francisphamsd/satellite-tracker` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 372 | `fredliporace/cbers-on-aws` | Satellite Data Infrastructure and Management |  |  |  | Dataset > Observation Data |
| 373 | `frydolin/r-sat-rain` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 374 | `funcube-dev/go` | Ground Station and Communication | Signal reception and decoding | Decoder |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 375 | `gcgbarbosa/satellite-exploration` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Analytical propagation using SGP4/TLE |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 376 | `genna-clow/cesm_cosp_chlor` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 377 | `gershfeld/DisasterGAN` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 378 | `gici-uab/v2f_codec` | Ground Station and Communication | Data processing and utilities |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 379 | `gitter-badger/TRMM_blend` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 380 | `gladyskenyon/Satellite-Feature-Extraction-for-Housing-Sub-markets` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 381 | `grinje/AutoSatTracker` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 382 | `gtrainar/findStarlink` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 383 | `hahnchuljung/satellite-geosciences` | Miscellaneous |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 384 | `haighr/pbs-satellite` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 385 | `hazcoper/distributed_ground_station` | Ground Station and Communication | Signal reception and decoding |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 386 | `hazrmard/SatTrack` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 387 | `helvecioneto/goesgcp` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Collection > Data Download |
| 388 | `hermanmitish/satellite-analysis` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 389 | `hgreenstein/Starlink-Latency-Analysis` | Ground Station and Communication | Network simulation and performance analysis |  |  | Testing > System Performance Testing |
| 390 | `hibajamal/Futuristic_LANDSTAT_View` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 391 | `hoangtv1899/Flood_innudation` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 392 | `hollydinkel/space_econometrics` | Educational and Research Projects | Data analysis and visualization projects |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 393 | `holmdk/CloudCast` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 394 | `hsfl/artemis-hardware` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 395 | `hsfl/cosmos` | Satellite Mission Operations and Control | Ground Control and Operations |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 396 | `huazai2023/awesome-satellite-imagery-datasets` | Satellite Image Processing and Analysis |  |  |  | Dataset > Observation Data |
| 397 | `hwzhang2010/satellite_cesium` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 398 | `iamMihirT/mpi-satellite` | Satellite Image Processing and Analysis | Data Access and Retrieval | Sentinel-specific (non-GEE) |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 399 | `imen-cherif/Satellite-Tracking` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 400 | `inanulusoy/STcorr` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 401 | `irr-github/sat-data` | Satellite Data Infrastructure and Management |  |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 402 | `its-charan-here/SWIR---Satellite-Image-Reconstruction` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 403 | `itsDaiton/eurosat-image-classification` | Educational and Research Projects | Course assignments and projects |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 404 | `iullah1980/Bayesian-mixture-models` | Educational and Research Projects | Data analysis and visualization projects |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 405 | `ivanstan/tle-api` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 406 | `jackiryan/satellite_viewer` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 407 | `jacksparrow61/gps_location_from_ephemerisdata` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 408 | `jacobbieker/goes-gpm-weather-forecasting` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 409 | `jacopodl/Spark` | Miscellaneous | Communication and Networking |  |  |  |
| 410 | `jakiestfu/himawari.js` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Collection > Data Download |
| 411 | `james1236/satellite` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 412 | `jason-jxc/NASA-WorldWind` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 413 | `jayharper77/clamav-on-satellite6` | Miscellaneous | Configuration and Deployment |  |  |  |
| 414 | `jayrajsinh255/Satellite_Image_segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 415 | `jdingel/lights_to_cities` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 416 | `jdrag/astronomy` | Space Weather and Astronomy |  |  |  | Tool > Orbit Computation Tool > Orbit Determination |
| 417 | `jduffy93/Gaia_variable_star_classification` | Space Weather and Astronomy | Data analysis and processing |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 418 | `jerdavies/Tennis-Court-Detection` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 419 | `jgrss/geowombat` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 420 | `jhuang97/starlink-constellation-animation` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 421 | `jiefeng0109/SDANet` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 422 | `jiupinjia/gtav-sattellite-imagery-dataset` | Satellite Image Processing and Analysis |  |  |  | Dataset > Observation Data |
| 423 | `jkleiber/ship-identification` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 424 | `joonne/reaktor-orbital-challenge` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Scheduling |
| 425 | `jorag/deadwood` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 426 | `joshcroad/webgl-earth` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Data Visualization |
| 427 | `joyce0803/Satellite-Image-Segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 428 | `jremillard/images-to-osm` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 429 | `julianManning/SatDataRetriever` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 430 | `junha1125/Segmentation-for-satellite` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 431 | `justgameartik/Data-cross-with-gcn` | Space Weather and Astronomy | Data analysis and processing |  |  | Tool > Visualization > Satellite Data Visualization |
| 432 | `jwwthu/SDN-Satellite` | Educational and Research Projects |  |  |  | Dataset > Communication and Network Data > Network Operation Data |
| 433 | `jwwthu/Satellite-Network-Simulators` | Educational and Research Projects |  |  |  | Dataset > Communication and Network Data > Network Operation Data |
| 434 | `jylu2020/StarlinkTrajectoryVisualization` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 435 | `kakirastern/Kaggle-Clouds-Classification-2019` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 436 | `kamanberr/Ocean-Data-Download` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Collection > Data Download |
| 437 | `kd2bd/predict` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 438 | `kenzaxtazi/cloud-id` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 439 | `kfnx/Chinasat11-auto-tracking` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 440 | `kggreene/remote-sensing` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 441 | `kgurlaga/Satellite_classification` | Satellite Image Processing and Analysis | Image Classification | Traditional machine learning classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 442 | `khorrami1/Deep-Learning-for-segmentation-with-application-to-roof-detection-from-satellite-images` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 443 | `kkelwood/nwt-landsat` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 444 | `kkurniadi/ComplexDataStructures-ProjectOne` | Educational and Research Projects | Course assignments and projects |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 445 | `kleinicke/cINN_on_OCO2` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 446 | `koansys/sgp4` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Analytical propagation using SGP4/TLE |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 447 | `kofes/satellite_image_analyze` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 448 | `kohlivrinda/Flood-detection` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 449 | `koleshjr/AgriFieldNet-India-Challenge` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Crop Type Mapping and Classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 450 | `kprimetis/Large_Scale_Land_Cover_Mapping_with_Satellite_Imagery_and_CNN` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 451 | `kuijiang94/PECNN` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 452 | `kun9717/STIN-data-set` | Satellite Data Infrastructure and Management |  |  |  | Dataset > Communication and Network Data > Network Operation Data |
| 453 | `kunanba/damage-from-satellite-images` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 454 | `lalligagger/leo-coverage` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Simulation > Satellite Orbit Simulation |
| 455 | `laurencejackson/NeuralNets_MRAI` | Educational and Research Projects | Workshop and tutorial materials |  |  |  |
| 456 | `lfsimoes/probav` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 457 | `lheitman0/mining_SRGANs` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 458 | `liuminghao0830/understanding-cloud-organization` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 459 | `livcristi/CVDL_project` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 460 | `lizajka/Sattelite-communication` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 461 | `lmartinp/Spectrometer-GenSpect` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 462 | `logangutknecht/LEO-Sat-Scheduling-System` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 463 | `lucasnapomucena/satellite-draw` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 464 | `maanuluque/CansatSoftware2022` | Satellite Mission Operations and Control | Flight Software |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 465 | `maitreyakv/satellite-constellation-demo` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 466 | `manavkaushik/Poverty-Estimation-using-Satellite-Imagery-through-Deep-Learning-and-Transfer-Learning` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Regression for continuous variable estimation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 467 | `manhtranduy/OC-Matchup-Extraction` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 468 | `manweichan/SatLib` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 469 | `mapbox/nodata` | Satellite Image Processing and Analysis | Image Enhancement and Restoration |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 470 | `mapbox/robosat` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 471 | `mapbox/satellite-change-detect` | Satellite Image Processing and Analysis | Change Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 472 | `mapbox/sentinel-tiler` | Satellite Data Infrastructure and Management |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 473 | `mar-koz22/Park-NET-identifying-Urban-parks-using-multi-source-spatial-data-and-Geo-AI` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 474 | `marakew/skystar2` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 475 | `marini-rahumath/MCTS` | Satellite Mission Operations and Control | Ground Control and Operations |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 476 | `mat10599/QB_hackaton` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 477 | `mcuttler/CoastSat.islands` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 478 | `mdminhazulhaque/uping` | Non-Satellite/Non-Space Software | End-User Applications |  |  |  |
| 479 | `melissa135/deep_typhoon` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Regression for continuous variable estimation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 480 | `mgrinstein/STOP` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 481 | `micuami/SatelliteTuning` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Attitude Control |
| 482 | `mihirlele/satellite_provisioning_templates` | Miscellaneous | Unclassified or Insufficient Information |  |  | Dataset > Satellite Mission Data |
| 483 | `mirai-innovation/JCansat` | Educational and Research Projects |  |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 484 | `mkap007/GEE-Satellite_Imagery_Extraction` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Collection > Data Download |
| 485 | `mnofresno/url-scrapper-extension` | Miscellaneous |  |  |  |  |
| 486 | `mobikom/xn--90aogfdid.xn--90ae` | Miscellaneous | Unclassified or Insufficient Information |  |  |  |
| 487 | `modhd/macroecology_DeepLearning-treemodels` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 488 | `motapaolla/satellite-communication-simulator` | Ground Station and Communication | Link budget and communication system simulation |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 489 | `mpmontesb/SafeWay` | Miscellaneous | Application and Service |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 490 | `msacwendychan/NMEAtoKML` | Ground Station and Communication | Data processing and utilities |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 491 | `muchemicarol/satellite-image-data` | Environmental Monitoring and Earth Observation Applications | Fire Detection and Monitoring |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 492 | `mzakocs/libspacepacket` | Ground Station and Communication | Data processing and utilities |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 493 | `n0ahds/satellite-network-sim` | Ground Station and Communication | Network simulation and performance analysis |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 494 | `nasa-nccs-hpda/ilab-geoproc` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Collection > Data Download |
| 495 | `nathanv221/basicGPS` | Educational and Research Projects | Learning experiments and personal exploration |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 496 | `nauaneed/OrbitPropagator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Simulation > Satellite Orbit Simulation |
| 497 | `neelblabla/satellite_data_for_sustainable_consulting` | Environmental Monitoring and Earth Observation Applications | Air Quality and Atmospheric Composition |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 498 | `nelinory/WMC7-DishNetwork-Guide` | Ground Station and Communication | Documentation and educational resources |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 499 | `nfischer/satelliteTracker` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 500 | `nhatrinh-269/Automated_ETL_pipeline` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 501 | `njueyupeng/satellite` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 502 | `nmerlene/satmap` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 503 | `nneupane1/Satellite_data_python_remote_sensing` | Educational and Research Projects | Workshop and tutorial materials | Remote sensing and geospatial analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 504 | `nowshadhossian/inventoryGWT` | Non-Satellite/Non-Space Software | End-User Applications |  |  |  |
| 505 | `o-b-p/bracken-bashers` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 506 | `oresat/oresat-linux` | Satellite Hardware and Embedded Systems | On-Board Computer and Core Avionics Software |  |  | System Implementation > Hardware-related Systems > Integration Systems |
| 507 | `oscam-emu/oscam-gx` | Miscellaneous | Communication and Networking |  |  |  |
| 508 | `oygx210/openSatCon` | Satellite Mission Operations and Control | Flight Software |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Attitude Control |
| 509 | `patmejia/resunet-contrail` | Satellite Image Processing and Analysis | Image Segmentation | Cloud and atmospheric segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 510 | `paulinhacnn/Satellite_Image_Object_Detection` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 511 | `pbrotoisworo/py-beam-dimap` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 512 | `pcabreracamara/QTrigdoppler` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Communication Transmission |
| 513 | `pge679/Satellite_Calculations` | Ground Station and Communication | Link budget and communication system simulation |  |  | Tool > Satellite Communication Management Tool > Link Analysis |
| 514 | `phess/satellite6-deploy-ansible-role` | Miscellaneous | Configuration and Deployment |  |  |  |
| 515 | `philippmwirth/Predicting-Rain-from-Satellite-Images` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 516 | `pikvic/pyvecplotter_torch` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Testing > Algorithm Effectiveness Testing |
| 517 | `pmonta/iTelescope-satellite-planner` | Space Weather and Astronomy |  |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 518 | `pradakev/SatelliteScout` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 519 | `prashantssingh/launchpad` | Miscellaneous |  |  |  | Simulation > Constellation Simulation |
| 520 | `prathamesh223/Satellite-Image-Classification-Using-CNN` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 521 | `przemas11/Sat-Track` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 522 | `ptalon91/cnn-for-satellite-data` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 523 | `puria-radmard/satellite` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 524 | `pwalck/positioning_satellites` | Satellite Data Infrastructure and Management | Data Management and Storage |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 525 | `pyReef-model/RADWave` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 526 | `pyroscopegridding/pyroscopegridding.github.io` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 527 | `qinglibupt/Satellite-computing-dataset` | Satellite Hardware and Embedded Systems |  |  |  | Dataset > Satellite Mission Data |
| 528 | `qpe-y9d37y/awx_linux-lifecycle` | Non-Satellite/Non-Space Software |  |  |  |  |
| 529 | `qqq3/sensat2` | Satellite Image Processing and Analysis | Data Access and Retrieval | Sentinel-specific (non-GEE) |  | Tool > Data Utility > Data Collection > Data Download |
| 530 | `r-medina/lunarImpact` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Simulation > Satellite Orbit Simulation |
| 531 | `radio-satellites/auto-scheduler` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Scheduling |
| 532 | `radio-satellites/radio-satellites.github.io` | Ground Station and Communication | Documentation and educational resources |  |  | Tool > Visualization > Satellite Data Visualization |
| 533 | `rai-shi/NEILA-Ground_Station` | Ground Station and Communication | Ground station control and telemetry display |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 534 | `ralphgutz/satellite-tracker` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 535 | `reizio/source` | Miscellaneous | Unclassified or Insufficient Information |  |  |  |
| 536 | `reututy/SatelliteCSharp` | Satellite Mission Operations and Control | Flight Software |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 537 | `rfernand387/SL2P-CCRS` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Regression for continuous variable estimation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 538 | `rhasspy/rhasspy-satellite` | Miscellaneous | Configuration and Deployment |  |  |  |
| 539 | `rijul10/Semantic-Segmentation-of-Satellite-Images` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 540 | `rkbauer/R_Package_oceanmap` | Satellite Image Processing and Analysis | Visualization and Interactive Tools |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 541 | `rkcosmos/Satellite-Kaggle` | Satellite Image Processing and Analysis | Image Segmentation | General-purpose segmentation frameworks |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 542 | `rludwick/Starlink` | Ground Station and Communication | Link budget and communication system simulation |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Communication Transmission |
| 543 | `rogerxujiang/dstl_unet` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 544 | `romajoshi17/Satellite_Images_to_Maps` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 545 | `roshantariq/Nowcasting-Convective-Rainfall-in-West-Africa-using-ConvLSTM` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 546 | `rtculberg/GEEImageProcessing` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 547 | `ryankemmer/Landsat-TimeLapser` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | Tool > Visualization > Satellite Data Visualization |
| 548 | `s17465ravindu/Detect_deforestation_using_satellite_images` | Environmental Monitoring and Earth Observation Applications | Land Cover and Land Use |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 549 | `sachatholl/MyDDENet` | Ground Station and Communication | Ground station control and telemetry display |  |  | Tool > Satellite Communication Management Tool > Protocol Analysis |
| 550 | `sadique-adnan/Benchmarking-and-DNN-compression-on-Satellite-Images` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 551 | `saif-sohail/curly-succotash` | Miscellaneous | Unclassified or Insufficient Information |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 552 | `salbaroudi/SatelliteOrbitVisualizer` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 553 | `salmamuhammede/Water-Segmentation-of-Satellite-images-U-NET-Cellula-computer-vision-task-` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 554 | `sandhintivr/planet-amazon` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 555 | `sanjay-mc21/Region-Connectivity` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 556 | `sanya008/fermi-swift-comp` | Space Weather and Astronomy | Data analysis and processing |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 557 | `sarachaourar/YOLOv8-Based-Car-Detection-on-Satellite-Images` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 558 | `sarahcd7/satellite-anomaly-detection` | Satellite Mission Operations and Control |  |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 559 | `sat-utils/sat-fetch` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 560 | `satellite-image-deep-learning/datasets` | Satellite Data Infrastructure and Management |  |  |  | Dataset > Observation Data |
| 561 | `savitore/STEAM-Celestial-Satellite-tracker-in-real-time` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 562 | `sbera7/SRGAN-for-enhancing-satellite-images` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 563 | `sbh2ch/GOCI_Observation_Application` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 564 | `scdaniels/vbox-kickstart` | Miscellaneous | Configuration and Deployment |  |  |  |
| 565 | `scivision/satkml` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 566 | `sctlcd/threejs-first-app` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 3D Globe and Scene Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 567 | `seakers/matlab-spacecraft-design` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | Simulation > Satellite Environment Simulation |
| 568 | `sefalab/Spatial_Project` | Satellite Image Processing and Analysis | Image Classification |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 569 | `sentinel-hub/sentinelhub-js` | Satellite Image Processing and Analysis | Data Access and Retrieval | Sentinel-specific (non-GEE) |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 570 | `serhatcanaerospace/satellite-orbit-simulation` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Simulation > Satellite Orbit Simulation |
| 571 | `shakasom/Deep-Learning-for-Satellite-Imagery` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 572 | `shiroinekotfs/SatelliteTracker` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Orbit Computation Tool > Orbit Propagation
/ Tool > Visualization > Satellite Trajectory Visualization |
| 573 | `shirsh10mall/Defense-Meteorological-Satellite-Program-DMSP---Particle-Precipitate-Flux-Prediction-Mesoscale-` | Space Weather and Astronomy | Data analysis and processing |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 574 | `shivangi013/Satellite-Control-System` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | Simulation > Satellite Orbit Simulation |
| 575 | `shixi2ng/Satellite_RS_process_module` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Utility and general-purpose analysis |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 576 | `shobhan-dash/SmartOrbit` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Orbit Simulation |
| 577 | `shoebahmedadeel/Design-of-Plasma-Thruster` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite Mission Management |
| 578 | `shrey423/Land-Use-and-Land-Cover-LULC-Classification-Using-Deep-Learning` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | ResNet and variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 579 | `shrhrw/CommunicationsProtocol` | Ground Station and Communication | Ground station control and telemetry display |  |  | Tool > Satellite Communication Management Tool > Protocol Analysis |
| 580 | `shroglck/Rl-for-satellite-control` | Satellite Mission Operations and Control | Simulation and Modeling |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 581 | `shrutimary15/Ship-detection-in-satellite-images` | Satellite Image Processing and Analysis | Object Detection | Vehicles |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 582 | `siddarth99/Satellite-Database-Management-System` | Satellite Data Infrastructure and Management | Data Management and Storage |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 583 | `silent-rookie/Dynamic_Load_Balancing_Routing_Algorithm` | Ground Station and Communication | Network simulation and performance analysis |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Communication Transmission |
| 584 | `simonpf/speed` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 585 | `sjmalice/Satellites` | Miscellaneous | Visualization and Mapping |  |  | Tool > Visualization > Satellite Data Visualization |
| 586 | `smzk20000601-pixel/ConSwarm` | Satellite Orbit and Constellation Simulation | Constellation and Network Simulation | Network simulation and protocol evaluation |  | Testing > System Performance Testing |
| 587 | `sohaila-ahmed3011/Artificial-Satellite-Stabilization` | Satellite Orbit and Constellation Simulation | Attitude Control and Dynamics |  |  | Simulation > Satellite Orbit Simulation |
| 588 | `sophia-kyr/PHYSHackthon2023` | Satellite Orbit and Constellation Simulation |  |  |  | Simulation > Satellite Orbit Simulation |
| 589 | `spacelab-ufsc/edc-power-adapter` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Control Systems > Satellite Bus Control |
| 590 | `spacelab-ufsc/obdh2` | Satellite Mission Operations and Control | Flight Software |  |  | System Implementation > Hardware-related Systems > Onboard Data Handling Systems |
| 591 | `spacemig/satellite-simulator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Analytical propagation using SGP4/TLE |  | Simulation > Satellite Orbit Simulation |
| 592 | `ssquilla/Earth_Observing_Satellites_benchmarks` | Satellite Mission Operations and Control |  |  |  | Dataset > Satellite Mission Data |
| 593 | `stanford-ssi/samwise-payload-software` | Satellite Hardware and Embedded Systems |  |  |  | System Implementation > Hardware-related Systems > Onboard Data Handling Systems |
| 594 | `stevefoga/satellite-rsr` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | Tool > Visualization > Satellite Data Visualization |
| 595 | `sthompson717/Classification-of-Aircraft-and-Watercraft-in-Satellite-Images` | Satellite Image Processing and Analysis | Image Classification | Convolutional Neural Network (CNN) based classification | Standard CNN (custom or basic architectures) | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 596 | `sukeshan/Satellite-Image-Segmentaion` | Satellite Image Processing and Analysis | Image Segmentation | Building and infrastructure segmentation | Building and Rooftop Segmentation | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 597 | `sumedh-shenoy/road-satellite-image-generation` | Satellite Image Processing and Analysis | Image-to-Image Translation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 598 | `sunmck/kruger_eia` | Environmental Monitoring and Earth Observation Applications | Vegetation and Agriculture | Vegetation Index Analysis and Monitoring |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 599 | `sunrise125/Satellites-Orbits` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Orbit determination from observations |  | Tool > Orbit Computation Tool > Orbit Determination |
| 600 | `syedmisbah/Satellite-Orbit-Simulator` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Numerical propagation from orbital elements |  | Simulation > Satellite Orbit Simulation |
| 601 | `tarunkatariaonline/SatelliteLocationTracker-TLELocationTracker-Backend` | Satellite Orbit and Constellation Simulation | Data Services and Libraries |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 602 | `tatooin6/geo-imagery` | Satellite Image Processing and Analysis | Visualization and Interactive Tools | Web Applications |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 603 | `thaspius/satellite-data` | Satellite Data Infrastructure and Management | Data Management and Storage |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Independent Processing |
| 604 | `tinajs/tina-redux` | Non-Satellite/Non-Space Software |  |  |  |  |
| 605 | `tobyweed/satellite_data` | Satellite Data Infrastructure and Management | Data Processing and Analysis |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 606 | `tomasferrerb/SatelliteProtocol` | Ground Station and Communication | Link budget and communication system simulation |  |  | Tool > Satellite Communication Management Tool > Protocol Analysis |
| 607 | `tomvdb/satellite-server` | Ground Station and Communication | Satellite tracking and antenna pointing |  |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 608 | `trailbehind/DeepOSM` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 609 | `tralie/GPStracks` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | Tool > Visualization > Satellite Trajectory Visualization |
| 610 | `trebonian/track` | Satellite Orbit and Constellation Simulation | Real-Time Tracking and Pass Prediction |  |  | Tool > Satellite Spatial Analysis Tool > Satellite Geolocation Analysis |
| 611 | `trishla18/Satellite-imagery-using-U-Net` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 612 | `txpost/mapshot` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Collection > Data Retrieval |
| 613 | `tytrusty/AR-Satellite` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 614 | `uditsangule/Building_Car_Detector_ISPRS` | Satellite Image Processing and Analysis | Image Segmentation | Multi-class semantic segmentation for general land features | U-Net variants | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 615 | `va7eex/Pi_WXRX` | Ground Station and Communication | Signal reception and decoding |  |  | System Implementation > Hardware-related Systems > Control Systems > Communication Signal Control |
| 616 | `vahidjfr/Satellite-Link-Budget-Beamforming-and-Multi-beam-Coverage` | Ground Station and Communication | Link budget and communication system simulation |  |  | Tool > Satellite Communication Management Tool > Link Analysis |
| 617 | `vaishalis27/Disaster-Risk-Monitoring-Using-Satellite-Imagery` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 618 | `vdevauxchupin/Satellite_Downloader` | Satellite Image Processing and Analysis | Data Access and Retrieval |  |  | Tool > Data Utility > Data Collection > Data Download |
| 619 | `vibes0408/SIH-Project` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing
/ Dataset > Observation Data |
| 620 | `virtual-labs/Virtual-Satellite-Image-Processing-and-Analysis-Laboratory` | Educational and Research Projects |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 621 | `vishalvrv9/multi-modal-weather-forecasting` | Environmental Monitoring and Earth Observation Applications | Weather and Climate |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 622 | `vitesh-2002/Google-Earth-Maps` | Miscellaneous | Visualization and Mapping |  |  | Tool > Data Utility > Data Processing > Non-Imagery Processing > Scenario-Specific Processing |
| 623 | `wallacegferreira/omdena_bhopal_satellite` | Environmental Monitoring and Earth Observation Applications | Water Resources |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 624 | `webrian/CloudlessAtlas` | Satellite Image Processing and Analysis |  |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 625 | `wri/mmdetection-satellite-dinov2` | Satellite Image Processing and Analysis | Object Detection |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 626 | `wvenialbo/GOES-DL` | Satellite Data Infrastructure and Management | Data Acquisition and Download |  |  | Tool > Data Utility > Data Collection > Data Download |
| 627 | `wx3eng/dotlookup` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | 2D Map and Chart Visualization |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 628 | `xjx00/sgp4_sat_tracker` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination | Analytical propagation using SGP4/TLE |  | System Implementation > Mission-related Systems > Satellite Control Systems > Satellite Tracking |
| 629 | `yash3972/Warning_System` | Environmental Monitoring and Earth Observation Applications |  |  |  | Tool > Visualization > Satellite Data Visualization |
| 630 | `yashvakil/orchard-segmentation` | Satellite Image Processing and Analysis | Image Segmentation | Vegetation and agriculture segmentation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 631 | `yasserius/satellite_image_tinhouse_detector` | Satellite Image Processing and Analysis | Object Detection | Buildings and Infrastructure |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 632 | `ybenkaci/Multibeam-satellite-system-simulator` | Ground Station and Communication | Link budget and communication system simulation |  |  | Simulation > Satellite System Simulation > Internal Subsystems Simulation |
| 633 | `yhhjo/OverpassR` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | System Implementation > Mission-related Systems > Satellite-Ground Systems > Satellite-Generated Data Management |
| 634 | `yigithanks/Satellite-Imagery-Regression-Precision-Mapping-with-Machine-Learning` | Satellite Image Processing and Analysis | Specialized Analysis and Prediction | Regression for continuous variable estimation |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 635 | `yihsuancheng/HRVIP_InspectionSatelliteSoftware` | Satellite Mission Operations and Control |  |  |  | Testing > Algorithm Effectiveness Testing |
| 636 | `yoachim/satellite_collisions` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 637 | `youneselha/OFDM` | Ground Station and Communication | Link budget and communication system simulation |  |  | Tool > Satellite Communication Management Tool > Signal Analysis |
| 638 | `yusuke-takase/Falcons.jl` | Satellite Orbit and Constellation Simulation | Mission Analysis and Planning |  |  | Simulation > Satellite System Simulation > External Interaction Simulation |
| 639 | `yzhan-met/ensat_reproj` | Satellite Image Processing and Analysis | Data Access and Retrieval | Other specific satellite/source |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |
| 640 | `yzyly1992/SSSwin` | Satellite Image Processing and Analysis | Image Segmentation |  |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Specific Processing |
| 641 | `zac717/Phase_1_idependent_project` | Educational and Research Projects | Course assignments and projects |  |  | Tool > Visualization > Satellite Trajectory Visualization |
| 642 | `zackhsi/zackhsi` | Miscellaneous | Configuration and Deployment |  |  |  |
| 643 | `ziyuwangg/Starlink` | Satellite Orbit and Constellation Simulation | Visualization and 3D Rendering | Dashboard and Data-Driven Application | Web-based Interactive Visualization | Tool > Visualization > Satellite Trajectory Visualization |
| 644 | `zplzmzmpl/satellite-position-and-doppler-shift-calculation-through-satellite-ephemeris` | Satellite Orbit and Constellation Simulation | Orbit Propagation and Determination |  |  | Tool > Orbit Computation Tool > Orbit Propagation |
| 645 | `ztubb/sat_telem_project` | Satellite Data Infrastructure and Management |  |  |  | System Implementation > Mission-related Systems > Communication and Network Systems > Signal Processing |
| 646 | `zxyl1003/dtgan` | Satellite Image Processing and Analysis | Image Enhancement and Restoration | Super-Resolution |  | Tool > Data Utility > Data Processing > Imagery Processing > Scenario-Independent Processing |

## 四、ATLAS 一级分支 × 原表顶层类别

原表的一级（`Tool` / `System Implementation` / `Simulation` / `Dataset` / `Testing` / `Conceptual Design`）是**按产物类型**分的，ATLAS 的一级是**按功能领域**分的，两者是正交的。

| 原表顶层 | Ground Station and Communication | Satellite Image Processing and Analysis | Satellite Orbit and Constellation Simulation | Satellite Mission Operations and Control | Environmental Monitoring and Earth Observation Applications | Satellite Data Infrastructure and Management | Educational and Research Projects | Space Weather and Astronomy | Satellite Hardware and Embedded Systems | Miscellaneous | Non-Satellite/Non-Space Software | 合计 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tool | 26 | 186 | 72 | 1 | 70 | 26 | 32 | 11 | 1 | 22 | 0 | 447 |
| System Implementation | 20 | 1 | 13 | 13 | 3 | 5 | 3 | 0 | 19 | 9 | 0 | 86 |
| Simulation | 6 | 0 | 29 | 6 | 1 | 0 | 1 | 0 | 0 | 3 | 0 | 46 |
| (空) | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 20 | 11 | 34 |
| Dataset | 2 | 3 | 0 | 1 | 0 | 5 | 3 | 0 | 1 | 3 | 0 | 18 |
| Testing | 4 | 2 | 3 | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 12 |
| Conceptual Design | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 0 | 3 |
