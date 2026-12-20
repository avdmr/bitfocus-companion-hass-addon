## 0.3.9
Updated Companion docker image to v5.1.5

## 0.3.8
Updated Companion docker image to v5.1.4

## 0.3.7
Updated Companion docker image to v5.1.3

## 0.3.6
Updated Companion docker image to v5.0.7

## 0.3.5
Updated Companion docker image to v5.0.5

## 0.3.4
Updated Companion docker image to v5.0.4

## 0.3.3
Updated Companion docker image to v5.0.3

## 0.3.2
Updated Companion docker image to v5.0.2

Created: Bitfocus Companion Bridge
A custom Home Assistant integration that imports Bitfocus Companion page exports as Home Assistant entities.
It can automatically create button, switch, and sensor entities from your exported Companion pages, allowing you to use your Companion buttons in Home Assistant automations.
You can find the integration here: https://github.com/avdmr/Bitfocus-Companion-HA-Bridge




## 0.3.1
Updated Companion docker image to v4.3.4

## 0.3.0
- Updated Companion docker image to v4.2.5
- Added custom UDP and TCP listeners:
  - 12321/udp: "OSC Listener"
  - 7788/tcp: "RossTalk Listener"
  - 9092/tcp: "Ember+ Listener"
  - 6454/udp: "Art-Net / Art-Net II"
  - 9990/tcp: "Videohub Panel Listener"  

## 0.2.9
Updated Companion docker image to v4.2.4

## 0.2.8
Updated Companion docker image to v4.2.2

## 0.2.7
Bugfix: reworked add-on startup to prevent Node.js permission errors in Companion modules
- /data/companion is now used as the actual config base directory:
- Companion and its modules now operate on a real directory, not a symlink.
- This avoids Node.js permission checks failing on /companion.
- The add-on remains compatible with Home Assistant’s persistent /data storage model.

## 0.2.6
Updated Companion docker image to v4.2.1

## 0.2.5
Updated Companion docker image to v4.1.4

## 0.2.4
Updated Companion docker image to v4.1.3

## 0.2.3.1
Updated Companion docker image to v4.1.1
- bugfix

## 0.2.3
Updated Companion docker image to v4.1.1

## 0.2.2
Updated Companion docker image to v4.0.3

## 0.2.1
Updated Companion docker image to v4.0.2
7
