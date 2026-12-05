# MR1-D5-W → Home Assistant (API locale HTTP)

<p align="center">
  <a href="https://buymeacoffee.com/khirale">
    <img
      src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png"
      alt="Buy Me a Coffee"
      height="45"
    >
  </a>
</p>


Intégration **100 % locale, sans cloud ni clé**, du compteur/logger WiFi **Solarman MR1-D5-W**
(IGEN-Tech avec firmware MaterFrance) dans Home Assistant, via son API locale OpenData en HTTP.

Le logger expose un serveur HTTP sur le port `8080` qui renvoie les mesures du compteur
en JSON clair. Un simple paquet de capteurs `rest:` suffit — aucune intégration custom,
aucun add-on.

![Activer l'API locale HTTP](docs/mr1_local_api_steps.png)

## Prérequis

1. Le MR1 et Home Assistant sont sur le même réseau (routage ouvert entre VLAN si besoin).
2. Activer l'API locale dans l'app **Solarman / IzyPower** :
   **Appareil → MR1 → ⚙ Paramètres → API locale → `HTTP`** (voir capture ci-dessus).
3. Relever l'IP du logger (DHCP, ou mDNS : `XXXXXXXXXXX.local`).

## Endpoints exposés

| Endpoint | Contenu |
|---|---|
| `http://<IP>:8080/rpc/Meter.JsonData` | Mesures temps réel du compteur |
| `http://<IP>:8080/rpc/Sys.GetConfig`  | Infos système (modèle, firmware, uptime) |

Exemple `Meter.JsonData` :

```json
{"SN":"xxxxxxxxxxxxxxx","voltage":231.21,"current":3.29,"active power":591.10,
 "apparent power":760.20,"reactive power":-367.40,"power factor":0.78,
 "frequency":50.02,"total_act_energy":2464.47,"total_act_ret_energy":194.23}
```

> Les clés `active power`, `apparent power`, `reactive power`, `power factor` contiennent
> un espace → dans les templates, on y accède via `value_json['active power']`.

## Installation

1. Copier [`mr1_d5w_mf.yaml`](mr1_d5w_mf.yaml) dans `config/packages/`.
2. Activer les packages dans `configuration.yaml` (si ce n'est pas déjà fait) :

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. **Éditer l'IP** du logger dans `mr1_d5w_mf.yaml` (2 occurrences, lignes `resource_template`).
4. Redémarrer / recharger la configuration YAML.

## Entités créées

**Compteur** (rafraîchissement 3 s) :

| Entité | Unité | `device_class` |
|---|---|---|
| `sensor.mr1_tension` | V | voltage |
| `sensor.mr1_courant` | A | current |
| `sensor.mr1_puissance_active` | W | power |
| `sensor.mr1_puissance_apparente` | VA | apparent_power |
| `sensor.mr1_puissance_reactive` | var | reactive_power |
| `sensor.mr1_facteur_de_puissance` | — | power_factor |
| `sensor.mr1_frequence` | Hz | frequency |
| `sensor.mr1_energie_soutiree` | kWh | energy (`total_increasing`) |
| `sensor.mr1_energie_injectee` | kWh | energy (`total_increasing`) |

**Système** (rafraîchissement 31 s) : `sensor.mr1_firmware`, `sensor.mr1_uptime`.

**Compteurs de période** (`utility_meter`, cycle journalier + mensuel) sur la conso soutirée
et l'injection — directement exploitables dans le **tableau de bord Énergie**.

## Notes techniques

- **Serveur HTTP fragile.** La pile HTTP du logger ne tient qu'une
  connexion à la fois. Des `Server disconnected` / `Timeout` ponctuels sont normaux et se
  rétablissent au cycle suivant ; `timeout: 10` les rend rares. Pour masquer ce bruit de log :

  ```yaml
  logger:
    logs:
      homeassistant.components.rest.data: fatal
  ```

- **Signe de la puissance active.** `active power` négatif = injection vers le réseau
  (cohérent avec `total_act_ret_energy`).
- **Puissance apparente.** `apparent power` ≈ `voltage × current` (VA). Avec des charges
  non linéaires, `S² ≠ P² + Q²` : ne pas recalculer l'un à partir des deux autres.
- **`Sys.GetConfig` → `time_stamp`** : c'est un epoch **décalé du fuseau** (`timezone` en
  minutes ajouté), donc pas un timestamp Unix UTC valide. `run_time` (uptime, en s) repart
  de 0 à chaque reboot — pratique pour détecter les redémarrages.
- **Sécurité.** En mode `HTTP` (sans Digest), l'API est accessible **sans authentification**
  à toute machine du réseau, lecture **et** écriture (`Sys.SetConfig`). À isoler sur un VLAN
  si besoin.

## Pourquoi pas une intégration custom ?

Pour deux endpoints JSON clairs en local, le paquet `rest:` est suffisant et sans code. Une
intégration custom (avec `DataUpdateCoordinator`) n'apporte un vrai gain que pour : regrouper
les entités sous un *device*, sérialiser les requêtes sur ce serveur mono-connexion, et gérer
proprement l'indisponibilité au boot.
