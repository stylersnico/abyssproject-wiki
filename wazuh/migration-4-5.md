---
title: Migrer Wazuh 4.14 vers 5.0 sur place
description: Procédure de migration sur la même machine (export, réinstallation, import) et ce que la 5.0 ne fait plus
published: true
date: 2026-12-21T06:59:58.358Z
tags: wazuh, siem
editor: markdown
dateCreated: 2026-12-18T15:22:44.150Z
---

# Migrer Wazuh 4.14 vers 5.0 sur place

Procédure réellement suivie le 17 décembre 2026 sur un Wazuh 4.14.11 tout-en-un (manager, indexer, dashboard, Filebeat) sous Ubuntu 24.04, avec 9 agents (Debian, Windows Server 2025, FreeBSD 15).

Documentation détaillée, outil de pré-vérification et remplaçants de ce que la 5.0 supprime : [Wazuh-4-to-5-Migration](https://github.com/stylersnico/Wazuh-4-to-5-Migration).

> La 5.0 n'est pas une mise à jour de la 4.x : c'est une nouvelle architecture. Il n'y a pas de mise à jour de paquets. « Sur place » veut dire export, désinstallation de la 4.14, installation neuve de la 5.0, puis import, sur la même machine.
{.is-warning}

## À savoir avant de commencer

- **Coupure** : la collecte est arrêtée de l'export jusqu'à la fin de l'import (environ 35 minutes ici). Les événements reçus pendant ce temps sont perdus.
- **Retour arrière** : un snapshot de la VM. La méthode officielle suppose le fichier `wazuh-install-files.tar` de l'installation d'origine.
- **OS** : la 5.0 recommande Ubuntu 24.04 et 26.04, Amazon Linux 2023, RHEL 9 et 10. **La 22.04 n'est pas supportée** : passez en 24.04 ou 26.04 avant de migrer.
- **RAM** : 8 Go demandés pour le tout-en-un.
- **Agents 4.x** : acceptés sur les anciens ports 1514/1515, avec leurs logs et les événements FIM. Le manager 5.0 refuse leur inventaire, leurs vulnérabilités et leur état FIM, et ne leur envoie aucune réponse active.

### Ce que la 5.0 supprime

| 4.x | 5.0 |
|---|---|
| Filebeat | supprimé |
| `wazuh-alerts-4.x-*` | `wazuh-events-v5-*` et `wazuh-findings-v5-*` |
| `wazuh-maild`, `<reports>` | rien : mails et rapport quotidien à reconstruire |
| `wazuh-logtest` | une API |
| écoute syslog du manager | rien : rsyslog + agent du serveur |
| agent 000 | `/var/ossec` devient un agent séparé ; le manager vit dans `/var/wazuh-manager` et `/etc/wazuh-manager` |
| règles de niveau 0 | un post-filtre du moteur |
| règles de fréquence | moniteurs OpenSearch Alerting |
| décodeurs et règles XML, niveaux 0 à 15 | décodeurs dans le moteur, règles façon Sigma dans l'indexer (Security Analytics) ; les alertes deviennent des findings, de informational à critical |

### Architecture 4.14 et 5.0

```mermaid
graph TD
  subgraph W4["Wazuh 4.14"]
    A4["Agents 4.x : ports 1514/1515"] --> M4["Manager analysisd : décodeurs et règles XML"]
    S4["Syslog"] --> M4
    M4 --> F4["Filebeat"]
    F4 --> I4["Indexer : wazuh-alerts-4.x-*"]
    I4 --> D4["Dashboard"]
    M4 --> ML4["wazuh-maild : mails et rapport"]
    M4 -.-> AR4["Active response vers les agents"]
  end
  subgraph W5["Wazuh 5.0"]
    A5["Agents 5.0 : port 1517, agents 4.x : 1514/1515"] --> E5["Moteur : décodeurs et post-filtre"]
    S5["Syslog : rsyslog puis agent du serveur"] --> E5
    E5 --> I5["Indexer : wazuh-events-v5-*"]
    I5 --> SA5["Security Analytics : règles façon Sigma"]
    SA5 --> FD5["Findings : wazuh-findings-v5-*"]
    FD5 --> D5["Dashboard"]
    FD5 -.-> R5["À reconstruire : mails par cron, déclenchement des scans"]
  end
```

## Préparation (sans coupure)

1. **Snapshot de la VM**, VM éteinte.
2. **Inventaire** : `wazuh4-preflight.py` (dépôt ci-dessus) lit le `etc/` d'une 4.x et liste ce qui bloque le démarrage de la 5.0, les fonctions à reconstruire et les règles à reprendre à la main.
3. **Secrets demandés par l'outil**, dans des fichiers lisibles par root seul, jamais en ligne de commande :
   - le mot de passe `admin` de l'indexer ;
   - celui de l'utilisateur `wazuh` de l'API (nom codé en dur, `wazuh-wui` ne marche pas ; s'il est inconnu, le réinitialiser via l'API en s'authentifiant avec `wazuh-wui`) ;
   - une phrase de passe d'au moins 12 caractères, qui chiffre l'export (GPG). À ranger d'abord dans un gestionnaire de mots de passe : sans elle, l'export est illisible.
4. **Sauvegarde hors du serveur** : `/var/ossec/etc`, les scripts d'active response, `/var/ossec/var/db`, la config de l'API, `/etc/wazuh-indexer`, `/etc/wazuh-dashboard`, `/etc/filebeat`, les objets sauvegardés du dashboard (export ndjson), les scripts maison et la crontab.
5. **Nettoyage de la config 4.14**, sinon le manager 5.0 refuse de démarrer : retirer `agents_disconnection_alert_time` et les wodles cis-cat et osquery.
6. **Télécharger et vérifier l'outil de migration** :

```bash
curl -fO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-migrate-5.0.0.sh
curl -fO https://packages.wazuh.com/production/5.x/checksums/wazuh/5.0.0/wazuh-migrate-5.0.0.sh.sha512
echo "$(cut -d' ' -f1 wazuh-migrate-5.0.0.sh.sha512)  wazuh-migrate-5.0.0.sh" | sha512sum -c -
mv wazuh-migrate-5.0.0.sh wazuh-migrate.sh && chmod +x wazuh-migrate.sh
./wazuh-migrate.sh --self-test
```

Même principe pour `wazuh-install-5.0.0.sh`. L'assistant 4.14, pour la désinstallation : `https://packages.wazuh.com/4.14/wazuh-install.sh`.

## Bascule (environ 35 minutes de coupure)

```mermaid
graph LR
  P["Préparation : snapshot, preflight, secrets, sauvegardes"] --> E["1. Export : arrêt du manager 4.14"]
  E --> U["2. Désinstallation 4.14"]
  U --> I["3. Installation 5.0 avec -as"]
  I --> IM1["4a. Import sans les règles : collecte rétablie"]
  IM1 --> IM2["4b. Import des règles"]
  IM2 --> H["5. Historique 4.x"]
  H --> R["Reconstruction"]
  R --> AG["Passage des agents en 5.0"]
  E -.- C["Coupure de la collecte : environ 35 min"]
  IM1 -.- C
```

### 1. Export

L'export arrête le manager 4.14. Les mots de passe 4.x passent par `V4_INDEXER_ADMIN_PASSWORD` et `V4_API_PASSWORD`, lus depuis un fichier root.

```bash
./wazuh-migrate.sh export --no-prompt --passphrase-file /root/secrets/passphrase -o /root/wazuh-export.tar.gz.gpg
```

Copier l'archive hors du serveur et vérifier son checksum.

### 2. Désinstallation de la 4.14

```bash
bash wazuh-install.sh -u
```

### 3. Installation de la 5.0

```bash
bash wazuh-install-5.0.0.sh -a -as IP_DU_SERVEUR
```

> `-as` (`--agent-san`) met dans le certificat d'écoute des agents l'adresse qu'ils utilisent pour se connecter. Sans lui, le certificat ne contient que localhost et aucun agent 5.0 ne peut le vérifier.
{.is-danger}

- Mots de passe : `/etc/wazuh-indexer/export/credentials.env` (admin) et `/etc/wazuh-manager/export/credentials.env` (API).
- Le journal d'installation les contient en clair : le supprimer avec `shred` une fois notés.
- L'API n'écoute plus que sur localhost (toutes les interfaces en 4.x).

### 4. Import en deux passes

L'outil pose ses questions dans `decisions.json` (options 4.x inconnues, correspondance des champs). D'abord tout sauf les règles, pour rétablir la collecte :

```bash
./wazuh-migrate.sh import /root/wazuh-export.tar.gz.gpg --no-prompt --passphrase-file /root/secrets/passphrase --only agents,users,settings,dashboards,alerts
```

Puis les règles, une fois `decisions.json` rempli (exemple : mapper les champs FIM `file` et `uname` sur `file.path` et `file.owner`, omettre les réglages rootcheck) :

```bash
./wazuh-migrate.sh import /root/wazuh-export.tar.gz.gpg --no-prompt --passphrase-file /root/secrets/passphrase --only ruleset
```

Résultat ici : agents revenus avec les mêmes ID et clés (encore en 4.14, port 1514), 45 tableaux de bord sur 58 repris (les autres reposaient sur des index disparus).

### 5. Historique 4.x

Chargé à part par l'outil, qui se met en pause quand la mémoire de l'indexer dépasse 85 %. Ici : 1 476 229 alertes en 36 minutes, sans perte, dans `wazuh-legacy-4x-alerts-*`, conservées 90 jours. Effacer ensuite la phrase de passe et l'archive.

## Après l'import : ce qu'il faut reconstruire

| Problème | Solution |
|---|---|
| Les règles importées ne déclenchent rien | elles sont dans l'espace « test » : les passer dans le logtest (API), puis les promouvoir |
| Événements nginx/Naxsi non indexés | l'intégration nginx standard est désactivée par défaut, et un événement non décodé n'est pas indexé : activer l'intégration |
| Décodeur qui étend un décodeur standard | l'outil ne sait pas le recréer : le réécrire à la main |
| Règles rattachées au groupe `windows_defender` | le groupe n'existe plus : règles à refaire |
| Règles de niveau 0 | conditions d'**un seul** post-filtre (le moteur n'en exécute qu'un par politique) |
| Règles de fréquence | moniteurs OpenSearch Alerting, avec un canal de notification pour les mails |
| Mails et rapport quotidien | script lancé par cron (un remplaçant est dans le dépôt) |
| Syslog | rsyslog reçoit l'UDP 514 et écrit des fichiers lus par l'agent du serveur |
| Agent 000 | installer un agent 5.0 sur le serveur |
| Active response vers les agents 4.x | rien n'est envoyé : à déclencher autrement (ici, un service qui lit les findings et lance le scan par SSH) |
| Tableaux de bord | à refaire sur les nouveaux index ; les anciens restent en « (4.x history) » |

Pièges rencontrés :

- Les titres de règles doivent être uniques dans un espace, sinon l'API répond 409.
- Le post-filtre jette l'**événement** entier avant indexation, pas seulement l'alerte.
- Le décodeur pare-feu pfSense/OPNsense de la 5.0 attend du syslog **RFC 5424** : écrire `filterlog` dans un fichier séparé, à ce format.
- Le FIM planifié des agents 5.0 ne produit plus de findings, seulement l'état FIM. Seuls les dossiers en temps réel déclenchent des findings.
- OpenSearch limite à **10 détecteurs** par défaut (14 nécessaires ici). Le délai de synchronisation des contenus (60 s par défaut) était trop court pour plus de 600 règles : passé à 900 s.
- Un saut de ligne dans un titre d'alerte faisait planter le script de mail.

### Le bruit que la 4.x n'avait pas

Après la migration : environ 220 000 findings par jour, contre environ 36 000 en 4.x, surtout à cause de règles standard de la 5.0 qui n'existaient pas en 4.x. Après épuration : environ 32 000 par jour.

| Source | Volume | Traitement |
|---|---|---|
| Vulnérabilités (`wazuh-vd`) : un finding par CVE et par paquet à chaque scan | ~50 000/jour | détecteur désactivé via l'API Security Analytics (l'intégration est protégée). Mémorisé dans les « user overrides » du content manager, survit aux synchros. Les vulnérabilités restent dans l'index d'état (dashboard et mail CVE inchangés) |
| Sysmon 13 : chaque écriture registre (svchost, Veeam, lsass/SAM, W32Time) | | filtres ciblés |
| Unités systemd de journald (une par connexion de l'agent CheckMK), fichiers temporaires root de mkinitramfs, SSH local de CheckMK, AppArmor sur `who` | | filtres ciblés |
| Doublons FIM (règle standard + règle 4.x migrée) | | gardés volontairement |
| Blocages Naxsi (100201 à 100206) | | passés en informational ; 100208 reste high, le moniteur 100207 mail toujours |

> Un changement de niveau de règle ne s'applique aux nouveaux findings qu'après un redémarrage de `wazuh-indexer` (cache de règles de Security Analytics).
{.is-warning}

## Passage des agents en 5.0

- `agent_upgrade -a <ID>` (paquets WPK). Le manager distribue les tâches toutes les 15 minutes. Les agents 5.0 se connectent sur le port **1517**.
- Commencer par un agent de test pour vérifier événements et findings.

> Le passage d'un agent en 5.x est **irréversible**.
{.is-warning}

- **FreeBSD** : pas d'agent 5.x, l'agent reste en 4.14. Inventaire, vulnérabilités et état FIM sont à remplacer par des scripts (ici : empreintes des dossiers système toutes les 6 h, `pkg audit` une fois par jour).
- **Config des agents** : le paquet garde l'ancien bloc `<client>`, dont la 5.0 ignore la plupart des options. Écrire un bloc `<agent>` et le vérifier avec `wazuh-agentd -t`.
- **Windows** : `client_buffer` est ignoré. La mémoire tampon vaut 4 fois `<agent><batch><size>`, sans limite d'envoi par seconde (réglé ici à 4 Mo). Démarrage différé du service et lecture des journaux depuis un signet, sinon l'agent peut rater le journal de Defender au démarrage (erreur 15007, jamais retentée).
- **Règles 202 à 204** (agent saturé, événements perdus) : elles n'existent plus en 5.0, à recréer.

## Mise à niveau d'Ubuntu après coup

Passage de 24.04 à 26.04.1 le même soir. Les paquets Wazuh sont des .deb locaux, sans dépôt apt : ils ne bougent pas pendant `do-release-upgrade`.

- Vérifier le debconf de GRUB (identifiant de disque) avant de redémarrer.
- La mise à niveau installe kdump-tools, qui réserve 512 Mo pour crashkernel.

> Après un redémarrage, attendre que l'indexer soit **vert** avant de lancer `wazuh-manager` : sinon des événements sont perdus (2 587 ici).
{.is-info}

## Durée

Environ 35 minutes de coupure pour la bascule, et une journée pour tout remettre au niveau de la 4.14.
