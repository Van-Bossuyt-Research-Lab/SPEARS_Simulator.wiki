SPEARS is a framework for the creation of [simulated environments](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Creating-a-Simulated-Environment) in which [autonomous decision making behaviors](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Creating-New-Autonomous-Behaviors) can be evaluated. Currently, SPEARS supports a Mars Exploration Rover (MER) and a micro-sub. 

## Risk Analysis
A wide variety of methods exist for performing failure analysis in physical systems. Commonly used methods include: Probabilistic Risk Assessment (PRA) which sees heavy utilization in nuclear power, defense, and aerospace; Reliability Block Diagrams (RBD) which provides insight into system reliability through modeling of parallel and serial failure flow paths through logic blocks containing statistical reliability data; Failure Modes and Effects Analysis (FMEA) which has found use in many industries since development for the military in the 1950s; and Fault Tree Analysis (FTA) which was developed in the 1960s for analysis of aerospace systems by Bell Labs. 

### Hazard Rate Estimation
One common metric in analyzing the probability of system failure during operation is calculation of a system's hazard rate. A hazard rate &lambda; is a probabilistic representation of failure in a system over a set period of time. Generally, the estimation of risk using a hazard rate is performed by using an exponential distribution (CITATION) to evaluate the expected rate of survivability _S_ at time _t_. 

[EQUATION]

The expected survival rate _S_ can then be subtracted from 1 to determine the expected failure rate _F_.

[EQUATION]

Under this convention, the rate of survivability _S_ describes the probability that the system will not have failed by time _t_, and the rate of failure _F_ is the probability that the system will have experienced failure by time _t_. 

SPEARS enables failure rate estimation through the generation of hazards with variable rates in the environment. An average mission hazard rate &Lambda; can be found by summing the product of the time exposed to a hazard and then dividing by the total mission duration. 

[EQUATION]

&Lambda; can be substituted for &lambda; in the expected failure rate equation about to determine the probability of mission failure over time. 

### Prognostics and Health Management
Prognostics and Health Management (PHM) as a field aims to predict and prevent failures in systems (CITE THESIS 25). Generally PHM focuses on the development of models and instrumentation that can better track and represent system health. Models offer a prediction of the results of an action on the physical state of the system. The process of making control, design, or management decisions based on PHM information is called Prognostics-Enabled Decision Making (PDM) (cite thesis 27). SPEARS was designed to model and test PDM-based navigational and system control algorithms. 

### Functional Models
Functional models represent mechanical, electrical, and information systems on a functional level and are often used in early physical phases of design, though in recent years multiple methods have been developed for the use of functional models for PHM applications (CITE TUMER WORK AND LINK TO PHM SECTION). The Functional Basis for Engineering Design (FBED) is the most commonly used form of functional modeling and establishes a common lexicon that can be used to describe the function of a system. FBED is often used with Function Flow Diagrams (FFD) (CITE THESIS 8) which are graphs in which blocks represent functions and directional lines represent flows that are being acted upon by the function. The function blocks are taken from the FBED lexicon and the flows are categorized as, object, energy, and information represented as a thick line, thin line, and dashed line, respectively. Generally the flows are color coded to represent specific flow types such as a thick blue line for water, a thin yellow line for electrical energy, or a dashed green line for serial communication. 

## Autonomous Mobile Systems 
Autonomous mobile systems broadly contain both autonomous vehicles such as cars, planes, or spacecraft, and mobile robotic systems such as planetary rovers, industrial robots, or home assistants. One of the earliest examples of autonomous behavior in a mobile system is William Grey Walter's robotic tortoises, which were developed in the 1950s (CITATION). Walter's tortoises used a simple circuit consisting of vacuum tubes and primitive detectors to actuate motors and move towards an emitted light. These simple systems were the start of an explosion of development in robotics over the next seven decades. 

In the early 1960s, the John Hopkins Beast (CITATION) was designed to be self-sustaining, by identifying black electrical outlets while navigating a white hallway and plugging itself in to charge when necessary. Around this same time, the Standford Cart began development and evolved from a radio controlled vehicle to one that could follow a high-contrast line on the ground and navigate around chairs in a room without human intervention by the late 1970s (CITATION).

The field of mobile robotics was relatively stagnant during the 1980s and 90s as technology and hardware lagged behind theory. During this time, a large focus on autonomous robotics was on industrial arms used for manufacturing with the advent of direct drive actuation (CITATION), improved process management, and constrained chain techniques (CITE GOLDRATT AND U of TOKYO). Notable exceptions to this include MIT's Genghis robot, a simple legged mobile platform better adapted to rough terrain, and Ernst Dickmanns' VaMoRs, an early self-driving car using primitive computer vision techniques. These efforts were restricted however by the limited computing hardware, computer vision, and artificial intelligence of the time. 

In the past 20 years, there has been an explosion in the capability of autonomous systems due to the proliferation of low cost, compact, and powerful computing hardware and improved techniques for machine visions and artificial intelligence (CITE cambrian explosion of robotics). In the past decade a growing number of technology and automotive companies have begun to address problems of self driving vehicles (CITATIONS), and autonomous mobile robots are seen in many new contexts such as home, medical care, warehouse management, exploration, and site security (CITE ALL THE THINGS).

## Path Finding
Computational methods for path finding based on terrain evaluation was developed in the 1960s (citation GLPFDOE 17) and has since matured for use in transportation infrastructure, navigation, logistics, robotics, and aeronautics (citations 18-21 GLPFDOE). Robotic path finding has applications in warehouse management, site security, automated guided tours, and exploration. 
**ADD MORE TEXT** 

### References