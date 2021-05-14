OpenEEW is an open network of affordable seismic stations that send data to a detection system for earthquake early-warnings (EEWs). 

### Earthquake Early-Warnings
Earthquake Early-Warning systems (EEWs) provide rapid detection of earthquakes and alerting of people and infrastructure at risk. The warnings can arrive seconds to minutes before strong shaking is felt, giving people sufficient time to protect themselves. 

The alerts can also trigger automatic systems that stop elevators, prepare backup power, turn off gas pipes, and more. However only several EEWs exist in the world due to the very high cost of sensors, infrastructure, and technology development. 

### OpenEEW
Traditional government-run EEWs have cost 10s millions of USD, but instead OpenEEW relies on modern and affordable off-the-shelf IoT and Cloud technologies. Since 2017 [Grillo has demonstrated](https://grillo.io/comparison-of-mexicos-earthquake-early-warning-systems/) that a cheaper IoT-based EEW can perform as well as an expensive traditional solution in Mexico.

![OpenEEW diagram](https://github.com/openeew/openeew/blob/master/images/openeew-diagram5.jpg)

OpenEEW brings together several technologies to achieve rapid and accurate alerts:
- A low-cost seismometer featuring an ESP32 microcontroller, a high-performance ADXL355 accelerometer, and alarm LEDS/buzzer
- Mobile app for provisioning the sensor
- Kubernetes cluster that includes an MQTT broker with micro-services that subscribe and transform data
- Seismology algorithms to rapidly detect and characterize an earthquake
- Dashboard for monitoring devices and earthquake events

#### OpenEEW dashboard
You can access the public dashboard here:

https://dashboard.openeew.com

You will be able to:
- See the global network of OpenEEW sensors
- See earthquakes detected by the community
- Manage your owned devices in the network

## Get Started
If you have a sensor and are ready to connect to the OpenEEW network, start [here](https://github.com/openeew/openeew/wiki/Quick-Start).

## History

This Linux Foundation project was founded by [Grillo](https://grillo.io), with support from USAID, IBM, AWS, and Arrow Electronics.

## Community
We use Slack as our main communication channel. Here we discuss issues arising from open source development of each component, as well as share news and ideas. You can join [here](https://join.slack.com/t/openeew/shared_invite/zt-cibhc0za-XKReMPobi2DsrPusORJZVQ).

We also use GitHub Projects to manage 'sprints' as we work towards specific goals. This includes for example our implementation of OpenEEW [for Puerto Rico](https://github.com/orgs/openeew/projects).


