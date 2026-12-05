# Zeus OS — Customer Documentation

**Zeus OS** is the visual day-2 control plane for **KubeVirt** virtual machines and Kubernetes infrastructure. This package is written for operators, platform admins, and FinOps users — not application developers hacking on the source tree.

| You want to… | Open |
|--------------|------|
| Prerequisites, install, upgrade, uninstall | [Install guide](install.md) |
| Log in and take the first steps | [Getting Started](getting-started.md) |
| Learn the shell (nav, search, workspaces) | [Using the Dashboard](using-the-dashboard.md) |
| Follow a page, step by step | [Page-by-page guides](pages/README.md) |
| Multi-page jobs (create, migrate, contain…) | [Common workflows](workflows.md) |
| Look up any screen by route | [Complete page index](PAGE_INDEX.md) |
| Deploy, auth, TLS, ports | [Admin basics](admin-basics.md) |
| Browse capabilities by theme | [Features](../FEATURES.md) |
| Report a problem | [sales@zyvor.dev](mailto:sales@zyvor.dev); security issues: security@zyvor.dev |

## Printable PDFs

| PDF | Contents |
|-----|----------|
| [`Zeus-OS-Customer-README.pdf`](pdf/Zeus-OS-Customer-README.pdf) | This overview |
| [`Zeus-OS-Getting-Started.pdf`](pdf/Zeus-OS-Getting-Started.pdf) | Access, login, dashboard basics, common workflows |
| [`Zeus-OS-Page-by-Page.pdf`](pdf/Zeus-OS-Page-by-Page.pdf) | Every dashboard page |
| [`Zeus-OS-Admin-Basics.pdf`](pdf/Zeus-OS-Admin-Basics.pdf) | Deploy, auth, TLS, ports |

## Product at a glance

```text
  Web dashboard  →  see inventory, operate VMs, consoles, cost, security
  TUI (zeus-os)  →  k9s-style terminal for the same cluster
  CLI            →  script power / snapshot / guest actions
  REST + WS API  →  /api/v1 (OpenAPI in Developer Center)
```

The terminal UI and CLI are not published as downloads yet; see the [install guide](install.md#what-you-can-download-today).

Zeus OS operates what is already running on Kubernetes + KubeVirt. VMware import / conversion lives in sibling products (**Transiva**, **h2kvm**); Zeus links out to those engines from Migrations / Migration Factory.

## How this manual is organized

1. **Install** and **Getting started** — prerequisites, URL, login, first five workflows.
2. **Using the dashboard** — sidebar, command palette, browse vs workbench.
3. **Page-by-page** — a guide for **every** dashboard screen (purpose, when to use it, steps, related pages). All 132 sidebar routes plus workbench pages, wizards, product centers, and Settings categories are covered.
4. **Page index** — every route with a one-line purpose and a link to its guide.
5. **Admin basics** — what platform admins configure before operators use the UI.

## Support surfaces (quick map)

| Need | Typical path |
|------|----------------|
| VM inventory & power | `/vms` → workbench `/vms/:namespace/:name` |
| Create a VM | `/vm-setup` or `/vms/new` |
| Live console (VNC/serial) | VM workbench → Console · `/consolehub` |
| Storage / PVCs | `/storage` |
| Network containment | `/packetwolf` |
| Backup / restore | `/velero`, `/backup-wizard`, `/restore-wizard` |
| Cost | `/cost-intelligence`, `/rightsizing` |
| Incidents | `/incidents` |
| Attention | `/attention` |
| Settings | `/settings` |

---

*ZyvorAI Labs · [zyvor.dev](https://zyvor.dev) · Zeus OS*
