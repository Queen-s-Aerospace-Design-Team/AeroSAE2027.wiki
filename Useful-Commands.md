# Useful Commands
Commands we've found to be useful.

# Building your ROS packages with `colcon build`

Every time you edit or create new ROS packages, you must build them using **`colcon build`**. Once again, ROS packages are held in the `src` directory under `AEAC2026/ros_ws` and `colcon build` will build all packages under the `src` directory from which you called it. Navigate to your ROS workspace directory and run:

```bash
cd ~/AEAC2026/ros_ws
colcon build # This will create an install/, build/, and log/ directory
```

Now your packages are built and can then be 'sourced' with the command:

```bash
source install/setup.sh
```

OR

```bash
sros # an alias for 'source install/setup.sh'
```

# Running a node

1. Ensure you have built the package that contains the nodes you are trying to run. 