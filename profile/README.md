# ZipNGo, LLC

**Independent software company based in Florida building local-first desktop applications.**

Welcome to the official GitHub organization for **ZipNGo, LLC**. We build focused, privacy-first software that users own outright—starting with our flagship product, **Egret Money**.

## About Us

ZipNGo, LLC is an independent software company. This organization hosts our active product development, shared tooling, and documentation.

## Flagship Product: Egret Money

> *"Pay once. Own it forever. Your banking data never leaves your computer."*

**Egret Money** is a local-first, cross-platform desktop budgeting and cashflow application for macOS, Windows, and Linux. Built for **1099 contractors, freelancers, UGC/content creators, solo LLC owners**, and privacy-minded personal budgeters, it bridges the gap between irregular business income and personal cashflow—completely offline, with zero bank logins or recurring subscriptions.

## Products

| Product | Status | Platforms | Stack |
| --- | --- | --- | --- |
| **Egret Money** | In Development | macOS, Windows, Linux | TypeScript, Electron, React 19, Express 5, SQLite |
| **GEDTree** | In Development | macOS, Windows, Linux, Web | JavaScript, Python | 
| **GENView** | In Development | macOS, Windows, Linux, Web | JavaScript, Python | 

### Egret Money: Key Capabilities

- **Isolated Local Workspaces:** Hot-swap between `Freelancer / 1099`, `Personal / W-2`, and `Business / LLC Only` profiles, each with its own local database and receipt storage.
- **1099 Invoicing & Tax Planning:** Flexible invoice tracking with weekend-adjusted settlement dates, a built-in PDF Invoice Builder, automated tax reserve set-asides, `Q1`–`Q4` quarterly tax tracking, and CSV deduction exports.
- **Owner Draws & Split Expenses:** Bi-weekly Owner Draw scheduling from Business to Personal checking, plus `BUSINESS`, `PERSONAL`, and configurable `SPLIT` expense allocations.
- **Cashflow Calendar & Budgeting:** Interactive cashflow calendar with Safe-to-Spend projections, account/credit/loan schedules, category rollover, and sinking funds.
- **Offline Privacy & Financial Precision:** Embedded local SQLite (`WAL` mode) with pre-migration auto-backups, manual export/restore, and App Lock—with all monetary values stored in integer cents and rates/splits in basis points (`100 bps = 1.00%`).

## Tech Stack

Egret Money is written end-to-end in **TypeScript**:

- **Desktop Shell:** Electron + TypeScript (`electron-builder` for macOS, Windows, and Linux)
- **Frontend:** React 19, Vite, Tailwind CSS v4, Lucide Icons
- **Backend & Database:** Embedded Node.js / Express 5, Prisma ORM, local SQLite, Zod, `pdf-lib`
- **Version Control & CI:** GitHub

## Community & Contributing

- **Bug Reports & Feedback:** Open an issue in the relevant repository once public, or reach out via email.

## Links & Contact

- **GitHub:** [github.com/ZipNGoLLC](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FZipNGoLLC)
- **Email:** [hello@egretmoney.app](mailto:hello@egretmoney.app)
- **Socials:** https://bsky.app/profile/egretmoney.app

*© ZipNGo, LLC. All rights reserved unless otherwise specified in individual repositories.*
