# MeshMind CLIX

CLIX is MeshMind’s smart utility management prototype for Bangladesh. It brings electricity, water, and gas monitoring into one platform. The project pairs a web application with a LoRaWAN-based smart metering design and research on how utilities and households could use it.

## Top 15 at Startup World Cup Bangladesh 2025

Our team placed in the **top 15 out of 4,500 teams** at **Startup World Cup Bangladesh 2025**.

![The MeshMind team with the CLIX smart meter prototype, gateway, and dashboard](MeshMind/Events/Startup%20World%20Cup%202025/startup.jpg)

## What CLIX covers

- **Customer portal** for live utility readings, usage history, bills, and outage information.
- **Admin portal** for device management, outage reporting, and usage analytics.
- **Metering and analytics** with a Python script for reading Arduino serial data, a separate analytics script, and project documentation outlining the LoRaWAN network design.

## Explore the project

| Location | Contents |
| --- | --- |
| [Web application](index.php) | PHP entry point, with the customer and admin pages in [`php/`](php/) and frontend assets in [`js/`](js/) and [`css/`](css/). |
| [Database](db/) | MySQL schema and database export. |
| [Python scripts](python/) | Arduino serial reader and utility analytics. |
| [CLIX documentation](doc/) | Final project report, short paper, and presentation. |
| [MeshMind project archive](MeshMind/) | Research papers, surveys, stakeholder interviews, diagrams, and hardware prototype materials. |

Start with the [final project report](doc/CLIX%20-%20Final%20Project%20Report.pdf) for the system design, research findings, and proposed deployment plan.
