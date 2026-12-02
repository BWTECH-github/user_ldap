# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)

## [0.21.2] - 2026-12-02

### Fixed

- Deutsche Übersetzungen vollständig: fehlende Texte ergänzt, Deutsch (Schweiz) und Deutsch (Österreich) vollständig.

## [0.21.1] - 2026-11-09

### Fixed

- Fehler behoben.

## [0.21.0] - 2026-09-29

Inhaltlich gleich 0.20.7, geändert ist nur die Versionsnummer.

### Changed

- **Versionsnummer auf 0.21.0 angehoben, damit die Migration aus 0.20.6 beim
  Update läuft.** Der Kern aktualisiert eine App nach Ordnertausch und
  `occ upgrade` nur, wenn sich mindestens die zweite Stelle ihrer
  Versionsnummer ändert (`OC_App::shouldUpgrade`). Ändert sich nur die dritte
  Stelle (0.20.5 → 0.20.6 oder 0.20.7), trägt er die neue Nummer ein und
  führt weder Migrationen noch Repair-Schritte aus. `Version20260926130000`
  blieb so offen, und die verwaisten Hintergrundjobs `UpdateGroups` und
  `CleanUp` blieben stehen, bis jemand `occ migrations:migrate user_ldap` von
  Hand aufrief. Mit 0.21.0 läuft die Migration beim Update von 0.20.5 wie von
  0.20.6 und 0.20.7 aus. Am Code ändert sich nichts. Anders als bei einem
  Sprung in der dritten Stelle zeigt die Instanz zwischen Ordnertausch und
  `occ upgrade` statt der Anmeldung die Update-Seite; mit eingeschaltetem
  user_ldap ist das HTTP 503 mit dem Verweis auf die Kommandozeile.

## [0.20.7] - 2026-09-29

Nicht zu verwechseln mit 0.20.7 auf `redesign` (dort = 0.20.5 dieses
Zweiges). `redesign` (1.0.1) hat beide Fehler unten ebenfalls und bekommt die
Korrektur beim Übertrag unter eigener Nummer.

### Fixed

- **Die erste LDAP-Konfiguration schrieb eine Deprecation ins Protokoll.**
  `occ ldap:create-empty-config` ohne bestehende Konfiguration führte zu
  `ltrim(): Passing null to parameter #1` (Stufe 3, `lib/Helper.php#219`):
  `nextPossibleConfigurationPrefix()` nahm das alphabetisch größte Präfix, und
  ohne Konfiguration war das null.
- **„Neue Konfiguration" im Admin-Panel konnte eine bestehende Konfiguration
  überschreiben.** Aus demselben Grund führte eine benannte Konfiguration, die
  im Alphabet hinter `s` liegt (`occ ldap:create-empty-config test`), zurück
  auf `s01`. Das Admin-Panel legte die „neue" Konfiguration dann unter `s01`
  an und setzte dabei alle Werte der bestehenden `s01` auf die Vorgaben
  zurück (Host, Bind-DN, Kennwort, Filter). `occ ldap:create-empty-config`
  meldete eine neue Konfiguration `s01`, legte aber keine an. Ab der
  hundertsten Konfiguration sortierte zudem `s100` vor `s99`. Das nächste
  Präfix ergibt sich jetzt aus der höchsten Zahl aller Präfixe der Form
  `s<Zahl>` (Groß-/Kleinschreibung egal) und ist nie ein bestehendes.
- **`occ group:list` ohne Suchmuster schrieb zwei Deprecations ins
  Protokoll.** Der Kern reicht den fehlenden Suchbegriff als null an
  `getGroups()` durch; `escapeFilterPart()` gab ihn an `strlen()` und
  `preg_replace_callback()` weiter (`lib/Access.php#1469` und `#1480`). null
  gilt jetzt als leere Suche.

## [0.20.6] - 2026-09-26

Nicht zu verwechseln mit 0.20.6 auf `redesign` (dort = 0.20.4 dieses
Zweiges). Beim Übertrag nach `redesign` bekommt dieser Stand dort eine eigene,
höhere Nummer.

### Fixed

- **Nach einem Umzug konnten sich LDAP-Konten mit einem Heimatverzeichnis
  außerhalb des Datenverzeichnisses nicht mehr anmelden.** Seit 0.20.4 weist
  `getHome()` jeden Pfad aus der `homeFolderNamingRule` ab, der weder im
  Datenverzeichnis noch unter `user_ldap.home_base_dirs` liegt. Der Kern ruft
  `getHome()` aber bei jeder Anmeldung und jedem `user:sync` auf, auch für
  Konten, deren Heimatverzeichnis längst in `oc_accounts` steht – übernehmen
  tut er den Wert nur, solange dort nichts steht, eine Abweichung
  protokolliert er bloß. Betroffen waren Konten aus Fassungen ohne
  Eingrenzung (ownCloud 10 mit user_ldap bis 0.19.x, upstream 0.20.0 bis
  0.20.2, owncloud.online bis 0.20.3), etwa `attr:homeDirectory` mit
  `/home/<uid>` oder einem NFS-Pfad, und Konten, bei denen gespeichertes
  Heimatverzeichnis und Attribut auseinanderlaufen (Namensregel nachträglich
  gesetzt, `occ user:move-home`, geändertes Attribut).

  Für ein Konto des LDAP-Backends (`backend = OCA\User_LDAP\User_Proxy`) mit
  absolutem Heimatverzeichnis in `oc_accounts` entscheidet jetzt dieses
  gespeicherte Heimatverzeichnis, denn nur damit arbeitet der Kern:
  - Ist es zulässig, gilt wie unter ownCloud 10 der Wert aus dem Verzeichnis.
    Liegt dieser außerhalb der erlaubten Verzeichnisse, steht einmal je
    Anfrage eine Zeile auf Stufe info im Protokoll.
  - Ist es unzulässig, bleibt das Konto gesperrt – auch wenn das Verzeichnis
    inzwischen einen harmlosen Wert liefert. Unzulässig ist ein
    Heimatverzeichnis, das die Wurzel ist oder das Datenverzeichnis (die
    Dateien aller Konten), den Code-, Konfigurations- oder App-Baum oder ein
    Systemverzeichnis (`/etc`, `/root`, `/usr`, `/proc`, `/var/log` …) enthält
    oder gleich einem davon ist, und eines, das außerhalb der erlaubten
    Verzeichnisse im Code-Baum oder in einem Systemverzeichnis liegt. Lag das
    Datenverzeichnis der Altinstanz im Code-Baum (`/var/www/owncloud/data`)
    und liegt es jetzt woanders, gibt `user_ldap.home_base_dirs` das alte
    Verzeichnis frei.

  Neue Konten und Konten mit leerem Heimatverzeichnis unterliegen weiter der
  Eingrenzung. Geschrieben wird nichts; für Konfigurationen mit Namensregel
  kommt je Konto und Anfrage eine Abfrage auf `oc_accounts` hinzu.
- **Hintergrundjobs früherer Fassungen blieben für immer liegen.** 0.9.0 bis
  0.13.x trugen `OCA\User_LDAP\Jobs\UpdateGroups` ein, 0.9.0 (ownCloud
  10.0.0) zusätzlich `OCA\User_LDAP\Jobs\CleanUp`. Beide Klassen gibt es nicht
  mehr, der Kern entfernt Jobs beim App-Update nicht, und seine Liste alter
  Jobs führt `CleanUp` nur mit führendem Backslash. Die Einträge ließen sich
  nicht bauen und wurden bei jedem Versuch protokolliert. Die neue Migration
  `Version20260926130000` entfernt genau diese Einträge, solange es die Klasse
  nicht gibt.

## [0.20.5] - 2026-09-22

Entspricht 0.20.7 auf `redesign`; die Nummerierung dieses Zweiges laeuft
eigenstaendig weiter.

### Fixed

- **Jeder Cache-Fehlschlag schrieb eine Protokollzeile.** `getFromCache()` gab
  das Ergebnis von `$this->cache->get()` direkt an `base64_decode()` weiter. Bei
  einem Fehlschlag ist das null, und die implizite Umwandlung nach string ist
  unter PHP 8 eine Deprecation — auf einem belebten Verzeichnisdienst sind das
  Tausende Zeilen am Tag, fuer einen voellig normalen Vorgang. Der Fehlschlag
  kehrt jetzt frueh zurueck. Gemeldet von Scott Barbour (EFAdrive); der Befund
  gilt unveraendert auch fuer upstream.

## [0.20.4] - 2026-09-21

### Security

- **Das Heimatverzeichnis aus dem Verzeichnisdienst wurde ungeprueft
  uebernommen.** `getHome()` hat den Wert der `homeFolderNamingRule` ohne
  Normalisierung zurueckgegeben. Der Wert kommt aus dem LDAP-Verzeichnis, das
  nicht zwangslaeufig unter der Kontrolle der ownCloud-Verwaltung steht: Zeigte
  er auf das Code-Verzeichnis, wurde die Dateiansicht des Nutzers zu Lese- und
  Schreibzugriff auf die PHP-Dateien der Anwendung. Der Pfad wird jetzt
  normalisiert (Symlinks auf dem existierenden Anfangsstueck aufgeloest) und
  muss im Datenverzeichnis liegen oder in einem Verzeichnis, das die Verwaltung
  ueber die neue Einstellung `user_ldap.home_base_dirs` ausdruecklich erlaubt
  hat. Andernfalls wird er abgewiesen und protokolliert. Uebernommen von
  upstream (#849).

- **`escapeFilterPart()` liess Platzhalter am Leben.** Die Ersetzungen liefen
  nacheinander, wodurch die Funktion ihre eigenen Backslashes nachescapte: Aus
  `*` wurde erst `\*` und dann `\\*` - ein escapter Backslash gefolgt von
  einem **rohen** Sternchen. Ein Anmeldename konnte so einen Platzhalter in den
  Suchfilter einschleusen, vor jeder Anmeldung erreichbar. Escapt wird jetzt in
  einem Durchgang in der Hex-Form nach RFC 4515 Abschnitt 3; Steuerzeichen sind
  damit gleich mit abgedeckt. Uebernommen von upstream (#846).

- **Bind-DN und die drei freien Suchfilter wurden nicht von Steuerzeichen
  befreit.** Nur `ldapAgentPassword` lief durch `FILTER_FLAG_STRIP_LOW`.
  `ldapAgentName`, `ldapUserFilter`, `ldapLoginFilter` und `ldapGroupFilter`
  gehen woertlich in die Bind-Anfrage bzw. in den Suchfilter und landen damit
  auf der Leitung zu dem Dienst, der auf dem eingestellten Host und Port
  lauscht. Uebernommen von upstream (#844).

### Added

- Neue Systemeinstellung `user_ldap.home_base_dirs` (Standard: leer): Liste
  zusaetzlicher absoluter Verzeichnisse, in denen ein aus LDAP gelesenes
  Heimatverzeichnis liegen darf. Das Datenverzeichnis gilt immer.

### Changed

- Die Testsammlung fuer `Access`, `Configuration` und `UserEntry` entspricht
  jetzt der von upstream: 278 statt 223 Faelle. Gegen den alten Code fallen
  davon 43.

## [0.20.3] - 2026-08-13

### Changed

- README als Betriebsdokumentation neu geschrieben: Installation, Einstellungen,
  Kommandozeile und Fehlersuche; tote und fremde Verweise entfernt.

## [0.20.2] - 2026-08-13

### Changed

- Produktname, Beschreibung und uebersetzte Zeichenketten nennen owncloud.online;
  Verweise auf Fehlerbereich, Repository und Dokumentation zeigen auf das eigene
  Repository. Screenshots aus fremden Repositories entfernt.

## [Unreleased] - XXXX-XX-XX


## [0.19.1] - 2024-10-23

### Fixed

- [#823](https://github.com/owncloud/user_ldap/pull/823) - Don't hit the LDAP server if no exposed attribute is configured


## [0.19.0] - 2024-01-18

### Added

- [#801](https://github.com/owncloud/user_ldap/pull/801) - Exposed attributes


## [0.18.0] - 2023-07-27

### Changed

- [#796](https://github.com/owncloud/user_ldap/pull/796) - Use alphabetical order instead of natural order
- [#787](https://github.com/owncloud/user_ldap/pull/787) - Always return an int from Symfony Command execute method
- [#783](https://github.com/owncloud/user_ldap/pull/783) - Add condition in `doConnect` for checking network timeout is set
- Minimum core version 10.11, mimimum php version 7.4
- Dependencies updated.

### Fixed

- [#800](https://github.com/owncloud/user_ldap/pull/800) - guessBaseDN: try to parse domain part from a user given in email syntax


## [0.17.0] - 2022-02.24

### Changed

- [#762](https://github.com/owncloud/user_ldap/pull/762) - Include a notice for the recursive group membership algorithm
- [#748](https://github.com/owncloud/user_ldap/pull/748) - [full-ci] Expose group's displayname
- [#734](https://github.com/owncloud/user_ldap/pull/734) - Rise default network timeout to 15 secs
- [#675](https://github.com/owncloud/user_ldap/pull/675) - [full-ci] Do not check for the username if if has been processed already

### Fixed

- [#771](https://github.com/owncloud/user_ldap/pull/771) - fix: fix config file for new transifex client
- [#770](https://github.com/owncloud/user_ldap/pull/770) - Don't trim binary attribute values as this might corrupt the value if it starts with a non-printable ASCII byte.


## [0.16.1] - 2022-11-07

### Changed

- [#678](https://github.com/owncloud/user_ldap/pull/678) - Change color of warning sign for expert settings
- [#711](https://github.com/owncloud/user_ldap/pull/711) - Decode binary GUID where we normally expected string (eDirectory)
- [#760](https://github.com/owncloud/user_ldap/pull/760) - Binary converter

## [0.16.0] - 2021-11-25

### Changed
- Fix user group selection layout [#672](https://github.com/owncloud/user_ldap/pull/672)
- Add a command to invalidate the LDAP cache [#670](https://github.com/owncloud/user_ldap/pull/670)
- Adjust command description [#671](https://github.com/owncloud/user_ldap/pull/671)
- Drop PHP 7.2 in sonar-project.properties [#680](https://github.com/owncloud/user_ldap/pull/680)
- When checking memberof, apply the group filter after getting all groups [#683](https://github.com/owncloud/user_ldap/pull/683)
- Include "memberOf"-based algorithms to find users within groups [#697](https://github.com/owncloud/user_ldap/pull/697)

## [0.15.4] - 2021-07-13

### Fixed
- user_ldap 0.15.3 double quote in passwords does not work [#662](https://github.com/owncloud/user_ldap/issues/662)
- Fix display errors in combination with other apps [#660](https://github.com/owncloud/user_ldap/issues/660)
- [QA] Frontend breaks with other auser auth apps [#659](https://github.com/owncloud/user_ldap/issues/659)
- [QA] tab break into new line hides content [#656](https://github.com/owncloud/user_ldap/issues/656)
- [QA] Login Attributes: LDAP Filter misagligned output [#653](https://github.com/owncloud/user_ldap/issues/653)

## [0.15.3] - 2021-06-14

### Fixed
- Fix display errors in combination with other apps [#660](https://github.com/owncloud/user_ldap/issues/660)
- Fixed read LDAP attribute value 0 returned as null [#599](https://github.com/owncloud/user_ldap/issues/599)
- Security: filter special characters from password field [#636](https://github.com/owncloud/user_ldap/issues/636)
- LDAP multiple base dns break pagination [#307](https://github.com/owncloud/user_ldap/issues/307)

### Changed
- Add warning for disabling email login regarding strict login check [#581](https://github.com/owncloud/user_ldap/issues/581) (Requires 10.5.0)
- Facelift [#597](https://github.com/owncloud/user_ldap/issues/597)
- Bump libraries



## [0.15.2] - 2020-06-16

### Fixed
- Reissue search in case of missing cookie in continued paged search - [#551](https://github.com/owncloud/user_ldap/issues/551)

### Changed
- Bump libraries

## [0.15.1] - 2020-03-09

### Fixed

- Allow plus in LDAP usernames - [#490](https://github.com/owncloud/user_ldap/issues/490)
- Easier tls - [#512](https://github.com/owncloud/user_ldap/issues/512)

## [0.15.0] - 2019-12-20

### Fixed

- Don't delete / disable Users if they change their DN - [#470](https://github.com/owncloud/user_ldap/issues/470)

### Changed

- Drop PHP 7.0 - [#474](https://github.com/owncloud/user_ldap/issues/474)
- Requires ownCloud min-version 10.4

## [0.14.0] - 2019-11-11

### Added

- Add network timeout setting - [#324](https://github.com/owncloud/user_ldap/issues/324)
- Log bind errors [#436](https://github.com/owncloud/user_ldap/pull/436)
- Reuse existing LDAP accounts if available [#165](https://github.com/owncloud/user_ldap/pull/165)

### Changed

- Allow avatars to be changed by users if not provided by LDAP - [#188](https://github.com/owncloud/user_ldap/issues/188)
- Remove PHP 5.6 support - [#388](https://github.com/owncloud/user_ldap/issues/388)
- Clean up Application initialization code - [#396](https://github.com/owncloud/user_ldap/issues/396)
- Remove unused use statements - [#399](https://github.com/owncloud/user_ldap/issues/399) [#400](https://github.com/owncloud/user_ldap/issues/400)
- Simplify connection: Get rid of init method [#437](https://github.com/owncloud/user_ldap/pull/437)
- Replace magic numbers with constants [#435](https://github.com/owncloud/user_ldap/pull/435)

### Fixed

- Only return users valid for ownCloud when getting LDAP group members - [#12](https://github.com/owncloud/user_ldap/issues/12)
- Fix paging when limit is used - [#315](https://github.com/owncloud/user_ldap/issues/315)
- Extract housekeeping part from new LDAP wizard - [#396](https://github.com/owncloud/user_ldap/pull/396)
- loginName2UserName is already called for an object, not a class - [#398](https://github.com/owncloud/user_ldap/pull/398)
- Remove unused use statements - [#400](https://github.com/owncloud/user_ldap/pull/400) - [#399](https://github.com/owncloud/user_ldap/pull/399)
- Include port only if there is port [#425](https://github.com/owncloud/user_ldap/pull/425)
- Remove no longer existing job from appinfo [#430](https://github.com/owncloud/user_ldap/pull/430)


## [0.13.0] - 2018-12-11

### Changed

- Set max version to 10 because core is switching to Semver - [#319](https://github.com/owncloud/user_ldap/issues/319)
- Update Screenshot - [#306](https://github.com/owncloud/user_ldap/issues/306)

### Fixed

- Remove legacy table and resolve dn encoding issues - [#248](https://github.com/owncloud/user_ldap/issues/248)
- Suppress "invalid quota" message if quota isn't set for the user - [#237](https://github.com/owncloud/user_ldap/issues/237)


## [0.12.0] - 2018-11-05

### Added

- Store "samaccountname" in user preferences table - [#254](https://github.com/owncloud/user_ldap/issues/254)
- PHP 7.2 support - [#280](https://github.com/owncloud/user_ldap/issues/280)

### Fixed

- Display name and email will not be editable from the profile page - [#218](https://github.com/owncloud/user_ldap/issues/218)
- Do not throw exception when user not found on LDAP during login - [#269](https://github.com/owncloud/user_ldap/issues/269)
- Users with no avatar in LDAP are now able to add avatar again, like in ownCloud 9.1 - [#256](https://github.com/owncloud/user_ldap/pull/256)
- Replaced deprecated config API calls - [#258](https://github.com/owncloud/user_ldap/pull/258)

### Removed

- Removed obsolete comment reference to ldapUserCleanupInterval - [#213](https://github.com/owncloud/user_ldap/issues/213)

## [0.11.0] - 2018-04-19

### Added

- Ability to output ldap configurations (`ldap:show-config`) as json [#185](https://github.com/owncloud/user_ldap/pull/185)

### Changed

- Frontend routes converted to proper Controllers [#199](https://github.com/owncloud/user_ldap/pull/199)
- Fully leverage core account synchronisation [#156](https://github.com/owncloud/user_ldap/pull/156)
- Improved error log messages [#194](https://github.com/owncloud/user_ldap/pull/194)

### Fixed

- Error with encrypted storage when a unsynchronized user logs in for the first time [#178](https://github.com/owncloud/user_ldap/pull/178)
- Properly use filters when synchronizing mapped users by dn [#168](https://github.com/owncloud/user_ldap/pull/168)
- Fallback to ownClouds default quota, if the provided quota by ldap can not be parsed correctly [#153](https://github.com/owncloud/user_ldap/issues/153)

## [0.10.0] - 2017-12-20

### Fixed

- Rework LDAP app to match account table logic [#125](https://github.com/owncloud/user_ldap/issues/125)
- Use custom uuid attribute if configured - [#158](https://github.com/owncloud/user_ldap/issues/158)
- Sync displayname on login - [#157](https://github.com/owncloud/user_ldap/issues/157)
- Fix working with LDAP replica server - [#138](https://github.com/owncloud/user_ldap/issues/138)
- Allow specifying the prefix for occ ldap:create-empty-config - [#7](https://github.com/owncloud/user_ldap/issues/7)
- Remove fix for ldap installation - [#132](https://github.com/owncloud/user_ldap/issues/132)
- Make the time between needsRefresh configurable - [#120](https://github.com/owncloud/user_ldap/issues/120)
- Keep the current quota if no suitable quota is found - [#123](https://github.com/owncloud/user_ldap/issues/123)
- Only use IndexIgnore if mod_autoindex.c is enabled/loaded - [#112](https://github.com/owncloud/user_ldap/issues/112)
- Remove unneeded account updates during sync - [#109](https://github.com/owncloud/user_ldap/issues/109)
- Fix possible race condition - [#8](https://github.com/owncloud/user_ldap/issues/8)
- Remove automatic enable of a configuration - [#10](https://github.com/owncloud/user_ldap/issues/10)
- Add missing spaces to log message - [#110](https://github.com/owncloud/user_ldap/issues/110)
- Add hint for max search term length - [#105](https://github.com/owncloud/user_ldap/issues/105)
- Allow proxy to check next server - [#101](https://github.com/owncloud/user_ldap/issues/101)


[Unreleased]: https://github.com/owncloud/user_ldap/compare/v0.19.1...master
[0.19.1]: https://github.com/owncloud/user_ldap/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/owncloud/user_ldap/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/owncloud/user_ldap/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/owncloud/user_ldap/compare/v0.16.1...v0.17.0
[0.16.1]: https://github.com/owncloud/user_ldap/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/owncloud/user_ldap/compare/v0.15.4...v0.16.0
[0.15.4]: https://github.com/owncloud/user_ldap/compare/v0.15.3...v0.15.4
[0.15.3]: https://github.com/owncloud/user_ldap/compare/v0.15.2...v0.15.3
[0.15.2]: https://github.com/owncloud/user_ldap/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/owncloud/user_ldap/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/owncloud/user_ldap/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/owncloud/user_ldap/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/owncloud/user_ldap/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/owncloud/user_ldap/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/owncloud/user_ldap/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/owncloud/user_ldap/compare/0.9.1...v0.10.0
