---
up:
  - "[[Home]]"
related:
  - "[[Webservers]]"
created: 2026-10-05
in:
  - "[[Views]]"
---

The trust's servers, network, and devices — everything that keeps the schools' systems running.

Flagship write-up: [[2026 06 16 - Webserver Updates]]

> [!leaf]- ## Patching & package management
> - [[dnf-automatic]]
> - [[YUM (Yellowdog Updater, Modified)]]
> - [[Dandified YUM]]
> - [[yum-utils]]
> - [[check-restarts script]]

> [!leaf]- ## Outbound mail chain
> check-restarts.sh → [[s-nail]] → [[msmtp]] → [[sendmail]] → Office 365
> - [[s-nail]]
> - [[msmtp]]
> - [[sendmail]]

> [!leaf]- ## Networking hardware
> - [[Cat6 Cables]]
> - [[Fibre Optic Cables]]

> [!leaf]- ## Device management
> - [[Staff MacBook setup 2026]]

---

> [!activity]+ ## Everything in this folder
> ```dataview
> TABLE WITHOUT ID
>  file.link as "",
>  file.mtime as "Updated"
> FROM "Atlas/IT Infrastructure"
> SORT file.mtime desc
> ```

Back to [[Home]]
