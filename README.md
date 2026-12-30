# Benjen Liquid Glass

Ein Home-Assistant-Theme im Glas-Look mit den Farben von macOS, für den hellen und den dunklen Modus. Es funktioniert ohne card-mod.

## Farben

| Bereich | Hell | Dunkel |
|---|---|---|
| Akzent, aktive Geräte | `#007aff` | `#007aff` |
| Eingeschaltete Schalter | `#007aff` | `#1664da` |
| Erfolg | `#28cd41` | `#32d74b` |
| Warnung | `#ffcc00` | `#ffd60a` |
| Fehler | `#fd4943` | `#ff453a` |

Energie-Dashboard, Klima, Wetter, Schlösser, Alarmanlage, Batteriestand, Personen und Media Player nutzen die Standardfarben von Home Assistant. Mushroom-Karten verwenden ebenfalls die macOS-Farben.

## Installation

### Über HACS (Marketplace)

1. HACS öffnen, dann im Drei-Punkte-Menü **Benutzerdefinierte Repositories** wählen.
2. Die Adresse dieses Repositorys eintragen und als Typ **Theme** wählen.
3. **Benjen Liquid Glass** herunterladen.

### Manuell

1. `themes/Benjen_liquidglass.yaml` nach `/config/themes/` kopieren.
2. Falls noch nicht vorhanden, in der `configuration.yaml` ergänzen und Home Assistant neu starten:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

## Aktivieren

1. Unter Entwicklerwerkzeuge → Aktionen `frontend.reload_themes` ausführen.
2. Im eigenen Profil das Theme **Benjen Liquid Glass** auswählen.

## Danke an

- [Liquid Mist](https://github.com/decibel95/liquid-mist) von decibel95 (MIT): Grundlage dieses Themes mit Glas-Look, Hintergrund und Rundungen
- [macOS Theme](https://github.com/JuanMTech/macOS-Theme) von JuanMTech: Vorlage für die Farben

## Lizenz

MIT, siehe [LICENSE](LICENSE).
