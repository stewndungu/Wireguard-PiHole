# Wireguard-PiHole

## INTRODUCTION

Hello! This project is about having a device ,that is connected to a portable router, route to a home network. With that, the device gains access to a home network DNS (PiHole) to remove ad tracking through DNS


## Pre requisite
Hey! So I did this project on a bent & screen busted laptop from a relative. Here were the pre-requisites I did

- Achieve Power to the Laptop
  - Power cable needs to be connected at all times
  
- Gain Access to the laptop
  - Remove Display Ribbon Cable from its connection
  - Attach HDMI cable from the Laptop to external monitor
  - Remove Secure Boot & Enable Hardware Virtualization (Need to a later step)
  - Due to previous owner, I flashed the Ubuntu 24.04 OS
    - Download OS on a flash drive

- Download the Software
  - Docker (follow Docker's documentation for installation)
    - Docker Desktop ( GUI experience)

- Have Knowledge on
  - Docker
  - Linux
  ** To be fair you can google it, but a base foundation helps alot **

## Steps

#### Boot OS

- You will need to restart the machine. Before the machine restarts from a black screen, either click and Hold F10/F12/F9/ESC depending on your machine's manufacturer. You can search online for this. The point of it is to go into your BIOS

- Once inside your BIOS, you have to find the toggle to turn off Secure Boot & turn on Hardware Virtulization. Based upon Manufacturer, you will need to search this before restarting isntructions above.

- If you have your os that you want to put it into the machine, insert the flashdrive before turning it on. 
- Then follow the instructions to finish the download
    - Most OS have instructions on what to do


#### Docker

- If you downloade Ubuntu, you can follow this guide : https://docs.docker.com/desktop/setup/install/linux/ubuntu/
- If you are in windows, you can follow this guide : https://docs.docker.com/desktop/setup/install/windows-install/

PLEASE FOLLOW THE PREREQUISITES!!! ESPECIALLY DOCKER ENGINE

- once installed, you can download the yaml file and run
  - docker compose up 
- TO tear it down
  - docker compose down

#### Login in to PiHole

- ONce you can run docker and the yaml in this project, you will need to login to the PiHole. However, you might run into an issue if incorrect passowrd. Just follow these instructions

1. Select your Pi-hole container to open its details view.
2. Click the Exec tab to open a terminal directly inside the container.
3. Run the reset command based on your Pi-hole version:
	• Pi-hole v6  Type" pihole setpassword" and press Enter, then enter your new password twice.

#### Generate Peer conf for your travel router

- WHen you docker compose up the yaml, a wireguard folder directory will appear. Look through the config/ folder to find the file called peer.conf
  - Or you can search within wireguard to find the peer.conf file

-That is the conf that you need to put into your travel router

##### Connect to home network

- You may need to go to your travel router's vpn settings to insert the peer conf
- Connect your travel router to the internet you are on.
- You should be set
