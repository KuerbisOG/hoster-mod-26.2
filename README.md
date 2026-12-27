# Hoster (Pterodactyl-Design) - von KuerbisOG

Custom by KuerbisOG. Mod-ID socialmod, Name Hoster, Lizenzdatei LICENSE_social-mod im Jar. Kein Quelltext vom Original vorhanden, daher per Vineflower dekompiliert und die Oberflaeche neu geschrieben. Funktionen blieben, nur Design und Layout wurden geaendert. Keine echte Pterodactyl-Verbindung, keine Zugangsdaten.

## Jars (zwei, ein Jar reicht nicht)
- social-mod-hoster-1.0.2-26.x.jar: Minecraft 26.1 bis 26.4 (Java 25, Fabric Loader >= 0.16, Fabric API)
- social-mod-hoster-1.0.2-1.21.11.jar: Minecraft 1.21.11 (Java 21)
Grund: 1.21.11 hat im Fabric zur Laufzeit andere Klassennamen (intermediary) als die 26er (unobfuscated). Das 1.21.11-Jar wurde dafuer neu kompiliert und mit tiny-remapper umgesetzt. Ein Kombi-Jar (Jar-in-Jar) wurde NICHT ausprobiert.

## Design
Dunkelblaugrau, linke Seitenleiste (Konsole, Dateien, Einstellungen, Mods und Plugins, Ressourcen, dazu Spieler, Backups, Netzwerk, Zeitplan, Start und Absturz), Kopf mit Servername, Statusbadge und Start/Neustart/Stopp, Karten fuer CPU/RAM/Spieler/Festplatte, Konsole im Terminal-Stil mit Farben fuer INFO/WARN/ERROR.

## Teststatus
Getestet mit echten Clients unter Xvfb und einem Attrappen-Server (kein echter Paper):
- 26.3 + 26.x-Jar: laedt, Host-Button, Konsole, Start, Befehl per Enter, Absturz-Anzeige, Mods-und-Plugins-Seite. Fruehere Staende: alle Seiten.
- 1.21.11 + 1.21.11-Jar: laedt, Start, Befehl, Neustart, Stopp, Konsole, Einstellungen, Alle-Server-Einstellungen, Ressourcenpaket, Mods-Seite, Modrinth-Suche, Installierte Plugins.
- Kompiliert gegen 26.1, 26.2, 26.3, 26.4 und 1.21.11. Laufzeit nur auf 26.3 und 1.21.11.

NICHT getestet: Laufzeit auf 26.1/26.2/26.4; Modrinth/Installierte-Mods-Bildschirm unter 26.3; CrashAnalysis-, Quit-Warn- und Online-Mode-Warnbildschirm optisch; Server-Erstellung mit echtem Paper-Download; Backups, Zeitplan, Spielerbefehle mit echtem Server; GUI-Skala 3. Die letzte Aenderung (Text "[Host]" ohne eckige Klammern in HostServer) wurde nur gebaut, nicht erneut im Client gestartet.

## Fixes
- Das Original-Jar lief auf 26.3 nicht (Fabric lehnt minecraft ~26.2 ab, ausserdem fehlt InputConstants.Type.KEYSYM).
- Im Original standen Platzhalter '- statt Umlauten (Zur'-ck); jetzt echte Umlaute.
- Enter in der Konsole wird mit isConfirmation() erkannt (unter 26.3 sonst kaputt).

Screenshots: screenshots/

## Version 1.0.2: Layout wie das echte Pterodactyl-Panel
Schiefer-Blaugrau (Seite 3C4A5A, Karten 4A5868, Konsole 1F2B36), abgerundete Karten, Konsole links mit Eingabezeile, rechts Karten (Adresse, Laufzeit, CPU-Last, Arbeitsspeicher, Festplatte, Spieler, Netzwerk), unten drei Verlaufsgrafiken (CPU, RAM, Spieler, letzte ca. 60 Messwerte). Farben zentral in Theme.java, alle Bildschirme nutzen sie. Netzwerk ein/aus gibt es nicht (der ResourceMonitor misst es nicht), die Karte zeigt ehrlich "nicht verfügbar". Adresse zeigt "IP verborgen". Laufzeit zaehlt ab dem Moment, in dem das Fenster den Lauf bemerkt. Getestet: 26.3 und 1.21.11 (Konsole), 26.3 zusaetzlich Dateien und Einstellungen.

## Version 1.0.3: Dateimanager und Update-Hinweis
Dateien-Seite: Liste mit Größe und Datum, Ordner betreten/zurück, Auswahl per Klick (zweiter Klick öffnet), Buttons Bearbeiten, Neue Datei, Neuer Ordner, Umbenennen, Löschen (mit Bestätigung). Eigener Texteditor (mehrzeilig, Zeilennummern, Cursor, Auswahl per Shift/Maus, Strg+A/C/X/V, Strg+S und Button, Ungespeichert-Anzeige, Abbrechen mit Rückfrage), nur Textdateien bis 2 MB (UTF-8, ohne Nullbytes). Jar usw. nur umbenennen/löschen. Schreibende Aktionen bei laufendem Server nur nach Bestätigung. Pfade: Namen ohne / \ : .. ; Ziel kanonisch unter dem Serverordner; Symlinks werden nicht verfolgt, geöffnet oder gelöscht.
Update-Hinweis: Beim Start ein GET auf latest.json (Raw-GitHub, 5 s Timeout, Fehler still). Neuere Version: Banner mit Button "Auf GitHub öffnen", Badge "Update" neben dem Logo, einmal pro Start eine Chatnachricht mit Link. Testschalter: -Dhoster.updateUrl=<url> und -Dhoster.currentVersion=<v>. latest.json in diesem Ordner ist der Stand für das Repo.
Getestet (echte Clients, Attrappen-Server): 26.3: Datei öffnen, ändern, speichern, Inhalt auf Platte geprüft; Neue Datei; "../evil.txt" wird abgelehnt und nichts außerhalb angelegt; Warnung bei laufendem Server (Datei erst nach Bestätigung); Symlink wird als Verknüpfung angezeigt; Update-Banner bei 1.0.9 sichtbar. 1.21.11: Editor öffnen, ändern, Strg+S, Platte geprüft; kein Banner bei gleicher Version.
NICHT getestet: Umbenennen und Löschen im Client, Ordner anlegen, Strg+C/X/V, Chatnachricht (nur kompiliert), Link-Öffnen per Button, 26.1/26.2/26.4 zur Laufzeit, Netzabruf von echtem GitHub (nur file://-Test). Hinweis: Ab 26.3 muss die Texteingabe per textInputManager aktiviert werden (per Reflection gelöst).

## Version 1.1.0
- Pro Spieler maximal 1 Server: "+" und "Server erstellen" zeigen die Meldung "Limit erreicht", Erstellen ist zusaetzlich im Code gesperrt (bestehende Server bleiben unveraendert).
- Standard max. Spieler 30 (neue Server, server.properties). Bestehende Server behalten ihren Wert.
- Plugin-Suche als Kartenraster: Icon, Name, Autor, Downloads, MC-Version, Kategorie, Installieren/Installiert, Kategorie-Filter (Modrinth, oeffentliche API), Seiten.
- Auto-Neustart bei Absturz mit Limit (5 in 10 min) und Backoff (10 s, 20 s, 40 s ...).
- Hosts / KVM (Proxmox-API mit Token, verschluesselt gespeichert, Audit-Log): siehe docs/proxmox.md.
Getestet: Build gegen 26.1-26.4 und 1.21.11; Mock-Tests (tools/test.sh, 42 Pruefungen, Attrappen-Server, KEIN echter Host); echter 26.3-Client: Plugin-Raster mit echten Modrinth-Daten, Limit-Meldung, Hosts-Formular + Verbindung zu einem TLS-Mock (Erfindene Testdaten).
UNGETESTET: gegen echten Proxmox/KVM; Start/Stopp/Snapshot-Klicks im GUI (nur Mock-API-Tests); 1.21.11 zur Laufzeit; Installiert-Anzeige nach echter Installation; Kartenlayout nach der letzten Zeilenhoehen-Aenderung nicht erneut angesehen.
NICHT gemacht: VM erstellen/klonen/loeschen, SSH, Velocity-/Netzwerkverwaltung, Templates, Migration, Monitoring-Seite, Automationen ausser Restart-Limit.

## Version 1.2.0
- Server erstellen: Typen Paper, Purpur, Fabric, Forge. Minecraft-Versionen 1.21.11 bis 26.4.x, echt aus dem Mojang-Manifest (nur Releases im Bereich). Downloads: Paper fill.papermc.io v3 (STABLE, sonst BETA mit Hinweis "Beta", z.B. 26.4.1), Purpur api.purpurmc.org, Fabric meta.fabricmc.net, Forge-Installer aus maven.minecraftforge.net (Version aus promotions_slim.json, SHA-256 falls vorhanden), Installation per --installServer im Hintergrund, Start ueber unix_args.txt/win_args.txt. Gibt es keine Version: Meldung "fuer Minecraft X nicht verfuegbar". NeoForge nicht eingebaut (Forge gibt es fuer alle Versionen im Bereich).
- Java: 1.21.x braucht Java 21, 26.x Java 25. Wird beim Erstellen angezeigt; Start wird mit klarer Meldung verweigert, wenn der Client eine zu alte Java-Version hat.
- Netzwerk-Seite: Velocity-Proxy anlegen (neueste stabile Version von fill.papermc.io, SHA-256 geprueft), starten/stoppen, Adresse kopieren. Server per Klick verbinden/trennen; velocity.toml ([servers], try mit Lobby zuerst, modern forwarding, forwarding.secret zufaellig erzeugt) wird automatisch geschrieben. Paper/Purpur: config/paper-global.yml proxies.velocity enabled/online-mode/secret, server.properties online-mode=false, server-ip=127.0.0.1, freier Port automatisch. Fabric: FabricProxy-Lite wird von Modrinth geladen + config/FabricProxy-Lite.toml. Forge: ehrlich als eingeschraenkt markiert (braucht Proxy-Compatible-Forge), kein Verbinden. Lobby (Fallback) waehlbar.
- Grenze: Mit dem Netzwerk verbundene Server zaehlen NICHT zur 1-Server-Grenze, maximal 4 Server pro Netzwerk. Trennen geht nur, wenn dadurch nicht 2 eigenstaendige Server entstehen.
Getestet: echter Velocity-4.4.1-Download + Paper-26.3-Backend als eigene Prozesse (Ports 25590/25591): Proxy "Done", Backend nur auf 127.0.0.1, offline, paper-global.yml velocity enabled nach Paper-Start erhalten, velocity.toml mit lobby/try.
UNGETESTET: Login ueber den Proxy und /server-Wechsel (kein Client-Test), Forge-Installation, FabricProxy-Lite-Download, alle GUI-Klicks im Client.

## Version 1.2.1
- Netzwerk-Seite: zwei Adressen mit "Kopieren"-Button (Zwischenablage, Button zeigt kurz "Kopiert!"):
  - LAN (selbes WLAN/Netzwerk): echte lokale IPv4 des PCs aus den Netzwerkadaptern (aktive, nicht-Loopback; 192.168.x vor 10.x vor 172.16-31.x; Docker/VPN/VirtualBox/VMware/TAP/WireGuard/Tailscale/ZeroTier/Hamachi-Adapter nur als letzte Wahl) + Port.
  - Oeffentlich (Internet): asynchron ueber api.ipify.org, Fallback checkip.amazonaws.com (je 5 s, nur GET ohne Nutzerdaten, Antwort als IPv4/IPv6 geprueft) + Port. Hinweis: Port muss im Router weitergeleitet sein.
- Streamer-Schutz: Adressen standardmaessig maskiert (z.B. 192.168.•••.•••:25565), "Anzeigen"/"Verbergen" umschaltbar, Kopieren kopiert immer die volle Adresse.
- "Freigeben (UPnP)": SSDP-Suche nach InternetGatewayDevice:1, Geraetebeschreibung, WANIPConnection/WANPPPConnection, SOAP AddPortMapping (TCP, Server-Port auf die LAN-IP). Ergebnis ehrlich: "Freigegeben" bzw. "Router unterstuetzt kein UPnP – bitte manuell weiterleiten" (mit Router-Fehlercode). "Freigabe entfernen" und automatisches DeletePortMapping beim Server-Stopp und beim Beenden von Minecraft.
- CGNAT/DS-Lite-Hinweis, wenn die per UPnP (GetExternalIPAddress) gemeldete Router-IP privat/100.64.0.0/10 ist oder von der oeffentlichen IP abweicht.
- Velocity-Netzwerk: ist der Server mit dem Proxy verbunden, werden die Proxy-Adressen/-Port geteilt und freigegeben (Backends bleiben 127.0.0.1). Eigenstaendige Server lauschen wie bisher auf allen Adressen (server-ip leer).
Getestet: tools/test.sh – Mock-Tests (Attrappen auf 127.0.0.1, KEIN echter Router, KEIN echter IP-Dienst): IP-Auswahl, Virtuell-Erkennung, IPv4/IPv6-Validierung, CGNAT-Bereiche, Maskierung, SSDP M-SEARCH/LOCATION, Beschreibungs-Parsing (WANIP/WANPPP/URLBase), SOAP Add/Delete/GetExternalIPAddress, Router-Fehler 718, Fallback der IP-Abfrage. Build 26.x und 1.21.11 erfolgreich.
UNGETESTET: echter UPnP-Router (hier keiner vorhanden), echte ipify/amazonaws-Abfrage aus dem Mod, die neue Netzwerk-Seite im laufenden Client (kein Xvfb-Test).

## Version 1.3.0
- Update direkt aus Minecraft: Ist auf GitHub eine neuere Version, erscheint im Hauptmenue unten rechts (ueber dem Copyright, ohne andere Knoepfe zu ueberdecken) eine Karte "Hoster-Update X verfuegbar" mit "Installieren" und "Auf GitHub oeffnen". Ist unten rechts kein Platz (kleines Fenster), wird eine schmale Leiste daraus, notfalls oben rechts.
- "Installieren" laedt ohne Browser im Hintergrund (Fortschritt in %, 15 s Timeout, max. 20 MB): passende Variante (26.x oder 1.21.11) aus latest.json "downloads", nur https von raw.githubusercontent.com/github.com unter /KuerbisOG/hoster-mod-26.2/ (Weiterleitungen nur auf GitHub-Hosts), SHA-256-Pruefung, Jar muss fabric.mod.json mit id socialmod und der angekuendigten Version enthalten.
- Austausch: .tmp -> atomar zu .jar.pending, altes Jar (Pfad ueber FabricLoader) loeschen, pending -> .jar. Linux/macOS sofort; Windows (Datei gesperrt): beim Beenden startet ein losgeloester PowerShell-Hilfsprozess, der bis 60 s wartet, bis das alte Jar frei ist, es loescht und das pending umbenennt (Pfade nur ueber Umgebungsvariablen). Lief der Hilfsprozess nicht, erkennt die Mod beim naechsten Start das liegengebliebene .pending und wiederholt den Austausch beim Beenden.
- Danach: "Wird beim naechsten Start aktiv - Minecraft neu starten" mit Knopf "Spiel beenden". Fehler werden benannt (Download fehlgeschlagen, Pruefsumme falsch, Datei zu gross, Adresse nicht erlaubt, Keine Hoster-Mod im Download ...) mit "Nochmal" und "Auf GitHub oeffnen".
- Achtung: Versionen bis 1.2.1 kennen die Auto-Installation noch nicht – dort gibt es nur den Browser-Link; 1.3.0 muss einmal von Hand installiert werden.
Getestet: tools/test.sh UpdateSelfTest mit Mock-HTTP-Server auf 127.0.0.1 (Variantenwahl, falsche SHA, falscher Host/fremdes Repo/http/.., Weiterleitung aus dem Repo heraus, zu gross mit und ohne Content-Length, 404, falsche Mod-ID, Fortschritt, Austausch im Temp-Ordner: genau ein Jar uebrig, verschobener Austausch). Xvfb-Client 26.3 gegen Mock-latest.json (-Dhoster.updateUrl, -Dhoster.updateAllowLocal=true): Karte erscheint, "Installieren" hat das laufende Jar durch das geladene ersetzt (SHA identisch).
UNGETESTET: Windows-Hilfsprozess (kein Windows hier), macOS, echter GitHub-Download, 1.21.11-Client, volle Karte bei grossem Fenster (Test lief im kleinen Fenster -> Leisten-Variante; volle Karte nur im ersten Lauf gesehen).

## Version 1.3.1
- Streamer-Schutz verschaerft: Alle Adressen (LAN, oeffentlich, Proxy-Adresse, Karte "Adresse (LAN)" in der Konsole) werden immer komplett als "**************" angezeigt (feste Laenge, auch der Port ist verborgen). Der Umschalter "Anzeigen/Verbergen" ist entfernt.
- Die Sterne selbst sind der Knopf (Hover-Rahmen/-Farbe, Tooltip "Klicken zum Kopieren"): Klick kopiert die volle echte Adresse, danach steht dort ca. 3 s gruen "✔ Kopiert!". Die separaten "Kopieren"-Knoepfe der Adressen sind entfallen.
- Status- und Fehlertexte (UPnP, oeffentliche IP, Proxy-Netzwerk) werden vor der Anzeige durchsucht; enthaltene IPv4/IPv6-Adressen werden ebenfalls durch Sterne ersetzt.
Getestet: tools/test.sh (Maskierung komplett, Adressen in Texten maskiert, Uhrzeiten/Versionsnummern bleiben), Build 26.x und 1.21.11 erfolgreich.
UNGETESTET: Netzwerk-Seite und Konsolen-Karte im laufenden Client (kein Xvfb-Test, Zeitlimit).

## Version 1.3.2
- UPnP-Portfreigabe repariert: Die Anfragen an den Router laufen jetzt ueber HTTP/1.1 (Java schickte sonst einen HTTP/2-Upgrade-Header, den viele Router ablehnen).
- Router-Suche gruendlicher: mehrere Suchanfragen (IGD 1/2, rootdevice, all), laengere Wartezeit, zusaetzlicher Versuch auf allen Netzwerkkarten, Antwort nur aus dem Heimnetz zugelassen.
- Lehnt der Router eine dauerhafte Freigabe ab (Fehler 725/402/501), wird sie mit 24 Stunden Laufzeit erneut versucht.
Getestet: tools/test.sh (Mock-Router), Build 26.x und 1.21.11 erfolgreich.
UNGETESTET: gegen einen echten Router. Hat der Anschluss keine eigene oeffentliche IPv4 (CGNAT), hilft UPnP weiterhin nicht.

## Version 1.3.3
- Bedrock: Neue Paper- und Purpur-Server bekommen automatisch Geyser und Floodgate (offizielle GeyserMC-Downloads) zusaetzlich zu den Standard-Plugins. Bedrock-Spieler joinen mit Adresse und Port 19132 (UDP).
- Im Netzwerk-Tab gibt es eine kopierbare Bedrock-Adresse (Adresse:19132).
- Die UPnP-Freigabe oeffnet zusaetzlich UDP 19132 fuer Bedrock (best effort) und entfernt es beim Stoppen wieder.
Getestet: tools/test.sh, Build 26.x und 1.21.11. UNGETESTET: Download von Geyser/Floodgate und Bedrock-Verbindung im echten Client.
