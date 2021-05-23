# Pick And Place Bot

***
![Robotic Arm](https://engineering.eckovation.com/wp-content/uploads/2018/08/featured-image-robotic-arm.jpg)

A pick and place robot is the one which is used to pick up an object and place it
in the desired location. It can be a cylindrical robot providing movement in horizontal, vertical and rotational axes, a spherical robot providing two rotational
and one linear movement, an articulate robot or a scara robot (fixed robots with
3 vertical axes rotary arms)


### Advantages :
* They are faster and can get the work done in seconds compared to their human counterparts.
* They are flexible and have the appropriate design.
* They are accurate.
* They increase the safety of the working environment and actually never get tried.

### Pick and place robot actually consists of:
* A Rover: It is the main body of the robot consisting of several rigid bodies like a
cylinder or a sphere, joints and links. It is also known as a manipulator.

* End Effector: It is the body connected to the last joint of the rover which is used
for the purpose of gripping or handling objects. It can be an analogy to the arm of a
human being.

* Actuators: They are the drivers of the robot. It actually actuates the robot. It can be
any motor like servo motor, stepper motor or pneumatic or hydraulic cylinders.

* Sensors: They are used to sense the internal as well as the external state to make
sure the robot functions smoothly as a whole. Sensors involve touch sensors, IR
sensor etc.

* Controller: It is used to control the actuators based on the sensor feedback
and thus control the motion of each and every joint and eventually the movement of the end effector

### Working of a Basic Pick N Place Robot:

The basic function of a pick and place bot is done by its joints. Joints are analogous to human joints and are used to join the two consecutive rigid bodies in the robot. They can be rotary joint or linear joint. To add a joint to any link of
a robot, we need to know about the degrees of freedom and degrees of movement for that body part. Degrees of freedom implement the linear and rotational movement of the body and Degrees of movement imply the number of
axis the body can move.

![simple bot](https://www.elprocus.com/wp-content/uploads/2013/09/A-Simple-Pick-and-Place-Robot.jpg)

A simple pick and place
robot consists of two rigid bodies on a moving base, connected together with rotary
joint. A rotary joint is a one which provides rotation in 360 degrees around any one
of the axes.
* The bottom or the base is attached with wheels which provide linear movement.
* The 1
st
rigid body is fixed and supports the second rigid body to which the end effector is provided.
* The 2
nd
rigid body is provided with movement in all 3 axes and has 3 degrees of
freedom. It is connected to the 1
st
body with a rotational joint.
* The end effector should accommodate all 6 degrees of freedom, in order to reach
all sides of the component, to take up position to any height.

The basic pick and place robot works as follows:
* The wheels underneath the base help to move the robot to the desired location.
* The rigid body supporting the end effector bends or straightens up to reach the position where the object is placed.
* The end effector picks up the object with a strong grip and places it at the desired
position

### Working Example of Controlling a Pick N Place Robot
The transmitter part consists of the keypad interfaced to the microcontroller. Any button number in decimal format is converted to 4 digit binary by the microcontroller and
the parallel output at one of its port is applied to the encoder. The encoder converts
this parallel data to serial data and this is fed to the transmitter, fitted with an antenna
to transmit the serial data.


![working](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Transmitter-of-a-pick-and-place-robot1.jpg)

The receiver side consists of a decoder interfaced to the microcontroller. The decoder
converts the received command in serial format to the parallel form and gives this
data to the microcontroller. Based on this command the microcontroller sends the appropriate input signals to the motor drivers to drive the respective

![working bot](https://www.elprocus.com/wp-content/uploads/2013/09/Block-Diagram-showing-Receiver-of-a-pick-and-place-robot1.jpg)

### Practical Applications of Pick and Place Robot:
* Defense Applications: It can be used for surveillance and also to pick up harmful
objects like bombs and diffuse them safely.
* Industrial Applications: These robots are used in manufacturing, to pick up the required parts and place it in correct position to complete the machinery fixture. It
can be also used to place objects on the conveyer belt as well as pick up defective
products from the conveyer belt.
* Medical Applications: These robots can be used in various surgical operations like
in joint replacement operations, orthopedic and internal surgery operations. It performs the operations with more precision and accuracy



|Sl.No|Components|Mechanisms/principles/working|
|-----|----------|-----------------------------|
||Mechanical||
|1|Gripper|In the simplest terms, grippers are devices that enable robots to pick up and hold objects. When combined with a collaborative (or 'cobot') industrial robot arm, grippers enable manufacturers to automate key processes, such as inspection, assembly, pick & place and machine tending.
|2|Gripper Arm|The gripper module is state of the art robotic arm which can be used in various 'pick and place' kind of robots. It works on DC Motor (9 to 12V DC). • Change in rotation direction of the DC Motor, generates Jaw Open & Close Action. • The DC motor can be easily be controlled with the help of DPDT Switch (manual mode) or with the help of any micro controller along with L293D Motor Driver module|
3|Lifter Assembly|It is made from laser cut Metal and acrylic. There is a worm gear and spur gear assembly which is attached with a DC motor (9 to 10 volt) to provide torque so that gripper can pick and lift the load.|
4| Track Wheel|Track wheel is a circular wheel with rubber grip fastened on DC motor shaft by screw. Track wheel provide help in movement of robot in any direction.|
5|Worm drive|Worm drive is a gear arrangement in which a worm (which is a gear in the form of a screw) meshes with a worm gear (which is similar in appearance to a spur gear, and is also called a worm wheel). (a) Spur gear (b) Worm gear, (Made by acrylic fiber)
||Electronic|
1| DC Motor|This is very commonly used in robotics. DC motors can rotate in both direction depending upon the polarity of the current through the motor . These motors have free running torque & ideally zero current. These motors have high speed which can be reduced with the help of gears.|
2|Arduino|The arduino board receives the command from the bluetooth module and provides the digital signal to the motor driver IC L293D. Motor driver IC takes signal from the arduino pins and drive the motors by using 12V battery power.|
3|The Bluetooth module| it's the channel between the pilot and the robot to send orders and take actions.It has 6 pins; we will use only the middle four pins|
4|Servo motor|The servo motor is a closed-loop mechanism that incorporates positional feedback in order to control the rotational or linear speed and position. The motor is controlled with an electric signal, either analog or digital, which determines the amount of movement which represents the final command position for the shaft.|