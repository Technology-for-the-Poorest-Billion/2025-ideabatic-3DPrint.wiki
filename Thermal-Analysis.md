Authors: Oliver Griffiths (owg21), Hussain Khan (hak36)

To maximise drone range, the mass of the cool box must be minimised. To come to a decision regarding the dimensions of the new cool box, a thermal analysis has been performed. For these calculations, the cool box has been modelled as a cylinder. 

Drones offer fast delivery, alleviating the constraint on the cool life of the cooler. A trip that took hours previously may now only take a few minutes. The current SMILE container can achieve a cool life of up to 4 days, but we believe a cool life closer to two days should be sufficient for most use cases.

Using a python notebook, a basic simulation using part IB heat transfer content has been implemented with some simplifications. 
The key assumptions are:
- neglecting thermal resistance of the 3D printed walls
- HUSSAIN DESCRIBE THE MODEL FOR THE AIR CHAMBER THERMAL RESISTANCE: The air chamber which was initially modeled as a conductive heat transfer meant that a huge amount of heat was transferred over this. Initial trials using Kitty's model's values suggested that the start of the air gap would be at 2.8 degrees c and the end of it would be at 25.3 degrees c destroying the vaccines within. 

However, this model is inaccurate as although the air is still, it still dominated heat transfer by natural convection, as the air molecules still has room to move around in that space. Thus the model was redone with convection instead and gave much more accurate number of 3.2 to 10.8 degrees celsius. This works well within the boundary of what is required to prevent the vaccines from spoiling. 



The approach utilises the ohms law analogy, considering the temperature difference to be equivalent to a potential difference, and heat transfer equivalent to current. The analysis has been split into two parts; the radial heat transfer through the cylindrical surface, and linear heat transfer through the ends of the cylinder. 

The calculations have been verified against the performance of the current smile system, which gives good agreement on the results. 

Hussain, could you write up the results of your thermal model, the key takeaways and what dimensions we will opt for. YEP, WILL DO.

As mentioned earlier the values the new thermal model provided us with are vastly different to the previous model. However these were calculated using Kitty's current prototypes measurements, which we do not plan on using as we are going to shrink the model to allow it to become compatible with drones. Her prototype had suggested that the time the device will remain at adequate temperature is approximately 120 hours. 
When the figures were tweaked to reflect the design choices we had made in regards to the ice packs, the number had dropped to 85 hours, which is still good enough for the work we want to do for the last mile.