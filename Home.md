Here’s a suggested format for a **GitHub Wiki Page** for your tool **Enola-Finds**. You can copy and paste this content into the appropriate sections of your GitHub Wiki.

---

# Enola-Finds Wiki

## Overview

**Enola-Finds** is an advanced OSINT (Open-Source Intelligence) tool designed to automate and streamline the process of gathering information about domains, IPs, and websites. Inspired by **Enola Holmes**, the sharp-witted detective from the movie, Enola-Finds embodies her investigative spirit, providing users with the power to uncover details efficiently and intelligently.

This tool is perfect for ethical hackers, cybersecurity professionals, and pentesters who need to gather actionable intelligence for security assessments.

---

## Features

- **Multithreading**: Run multiple tools simultaneously for faster results.
- **Batch Target Scanning**: Supports scanning multiple domains or IPs in a single session.
- **HTML Report Generation**: Automatically generate structured reports after each scan.
- **Integrated Tools**: Enola-Finds integrates popular tools such as `nmap`, `whois`, `Sublist3r`, `gobuster`, `nikto`, and more, under one powerful interface.
- **Progress Bars and Logging**: Keep track of tool installations and operations with progress bars and detailed logs.
- **Retry Mechanism**: Automatically attempts to reinstall any tool that fails during installation.
- **Password Authentication**: Secures the tool’s operations with user authentication.
- **Cron Scheduling**: Automate regular scans using cron jobs.
  
---

## Installation

To install and run **Enola-Finds**, follow the steps below:

### Prerequisites
- A Debian-based Linux distribution (e.g., Parrot , Kali-Linux )
- Sudo privileges

### Installation Steps:
1. Clone the repository:
    ```bash
    git clone https://github.com/HackersParadisee/Enola-Finds.git
    cd Enola-Finds
    ```

2. Make the script executable:
    ```bash
    chmod +x Enola-Finds.sh
    ```

3. Run the installation script:
    ```bash
    ./Enola-Finds.sh
    ```

This script installs all the necessary dependencies and tools for you, including `nmap`, `dnsenum`, `Sublist3r`, and others.

---

## Usage

To start **Enola-Finds**, simply run the following command:

```bash
./Enola-Finds.sh
```

After launching, you'll be prompted to provide a target domain or IP address. You can choose from several tools, or run all tools in sequence for a comprehensive scan.

### Available Tools:
- **Nmap**: Network exploration and security auditing.
- **Whois**: Domain and IP ownership lookup.
- **DNSenum**: DNS enumeration.
- **Sublist3r**: Fast subdomain enumeration.
- **Dirb**: Directory brute force.
- **Gobuster**: Directory and DNS brute force.
- **Nikto**: Web server vulnerability scanner.
- **WhatWeb**: Website fingerprinting.
- **WafW00f**: Web Application Firewall detection.
- **DNSrecon**: DNS enumeration and brute forcing.
- **SSLscan**: SSL/TLS security testing.

---

## Reporting and Logs

After each scan, **Enola-Finds** generates logs and reports:

- **Logs**: All actions and tool outputs are saved in `enola_finds.log` by default.
- **Reports**: An HTML report is generated summarizing the results of all tools used during a scan.

Reports are automatically saved in the `reports/` directory for easy access.

---

## Configuration

The tool uses a simple `config.ini` file for customizable settings. This file allows you to set:
- Default target domains or IPs
- Output directories for logs and reports
- API keys (e.g., Shodan API)

---

## Scheduling Scans

You can automate recurring scans with **Enola-Finds** using cron jobs. The tool comes with an easy interface to help you schedule these scans.

To create a scheduled scan:
1. From the main menu, select the **Schedule Scan** option.
2. Input the target and the desired cron timing.

---

## Contribution

We welcome contributions! To contribute to Enola-Finds:
1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Open a pull request with a detailed description of your changes.

For any ideas, issues, or improvements, feel free to open an issue on GitHub.

---

## License

**Enola-Finds** is licensed under the MIT License. See the `LICENSE` file for more details.

---

## Authors

- **Yash Pawar** - yashpawar1199@gmail.com
- **Om Navale** - omnavale930@gmail.com
- **Siddhanth Gaikwad** - siddhanthgaikwad7@gmail.com

This tool is intended for **educational** and **ethical hacking** purposes only. Please ensure you have permission to scan any targets you choose to investigate using Enola-Finds.

---

This content provides a well-rounded introduction, usage guide, and contribution guidelines for **Enola-Finds** on your GitHub Wiki. Let me know if you need any further modifications!