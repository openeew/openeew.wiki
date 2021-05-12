### What is an Earthquake Early-Warning (EEW) ?
EEWs are one of the principle methods for mitigating loss of life and injury from earthquakes. EEWs provide rapid detection of earthquakes and alerting of people and infrastructure at risk. The warnings can arrive seconds to minutes before strong shaking is felt, giving people sufficient time to protect themselves. The alerts can also trigger automatic systems that for example stop elevators, prepare backup power, and turn off gas pipes.

### How much warning time do you get from EEWs ?
The time of opportunity for an EEW refers to the window from which a user receives an alert to when the user feels the shaking of the earthquake. This time is defined by the distance from user to the earthquake rupture, given that earthquakes travel at a constant velocity. The processing time required by the EEW to detect the earthquake and issue alerts is subtracted from this time of opportunity.

Creating a larger window of time will assist the user by providing more time to take action, which could include taking cover beneath furniture or leaving a building. This is done by having a denser network of seismic sensors, as well as reducing the time of processing.

### Where do EEWs currently operate ?
Even though 2.7 billion people live in seismically active regions (JRC Atlas 2017), only several EEWs exist in the world. This is due to the very high cost of sensors, infrastructure, and technology development, which can cost 100s millions of USD.

Currently only Japan and Taiwan have complete national EEWs in operation. Other countries with partial systems include Mexico (SASMEX), Canada (ShakeAlarm), and the United States (ShakeAlert).

### What is OpenEEW ?
OpenEEW is an open source initiative to create a global network of seismometers that issue EEW alerts to citizens. The initiative leverages IoT technologies that have been selected specifically for the EEW application, which means that expensive seismometers, dedicated datacenters and bespoke infrastructure are not required. 

OpenEEW is a combination of separate yet interdependent technologies; A low-cost hardware sensor module, firmware for the hardware, a cloud-based detection system, a mobile app for provisioning sensors and receiving alerts, and a dashboard for monitoring and configuring OpenEEW.

### How does OpenEEW differ from a traditional EEW like ShakeAlert or SASMEX ?
OpenEEW is building a global system where the boundaries of the alert reception is not limited by a governmental owner of the system. Therefore an earthquake in northern India may generate alerts for users in Nepal, or an earthquake in southern Mexico may generate alerts for users in Guatemala.

Given the limitation of resources, OpenEEW is very focused on building a low-cost platform. The sensors are based on widely available components, and the detection system and dashboard can be hosted in the cloud or even a laptop.

### How was OpenEEW created ?
OpenEEW’s core technologies were provided initially by Grillo, a social enterprise dedicated to the development of solutions for seismically-vulnerable communities. The data from Grillo’s networks has been shared through AWS Open Data platform since 2019, enabling researchers to benefit from recordings of over 1000 detections in Mexico and Chile.

In 2020, OpenEEW evolved greatly when IBM and the Linux Foundation backed the project. OpenEEW then became a complete set of technologies that are freely available to developers, seismologists, data scientists, and entrepreneurs around the world.

### What does open source mean for OpenEEW ?
As a Linux Foundation project OpenEEW follows typical conventions for an open source project. The code resides in various OpenEEW Github repositories, and everything has been licensed so that anyone can benefit from the work, which has already led to several community projects being created around the world.

As an open source project, the community that maintains the code always welcomes new members and contributions.

Besides EEWs, what other applications can I use OpenEEW for ?
The OpenEEW sensor is a very affordable seismometer that can be used for research and education purposes. Its MEMS accelerometer is able to reliably record magnitude 3.5 and above earthquakes given certain distances.

OpenEEW sensors have also been used by Grillo for Structural Health Monitoring in Mexico, as well as seismologists in US universities.

### How do I develop my own OpenEEW network deployment ?
If you wish to protect your community, city or even country, you should first get in touch with the OpenEEW community. This is best done via Slack where you can post your project in the #networks channel. Typically, these projects can be phased which may require only a handful of sensors to start.

Alternatively you can contribute as a citizen scientist with a single sensor. By sharing data with the OpenEEW platform your sensor will work in tandem with many others to provide alerts to nearby communities.

### How can I get an OpenEEW sensor ?
You are free to make your own sensors by following the instructions in Github. This involves generating Gerbers and a Bill of Materials from the KiCad files. These are then used to manufacture the PCBs, and then assemble the boards with components that can be sourced from various suppliers.

Alternatively you can buy a ready made sensor from Grillo, which has been affordably priced thanks to the support from Arrow Electronics to OpenEEW.

### Is there a mobile app for OpenEEW?
OpenEEW mobile app is available for :
     - iOS
     - Android
and can be downloaded from the current App Store or Play Store. For more information about requirements, please visit the GitHub project repository.

### How do I contribute to OpenEEW's development ?
Everyone is welcome to work on OpenEEW no matter what your background or level of expertise is! You can look through Github and find issues that you wish to work on, or you can introduce yourself in Slack to the community where we can help steer you.
