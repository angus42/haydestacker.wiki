# Introduction
To automate hay racks one can use roller shutter timers. These are usually quiet simple and do not support monitoring of end positions and alarming when there is any failure detected.
The idea behind this project is to have a Raspberry Pi as a central controller where you can configure schedules for multiple hay racks via a web interface or even a Mobile App. The actual motor control is done via simple network connected home automation controllers that run the Tasmota firmware and communicate via MQTT with the Raspberry Pi (that also acts as the MQTT broker). 

# Technologies
The central service runs as a .NET Core application.
The Web App may be implemented via Vue, React or Agular and communicate via WebAPI with the service.

Links:
* https://tasmota.github.io/docs/
* https://github.com/quartznet/quartznet
* https://github.com/chkr1011/MQTTnet
* https://github.com/aaubry/YamlDotNet

# Design
* Configuration of open-close-events: name, week days, opening time of day, closing time of day (may be expressed as duration).
* Configuration of racks: name, MQTT topic, list of open-close-events to use.

# Roadmap
## Phase 1: Proof-Of-Concept
Configuration of racks and schedules via YAML.
Open and close racks as scheduled.
Log actions to file.

## Phase 2: Initial Release
Web interface with basic authentification for configuration of events and assigning them to racks. Must only be accessed from an encrypted WLAN, not from the internet!
Monitor end positions via sensors connected to GPIO pins.
Email messages in case of failure.

## Phase 3: Brush up Release
Make it reliable.
External access. Must support TLS, preferably with automatic Let's encrypt certificate creation and renewal.

## Future Development
If this project gets installed at more than one horse stable and may even get other contributors.
This phase should be driven by community feature requests.

Some ideas what features to work on:
* i18n
* Mobile client
* User roles (read only).
* Two factor authentification.
* Auto configure Tasmato devices. Is this possible?