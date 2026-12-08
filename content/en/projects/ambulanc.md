---
title: "Ambulanc: wildlife rescue transport app (internship)"
type: projects
url: /en/projects/ambulanc/
---
My 2019 internship project for the Erdőmentők Foundation: a web app to
organise volunteer transport of the injured wild animals the foundation
cares for.

## The problem

A rescued animal may travel in several legs, each driven by a different
volunteer. The drivers, their regular routes and the handovers were arranged
by hand.

## What the app does

- **Volunteers** register, confirm their e-mail address and are approved by
  an administrator. Each volunteer records regular routes: town, day and time.
- **Transports** are split into legs between handover stations, so one
  journey can be covered by several drivers.
- **Animals** are recorded with species, carrier size, headcount, and whether
  the animal is injured or dangerous.
- **Administration:** CRUD screens for animals, stations, routes, recurring
  trips and transports; user and permission management.

## How it was built

Plain PHP with PDO and MySQL, PHPMailer for e-mail. The database was designed
first: an ER diagram, a relational schema and normalisation, ending in 19
tables. A work log recorded 325 hours between August and November 2019.

The route planner was not finished.

## Later

In 2021 I started a rebuild in Laravel 8 with Jetstream and Livewire; the
linked repository is that rebuild, which got no further than accounts and the
user model. The idea returned in the animal-transport module of
[Nexus](/en/projects/nexus/).
