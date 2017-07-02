## Summary
IN DEVELOPMENT

MAVLAB is a suite of tools which enables monitoring and control of MAVs from within the MATLAB environment. Communications are based on the MAVLINK protocol, ported to the MATLAB scripting language. The suite currently consists of the following 4 components:

[Library Generator](https://github.com/SamuelPownall/uob-mav/wiki/MAVLAB-Library-Generator)
 - A Python code generation script which reads from a set of MAVLINK XML dialect files and produces a MATLAB implementation of the MAVLINK communications library.

[Simulink Integration](https://github.com/SamuelPownall/uob-mav/wiki/MAVLAB-Simulink-Integration)

 - A Python code generation script which produces a series of Simulink blocks that tie in to the MAVLINK library.

[Dialect Editor](https://github.com/SamuelPownall/uob-mav/wiki/MAVLAB-Dialect-Editor)

 - A MATLAB app which can be used to easily create and modify MAVLINK dialect files, and run the code generator.

[Drone GUI](https://github.com/SamuelPownall/uob-mav/wiki/MAVLAB-Drone-GUI)

 - A MATLAB app which displays telemetry from a connected MAV and allows for basic control input.

