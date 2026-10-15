# Shackworks contributor whitepaper

> Status: first draft. Written from the code and the repositories' own notes. Pages marked *Draft* or with a To write list are incomplete; fix them as you learn better.

This wiki explains how Shackworks is built and why, for people who want to change it. It is not the user documentation (that lives on the [docs site](https://docs.shackworks.app)) and not the install guide. If you want to *use* Shackworks, start there. If you want to *contribute*, start here.

## What Shackworks is

Shackworks is a self-hosted logbook for amateur radio clubs: general logging, contests (scored from JSON templates, Cabrillo-ready), POTA, a live radio link, statistics and a dashboard. A club installs it as one container and names its own instance in a setup wizard. An optional central server, Shackworks Net, lets instances share contest templates, themes, a calendar and leaderboards, but no instance ever depends on it.

## Read in this order

| # | Page | You will learn |
|---|---|---|
| 1 | [Overview and Principles](Overview-and-Principles) | The rules every change is judged against |
| 2 | [System Architecture](System-Architecture) | The five components and how they connect |
| 3 | [Instance App](Instance-App) | Server, web app, shared code, database, realtime |
| 4 | [Authentication and Roles](Authentication-and-Roles) | Providers, roles, permissions |
| 5 | [Contest Engine](Contest-Engine) | Templates as data, scoring pipeline, Cabrillo |
| 6 | [Radio Bridge](Radio-Bridge) | Scripts, the Windows bridge app, the protocol |
| 7 | [Container, Admin Panel and Install](Container-Admin-Panel-and-Install) | Supervisor, panel, configuration, backups |
| 8 | [Shackworks Net](Shackworks-Net) | The central server: linking, signing, sharing, library |
| 9 | [Themes and Design](Themes-and-Design) | Design language, theme API, brand kit |
| 10 | [Documentation Site](Documentation-Site) | How the docs are built and where they stand |
| 11 | [Security and Privacy Model](Security-and-Privacy-Model) | What we protect and the lines we do not cross |
| 12 | [Contributing Workflow](Contributing-Workflow) | Set up, test, rules for new code, release flow |
| 13 | [Glossary](Glossary) | Ham radio and project terms |

## The repositories

| Repository | What it is | Stack |
|---|---|---|
| `shackworks` | The instance app: server, web app, admin panel, container, radio bridge | Node 24, Hono, SQLite, React, Vite |
| `shackworks-net` | Home page and Shackworks Net (the central server) | Astro on Cloudflare Workers, D1, R2 |
| `shackworks-docs` | The documentation site | Astro + Starlight |
| bridge (inside `shackworks`) | Radio bridge scripts and the Windows bridge app | Node/PowerShell; C# / .NET with Avalonia |
| `shackworks-brandkit` | Logos, palette, design tokens | SVG, PNG, CSS |

Licence: the app is AGPL-3.0.

## About these pages

They live in this wiki instead of the docs site because they are for contributors and change with the code. As everywhere else, keep names, hosts, callsigns and accounts of real people and clubs out of them.
