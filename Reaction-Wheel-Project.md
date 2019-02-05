# Overview



* [Reaction Wheel Project References and Interesting Reads](#reaction-wheel-project-references-and-interesting-reads)
* [Prototypes](#prototypes)
* [Meeting Notes](#meeting-notes)

***

# Reaction Wheel Project References and Interesting Reads
### Reaction Wheel references:
* [Reaction Wheels vs. Control Moment Gyroscopes](https://space.stackexchange.com/questions/10622/how-powerful-are-reaction-control-wheels)
* [Why Reaction Wheels Fail So Frequently](https://space.stackexchange.com/questions/1314/why-do-reaction-wheels-fail-so-frequently)

### Gyro References
* [How insects detect body rotation during flight](https://en.wikipedia.org/wiki/Halteres)
* [How a Gyroscope on a chip works](https://en.wikipedia.org/wiki/Vibrating_structure_gyroscope)

### Code references:
* [I2Clib: Library for MPU6050 chip with gyros and accelerometers](https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050)


***
# Prototypes
## Prototype 1:
[[https://github.com/stanford-ssi/Sats-Organization/blob/master/images/reaction-wheel-images/IMG_0996.jpg]]

# Meeting Notes
## Meeting: 2nd February, 2019: Plan until March 3 Design Review
Below is a transcription of the whiteboard notes taken during this meeting, in which the reaction wheel team outlined the major items that would need to be done by the 3/3/19 design review.

### Project Planning:
We will focus on this during our 2/4 meeting. 

1. **System Requirements:** 
> Longevity. How long will the mission last? If simulating deep space, determine how long components will have to function.
> Rotation rate. How quickly do we need to spin the satellite? This will determine aspects of the control system, motor choice, the torque needed, etc.
> Current draw. Will determine power requirements
> Weight. Get a ballpark figure. This will depend on whether the sat is 3U or 1U

2. **Timeline**:
> What prototypes do we want to build? What will we learn from every iteration?
> What will the timeline for these prototypes look like?


### Testing Rig:
We need some way of testing 3 axis motion without external torques. Ian and Rekha will take on this challenge.
Some ideas we discussed:

1. Neutral buoyancy. Put the satellite in a hamster ball underwater. Problems: Friction between the surface of the ball and the water, difficult to make neutrally buoyant, water + electronics not good. Alternate idea: hamster ball that floats on water. Problem: still has friction, still water + electronics no good.
2. Gyro system. Concentric rings that pivot around each other. Problems: Gimbal lock. Alternate idea: actively moved 4th ring that is kept at 90 degrees from the 3rd ring. Problems: Complicated actuation, controls. A lot of work.
3. Spherical air bearing. Make a concave spherical pedestal with small perforations in it, blowing air out (like an air hockey table). Put the satellite in a sphere and it can spin freely. Problem: Difficult to make a big ideal sphere. Alternate idea: Mount the satellite on top of a small metal sphere. Problem: only allows partial motion on two of the axes.


### Mechanical Design:
Figuring out components for a single axis system. Goal: Smaller, lighter, cleaner design that can be a test platform for controls testing. Connor will head this effort.

1. **Motor Choice**:
> What motors are we going to use. Look at the current draw, bearing life, etc. Ideally, the reaction wheel would not need to be spinning or would be spinning very slowly. However, this is difficult to control, and outrunners behave non-linearly at very slow speeds.
2. **Wheel Design**:
> Ideally get something lathed out. Will depend on motor choice, torque requirements, and weight requirements. Need to consider how multiple motors and wheels can be packaged in future multi-axis designs.
3. **Electronics Mounts**
> Make a nice clean box in which to put hardware components.
4. **Single Axis "Suspension"**
> Figure out how to best hang the system from string. It is annoying to have the string always attached to the rest of the system, especially when carrying it around. Ideally, design something that will allow the string to be easily removed and put on. 


### Hardware
Figure out electrical components for the single axis system. Will talk to Extreme Mobility team about motor controllers, computer choice.

Connor will:
1. Pick the Controller. Ideally something small, like an Arduino Nano
2. Pick the Motor Controller
3. Pick the Battery

Roman will:
1. Figure out wireless communication: Bluetooth is poorly documented, look into using wifi system that many SSI members are familiar with.
2. Pick an IMU. The MPU6050 is standard, but there may be better choices.
3. We may need a sensor to get feedback on wheel speed. Look into hall effect sensors, encoders.


### Simulation
Make a simulation of the satellite and reaction wheel system that will allow the team to test control algorithms. Tunde will lead this effort.

1. Talk to Sats CS Sims people about what they have, if/how they can help
2. Develop a single-axis system simulation
3. Begin work on a 3-axis system simulation


### Controls
Write and test the algorithm that will control a single axis system. Roman and Takao will work on this.
