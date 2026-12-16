Our team built a controller that holds a  F1TENTH car in a controlled drift (sliding sideways at 35–55°) while still following a path, using an EKF, learned vehicle model and GPU-based MPPI.

### **Why drifting?**

In the first two races of the semester we placed around the top five, but every time we tried to go faster the car would slide out of control and crash. So for our final project we decided to stop fighting the slide and *learn to control it instead*.

**Our goal:** one controller that can hold the car in a drift at a chosen sideslip angle (35–55°) and speed (3–3.5 m/s) while still following the path, using only the car's onboard sensors.

### Step 1: Knowing what the car is really doing

You can't control a drift if you can't measure it. The key number is sideslip: the angle between where the car points and where it's actually moving. Our particle filter's pose wasn't accurate enough to estimate this, so we built a new extended Kalman filter (EKF). It fuses the IMU inside the VESC, LiDAR scan matching and wheel speed, and estimates both the forward and sideways velocity. We checked it against tape-measure runs (straight lines, steady turns and fast drifts) and it stayed within centimetres.

### Step 2: A model that understands sliding

The usual bicycle model assumes the tires never slip, which is exactly wrong for drifting. We added a Fiala tire model, which captures how a tire runs out of grip. We also switched from speed control to motor current control, so the controller sets the force at the tires directly instead of fighting the VESC's speed loop. To cover what the physics misses, we trained a small neural network (two layers of 32) that corrects the model's predictions. With \~20 mins of good driving data per floor surface, it cut our 2-second prediction errors for sideslip and yaw rate by about 60%.

### Step 3: Letting MPPI find the drift

For control we used MPPI on the Jetson's GPU. Every cycle it simulates \~4,000 possible steering and current sequences, each 2 seconds long, and averages the best ones. We never tell the car when to countersteer or when to flip the slide. The waypoints only give a position, a speed and a target sideslip angle, and MPPI works out the steering and current itself.

### Results

**Circles:** on Levine's first floor, the car held 36° of sideslip against a 35° target, with 18 cm RMS tracking error. On the second floor, it held 55° against a 55° target on a tighter 1.3 m circle, with 12 cm RMS error.

**Figure eight:** switching between left and right drifts with 6.5 cm RMS error.

![Drifting circles and eight](youtube:C73NPrqdCQ4)

*Drifting around Levine in circles and a figure of eight*

**Complex course:** with a planned reference, the car did ten clean laps with 9.1 cm RMS error. With no plan at all (just one speed and one sideslip target for the whole course), it still drifted the whole course at 3.0 and 3.5 m/s. Raising the target from 35° to 55° raised the measured sideslip from 36° to 45° while the speed stayed the same.

![Drifting complex](youtube:Ne6g01Y9Dz0)

*Drifting around Levine on a complex course*

### What we learned

1. Getting the state estimate right came first. The controller is only as good as the sideslip it's given.
2. The transitions are the hard part: getting into a drift and flipping from one side to the other. Our controller tracked best when the reference planned those transitions explicitly.
3. The model is tied to the car and the floor. When we added a rear wing, the old model stopped matching well and had to be refitted.

**Thanks**

A huge thank you to [Aniket Datar](https://www.linkedin.com/in/datar-aniket/) (GMU) for his advice during our early technical approach. Thanks also to Professor Rahul Mangharam and the ESE 6150 teaching team.
