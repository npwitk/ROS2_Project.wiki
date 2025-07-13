# ROS2 Vision System for Rescue Robotics - Quick Wiki

## Overview
A distributed vision processing system built with ROS2 that simulates victim detection for rescue robotics scenarios. The system consists of two main components: a camera simulator and a vision processing node.

## System Architecture

```
Camera Simulator  ──→  Vision Node  ──→  Detection Results
(Publishes images)    (Processes CV)    (Publishes alerts)
```

### Components
- **Camera Simulator**: Generates test images with different scenarios
- **Vision Node**: Processes images using OpenCV for victim detection
- **Communication**: ROS2 topics for real-time data exchange

## How It Works

### 1. Camera Simulator
- Publishes images at 10 FPS to `/camera/image_raw` topic
- Cycles through 3 scenarios every 100 frames:
  - **Frames 0-29**: Empty scene (dark background)
  - **Frames 30-59**: Scene with simulated victim (skin-colored object)
  - **Frames 60-99**: Debris/rubble scene

### 2. Vision Processing Pipeline
1. **Receive**: Subscribes to camera images
2. **Convert**: ROS2 Image → OpenCV format using `cv_bridge`
3. **Process**: 
   - Convert BGR → HSV color space
   - Create mask for skin-like colors
   - Find contours (shapes) in the mask
   - Calculate area of detected regions
4. **Detect**: If area > 100 pixels → Victim detected!
5. **Publish**: Results to `/vision/victim_detected` and `/vision/status`

### 3. Detection Algorithm
```python
# HSV color range for skin detection
lower_skin = [0, 20, 70]
upper_skin = [20, 255, 255]

# Detection logic
if contour_area > threshold:
    victim_detected = True
```

## Installation & Setup

### Prerequisites
```bash
# Ensure ROS2 Humble is installed
source /opt/ros/humble/setup.bash

# Install dependencies
sudo apt install python3-opencv python3-numpy
```

### Build the Package
```bash
# Create workspace
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# Create package
ros2 pkg create --build-type ament_python vision_rescue_bot \
    --dependencies rclpy sensor_msgs cv_bridge opencv-python std_msgs

# Add the source files (vision_node.py, camera_simulator.py)
# Update package.xml and setup.py as provided

# Build
cd ~/ros2_ws
colcon build --packages-select vision_rescue_bot
source install/setup.bash
```

## Running the System

### Method 1: Complete System (Recommended)

**Terminal 1 - Vision Node:**
```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run vision_rescue_bot vision_node
```

**Terminal 2 - Camera Simulator:**
```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run vision_rescue_bot camera_simulator
```

**Terminal 3 - Monitor Results:**
```bash
# Watch victim detection results
ros2 topic echo /vision/victim_detected

# Or watch status messages
ros2 topic echo /vision/status
```

### Method 2: Alternative Camera Source

**Terminal 1 - Vision Node:**
```bash
ros2 run vision_rescue_bot vision_node
```

**Terminal 2 - Use Built-in Image Tools:**
```bash
# Install if needed
sudo apt install ros-humble-image-tools

# Publish webcam or test images
ros2 run image_tools cam2image --ros-args -p frequency:=2.0
```

## Monitoring & Debugging

### Check System Status
```bash
# List all active nodes
ros2 node list

# List all topics
ros2 topic list

# Check topic data rates
ros2 topic hz /camera/image_raw

# View system graph
ros2 run rqt_graph rqt_graph
```

### Debug Commands
```bash
# Check if vision node is receiving images
ros2 topic echo /camera/image_raw --once

# Monitor processing performance
ros2 topic echo /vision/status

# Check for errors
ros2 node info /vision_rescue_node
```

## Expected Output

### Successful Detection
```
[INFO] [vision_rescue_node]: Vision Rescue Node started - ready for camera input!
[INFO] [vision_rescue_node]: Potential victim detected! Area: 40000.0
[INFO] [vision_rescue_node]: Processed 30 frames
```

### Topic Data
```bash
# /vision/victim_detected
data: true

# /vision/status  
data: "Processed 60 frames"
```

## Configuration

### Key Parameters
- **Detection Threshold**: `self.detection_threshold = 100` (minimum area in pixels)
- **Frame Rate**: Camera simulator runs at 10 FPS
- **Color Range**: HSV values for skin detection
- **Queue Size**: `10` for all topics (adjust for latency vs reliability)

### Customization
```python
# In vision_node.py - adjust detection sensitivity
self.detection_threshold = 200  # Require larger areas

# Modify color detection range
lower_skin = np.array([0, 15, 60])  # More restrictive
upper_skin = np.array([25, 255, 255])  # Wider range
```

## Troubleshooting

### Common Issues

**"No executable found"**
```bash
# Rebuild package
colcon build --packages-select vision_rescue_bot
source install/setup.bash
```

**"Module not found"**
```bash
# Install missing dependencies
sudo apt install python3-opencv python3-numpy ros-humble-cv-bridge
```

**"No images received"**
```bash
# Check if camera simulator is running
ros2 topic list | grep camera
ros2 topic hz /camera/image_raw
```

### Performance Issues
- **High CPU usage**: Reduce image resolution or processing frequency
- **Memory leaks**: Check OpenCV window cleanup (`cv2.destroyAllWindows()`)
- **Network delays**: Adjust QoS policies for real-time performance

## Next Steps

1. **Real Camera Integration**: Replace simulator with actual Pi Camera
2. **Advanced Detection**: Add thermal imaging, machine learning models
3. **Hardware Integration**: Connect to robot navigation and control systems
4. **Performance Optimization**: GPU acceleration, multi-threading
5. **Safety Features**: Fail-safe mechanisms, redundancy

## Files Structure
```
~/ros2_ws/src/vision_rescue_bot/
├── package.xml
├── setup.py
├── resource/
└── vision_rescue_bot/
    ├── __init__.py
    ├── vision_node.py
    └── camera_simulator.py
```

---
*This system demonstrates the foundation of rescue robotics vision processing using ROS2's distributed architecture and real-time communication capabilities