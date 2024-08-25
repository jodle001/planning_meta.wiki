Welcome to the planning_meta wiki!
# TODO

1. Get bio_ik to compile



## High Level Goal

A Cartesian planner which takes in a set of optionally time-stamped poses which are expressed with respect to a frame (called work_frame) which is a child of a 7th axis, whose parent is the base_link of a robot. The planner would output a set of joint-space coordinates for the 6 axis chain and 7th axis which minimize the total joint space motion to traverse the pointset. 

A generic case of this is a chain to chain solver - where a set of poses are expressed with respect to a link at the end of some kinematic chain, and a tool is connected to the end of some kinematic chain. Imagine a robot holding a workpiece and another robot holding the tool. How could we minimize the total motion to machine the workpiece?

## Define Interfaces
Do we want this to be a moveit planning adapter? For example 


