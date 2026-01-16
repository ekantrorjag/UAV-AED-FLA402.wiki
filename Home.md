# Welcome to the UAV-AED-FLA402 wiki!

## Authors and course
This project was created based on the work group's own idea and developed during the fall of 2025.
The authors of the project were: 
Chief engineer: karl Blomqvist, Karl.Blomqvist00@gmail.com.
Requirements manager: Eric Jansson, ekan.jansson@gmail.com
Safety manager: Hadi Alshenawi, mr.hadhod16@gmail.com.
V&V manager: Albin Attermo, albinsbbk23@gmail.com.
Quality and Configuration manager: Marwan Shakarna, MarwanShakarna@gmail.com.


 
## The Problem
The work group's idea was born from a real-world limitation in emergency services in Sweden and especially in smaller municipalities. Rural areas and densely populated municipalities often lack ambulance services within a reasonable time. In these situations, the fire department and civillians responds to cardiac arrests and other time-critical calls. However, due to the strucutre of the fire departments in these areas with on-call firefighters, the time between the call to SOS Alarm and the arrival of trained professionals can sometimes exceed 10 minutes. Civilians in some regions of Sweden are alerted to these calls through an application called SMS-Livräddare, which points the voluntary civilian to the location of the call. Due to the limitations of publicly available heart-starters, Automatic external defibrillators (AED), the person reporting the cardiac arrest or the civilian responding through SMS-livräddare cannot efficiently provide care. The AED is crucial for restarting the heart and studies conducted by the Karolinska Institute have found that the survival rate may increase by up to five times if an AED is used within 10 minutes of a cardiac arrest. 

Therefore, the work group's initial idea and problem was to ensure delivery of an AED within 10 minutes of a cardiac arrest call. 


## The proposed solution 
The work group conducted an extensive pre-study in the early phases of the project, which concluded that a fixed-wing VTOL drone should be able to address the problem. By selecting components capable of producing thrust to achiehve ground speed of 41.6 m/s, the drone should, in theory, be able to provide an AED within 10 minutes in a 20km radius. Furthermore, simulation of a windtunnel in Inventor CFD concluded that the aerodynamic principles of drift and lift, with remarks on the components selected, allowed for enough time of flight to achieve the goal. 

Therefore, the proposed solution is a fixed-wing VTOL drone equipped with a winch for lowering the AED at the cardiac arrest location without landing. 
The pictures below are from the pre-study and showcase how a 20km radius aligns over Västmanland together with the 3D-model used for simulations.

<img width="279" height="308" alt="Skärmavbild 2026-01-16 kl  09 38 11" src="https://github.com/user-attachments/assets/f3c1fab0-13b7-457d-a49e-33d059fbdf8a" />

<img width="599" height="385" alt="Skärmavbild 2026-01-16 kl  09 39 28" src="https://github.com/user-attachments/assets/0d5614f2-8d4f-4724-8946-b5d54887ed70" />

## Limitations
The work group experienced limitations during the projects of both financial, time and location aspects, which impacted the end result. 
The initial ambition of the work group was to create a physical prototype of the drone by using the assigned laboratory at the university. However, the work group did not receive any funding nor a physical work station at the laboratory. Furthermore, the execution phase of the project was supposed to consist of 7 weeks, but was later revised to 6 weeks. These factors limited the work heavily, rendering the produced material to only paper products. These paper products were also limited to only taking the drone and winch into account. Thus, the project starts when the drone receives a mobilization alert from SOS Alarm and ends when the drone lands back at the launch site. The project does not incorporate the AED nor the potential docking station at the launch site. Furthermore, the transport of the AED back to the launch site and rearming is not processed. 

## Completed work 
During the execution phase, the work group created almost a sequential use-case together with scenarios for all managers to work from, together with a MATLAB Simulink Mock-up, dictated by the requirements management plan. The safety manager produced safety objectives that the project must conform to and later processed in the requirements. The chief engineer further specified the components together with the system architecture based on the requirements. The V&V manager ensured traceability and validated the system both from the requirements and the architecture. The quality and configuration manager ensured the quality of the requirements and document configurations.

The presented result included a completed architecture and component selection by Karl. Comprehensive safety portfolio created by Hadi. Elicitation process and requirements specification created by Eric. An extensive V&V process of multiple aspects was created by Albin. Marwan ensured the quality of the project and configurational items. 

### Produced artifacts and order of reading
The produced artifacts of the project are divided between collaborative artifacts and individual artifacts. This approach was caused by the dictated structure within the work group by the course. The collaborative artifacts are listed below, whilst the rest are to be considered individual.

#### Collaborative
1. Pre-Study 
Contains the extensive research conducted into regulations, standards, components, RAMS and aerodynamics.
2. Use-Case and Scenarios
Available in the appendix of the "Elicitation of requirements" document.
3. Mock-Up-UAV-AED.slx
This file is intended to run in MATLAB Simulink and provides the full mock-up of the system. It is essential to verify that Stateflow is properly installed and functioning correctly.

#### Order of reading 
In order to understand the rather extensive library of the project, please refer to the document labeled "Release Note" and especially the appendix. Below is a picture from the appendix displaying the order of the documents. 
<img width="485" height="365" alt="Skärmavbild 2026-01-16 kl  10 17 26" src="https://github.com/user-attachments/assets/74b4bb87-3e0c-4f31-b53d-a68988d2d5ad" />


## Future work
Due to the limitations the work group faced during the course, the results are not aligned with the initial expectations of the team. The team did not have the time, financial support nor workplace to create a physical prototype. Furthermore, these limitations hindered the work group from fully developing subsystems in the architecture and testing the suggested software. 

Thus, the future work of this project, whilst aligned with the limitations, is to develop a physical prototype and ensure the functionality of the intended software. Furthermore, the docking station of the drone at the base and optimizing the path-planning should be studied in future work.  
  


