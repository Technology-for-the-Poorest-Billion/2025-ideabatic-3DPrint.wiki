# Overview
Author: Oliver Griffiths

One of the key aims of this project work is to produce a product suitable for delivery using drones. 

Drones offer many advantages for this application; the routes taken for the last mile vaccine delivery to these remote locations are long and difficult. Drones entirely circumvent this problem.
 
Drone technology has developed rapidly in recent years, with cost falling and range increasing. Whilst the development of drones can be complex, firms developing suitable drones are ample and our focus will be on producing a 3D printed payload suitable for a selected drone platform. 

A brief overview of the key factors affecting flight time and range will be discussed, to provide a basic introduction to those with little knowledge of the area. Then, multiple potential drones will be explored.

A meeting with ISS Aerospace, a UK based drone manufacturer, was organised. They were kind enough to share technical details on a range of their aircraft, as well as provide insight to regulation and operating the drones in remote areas. This interview has been summarised and the next steps outlined.

For context, Oliver Griffiths has experience as a hobbyist drone builder, and has worked in industry developing a drone platform for remote, offshore applications.

# Drone Design Overview
There are a number of key factors that affect drone performance. The most important factor that underpins a drones size and capability is the propeller size.
 
## 1) Drone rotor size
Where possible, drones should maximise the size of propellers used.

A slower spinning, bigger propeller can provide the same lift as a smaller, higher speed propeller, given the mass flow rate of air is the same. There is one significant benefit to a bigger propeller - less energy is lost to the kinetic energy of the air leaving the propeller (which scales with the square of velocity), resulting in significantly more efficient flight.

This principle underpins the transition of commercial airliners away from turbojet engines to increasingly large, high bypass turbofan engines that move as much air as possible at speeds close to the aircraft speed. 

Rotor craft can be described by their disk loading, defined:

Disk loading = total weight / rotor area

There are limitations however, with large blades presenting problems. Increasing propeller size will also increases drone mass, with longer arms to mount the motors and limitations with their mounting. These big drones also become more difficult to transport, presenting more difficulties, particularly in this application where the drone may need to be transported closer to the final delivery location. As a result, the size of drone propellers are limited. We will consider drones up to the size where they can still be easily transported by vehicle. 

## 2) Battery Size and chemistry

Most drones are powered by standard chemical batteries. There is a fine tradeoff between battery size and range, with too large or small a battery limiting range. Where possible, the payload size should be minimised, with weight being the determining factor in a drones performance. 

Drone producers will perform studies to best understand the battery size to maximise performance, and this will not be a concern of this study. The same applies to the battery chemistry, with LIPO batteries generally being the go to for these drones due to their high current outputs. 

# Drone Regulation considerations

As a relatively new technology, drone regulation is updated and reviewed regularly, and varies largely between countries. 

For the sake of this study, there will not be an in depth exploration of a particular countries regulation. However, drone operators typically can get clearance from the government to operate more freely, and there are examples of companies who operate drones for a similar purpose (Zipline).

Generally, the most common regulatory hurdles are in:

1) licensing (requiring training and pilot certification)

2) drone size (maximum weight, size)

3) operating regions (typically limited in densely populated regions and airports)

Despite this, Ideabatic has received significant support from governments in the region, with many looking to implement a drone delivery system. As such, I am confident that for the majority of use cases, there will be regulations that are easily met or reviewed as necessary. 

An in depth exploration does not make sense at this time, due to the intricacies of every countries policies, but I am confident regulation will not be a significant barrier to using drones. 

# ISS AEROSPACE Sensus M Overview
ISS AEROSPACE is a British drone producer, specialising in defence applications. 

We have been in touch with them, and they kindly agreed to share technical details and discuss the project further.

They offer a range of platforms, with the Sensus M4 appearing as the best choice. Its specifications with no payload are as follows:

> Max Flight time (No Payload): 45 minutes

> Max Flight time (5kg Payload): 25 minutes

> Range: 67.5km

# ISS Aerospace Interview

Oliver arranged to meet with ISS aerospace and interview one of their engineers. The interview spanned multiple topics, from range and in depth drone specification, to regulation and the experiences they have had when operating in remote areas. 

To summarise the technical aspects, they believed a flight time with a 2.2kg payload of 35 minutes (range of 60km) was feasible when using standard chemical batteries. There also suggested the possibility of using a hydrogen fuel cell, with flight time moving closer to an hour (range above 100km). They felt their Sensus M aircraft, as we hypothesised, would be the ideal fit for this purpose. 
When questioned about any key considerations for the payload and how it is mounted, they stated that this is fairly lenient, and a diameter of 35cm is acceptable. The payload is best mounted under the drone, and the landing legs can easily be extended/reconfigured if required. The use of straps was also said to be sensible and a secure, simple method for quickly attaching and removing the vaccine cooler.

With the technical feasibility aspects out of the way, we moved onto a discussion regarding regulation and operating the drone.
Whilst regulation can vary massively and contain many grey areas in these remote locations, ISS felt that the biggest regulatory hurdles would be due to the long range nature of this operation, referred to as "BVLOS" (Beyond Visual Line of Sight). Many regulations require the drone to be operated within visual line of sight, with BVLOS regulations more stringent. However, ISS have received clearance to operate BVLOS in remote areas before, and they felt it would not be unreasonable to get special clearance for these missions. 

For operating the drone, their drones come equipped standard with basic route planning, where the drone is taken to a particular height, follows a set of GPS coordinates before being able to land at a specific GPS location with 1 - 2 meter accuracy. They believe this would be sufficient for areas that do not have significant elevation change, but may struggle in mountainous regions. When operating in these mountainous regions, there is also the increased possibility of losing radio signal, but there are methods to mitigate this and we were assured this has been done before. Any pilot overseeing the flight would likely have to complete several training courses, dependent on the region, as well as likely needing insurance.

Overall, they were confident that the nature of the operation was possible to be made by drone, with careful consideration on a case by case basis. It is important for any future consideration that the drones can be safely operated in the typical regions these vaccines need to be delivered, and this could be explored with future collaboration with ISS aerospace.

With regards to landing, they would have to ensure that the drone is properly disarmed as the vaccine cooler is removed otherwise this could be unsafe. As well, they stressed the importance of an easy to use, intuitive connection system. There should also be available a suitable landing pad, consisting of level, firm and smooth ground. If this is not available, the risk of attempting a landing is likely too high, with risk of the drone toppling over, damaging propellers, etc. This is not ideal, as it would likely require a team to be sent out to recover the drone. They also suggested it would be useful to have communication with someone on the ground, who can update the observing pilot in landing and take off. 

Finally, they revealed the cost a complete drone system to this specification would cost. This includes the drone, a couple batteries, a charger, radio handset and ground station. This base system would cost approximately £30 000, and a more comprehensive sensor and controller package would increase this price. 

For future consideration of using drones for vaccine delivery, it is important to understand the regulatory landscape of different regions where SMILE is currently operating, to get a sense of any hurdles and if special clearance can be granted. Finding suitable pilots should not be an issue, as standardised training and licenses are easily acquired. 

The total cost of operation should be evaluated and compared to current delivery methods by foot and motorbike. I believe with sufficient use and local government backing, that the cost of using drones will become competitive with current delivery methods, especially when using our newly designed, 3D printed vaccine cooler.


  
