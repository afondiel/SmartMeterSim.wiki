# Welcome to the SmartMeterSim wiki!

SmartMeterSim is an *IoT smart meter simulator* that demonstrates **real-time energy monitoring**.
It uses **AWS IoT Core** to securely send simulated energy usage data from a 'smart meter'
to the cloud, where it's collected and displayed on an *interactive dashboard* for live visualization.


## Visual Overview

```mermaid
flowchart TD
    A0["AWS IoT Core Integration
"]
    A1["Smart Meter Data Simulation
"]
    A2["Real-time Data Collection & Persistence
"]
    A3["Interactive Dashboard Visualization
"]
    A4["Security and Authentication
"]
    A1 -- "Publishes Data To" --> A0
    A0 -- "Delivers Data To" --> A2
    A2 -- "Stores Data For" --> A3
    A4 -- "Secures Access To" --> A0
    A1 -- "Authenticates Via" --> A4
```

## Chapters

1. [Interactive Dashboard Visualization
](01_interactive_dashboard_visualization_.md)
2. [Real-time Data Collection & Persistence
](02_real_time_data_collection___persistence_.md)
3. [AWS IoT Core Integration
](03_aws_iot_core_integration_.md)
4. [Smart Meter Data Simulation
](04_smart_meter_data_simulation_.md)
5. [Security and Authentication
](05_security_and_authentication_.md)
