Toward Force Estimation - Zonghe Chua 

Abstract
 - Targeting the issue with a robot's end effector having too much or too little force when performing surgery 
 - Requires biocompatable, sterilizable, and cost-effective sensors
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

Introduction
- Haptic: relating to the sense of touch; giving feedback to a surgeon like resistance when they are cutting through tissue 
- "In vivo": inside a living being 
- Using force sensors withing the environment or at the end effectors could help detect how much force is being used on a patient's tissue
    - Issue: force sensors meeting guidelines of biocompatability, sterilizability, and cost-effectiveness
- Alternate approach: Skill assessment and feedback
    -Rating inconsistencies between experts 
    - Takes long time to review and takes away time from already busy surgeons
- Another approach: set quantitative measures of skill as comparison (APMs) - automated performance metrics 
- Economy of motion: how efficiently a surgeon moves (shorter distance the tool travels and smoother movements are better)
- Bimanual dexterity: how well a surgeon uses both hands together 
- Force APMs have been excluded from studies due to the need of force sensors in the environment or end effector 
- Cable-driven tool: a tool that is controlled by thin cable wires like tendons in a wrist 
    - they however do not generalize well outside their set trajectories 
- Neural networks are an alternative to physics based models 
- Finite element mesh: a computer model that breaks the tissue into thousands of small connected pieces 
- Using vision for force estimation
    - One approach: use two cameras similar to eyes to contruct a 3D shape of the tissue, then mapped to a computer model than breaks that tissue into thousands of connect pieces similar in physical property of the actual tissue
    - this approach includes offsets and scaling which means the estimates are shifted not giving the precise quantity needed  
-"Ex vivo": outside living being 


