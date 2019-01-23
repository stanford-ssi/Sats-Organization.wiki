# Welcome to the Satellites wiki!

For those looking to join, this is a good resource to read. Join ssi-teams on slack (very important) and look at the [SSI wiki](http://wiki.stanfordssi.org/How_to_Join_SSI). You are encouraged to ask anyone and take on a task if you would like to contribute!<br/>
<br/>
Navigate this page:
* [About](https://github.com/stanford-ssi/Sats-Organization/wiki/Sats-Home#about)
* [Leadership](https://github.com/stanford-ssi/Sats-Organization/wiki/Sats-Home#leadership)
* [Current Subteam Projects](https://github.com/stanford-ssi/Sats-Organization/wiki/Sats-Home#current-subteam-projects)

## About
We are a group of 15-20 students working on a deep space cubesat with autonomous navigation capabilities. Find the current sats roster [here](https://docs.google.com/spreadsheets/d/10pNvUiJhFHKv67hVlN4dQsesDVeAVebQ8tDubMzrNJc/edit?usp=sharing) and add yourself [here](https://docs.google.com/forms/d/e/1FAIpQLSdBbIXAAzZyaE_BDW2gX6W896uQx1N8r3upN3zItLRRLtzokA/viewform). Current satellites and probes determine their position using radio communication with Earth. The satellite we are developing will be able to determine its position and move beyond Earth orbit without any communication with Earth. The Satellites team is composed of four subteams, which are working on different parts of the satellite:

### Software
The software subteam is developing both the algorithm that finds the satellite's position and simulations required to test the algorithm before flight. To actually determine its position, the satellite will take photos of asteroids in the astroid belt and compare them to a database of asteroids compiled by NASA. This is similar to celestial navigation technology, but the relative proximity of asteroids allows the satellite to find its position rather than just its orientation. Once this project has been largely developed, we will use the simulations we develop to test the ability of the algorithm to compare data from our cameras to the NASA database and correctly find its position in space.

### Avionics
![Lol this is actually a bloons pcb](http://wiki.stanfordssi.org/images/thumb/d/d9/Elmo.jpeg/1600px-Elmo.jpeg)

### Structures
Structures is tasked with fabricating the frame and external structures of the satellite, along with the reaction wheels and control algorithms for our reaction control system. A reaction wheel is a wheel on a satellite with large rotational inertia that can be spun up (accelerated) or spun down (decelerated) in order to cause the satellite to rotate or stop rotating according to conservation of angular momentum. A cool example of this on Earth can be found [here](https://www.youtube.com/watch?v=n_6p-1J551Y). Structures is working on a three-axis reaction wheel system that will allow the satellite to rotate in any direction. The fabrication and testing of the wheels entails lot of CAD and 3D printing. This is an ideal project for mechanical engineers. Our control algorithms for the wheels are based on [proportional derivative (PD)](https://en.wikipedia.org/wiki/PID_controller) controls. This type of project is perfect for those interested in AeroAstro and controls. The thrusters subteam is also working on mechanical systems for one wheel, one axis through four wheel, three axis reaction wheel testing.

### Thrusters
Cold Gas Thruster          |  Plasma Thruster
:-------------------------:|:-------------------------:
![Stanford Hall Thruster](https://web.stanford.edu/group/pdl/Pictures/Projects/z70.jpg)  |  ![Stanford Hall Thruster](https://web.stanford.edu/group/pdl/Pictures/Projects/z70.jpg)



## Leadership
Satellites has two co-leads and four subteam leads. Use the handles below to message them on slack.

### Co-leads
Katie Mishra @katie<br/>
Drew Wadsworth @Drew Wadsworth

### Subteam Leads
Software: Natalie Cygan @Natalie Cygan<br/>
Avionics: Shi Tuck @tucks<br/>
Structures and Thrusters: Connor Cremers @Connor Cremers

## Current Subteam Projects
* [[Systems]]
* [[Thrusters Current Work]]
* [[Reaction Wheel Research and Current Work]]