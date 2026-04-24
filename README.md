# Hendrik-2beonline — Repo-Index

**2beonline GmbH / LEADHERO — Hendrik Runnebaum**

Dieser User-Account bündelt alle Repos von [2beonline](https://2beonline.com) und dem LEADHERO-Whitelabel-GHL-Ökosystem. Zielgruppe: Freiberufler, KMU, Selbstständige (Pflege, Handwerk, Fahrschulen, Tiefbau, etc.) mit KI-gestütztem Online-Marketing + GHL-Whitelabel.

---

## 📚 Repo-Struktur

Wir arbeiten mit drei Repo-Klassen. Die Naming-Convention macht sie auf einen Blick unterscheidbar.

### 🟣 Framework-Repos (Multi-Tenant)

Wiederverwendbarer Code für eine ganze Branche. Ein Repo — viele Tenants (Kunden-Server) deployen daraus.

**Pattern:** `<branche>-<modul>`

#### Pflege (PflegeStep-Plattform)

| Repo | Status | Pilot |
|---|---|---|
| [pflegestep-billrenamer](https://github.com/Hendrik-2beonline/pflegestep-billrenamer) | 🟢 produktiv | Pflegedienst Blu |
| pflegestep-voice-ki | ⏳ geplant Q3 2026 | — |
| pflegestep-doku-ki | ⏳ geplant Q4 2026 | — |
| pflegestep-social-bot | ⏳ geplant | — |
| pflegestep-reporting | ⏳ geplant | — |

#### Metallbau
*Noch keine Framework-Repos. Pilot läuft mit [Eggersmann](https://eggersmann-metallbau.de) als Einzel-Projekt.*

#### Straßen-/Tiefbau + GaLaBau
*Noch keine Framework-Repos. Pilot startet mit [Terra Tiefbau](https://terratiefbau.com) am 27.04.2026.*

#### Fahrschulen
*Noch keine Framework-Repos. Pilot läuft mit Profi Training 95.*

### 🔵 Infrastruktur-Repos

Interne Systeme, nicht Kunden-zugeordnet.

| Repo | Status | Zweck |
|---|---|---|
| [paperclip-brain](https://github.com/Hendrik-2beonline/paperclip-brain) | 🟢 produktiv | Hendriks persönliches KI-Brain (Agent-Daemon) |
| paperclip-infra | ⏳ geplant | Server-Provisioning (Ansible/Bash) |

### 🟡 Einzel-Kunden-Repos

Für Normal-Kunden (kein Branchen-Pilot, kein Multi-Tenant).

**Pattern:** `kunde-<name>-<projekt>`

Aktuell keine. Neue werden hier gelistet sobald sie angelegt werden.

---

## 🏷️ Topics / Filter

Jedes Repo trägt standardisierte Topics:

- **Klasse:** `framework` / `infrastructure` / `kunde-einzeln`
- **Branche:** `pflege` / `metallbau` / `tiefbau` / `fahrschule` / `versicherung` / `handwerk`
- **Tenant (bei Framework-Repos):** `tenant-blu`, `tenant-eggersmann`, etc.
- **Plattform-Zugehörigkeit:** `pflegestep`, `leadhero`
- **Status:** `produktiv` / `in-development` / `archiv`
- **Technologie:** `claude-agent-sdk`, `fastapi`, `flask`, `ai-agent`, etc.

**Nach Topic filtern:** z.B. [topic:pflege](https://github.com/search?q=topic%3Apflege+user%3AHendrik-2beonline&type=repositories) oder [topic:framework](https://github.com/search?q=topic%3Aframework+user%3AHendrik-2beonline&type=repositories).

---

## 🧭 Wann bekommt ein Projekt ein Repo?

Klare Regel um Repo-Wildwuchs zu vermeiden:

### ✅ Eigenes Repo wenn

- **Multi-Tenant-Code** (ein Code-Stand für mehrere Kunden) → Framework-Repo
- **Komplexe App** mit Backend, API, Datenbank, Secrets, CI/CD
- **Aktive Weiterentwicklung** (regelmäßige Commits, mehrere Mitwirkende, Versionskontrolle nötig)
- **Deployment-Pipeline** (GitHub Actions, automatisches Deploy auf Server)
- **Kritische Infrastruktur** (Brain, Tenant-Server-Stacks)

### ❌ Kein Repo, bleibt im Vault / bei Vercel / sonstwo

- **Statische Websites** für Einzel-Kunden (wenn keine Features geplant)
- **Einmalige Konfigurationen** (Marketing-Funnels in GHL → gibt's nur in GHL)
- **Kleine Scripts** (wenn sie nur 1x laufen und dann weg können)
- **Content** (Texte, Bilder, Markdown) → Vault

### 🤔 Grenzfall

Wenn unsicher: **nicht anlegen**. Lieber später erstellen wenn der Bedarf klar ist, als ein totes Repo zu pflegen. Bei Zweifel Hendrik fragen.

---

## 🔗 Kreuz-Referenz Vault ↔ GitHub

Jeder Kunden-Vault-Ordner hat eine `INDEX.md` mit Tabelle **"Eingesetzte Framework-Repos"** → Links zu GitHub.

Jedes Framework-Repo hat eine `CUSTOMERS.md` mit Tabelle **"Aktive Tenants"** → Links zurück zum Vault-Pfad (relativ).

Vault-Register: `00 Kontext/Kunden-Register.md` (private, im Obsidian-Vault)
GitHub-Register: `00 Kontext/GitHub-Register.md` (private, im Obsidian-Vault)

---

## 📝 Konventionen

- **Privacy:** alle Repos privat (keine Open-Source-Pläne)
- **License:** proprietär, keine öffentliche Nutzung
- **Sprache Commit-Messages + Doku:** Deutsch (oder English bei technischen Bibliotheks-Themen, dann konsistent im Repo)
- **Branches:** `main` als Default. Feature-Branches bei größeren Änderungen.
- **Secrets:** NIEMALS in Git. `.env.example` als Template, echte `.env` lokal und auf Kunden-Servern.
- **Tenant-spezifische Configs:** `config.example.yml` im Repo, echte `config.yml` NICHT committen.

---

## 📞 Kontakt

- **Website:** https://2beonline.com
- **Mail:** hendrik@2beonline.com
- **LinkedIn:** (hendrik-runnebaum o.ä.)

*Letzte Aktualisierung: 2026-04-24*
