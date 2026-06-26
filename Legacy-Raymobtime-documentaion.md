# Welcome to the Raymobtime dataset description!

[Raymobtime](https://www.lasse.ufpa.br/raymobtime/) is a collection of ray-tracing datasets for wireless communications, that can be accessed [here](https://nextcloud.lasseufpa.org/s/7FrX2883E4yorbB). It considers scenarios with mobility and time evolution, for consistency over time, frequency and space. We have used Remcom’s Wireless Insite for ray-tracing and the open source Simulator of Urban Mobility (SUMO) for mobility simulation (of vehicles, pedestrians, drones, etc). We also use Cadmapper and Open Street Map to simplify importing realistic outdoor scenarios. For more details, please check our [publications](https://www.lasse.ufpa.br/raymobtime/).

### In order to use the Raymobtime datasets/codes or any (modified) part of them, please cite this paper:

A. Klautau, P. Batista, N. Gonzalez-Prelcic, Y. Wang and R. W. Heath, [“5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning”](https://ieeexplore.ieee.org/document/8503086) in 2018 Information Theory and Applications Workshop (ITA).

### In order to use the Raymobtime LIDAR datasets/codes or any (modified) part of them, please cite this paper:

A. Klautau, N. González-Prelcic and R. W. Heath, “LIDAR Data for Deep Learning-Based mmWave Beam-Selection” in IEEE Wireless Communications Letters.

# Methodology

Raymobtime is a simulation methodology developed to create realistic datasets for communication systems, especially millimeter (mmWave) MIMO systems, which uses a traffic simulator and ray-tracing (RT) [1,2]. The 3D scenario is exported from Cadmapper [3], and imported to Wirelles InSite [4]. The traffic simulation is made using SUMO [5], combining the information from the Cadmapper 3D model and location of streets from OpenStreetMaps [6].

After the so-called "base" scenarios files are generated with the static objects that compose the 3D scene, the mobile objects are continuously re-positioned for each scene, over the duration of an episode. All the files and their path are informed to the orchestrator Python code in file "config.py". The process of simulation executed according to the loop of the flowchart below.

![5GM data generation process](https://github.com/lasseufpa/Raymobtime/blob/master/documentation/flowchart.png)

# Scenes and Episodes

To organize the placement procedure of the mobile objects (vehicles, pedestrians, drones, etc.) in simulations, Raymobtime uses the concepts of "episodes" and "scenes", as shown in Figure 2. An episode is composed by sequential scenes ("snapshots"). At the beginning of an episode, the given number (say 10) of receivers are associated (positioned) to randomly selected cars (when the receivers are on top of vehicles), drones or fixed buildings (when we simulate fixed wireless systems), etc. These individual receivers play the role of user equipment and receive a number that identifies them until the end of the episode, even if they change position. In other words, within an episode, receiver 3 will be always the same vehicle or building. But at the end of the episode, a new random selection takes place, and the receivers will be different from the ones in the previous episode. 

Over the duration of an episode, the scenes are extracted by periodic sampling based on the specified sampling interval Ts (say, Ts = 0.1 seconds). The smaller Ts, the more similar are consecutive scenes within an episode and, consequently, the more correlated are the communication channels of a given receiver along with the scenes (over the discretized time imposed by Ts). But when a new episode starts, if the receivers are mobile users, then the channel of a given receiver (say receiver 3) is potentially very different from the receiver with the same number in the previous episode. In other words, in datasets "mobile-type", the vehicle corresponding to receiver 3 will change every episode, but not along the scenes within an episode. If the receivers are in fixed positions ("fixed-type"), then their position is the same over all episodes (in this case, receiver 3 will be in a fixed position for all episodes and scenes). We use different episodes to give to have more diverse situations, and we use Ts to control the time scale of the simulation, and enable investigating algorithms such as MIMO channel tracking.

![scenes and episodes organization](https://github.com/lasseufpa/Raymobtime/blob/master/documentation/scenes_and_episodes.png)

All mobility is based on SUMO simulation parameters (speed, acceleration, ...).

In s001 to s006, the fixed receivers are placed on top of buildings or mounted on buildings’ walls. They do not have any mobility.
s000 and s007 to s009, the mobile receivers were placed on top of vehicles that are moving along with the episode. Important: when the receivers are mobile some will eventually leave the analysis area (the street, etc.), and will correspond to "invalid" communication channels. The associated source code indicates how we identify invalid channels in the Raymobtime files.

# Structure of the Raymobtime datasets

### Ray-Tracing Data

**File Name Format**: ray_tracing_data_"**simulation ID**"_carrier"**Frequency**"
 
Example: ray_tracing_data_s008_carrier60GHz

| Archive type | Archive format	| Order of path parameters |
|---|---|---|
| HDF5 | 4D structure<br>[number of scenes, number of TX RX pairs, maximum number of rays (paths), number of storage path parameters] | 1. Received power (dBm)<br>2. Time of arrival (seconds)<br>3. Elevation angle of departure (degrees)<br>4. Azimuth angle of departure (degrees)<br>5. Elevation angle of arrival (degrees)<br>6. Azimuth angle of arrival (degrees)<br>7. Flag ‘1’ for a line of sight ray, and ‘0’ for non line of sight<br>8. Ray phase (degrees) |

**OBS 1:** The ray phase is available ONLY in simulations that used Wireless Insite (WI) 3.3 Version or superior. The p2m files generated by WI 3.2 do not include the ray phase information. Therefore, the hdf5 files of WI 3.2 have one less parameter than the ones obtained with WI 3.3. When using a WI 3.2 dataset, one typically generates a random phase to play the role of the ray phase.

**OBS 2:** Some Raymobtime datasets (s008 and s009) of "mobile-type" also contain an extra parameter, corresponding to the orientation of the vehicle, indicated as the angle that the main axis of the vehicle 3D object has with respect to the Y-axis. Knowing this angle is important to properly place the antenna, which requires knowing whether the vehicle is facing North, South, etc.

### Lidar data

**File Name Format**: lidar_data_"**simulation ID**"
 
Example: lidar_data_s008

| Archive type | Archive format	| Details |
|---|---|---|
| NPZ | 4D structure<br>[Max number of TX/RX pairs in episode, PCD(X, Y, Z)] | PCD(X, Y, Z) - Uniform quantized representation|

### Beam data

**File Name Format**: beam_data_"**simulation ID**"
 
Example: beam_data_s008

| Archive type | Archive format	| Details |
|---|---|---|
| NPZ | 3D structure<br>[Valids channels, Tx Codebook, Rx Codebook] | Describe codebook |

### Matrix channel data

**File Name Format**: matrix_channel_data_"**simulation ID**"
 
Example: matrix_channel_data_s008

| Archive type | Archive format	| Details |
|---|---|---|
| NPZ | 4D structure<br>[Number of channels, Number of antennas in the receiver (Nr), Number of antennas in the transmitter (Nt), Number of subcarriers in wideband channel model (Nc)] | For default, we provide the MIMO channel with these parameters: Nr(8), Nt(8), Nc(1), in spatial domain, using ULA model  |

### Image data

**File Name Format**: image_data_"**simulation ID**"
 
Example: image_data_s008

| Archive type | Archive format	| Details |
|---|---|---|
| PNG | RGB images, Size(1280X720) | Images provides by 3 cameras placed in the base station, with 60º angulation |

### GPS user info data

**File Name Format**:  CoordVehiclesRxPerScene_"**simulation ID**"
 
Example: CoordVehiclesRxPerScene_s008

| Archive type | Archive format	| Details |
|---|---|---|
| CSV | 9 columns<br>[Val,EpisodeID,SceneID,VehicleArrayID,VehicleName,x,y,z,LOS] | 1. Val(Channel Valid[V] or Invalid[I])<br> 2. EpisodeID(Int)<br> 3.SceneID(Int)<br> 4.VehicleArrayID(Number of the Rx in the Vehicle)<br>5. VehicleName(Example: flow1.2)<br>6.X(Float - Coordinate )<br>7.Y(Float - Coordinate)<br>8.Z(Float - Coordinate)<br>9.LOS ( Line of Sight - True(1), False(0) |


# Datasets with only ray-tracing (no LIDAR, etc.)

| Dataset name | 3D scenario | Frequency | Number of receivers and type | Time between scenes | Time between episodes | Number of episodes | Number of scenes per episode | Number of valid channels |
|  ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
| s000  | Rosslyn | 60GHz | 10 Mobile | 100 ms | 30 s | 116 | 50 | 41K |
| s001  | Rosslyn | 2.8; 5 GHz | 10 Fixed | 5 ms | 37 s | 200 | 10 | 20K |
| s002 | Rosslyn | 2.8; 60 GHz | 10 Fixed | 1 s | 3 s | 1800 | 1 | 18K |
| s003  | Rosslyn | 2.8; 5 GHz | 10 Fixed | 1 ms | 35 s | 200 | 10 | 20K |
| s004  | Rosslyn | 60 GHz | 10 Mobile | 1 s | 30 s | 5000 | 1 | 35K |
| s005  | Rosslyn | 2.8; 5 GHz | 10 Fixed | 10 ms | 35 s | 125 | 80 | 100K |
| s006  | Rosslyn | 28; 60 GHz | 10 Fixed | 1 ms | 35 s | 200 | 10 | 20K |

# Paired datasets with ray-tracing and LIDAR

| Dataset name | 3D scenario | Frequency | Number of receivers and type |  Time between scenes | Time between episodes | Number of episodes | Number of scenes per episode | Number of valid channels |
|  ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| s007  | Beijing | 2.8; 60 GHz | 10 Mobile| 1 s | 5 s | 50 | 40 | 15K |
| s008  | Rosslyn | 60GHz | 10 Mobile | 0.1 s | 30 s | 2086 | 1 | 11K |
| s009  | Rosslyn | 60GHz | 10 Mobile | 0.1 s | 30 s | 2000 | 1 | 10K |

# Position of transmitters
The position (x,y,z) of the base station (the transmitter Tx for downlink) are (746.0, 560.0, 4.0) for the Rosslyn datasets and (244.311744, 316.4967839, 10) for Beijing, respectively.

# Position of fixed receivers

![Rosslyn](https://github.com/lasseufpa/Raymobtime/blob/master/documentation/rosslyn.png)

![Beijing](https://github.com/lasseufpa/Raymobtime/blob/master/documentation/beijing.PNG)

# Characteristics of simulations

Sumo Rosslyn:Max vehicles speed 17.8 m/s
Car acceleration:3 m/s²
Car deceleration:4.5 m/s²
Bus acceleration:2 m/s²
Bus deceleration:4 m/s²
Truck acceleration: 2 m/s²
Truck deceleration:4 m/s²

Sumo Beijing:Max vehicles speed 17.8 m/s
Car acceleration:3 m/s²
Car deceleration:4.5 m/s²
Bus acceleration:3 m/s²
Bus deceleration:4 m/s²
Truck acceleration: 2.5 m/s²
Truck deceleration:4 m/s²


S001: 
2.8GHz/5GHz
Insite version: 3.2
Max number of rays: 100
Difuse scatering: No

S002:
2.8GHz/60GHz
Insite version: 3.2
Max number of rays: 100
Difuse scatering: 2.8GHz-No / 60GHz-Yes

S003:
2.8GHz/5GHz
Insite version: 3.2
Max number of rays: 100
Difuse scatering: No

S004:
2.8GHz/5GHz
Insite version: 3.2
Max number of rays: 25
Difuse scatering: No

S005:
2.8GHz/5GHz
Insite version: 3.3
Max number of rays: 100
Difuse scatering: No

S006:
2.8GHz/60GHz
Insite version: 3.3
Max number of rays: 100
Difuse scatering: 2.8GHz-No / 60GHz-Yes

S007:
60GHz
Insite version: 3.3
Max number of rays: 100
Difuse scatering: Yes

s008:
60GHz
Insite version: 3.2
Max number of rays: 100
Difuse scatering: Yes
Lidar data: Yes

s009:
60GHz
Insite version: 3.3
Max number of rays: 100
Difuse scatering: Yes
Lidar data: Yes

# References

1. A. Klautau, P. Batista, N. Gonzalez-Prelcic, Y. Wang and R. W. Heath, [“5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning”](https://ieeexplore.ieee.org/document/8503086). ITA, 2018.

2. Oliveira, A., Dias, M. Trindade, I. Klautau, A. "Ray-Tracing 5G Channels from Scenarios with Mobility Control of Vehicles and Pedestrians." XXXVII Simpósio brasileiro de telecomunicações e processamento de sinais. SBRT, 2019.

3. Brandon, Liu. Cadmapper: Transform data to CAD files. [S. l.], 2013. Available: https://cadmapper.com/. Accessed on: 8 nov. 2019.

4. REMCOM. Wireless InSite: Electromagnetic Simulation Software. [S. l.], 2019. Available: https://www.remcom.com/. 

5. Daniel Krajzewicz, Jakob Erdmann, Michael Behrisch, and Laura Bieker. Recent Development and Applications of SUMO - Simulation of Urban MObility. International Journal On Advances in Systems and Measurements, 5 (3&4):128-138, December 2012.

5. OPENSTREETMAPS: Open source world map. [S. l.], 2004. Available: https://www.openstreetmap.org/.  Accessed on: 08/11/2019
