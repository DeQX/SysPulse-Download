# SysPulse

**Deutsch** | [English](#english)

Diagnose für Windows-PCs: Temperaturen, Takt, Treiber, Abstürze, Ruckler und Benchmarks, auf Wunsch mit Zugang für KI-Programme. In 33 Sprachen, passend zur Sprache von Windows.

**[Neueste Version herunterladen](https://github.com/DeQX/SysPulse-Download/releases/latest)** (`SysPulse-Setup-….exe`)

Einmal installieren reicht: SysPulse fragt danach selbst, wenn es eine neue Version gibt. Vorabversion für Tester, ab Windows 10 (1809), 64 Bit.

Hier liegen nur die fertigen Setups. `update.json` und `update.json.sig` braucht SysPulse, um Updates zu erkennen und ihre Echtheit zu prüfen.

## Fremde Bestandteile

SysPulse enthält unverändert:

- [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0, Quellcode unter dem Link)
- [.NET](https://github.com/dotnet/runtime), [TraceEvent](https://github.com/microsoft/perfview), [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows) (MIT)
- [HidSharp](https://www.nuget.org/packages/HidSharp) (Apache-2.0), [SQLite](https://www.sqlite.org/) (gemeinfrei)

Den Sensortreiber [PawnIO](https://github.com/namazso/PawnIO.Setup) lädt das Setup auf Wunsch direkt vom Hersteller.

## Entwicklung mit KI

SysPulse wird mit Hilfe von KI entwickelt: Programmcode und Texte entstehen zusammen mit verschiedenen KI-Programmen.

---

## English

Diagnostics for Windows PCs: temperatures, clock speeds, drivers, crashes, stutters and benchmarks, with optional access for AI apps. Available in 33 languages, following the language of Windows.

**[Download the latest version](https://github.com/DeQX/SysPulse-Download/releases/latest)** (`SysPulse-Setup-….exe`)

You only need to install it once: after that, SysPulse asks you when a new version is available. Preview version for testers, Windows 10 (1809) or later, 64-bit.

This repository only contains the finished installers. SysPulse uses `update.json` and `update.json.sig` to detect updates and verify that they are genuine.

### Third-party components

SysPulse includes, unmodified:

- [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0, source code at the link)
- [.NET](https://github.com/dotnet/runtime), [TraceEvent](https://github.com/microsoft/perfview), [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows) (MIT)
- [HidSharp](https://www.nuget.org/packages/HidSharp) (Apache-2.0), [SQLite](https://www.sqlite.org/) (public domain)

If you choose to install it, the setup downloads the [PawnIO](https://github.com/namazso/PawnIO.Setup) sensor driver directly from its developer.

### Developed with AI

SysPulse is developed with the help of AI: code and texts are created together with various AI tools.
