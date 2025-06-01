# Current Progress
At this stage (01/06/2025), we have developed an initial prototype of a smaller, 3D printed vaccine cooler. 

Using our own thermal simulation, we have sized the cooler with consideration of cool life, weight and size; all in the context of being used as a payload for a selected drone. 
The last week, we have developed the CAD model and have 3D printed the initial design. We are currently reviewing this design, and throughout the next week, we will be updating and refining it based on the lessons learnt. We will document this extensively to ensure all design for manufacture decisions are explained. Experimentation of the cool life will also be performed, to verify our thermal simulations.
We will also be speaking to ISS aerospace, a British drone manufacturer who have a suitable drone platform and may be a suitable partner for Ideabatic in the long run. 

## Drone suitability review
Spoken to ISS aerospace to get technical data regarding payload sizing, regulation discussion 
Discuss key takeaways from discussion
- oliver will write this 

## Python Thermal Simulation
A thermal simulation has been developed in python to best understand the performance of the cooler, and make informed decisions regarding the amount of ice and thickness of insulation used. 

Why is having a thermal model important?

The vaccines which are being transported need to be kept within a specific temperature range otherwise will spoil and become ineffective.

The first thermal model I was given to work on suggested the air gap in which the vaccines are kept has a temperature range across it from from 2.7 degrees to 25.8 degrees. This would imply that the vaccines were unless upon delivery.

This was caused by a line in the code which indicated that the air gap in which the vaccines ware kept loses heat via conduction as the air is still. However this is incorrect and the method of heat transfer in that air gap is via convection, and once that was factored in, the figures looked a lot more realistic, suggesting the outer diameter had a temperature of approximately 11 degrees, which is much more realistic. 

This was using Kittys current model of ice.

However as we had planned on shrinking our model and we have a fixed ice bottle we wish to use, the results for our model size was similar, the difference was how long the total amount of time the ice pack would stay cool for.

Now the next step I had done was, since drones will be used at some stage, and the sizes of the drone can increase, flight time will increase, payload size can increase, I had redone the model using the mass of ice not as a fixed number but a function of radius and length, which spits out when the function has reached a point of diminishing  returns based on the thickness of the internal and outer insulation. This means that this model can hopefully be used for used to come.

This was for the 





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

## Iain Lam



