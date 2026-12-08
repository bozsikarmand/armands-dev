---
title: "Bookshop system (BSc thesis)"
type: projects
url: /en/projects/bookshop-thesis/
---
My BSc thesis at the University of Szeged (Institute of Informatics), 2019.
Hungarian title: *Könyvesbolti rendszer elemzése, digitális alapokra
helyezése, új implementáció készítése C# nyelven, SQL adatbázis
felhasználásával* (Analysis of a bookshop system, its move to digital
foundations, and a new implementation in C# with an SQL database).

## The task

A fictional, fully manual bookshop is analysed and moved to digital services,
across the whole software lifecycle: analysis, design, implementation and
testing. The new system sells e-books only, for environmental reasons.

## Analysis and design (SSADM)

- data flow diagrams of the current system (physical, levels 1 and 2) and
  its logical model
- requirements specification, then logical and physical data flows of the
  new system
- entity model and ER diagram, turned into a relational schema and
  normalised to third normal form
- entity–event and role–function matrices, table designs

The book data came from the Hungarian Electronic Library (MEK).

## The application

A desktop application in C# and WPF (.NET Framework 4.6.1), with LINQ to SQL
on Microsoft SQL Server 2017 and 9 tables.

- **Customers:** registration and login, profile and password change, a
  forgotten-password e-mail with a temporary password, browsing and buying
  books, recommendations by interest, the 10 newest books, purchase history.
- **Invoices:** a PDF e-invoice (iTextSharp), sent by e-mail after the terms
  and the privacy notice are accepted.
- **Administrators:** user, book and author management, and statistics
  charts (LiveCharts).
- **Passwords** are hashed with BCrypt.

Testing followed use-case-based test protocols.

## Looking back

The thesis listed the next steps: a web version on ASP.NET Core, two-factor
login, online payment, and book data from an ISBN service.

Source: the thesis, its database and the code are in
[bsc-thesis-bookshop](https://gitlab.com/bozsikarmand/bsc-thesis-bookshop); the submitted
implementation package is in
[bsc-thesis-implementation](https://gitlab.com/bozsikarmand/bsc-thesis-implementation).
