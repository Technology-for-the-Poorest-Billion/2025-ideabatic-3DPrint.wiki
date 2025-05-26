Authors: Oliver Griffiths (owg21), Hussain Kahn (hak36)

To maximise drone range, we want to minimise the mass of the cool box. A thermal analysis has been performed to estimate the impact of resizing and make a decision for the cool box dimensions. For these calculations, the cool box has been modelled as a cylinder. 

Drones offer fast delivery, alleviating the constraint on the cool life of the cooler. A trip that took hours before may now only take a few minutes. The current SMILE container can achieve a cool life of up to 5 days, but we believe a cool life closer to two days should be sufficient for most use cases.

Using a python notebook, a basic simulation using part IB heat transfer content has been implemented with some simplifications. 
The key assumptions are:
- neglecting thermal resistance of the 3D printed walls
- HUSSAIN DESCRIBE THE MODEL FOR THE AIR CHAMBER THERMAL RESISTANCE

The approach utilises the ohms law analogy, considering the temperature difference to be equivalent to a potential difference, and heat transfer equivalent to current. The analysis has been split into two parts; the radial heat transfer through the cylindrical surface, and linear heat transfer through the ends of the cylinder. 

The calculations have been verified against the performance of the current smile system, which gives good agreement on the results. 