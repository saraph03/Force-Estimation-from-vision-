Toward Force Estimation - Zonghe Chua 

Abstract
 - Targeting the issue with a robot's end effector having too much or too little force when performing surgery 
 - Requires biocompatable, sterilizable, and const-effective sensors
 - Vision based neural networks in robot-assisted surgery:
    - worry about generalizations to new scenarios: will the end effector's performance be accurate given a scenario it has never seen before?
    - sensitive to shift in viewpoints from training 
- Proposing force estimation as a solution
    - Includes RCG images and a robot state as its inputs 
        - RGB images: red, green, blue images
        - Robot state: a robot's record of what its doing at each moment separate from what the cam captures (ex: joint positions, velocities, tool tip position, gripper opening etc.)
- State inputs are sensitive to a vertical shift in the workspace; so if the body is higher or lower than where it was put during training 
- Unseen tool: A tool that has not been seen in training but the tissue stays the same 
- Unseen material: The tissue is different (not the silicone used in training) but the tools stay the same
- Network using both vision and state inputs performed high for an unseen tool 
- State only performed high for unseen material
- Force features (force n torque) >(better accuracy) kinematics only features as inputs (positions of tool, joint, linear + angular velocity)
- Recurrent neural network: a network with memory 
- Network with vision and state as inputs perform with similar accuracy but faster than an RNN


