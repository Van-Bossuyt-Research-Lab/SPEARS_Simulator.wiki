# Introduction 
Global to Local Path Finding, Design, and Operation Exploration (GLPFDOE) attempts to addresses the problem of design and navigational control for an unknown environment and the gap between limited information during planning stages, and actual operation. To achieve Global to Local planning GLPFDOE initially develops a planned mission route between multiple target points based on low-resolution maps representative of what can be gathered from telemetry. The planned route proposes a path that is then used to navigate between multiple objectives during simulation while navigating around hazards or towards points of scientific interest that were not visible on the global map. A more detailed paper was published on GLPFDOE in the Proceedings of the 2016 IDETC/CIE Conference (CITATION). 

# Background 
GLPFDOE builds on concepts such as variable risk attitudes, autonomous navigation, and Prognostics and Health Management. 

## Risk Attitude 
A risk attitude is a preference towards an acceptable level of risk when making decisions (CITATIONS 27 28). Risk attitudes can broadly be described as either risk averse or risk tolerant. Individuals with risk averse attitudes are less likely to accept increased risk for reward. For example, a risk tolerant individual when at a crosswalk is more likely to stop and wait for appropriate signal lights, sacrificing time. Risk tolerant individuals are more likely to accept increased risk for reward, and using the crosswalk example would be more likely to jaywalk in order to save time. Risk attitudes become important in the creation of autonomous behavior because the system designers may be very cautious, such as in the case of a one-of-a-kind unrepairable system such as the Curiosity Mars Rover. Alternatively, if the system is highly repairable or part of a low-cost swarm a more risk tolerant approach may be adopted. GLPFDOE uses a [GORADRO](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/GORADRO) based method for risk attitude-informed decision making, which is an improvement upon the [RAIR](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/RAIR) method.

## Autonomous Mobile Robots 
[Autonomous mobile robots](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#autonomous-mobile-systems) have a long history, detailed in the background section of this wiki. The GLPFDOE method was evaluated using a NASA Sojourner based chasis (CITATION). Sojourner launched in December of 1996 and arrived on Mars in July of 1997. The chasis of Sojourner consisted of a six-wheel rocker-bogie suspension, solar cell array, batteries, and simple scientific payload, communication system, on board computer, and camera. A [functional model](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#functional-models) was used to evaluate the system health using FFIP (CITATION)

[PICTURE OF SOJOURNER]

## Path Finding
[Path finding](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#path-finding) is the operation of navigating through an environment autonomously. Traditional path finding uses physical attributes of the environment to navigate around obstacles, but GLPFDOE also uses PDM(LINK) to determine the risk presented to the system by the environment, in additional to topographical information. 

## Prognostics and Health Management 
[Prognostics and Health Management](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Background#prognostics-and-health-management) (PHM) as a field aims to predict and mitigate failure in systems. Prognostics-Enabled Decision Making (PDM) is the practice of using PHM data to inform design or control decisions. The GLPFDOE method uses PDM to both inform physical system design and navigational controls.  


# Methodology 
## Phase 1: Generate Path Plan
1. Gather telemetry data
2. Generate map from telemetry 
3. Analyze terrain using [GORADRO](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/GORADRO) based utility function
4. Find best path between mission objective waypoints 
5. Break path into shorter sections for use in Phase 2

## Phase 2: In-Situ Test 
1. Adjust deviation penalty parameter, &Beta;
2. Place system of interest in desired environment 
3. Perform mission test run and record points scored and hazards encountered 
4. Tabulate and score results for the run 

[EQUATION]

## Phase 3: Physical Design Iteration 
1. Generate functional models for new design iteration choices 
2. Analyze each design based on previous run data 
3. Score designs based on ability to perform mission successfully 
4. Select best design as new primary system design 
5. Return to Phase 2 until desired level of system reliability is achieved 

# Case Study 
A Sojourner based rover operating in a simulated Mars like environment was evaluated based on its ability to navigate between multiple points through an environment with randomly distributed hazards and scientific points of interest. Maps were generated in SPEARS and then exported and blurred using MATLAB, and a global path plan was generated. The local path finding algorithm was able to divert from the planned path in order to avoid obstacles or capture scientific objectives. During the physical design iteration phase, environmental protection for specific types of hazards are added. 

[SECTION ON BLURRING]

[SECTION ON OBJECTIVES HAZARDS AND SCORING]

# Results and Discussion 
GLPFDOE was shown to improve performance of a simulated planetary rover in a Mars-like environment. Future work will focus of the development of analysis of more complex control-design integration problems. 