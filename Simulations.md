The Simulations team is using the Entity-Component-System model to build a game engine to simulate SSI missions. Our initial engine will be for the satellites team exclusively, so we don't have to take Earth forces such as wind into account. Ultimately, we want to build a modular HOOTL (hardware out of the loop) engine that has adjustable physics modules and sensors so it can be used for any SSI simulations need. 

# Entity-Component-Systems
We are using the Entity-Component-System architecture to build our game engine. 

# Engine Team
Our engine team focuses on the software side to build a robust engine. We have a basic working engine heirarchy written in C++. Currently, we are researching OpenGL to create graphics to accompany our simulations. We are also creating a JSON file writer/reader to generate lists of components that can be loaded into our engine. 

# Physics Team
The physics team is working in Matlab to create the physics systems for our engine. We are currently in the research phase, determining what forces we'll account for and how to make them interface with the rest of the engine. 