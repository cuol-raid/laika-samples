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