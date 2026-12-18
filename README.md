# Status Page

![TypeScript](https://shieldcn.dev/badge/TypeScript.svg?color=007ACC&logo=typescript&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![React](https://shieldcn.dev/badge/React.svg?color=61DAFB&logo=react&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Vite](https://shieldcn.dev/badge/Vite.svg?color=6B1EB9&logo=vite&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![TailwindCSS](https://shieldcn.dev/badge/TailwindCSS.svg?color=38BDF8&logo=tailwindcss&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Cloudflare](https://shieldcn.dev/badge/Cloudflare.svg?color=F38020&logo=cloudflare&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![Make](https://shieldcn.dev/badge/Make.svg?color=6D00CD&logo=make&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![ntfy](https://shieldcn.dev/badge/ntfy.svg?color=50B7A1&logo=ntfy&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)
![PurgeCSS](https://shieldcn.dev/badge/PurgeCSS.svg?color=14161A&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDBDNS4zNzMgMCAwIDUuMzczIDAgMTJhMTIgMTIgMCAwIDAgOS43NjQgMTEuNzkxYy4wNDgtMS4wMDMuMDUyLTIuNTUuMDQ3LTkuOTY3IDAtNS40ODQuMDAzLTkuOTk1LjAxMy0xMC4wMjMuMDI4LS4wOCAyLjI2LS4wNDIgMi42NzguMDQ3YTQuOSA0LjkgMCAwIDEgMy4wNzggMi4wOCA0LjgzNCA0LjgzNCAwIDAgMS0uNyA2LjE2NGMtLjkyNC44NzgtMi4wNDEgMS4zMzQtMy4yOSAxLjMzNC0uMjI1IDAtLjI5LjAxMi0uMzA1LjA2OC0uMDEuMDQzLS4wMiAyLjQxOC0uMDE0IDUuMjg3djUuMTk2QTEyIDEyIDAgMCAwIDEyIDI0YzYuNjI3IDAgMTItNS4zNzMgMTItMTJTMTguNjI3IDAgMTIgMG0tLjY5MSA0LjMxcS0uMDE4LjAwNC0uMDIuMDYzYy0uMDE4LjI0NS0uMDIzIDguMzU4LS4wMDQgOC4zOS4wMS4wMi4wNzUtLjAxNC4xNDUtLjA3IDIuNjczLTEuOTUyIDMuNDY3LTIuNzkyIDMuNzM4LTMuOTM5LjE0LS43NDYtLjE3NC0xLjQ2Ni0xLjAxLTIuMy0uNjk5LS43Mi0xLjY5Mi0xLjM1OC0yLjc3OS0yLjA5OS0uMDM4LS4wMzMtLjA1OC0uMDQ3LS4wNy0uMDQ0eiIvPjwvc3ZnPg==&valueColor=white&logoColor=white&size=xs&height=20&fontSize=11&iconSize=12&radius=3&padX=6)

Status page for my projects built on Cloudflare.

## Overview

Fork of UptimeWorker with custom modifications. It monitors my projects (Portfolio, Set Intersection, Table Tennis Manager) and splits TTM into FE/BE/DB for granular monitoring. The granular split was a bit of a pain to set up, but now I can see exactly which part is failing. And for notifications I use Make as a bridge between Cloudflare Workers and ntfy, since they can't talk to each other directly.

## Tech stack

- **Core:** TypeScript, React, Vite, TailwindCSS
- **Deploy:** Cloudflare Pages, Cloudflare Workers
- **Storage:** Cloudflare KV
- **Automation:** Make
- **Notifications:** ntfy
- **Assets:** PurgeCSS

## Website

[Status Page](https://mk-forge-status.pages.dev)

## Screenshots

![Status page](https://raw.githubusercontent.com/mk-forge/status-page/main/Screenshots/status_page.png)
![Status page detail](https://raw.githubusercontent.com/mk-forge/status-page/main/Screenshots/status_page_detail.png)
![Make automation](https://raw.githubusercontent.com/mk-forge/status-page/main/Screenshots/make_automation.png)
![Ntfy notification](https://raw.githubusercontent.com/mk-forge/status-page/main/Screenshots/ntfy_notification.png)

## Credits

Based on [UptimeWorker](https://github.com/UptimeWorker/UptimeWorker) by [slymb](https://github.com/slymb).

## License

[Apache-2.0](LICENSE)