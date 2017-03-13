# Introduction 
Global to Local Path Finding, Design, and Operation Exploration (GLPFDOE) attempts to address the problem of design and navigational control for an unknown environment and addresses the gap between limited information during planning stages and actual operation. To achieve this GLPFDOE initially develops a planned mission route between multiple objectives based on low resolution maps representative of what could be gathered from telemetry. The planned route is then used to navigate between multiple objectives during simulation while navigating around hazards or towards points of scientific interest that did not appear on the initial map. A more detailed paper was published on GLPFDOE in the Proceedings of the 2016 IDETC/CIE Conference (CITATION). 

# Background 
## Autonomous Mobile Robots 


## Risk Attitude 


## Path Finding 


## Prognostics and Health Management 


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

## Phase 3: Physical Design Iteration 
1. Generate functional models for new design iteration choices 
2. Analyze each design based on previous run data 
3. Score designs based on ability to perform mission successfully 
4. Select best design as new primary system design 
5. Return to Phase 2 until desired level of system reliability is achieved 

# Case Study 


# Results and Discussion 
