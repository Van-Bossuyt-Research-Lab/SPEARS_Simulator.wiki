# Introduction 
Risk Attitude Informed Route-planning (RAIR) is a method for the navigation of an unknown hazardous environment with decisions biased towards a particular risk attitude. The advantages of a variable risk attitude are twofold: 1) A variable risk attitude allows for an autonomous system to use an optimal risk attitude for an environment, allowing for maximization of objective yield and minimization of risk; 2) A risk attitude can be biased on the optimal environmental attitude to be more risk averse and take fewer risks or more risk tolerant and accept more danger for greater yields. This page discusses a case study performed in 2014 on a simulated rover navigating through an unknown hazardous environment to a target location. A conference paper has been published on RAIR in the proceedings of IDETC 2015 (citation). 

# Background 
## Risk Attitude 
A risk attitude is a preference towards an acceptable level of risk when making decisions (CITATIONS 27 28). Risk attitudes can broadly be described as either risk averse or risk tolerant. Individual's with risk averse attitudes are less likely to accept increased risk for reward. For example, a risk averse individual when at a crosswalk is more likely to stop and wait for appropriate signal lights, sacrificing time. Risk tolerant individuals are more likely to accept increased risk for reward, and using the crosswalk example would be more likely to jaywalk in order to save time. Risk attitudes become important in the creation of autonomous behavior because the system designers may be very cautious, such as in the case of a one-of-a-kind unrepairable system such as the Curiosity Mars Rover. Alternatively, if the system is highly repairable or part of a low cost swarm, a more risk tolerant approach may be adopted. 

## Autonomous Mobile Robots 
[Autonomous mobile robots](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#autonomous-mobile-systems) have a long history, that is detailed in the background section of this wiki. The RAIR method was evaluated using a NASA Sojourner based chasis (CITATION). Sojourner launched in December of 1996 and arrived on Mars in July of 1997. The chasis of Sojourner consisted of a six-wheel rocker-bogie suspension, solar cell array, batteries, and simple scientific payload, communication system, on-board computer, and camera. 

[SOJOURNER PHOTO]

## Path Finding
[Path finding](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#path-finding) is the operation of navigating through an environment autonomously. Traditional path finding uses physical attributes of the environment to navigate around obstacles, but RAIR uses Prognostics and Health Management (LINK) to determine the risk presented to the system by the environment, in addition to topographical information. 

## Prognostics and Health Management 
[Prognostics and Health Management](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#prognostics-and-health-management) (PHM) as a field aims to predict and mitigate failure in systems. Prognostics-Enabled Decision Making (PDM) is the practice of using PHM data to inform design or control decisions. RAIR is a form of PDM-based control because it examines the surrounding operating environment and makes navigational decisions based on the projected system health impacts of various paths. 

# Methodology 
The RAIR method consists of 11 steps. 

1. The rover determines its current location and heading.
2. The rover determines the direction and distance to target position. 
3. The rover checks status of mechanical and electrical sub-systems. 
4. The rover looks evenly distributed points around its current position. 
5. The rover determines relevant point parameters with respect to target position and environmental hazards. 
6. The rover takes populates an objective function with the parameters for each point. 
7. The rover records the values of the objection function for each point. 
8. The highest scoring point is selected as the next point for navigation. 
9. The rover rotates to align its heading with the selected point. 
10. The rover drives to the desired point. 
11. The process is repeated from step 1 until target is reached. 

This general method was improved upon in the [GORADRO](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/GORADRO) method. 

# Case Study 
To analyze the effectiveness of RAIR, a case study was performed in the SPEARS simulator in which a rover navigated through a Mars-based planetary environment around environmental hazards to a target destination. This was performed on an older version of SPEARS and current simulator features may not have been implemented. (LINK TO OLD BRANCH)

[SIMULATOR INTERFACE AND GENERATED MAP IMAGES]

**[ADD SECTION ON FAILURE CALCULATION AND SCORING]**

# Results and Discussion 
As seen below, paths for each map tended to converge along topographical features of the terrain; however, various risk attitudes did tend to diverge significantly when hazardous conditions were encountered. Additionally, there appears to be a high degree of repeatability between trials. 

[IMAGES OF PATHS GENERATED]

One of the most notable results is that the behaviors that were too risk averse would eventually reach a point at which the safest position was their current position and they would stop navigating towards the target. On the contrary, high risk tolerant behaviors would reach the target, but analysis of the paths they took would show that they likely would have experienced system failure from accumulated damage along the way. Between the two extremes a behavior was found that was capable of assuming sufficient risk to reach the objective, without exposing itself to so much danger that failure became inevitable. 

[PLOTS]