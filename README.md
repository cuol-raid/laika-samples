# Laika (samples)

laika simulates drones, their lidar, cameras, IMU and GPS. This package runs it with one PX4 autopilot (software in the loop) per drone, from the published Docker images. You describe the scene and the drones in a manifest (a JSON file) and fly them with QGroundControl, PX4's own commands, MAVLink or ROS 2.


## Setup

Users of the software will be emailed credentials and license keys.


To setup the software: (assuming a Linux or WSL environment)

1. Ensure [Docker Engine](https://docs.docker.com/engine/install/) is installed.

    If using an NVIDIA GPU, please additionally install `nvidia-container-toolkit` and then run `sudo nvidia-ctk runtime configure --runtime=docker`.

2. Clone this [Git](https://git-scm.com/) repository (eg using a terminal):

    `git clone https://github.com/cuol-raid/laika-samples`

    and navigate to the cloned path.

3. Create a `license` folder and place inside the following license files received via email:
    - `client.crt`
    - `client.key`
    - `root.crt`

4. Log into the Docker registry using the command provided via email.

5. Fetch the docker images by running the following command:

    `./laika-sitl pull --ros`

6. Download simulation assets by running the following command:

    `./laika-sitl fetch-assets`


7. Ready! You can test your installation by running a sample manifest (see below)\


## Running simulations

Sample manifests are provided which can be modified to suit your requirements. These can be executed using the following format

```shell
./laika-sitl run (path to manifest) [--ros] [--viewer]
```
e.g. to run the scenario 2 sample with two drones, a ROS2 Humble bridge and a viewer window:

```shell
./laika-sitl run examples/scenario2_double.json --ros --viewer
```

## ROS Integration

When running the simulator, the `--ros` flag can be added:

```shell
./laika-sitl run examples/scenario2_single.json--ros
```

This will start a ROS node publishing data from the simulated drones as well as a MicroXRCE-DDS agent node connected to each drone's simulated PX4 flight controller.

> Please note that this currently uses ROS2 Humble.

The ROS domain ID can be set as normal using the environment variable `ROS_DOMAIN_ID`.

Each drone will publish namespaced topics to the given domain ID. Each drone's namespace is its manifest name with `-` replaced by `_`, so
`drone-one` publishes under `/drone_one`.

The following topics are currently published:


| Topic | Type |
|---|---|
| `/clock` | `rosgraph_msgs/Clock` |
| `/<ns>/ouster/points` | `sensor_msgs/PointCloud2` (best effort) |
| `/<ns>/ouster/imu` | `sensor_msgs/Imu` |
| `/<ns>/ouster/metadata` | `std_msgs/String`, latched |
| `/<ns>/ground_truth/odom` | `nav_msgs/Odometry` |
| `/<ns>/gps/fix`, `/<ns>/gps/vel` | `sensor_msgs/NavSatFix`, `geometry_msgs/TwistWithCovarianceStamped` |
| `/<ns>/camera_front/image_raw`, `/<ns>/camera_up/image_raw` | `sensor_msgs/Image`, rendered only while subscribed to (best effort) |
| `/<ns>/camera_*/camera_info` | `sensor_msgs/CameraInfo`, latched |
| `/<ns>/fmu/out/...`, `/<ns>/fmu/in/...` | `px4_msgs`, PX4's own topics |

##### Notes

- **Sim time.** Every timestamp is in simulation time, so run subscribers
  with `use_sim_time:=true`.
- **Best-effort QoS.** Point clouds and images are best effort, so set RViz
  displays to Best Effort.