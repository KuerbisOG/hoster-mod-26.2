# Proxmox-Anbindung (Hosts / KVM) - Version 1.1.0
1. In Proxmox: Datacenter > Permissions > API Tokens > Add. Benutzer z. B. root@pam, Token-Name z. B. hoster, "Privilege Separation" aus oder dem Token Rechte VM.Audit, VM.PowerMgmt, VM.Snapshot geben. Das Secret wird nur einmal angezeigt.
2. In Minecraft: Hoster > links unten "Hosts / KVM" > "+ Host hinzufuegen": Name, Adresse (IP/DNS), Port (8006), Node-Name (wie in der Proxmox-Seitenleiste), Token-ID (benutzer@pam!hoster), Secret.
3. "Zertifikat nicht pruefen" nur fuer selbstsignierte Zertifikate in vertrauenswuerdigen Netzen (unsicher).
Das Secret wird mit AES-256-GCM verschluesselt in socialmod/infra/hosts.json gespeichert (Schluessel: socialmod/infra/infra.key), nie angezeigt und aus Logs geschwaerzt. Audit-Log: socialmod/infra/audit.log.
Funktionen: Node-CPU/RAM/Festplatte/Laufzeit, VM-Liste (alle 5 s aktualisiert), Start, Stopp (ACPI-Shutdown), Neustart, Snapshot erstellen.
Nicht enthalten: VM erstellen/klonen/loeschen, SSH, Konsole, Netzwerk-/Velocity-Verwaltung.
