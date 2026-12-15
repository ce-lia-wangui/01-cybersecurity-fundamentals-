# Simple Port Scanner

## Project Overview

Simple Port Scanner is a C++ network security application designed to identify accessible TCP ports on a target machine. It uses asynchronous networking to check multiple ports simultaneously and classify their states as open, closed, or filtered.

The project also explores basic service identification and banner grabbing to understand how information about running network services can be collected.

The main goal is to understand how network reconnaissance works at the TCP level while developing practical C++ programming and networking skills.

## Why This Project Matters

Port scanning is an important technique in network security. It helps identify exposed services, understand network configurations, and discover potential security weaknesses.

### Real-World Applications

- **Penetration Testing:** Identifying exposed services during authorized security assessments.
- **Security Auditing:** Discovering unnecessary open ports and potentially misconfigured services.
- **Incident Response:** Investigating unexpected services and suspicious network exposure.
- **Network Administration:** Monitoring accessible ports and understanding network attack surfaces.

## What I Aim to Learn

### Cybersecurity Concepts

- **TCP Port States:** Understanding open, closed, and filtered ports.
- **TCP Three-Way Handshake:** Exploring SYN, SYN-ACK, and ACK communication.
- **Service Identification:** Learning how service banners reveal information about running applications.
- **Network Reconnaissance:** Understanding how exposed services are discovered.
- **Firewall Behaviour:** Exploring how filtering affects network connections.

### Technical Skills

- **C++ Programming:** Applying modern C++ concepts to network security.
- **Asynchronous I/O:** Performing multiple network operations simultaneously.
- **Concurrent Programming:** Managing multiple operations and shared resources.
- **Socket Programming:** Understanding TCP connections.
- **Memory Management:** Working with smart pointers such as `std::shared_ptr`.
- **C++20:** Applying lambda expressions and structured bindings.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| C++20 | Programming language |
| Boost.Asio | Asynchronous networking |
| Boost.Program_options | Command-line argument handling |
| CMake | Build configuration |
| GCC / Clang / MSVC | C++ compilation |
| Wireshark | Network traffic analysis |
| Nmap | Reference for port scanning techniques |

## Prerequisites

### Required Knowledge

- Basic C++ programming.
- Understanding of classes and functions.
- Familiarity with IP addresses and port numbers.
- Basic knowledge of TCP and UDP.
- Understanding of the TCP handshake.
- Basic command-line operations.

### Development Requirements

- CMake 3.31+
- C++20-compatible compiler.
- Boost development libraries.
- Terminal or command-line environment.

## Installation and Setup

### 1. Install Dependencies

For Ubuntu or Debian:

```bash
sudo apt update
sudo apt install build-essential cmake libboost-all-dev
