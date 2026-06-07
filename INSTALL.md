\# Ingress Dashboard Installation Guide



\## Requirements



\- Compatible Axis camera

\- Axis OS 12.x recommended

\- Axis Object Analytics installed and running

\- Crossline Counting scenarios configured



Ingress Dashboard uses Axis Object Analytics (AO) as the counting engine.

Counting rules must be created before configuring Ingress.





\---



\# 1. Configure Axis Object Analytics



Before installing Ingress Dashboard, configure your counting scenarios.



Open the Axis camera web interface.



Go to:



Apps → Axis Object Analytics → Open





\## Create a counting scenario



Select:



Create Scenario



Scenario type:



Crossline Counting





\## Configure the counting line



Position the counting line across the entrance.



Set the counting direction.



Example:



Walking into the building:

\- Direction = IN





\## Scenario naming



Create a separate scenario for each direction.



Recommended naming:



Entrance 1 IN



Entrance 1 OUT





Example:



Main Entrance IN

Main Entrance OUT





For multiple entrances:



Entrance 1 IN

Entrance 1 OUT



Entrance 2 IN

Entrance 2 OUT





Ingress Dashboard supports:



\- Up to 4 entrances per camera

\- IN and OUT counting per entrance





\## Enable daily reset



For each Crossline Counting scenario:



Enable:



Reset count at midnight





This allows Ingress Dashboard to maintain accurate daily history.





\---



\# 2. Install Ingress Dashboard



Download the latest:



IngressDashboard\_x.x.x\_aarch64.eap



Open the Axis camera web interface.



Go to:



Apps



Select:



Add App



Upload the EAP file.



Start Ingress Dashboard.





\---



\# 3. Initial Ingress Setup



Open:



Ingress Dashboard





Go to:



Settings





Configure:



\- Entrance name

\- IN scenario

\- OUT scenario





Example:



Entrance name:

Main Entrance



IN:

Main Entrance IN



OUT:

Main Entrance OUT





Save settings.





\---



\# 4. Verify Operation



The dashboard should display:



\- Total IN

\- Total OUT

\- Current occupancy





Check:



Settings → System Health





Confirm:



Axis Object Analytics:

OK



Scenario Mapping:

OK





\---



\# Multi Camera Setup



For multiple cameras:



Configure each camera's Axis Object Analytics first.



Then select:



Standalone

Master

Slave



from Ingress settings.





\---



\# Trial License



A 14 day trial starts automatically on first installation.





\---



\# Release Candidate Notes



RC builds are for testing.



\- Unsigned ACAP package

\- Axis application signing pending

