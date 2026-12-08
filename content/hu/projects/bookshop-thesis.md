---
title: "Könyvesbolti rendszer (szakdolgozat)"
type: projects
url: /hu/projects/bookshop-thesis/
---
BSc-szakdolgozatom a Szegedi Tudományegyetemen (Informatikai Intézet), 2019.
Címe: *Könyvesbolti rendszer elemzése, digitális alapokra helyezése, új
implementáció készítése C# nyelven, SQL adatbázis felhasználásával*.

## A feladat

Egy kitalált, teljesen kézi működésű könyvesbolt elemzése és digitális
szolgáltatásokra állítása a teljes szoftver-életcikluson át: elemzés,
tervezés, megvalósítás és tesztelés. Az új rendszer környezettudatossági
okból csak e-könyveket árul.

## Elemzés és tervezés (SSADM)

- a jelenlegi rendszer adatfolyam-ábrái (fizikai, 1. és 2. szint) és logikai
  modellje
- követelményspecifikáció, majd az új rendszer logikai és fizikai
  adatfolyamai
- egyedmodell és ER-diagram, relációs sémává alakítva és harmadik normálformára
  hozva
- egyed–esemény és szerepkör–funkció mátrix, táblatervek

A könyvadatok a Magyar Elektronikus Könyvtárból (MEK) származtak.

## Az alkalmazás

Asztali alkalmazás C#-ban és WPF-ben (.NET Framework 4.6.1), LINQ to SQL-lel
Microsoft SQL Server 2017-en, 9 táblával.

- **Vásárlók:** regisztráció és belépés, profil- és jelszómódosítás,
  elfelejtett jelszó esetén ideiglenes jelszó e-mailben, könyvek böngészése és
  vásárlása, ajánlás érdeklődési kör szerint, a 10 legújabb könyv, vásárlási
  előzmények.
- **Számlák:** PDF e-számla (iTextSharp), e-mailben küldve, miután a vásárló
  elfogadta a feltételeket és az adatkezelési tájékoztatót.
- **Adminisztrátorok:** felhasználók, könyvek és szerzők kezelése,
  statisztikai diagramok (LiveCharts).
- **Jelszavak** BCrypt-hash-sel tárolva.

A tesztelés használatieset-alapú tesztjegyzőkönyvek szerint történt.

## Visszatekintve

A dolgozat felsorolta a következő lépéseket: webes változat ASP.NET Core-on,
kétlépcsős belépés, online fizetés és könyvadatok ISBN-szolgáltatásból.

Forrás: a dolgozat, az adatbázis és a kód a
[bsc-thesis-bookshop](https://gitlab.com/bozsikarmand/bsc-thesis-bookshop) repóban van, a beadott
implementációs csomag a
[bsc-thesis-implementation](https://gitlab.com/bozsikarmand/bsc-thesis-implementation) repóban.
