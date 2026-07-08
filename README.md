# homelab-media-server (Raspberry Pi)

Self hosted media server built and maintained on Raspberry Pi 4 using Docker to manage and run a containerised service. This project has been my main hands on introduction to Linux administration,  containers, networking and troubleshooting in real world scenarios.

## Overview
The goal has always been to build a reliable, always on media server that streams a personal media library to devices around the home, whilst also leaning more on how the underlying infrastructure works, rather than using a prebuilt, "off the shelf" solution.

## Tech Stack
- **Hardware:** Raspberry Pi 4
- **OS:** Raspberry PI OS lite (Linux)
- **Containerisation:** Docker & Docker Compose
- **Media Server:** Jellyfin
- **Storage:** External SSD for the media library

## Key SKills Demonstrated
- **Linux Administration** - managing a headless Linux system via the command line.
- **Docker** - deploying and configuring containerised services with Docker Compose.
- **Networking** - configuring ports and enabling access to the server across the local network.
- **Storage Management** - mounting and managing an external drive for media.
- **Troubleshooting** - diagnosing and resolving system failures in real time (see below)

## Challenges & Solutions
Running a Pi as an always on server surfaced some issues worth documenting:

- **SD card corruption / boot issues:** The Pi suffered repeated corruption and boot failures when running from the SD card under sustained load. I diagnosed the cause of this issue, and planned a migration to SSD based booting for improved reliability and better performance in the future.
- **Managing Services:** Learning to use Docker Compose to keep services organised and easy to restart/rebuild after a failiure.

## What I learned
This project has taught me more about practical IT than following the steps of a single tutorial. I've learned how services run on Linux, how containers simplify deployment, how home networking fits in together, and most crucial of all, how to methodically troubleshoot when something breaks.

## Future Improvements
- Migrate the boot drive from SD card to SSD for better reliability.
- Increase storage capacity for more media, and redundancy.
- Expand monitoring and automated backups.




