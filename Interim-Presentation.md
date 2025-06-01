# Current Progress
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

## Drone suitability review
Spoken to ISS aerospace to get technical data regarding payload sizing, regulation discussion 
Discuss key takeaways from discussion

## Initial CAD prototype, designed and 3D printed
Discuss issues so far, what will be changed. Any features we may need to omit? 
May speak to Batch.works, a 3D printing specialist to aid in understanding regulations and important considerations of printing at scale.

# Personal Development

## Oliver Griffiths 
Worked between Iain and Hussain on both CAD and thermal model, offering advice where possible. 
Reached out to ISS aerospace and developed technical requirements of drone, guiding overall direction of current development. 
Worked to 3D print model and address any issues of 3D printing as they presented themselves.

Learnt to better communicate on technical projects in a short time span, utilising GIT and whatsapp for effective communication and progress tracking.

## Hussain Kahn

## Iain Lam



