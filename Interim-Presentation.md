# Current Progress
At this stage (01/06/2025), we have developed an initial prototype of a smaller, 3D printed vaccine cooler. 

Using our own thermal simulation, we have sized the cooler with consideration of cool life, weight and size; all in the context of being used as a payload for a selected drone. 
The last week, we have developed the CAD model and have 3D printed the initial design. We are currently reviewing this design, and throughout the next week, we will be updating and refining it based on the lessons learnt. We will document this extensively to ensure all design for manufacture decisions are explained. Experimentation of the cool life will also be performed, to verify our thermal simulations.
We will also be speaking to ISS aerospace, a British drone manufacturer who have a suitable drone platform and may be a suitable partner for Ideabatic in the long run. 
Throughout, we have logged our work and findings within the wiki section of GIThub, ensuring our decisions are fully explained.

## Drone suitability review
One of the key aims of this project is to provide a cooler that can be delivered by drone. We have completed market research on this area to explore different drone options, and the key considerations one should make when selecting a suitable drone platform. This has been compiled and put into a separate wiki, but a brief overview is provided here: 

Disk loading = Total Weight / Rotor disk area 

Low disk loading - large rotors spread weight over more air, resulting in more efficient flight. 

To maximise flight time, disk loading should be minimised; 
- rotor size limited by transport considerations.
- minimise the payload weight.

We have reviewed the market for drones that will be small enough for transport by car/ truck, before exploring the impact different weights have on range. 

ISS aerospace offers a range of drone platforms. We believe their sensus M4 will be a good choice, considering its size and payload capabilities. 
Its specs are as follows:
> Max Flight time (No Payload): 45 minutes

> Max Flight time (5kg Payload): 25 minutes

> Range: 67.5km

Considering our basic thermal model, the reduced need for cooling due to faster delivery, we concluded using a 1 litre bottle with 1kg of ice was the best middle ground in terms of range and cool life, close to two days. We expect a flight time of approximately 35 - 40 minutes, which should enable a delivery distance of around 30km. We are meeting with ISS Aerospace later this week to discuss further the use of this drone, and understand any regulatory hurdles we may face. 

It is worth noting that the operator can use less ice if further range is required.  

## Python Thermal Simulation
A thermal simulation has been developed in python to best understand the performance of the cooler, and make informed decisions regarding the amount of ice and thickness of insulation used. 

A thermal simulation has been developed in Python to help us understand and optimise the cooling performance of our vaccine container. This model informs decisions about the required amount of ice and the thickness of insulation for different operating conditions.

Thermal modelling is a crucial part of this project because vaccines must be maintained within a specific temperature range to remain effective. A failure to do so renders them unusable and potentially dangerous.

Initially, the model I was given showed the air gap (where the vaccines are stored) reaching temperatures between 2.7°C and 25.8°C, which would imply complete failure of the cooling system. After inspecting the code, I discovered the issue: the air gap was incorrectly modelled as losing heat via conduction through still air. In reality, convection is the dominant mode of heat transfer in this section. Once this was corrected, the predicted air gap temperature stabilised around 11°C, which was far more realistic.

This updated model was based on the dimensions and mass of the ice pack used in our initial design. However, as we began developing a smaller prototype, it became necessary to make the ice pack variable in size. I rewrote the model to take ice mass as a function of radius and length, rather than a fixed value. This change allows us to simulate how long the cooling effect will last based on different container and insulation sizes.

The model can now determine when additional insulation or ice mass yields diminishing returns, helping us design a system that is both efficient and drone-compatible.


![Diminishing returns graph](https://github.com/Technology-for-the-Poorest-Billion/2025-ideabatic-3DPrint/blob/main/Images/Diminishing%20returns%20case.png?raw=true)

Initially the thermal model contained a massive

SHOW RESULTS OF WORK, PLOT OF INSULATION THICKNESS, APPROXIMATE MASS. 
Discuss issues of potential temp drop in vaccine chamber


## Initial CAD design
Discuss issues so far, what will be changed. Any features we may need to omit? 
May speak to Batch.works, a 3D printing specialist to aid in understanding regulations and important considerations of printing at scale.

## Key considerations for DFM with 3D printing
### What went well:
Parts produced generally to a good standard, with key surfaces sized accordingly. Parts designed to screw together did so, very well!
### What didn't do so well:

Generally, the parts printed suffered from poor print quality at overhangs
Based on the results of prototype, what areas need improvement to ensure they are properly 3D printed? Distinguish between what can be solved in slicer settings, what needs to be changed regarding design. 
- oliver will write this up.

# Personal Development

## Oliver Griffiths 
Worked between Iain and Hussain on both CAD and thermal model, offering advice where necessary. 
Reached out to ISS aerospace and developed technical requirements of drone, guiding overall direction of current development. 
Worked to 3D print model and address any issues of 3D printing as they presented themselves, as well as evaluating the current prototype. 

Learnt to better communicate on technical projects in a short time span, utilising GIT and whatsapp for effective communication and progress tracking.

## Hussain Kahn
Technical Skills:
Strengthened my Python skills, especially around functions, loops, and array manipulation.

Learned to implement physical equations involving conduction and convection into a working simulation.

Gained experience using NumPy and Matplotlib to process data and create visual outputs.

Learned how to debug thermal models and verify the realism of outputs by comparing to physical intuition.

Non-Technical Skills:
Improved my problem-solving and troubleshooting abilities, especially when resolving unexpected outputs.

Developed communication skills through working closely with my team and explaining technical problems clearly.

Practised collaboration and adaptability, ensuring my part integrates well with other aspects of the project like CAD and prototyping.

Next Steps
Use the model to evaluate different insulation materials and their effect on cooling time.

Simulate performance for various ice masses and payload limits based on drone size and range.

Generate a library of model outputs to inform future design choices or extensions of this project.

Add more refined visual outputs (e.g. contour plots, time vs. temperature graphs) to aid decision-making.





## Iain Lam



