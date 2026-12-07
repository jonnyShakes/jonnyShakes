# Jonathan Laughlin aka jonnyShakes

> _Software Developer · Senior Software Developer and Engineer / specializing in .NET technologies_

<!-- TODO: Replace with your own introduction -->
Hi, I'm Jonathan. I'm a software developer with 22 years of experience building
Web, Mobile, API, and Desktop applications using C#.NET, Visual Basic.NET, Javascript, and SQL database back-ends. I enjoy
**[what motivates you: solving hard problems, shipping products, mentoring, etc.]**.

📫 **Contact:** [LinkedIn](https://www.linkedin.com/in/jonathan-laughlin-9b690488) | [GitHub](https://github.com/jonnyshakes)

---

## Table of Contents

- [At a Glance](#at-a-glance)
- [Milestones](#milestones)
- [Nerd Alert](#nerd-alert)
- [Projects](#projects)
- [Interests](#interests)

---

## At a Glance

| | |
|---|---|
| **Experience** | 22 years in software development |
| **Current Role** | Sr. Software Developer at AnazaoHealth Corporation |
| **Languages** | C#.NET, Visual Basic.NET, Javascript, SQL |
| **Frameworks & Tools** | .NET, React, Docker |
| **Cloud & Infra** | Azure, AWS, Kubernetes |
| **Location** | Las Vegas, NV - Remote |

---

## Milestones

<!-- Career highlights, newest first -->

- **[Year]** — [Milestone, e.g., promoted to Senior Engineer at Company]
- **[Year]** — [Milestone, e.g., led migration of X to Y, reducing costs by Z%]
- **[Year]** — [Milestone, e.g., earned certification / degree]
- **[Year]** — [Milestone, e.g., started career as Developer at Company]

---

## Nerd Alert

<!-- The fun, deep-technical stuff you geek out about -->

- Home Lab:
	- 24 port 10GbE switch
	- Linux Ubuntu Server running TailScale VPN, Portainer, Docker containers, and Claude Code
	- Runs on a hybrid mesh and container network architecture
		- Tailscale providing secure external access
		- Docker isolating internal application traffic
		- Client devices connect over an encrypted WireGuard tunnel
		- Private Docker bridge network routes traffic between web apps, API, and database
	- Windows Development Laptop with VS Code, Visual Studio, and WSL2

+-----------------------------------------------------------------------+
|                        TAILSCALE MESH NETWORK                         |
|                    (Encrypted WireGuard Overlay)                      |
|                                                                       |
|   +-----------------------+               +-----------------------+   |
|   | MS Windows Dev Laptop |               |        iPhone         |   |
|   |  (Tailscale Client)   |               |  (Tailscale Client)   |   |
|   +-----------+-----------+               +-----------+-----------+   |
|               |                                       |               |
|               +-------------------+-------------------+               |
|                                   |                                   |
|                                   v (HTTPS / HTTP via Tailscale IP)   |
|   +---------------------------------------------------------------+   |
|   |              LENOVO THINKPAD T440s (Host Machine)             |   |
|   |                 OS: Ubuntu Server 26.04 LTS                   |   |
|   |                 Tailscale Node (100.x.y.z)                    |   |
|   |                                                               |   |
|   |   +-------------------------------------------------------+   |   |
|   |   |              PORTAINER.IO (Management UI)             |   |   |
|   |   +-------------------------------------------------------+   |   |
|   |                                                               |   |
|   |   +-------------------------------------------------------+   |   |
|   |   |         DOCKER BRIDGE NETWORK (Internal Only)         |   |   |
|   |   |                                                       |   |   |
|   |   |   +-------------------+       +-------------------+   |   |   |
|   |   |   |  C# .NET Web App  |       |   Rust Web App    |   |   |   |
|   |   |   |  (Exposed Port)   |       |  (Exposed Port)   |   |   |   |
|   |   |   +---------+---------+       +---------+---------+   |   |   |
|   |   |             |                           |             |   |   |
|   |   |             +-------------+-------------+             |   |   |
|   |   |                           |                           |   |   |
|   |   |                           v (Internal DNS)            |   |   |
|   |   |               +-----------------------+               |   |   |
|   |   |               |   C# .NET Web API     |               |   |   |
|   |   |               |   (Internal / API)    |               |   |   |
|   |   |               +-----------+-----------+               |   |   |
|   |   |                           |                           |   |   |
|   |   |                           v (Internal DNS)            |   |   |
|   |   |               +-----------------------+               |   |   |
|   |   |               |     SQL Database      |               |   |   |
|   |   |               |  (No Host Port Bound) |               |   |   |
|   |   |               +-----------------------+               |   |   |
|   |   +-------------------------------------------------------+   |   |
|   +---------------------------------------------------------------+   |
+-----------------------------------------------------------------------+

- [A favorite tool, language feature, or setup detail]
- [A hot take or obscure fact you enjoy sharing]

---

## Projects

<!-- Copy this block for each project -->

### [Project Name]
**Tech:** [Stack used] · **Link:** [repo or demo URL]

[One or two sentences on what it does, the problem it solves, and your role.]

### [Project Name]
**Tech:** [Stack used] · **Link:** [repo or demo URL]

[One or two sentences on what it does, the problem it solves, and your role.]

---

## Interests

<!-- Life outside of (or alongside) code -->

- [Interest, e.g., hiking]
- [Interest, e.g., woodworking]
- [Interest, e.g., reading sci-fi]
