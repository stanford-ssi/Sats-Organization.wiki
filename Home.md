# Welcome to the Satellites wiki!

For those looking to join, this is a good resource to read. Join ssi-teams on slack (very important) and look at the [SSI wiki](http://wiki.stanfordssi.org/How_to_Join_SSI). You are encouraged to ask anyone and take on a task if you would like to contribute!<br/>
<br/>
Navigate this page:
* [About](#about)
* [Leadership](#leadership)
* [Current Subteam Projects](#current-subteam-projects)

## About
We are a group of 15-20 students working on two satellites projects - QuickSat and LongSat. Find the current sats roster [here](https://docs.google.com/spreadsheets/d/10pNvUiJhFHKv67hVlN4dQsesDVeAVebQ8tDubMzrNJc/edit?usp=sharing) and add yourself [here](https://docs.google.com/forms/d/e/1FAIpQLSdBbIXAAzZyaE_BDW2gX6W896uQx1N8r3upN3zItLRRLtzokA/viewform). 

## QuickSat
With QuickSat, we aim to do GPS-denied orbit and location determination. Our on-board camera will constantly take images of the Earth and, after filtering out useless images such as cloud-cover and open ocean, determine orbit. 

## LongSat
We are in the process of determining our mission for LongSat, but plan to focus on a project in deep space. This project will also host a custom-designed thruster and use simulation software to test its feasibility. 

### Software
The software subteam is developing both the algorithm that finds the satellite's position and simulations required to test the algorithm before flight. To actually determine its position, the satellite will take photos of asteroids in the astroid belt and compare them to a database of asteroids compiled by NASA. This is similar to celestial navigation technology, but the relative proximity of asteroids allows the satellite to find its position rather than just its orientation. Once this project has been largely developed, we will use the simulations we develop to test the ability of the algorithm to compare data from our cameras to the NASA database and correctly find its position in space.

### Avionics
![Lol this is actually a bloons pcb](http://wiki.stanfordssi.org/images/thumb/d/d9/Elmo.jpeg/1600px-Elmo.jpeg)

### Structures
Structures is tasked with fabricating the frame and external structures of the satellite, along with the reaction wheels and control algorithms for our reaction control system. A reaction wheel is a wheel on a satellite with large rotational inertia that can be spun up (accelerated) or spun down (decelerated) in order to cause the satellite to rotate or stop rotating according to conservation of angular momentum. A cool example of this on Earth can be found [here](https://www.youtube.com/watch?v=n_6p-1J551Y). Structures is working on a three-axis reaction wheel system that will allow the satellite to rotate in any direction. The fabrication and testing of the wheels entails lot of CAD and 3D printing. This is an ideal project for mechanical engineers. Our control algorithms for the wheels are based on [proportional derivative (PD)](https://en.wikipedia.org/wiki/PID_controller) controls. This type of project is perfect for those interested in AeroAstro and controls. The thrusters subteam is also working on mechanical systems for one wheel, one axis through four wheel, three axis reaction wheel testing.

For useful links, visit:
Cubesat mechanical requirements
https://static1.squarespace.com/static/5418c831e4b0fa4ecac1bacd/t/56e9b62337013b6c063a655a/1458157095454/cds_rev13_final2.pdf

NASA's cubesat 101 guide
https://www.nasa.gov/sites/default/files/atoms/files/nasa_csli_cubesat_101_508.pdf

### Thrusters
Cold Gas Thruster          |  Plasma Thruster
:-------------------------:|:-------------------------:
![Cold Gas Thruster](https://i.imgur.com/mfJ3kZG.png)  |  ![Stanford Hall Thruster](https://web.stanford.edu/group/pdl/Pictures/Projects/z70.jpg)

### Simulations
We are building an entity-component-system game engine to simulate whether our algorithms and designs will actually work in space. 

## Current Subteam Projects
* [[Systems]]
* [[Thrusters Current Work]]
* [[Reaction Wheel Project]]