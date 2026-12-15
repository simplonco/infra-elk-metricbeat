---
title: "ELK - Metricbeat"
description: "Installer et configurer Metricbeat sur Debian, collecter les métriques système et Docker avec les modules system et docker, les envoyer à Elasticsearch et les visualiser dans les dashboards Kibana."
show_toc: true
---

## Introduction

Dans la ressource sur Filebeat, tu as vu comment utiliser Filebeat pour envoyer des fichiers de logs dans la pile.  
Dans cette ressource, tu vas apprendre à utiliser Metricbeat, l'un des expéditeurs Beats les plus populaires.

![](images/elk-metricbeat-schema.png)

## 🤓 Objectifs

- ✅ Installer Metricbeat sur un système Linux Debian
- ✅ Spécifier les métriques à collecter
- ✅ Envoyer les métriques à Elasticsearch
- ✅ Visualiser les données de métriques dans Kibana

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "ELK - Filebeat"](https://simplonco.github.io/infra-elk-filebeat/)

---

## 🔬 Qu'est-ce que Metricbeat ?

À l'heure actuelle, avec des systèmes et des environnements informatiques très complexes, la surveillance des métriques du système est devenue cruciale. Elle permet d'augmenter la disponibilité et la fiabilité du système et aide les équipes informatiques à réagir rapidement en cas de panne.  
Divers outils existent pour aider à récupérer ces données, dont **Metricbeat**.

Metricbeat est un agent léger que tu peux installer sur les serveurs cibles pour collecter régulièrement des métriques. Il peut s'agir de métriques du système d'exploitation comme le processeur ou la mémoire, ou de données liées aux services exécutés sur le serveur.

Tout comme Filebeat, il peut être configuré pour envoyer directement les données à Elasticsearch ou à Logstash si tu souhaites transformer les données au préalable.

## 🔧 Installation et configuration de Metricbeat

### Installation

Avant de débuter l'installation, assure-toi d'avoir installé Elasticsearch pour stocker et rechercher les données, ainsi que Kibana pour les visualiser et les gérer (voir la ressource [ELK - Principes et installation](https://simplonco.github.io/infra-elk-principes-et-installation/) qui reprend l'installation de la stack ELK à l'aide de Docker Compose).

Tu dois aussi disposer d'une machine **Linux Debian** ou **Ubuntu**, qui servira de machine à monitorer.  
Dans mon cas il s'agit d'une distribution **Debian 12 Bookworm**, et a comme hostname : `deb12`.
{:.alert-info}

Tout comme pour Filebeat, il existe plusieurs façons d'installer Metricbeat.

Dans notre cas, nous allons, comme pour Filebeat, installer Metricbeat depuis le gestionnaire de paquets par défaut de notre distribution Linux Debian.

Je ne vais pas détailler les différentes commandes ici, juste les présenter telles quelles.  
Voir la documentation pour plus de détails.  
[https://www.elastic.co/guide/en/beats/metricbeat/current/setup-repositories.html](https://www.elastic.co/guide/en/beats/metricbeat/current/setup-repositories.html)
{:.alert-info}

```bash
wilder@deb12:~$ sudo apt update -y && sudo apt upgrade -y
wilder@deb12:~$ sudo apt install -y gnupg2 apt-transport-https
wilder@deb12:~$ wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
wilder@deb12:~$ echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-8.x.list
wilder@deb12:~$ sudo apt update && sudo apt install metricbeat
wilder@deb12:~$ sudo systemctl start metricbeat.service
wilder@deb12:~$ sudo systemctl enable metricbeat.service
```

### Configuration

La configuration de Metricbeat est très similaire à celle de Filebeat.

Le fichier de configuration de Metricbeat se trouve dans `/etc/metricbeat/metricbeat.yml`.

Dans ce fichier, assure-toi que la configuration de Metricbeat contient les bonnes informations pour communiquer avec Kibana et Elasticsearch.

Adapte le fichier de configuration à ton laboratoire :

```bash
wilder@deb12:~$ sudo nano /etc/metricbeat/metricbeat.yml


# Section Filebeat modules ==========================
metricbeat.config.modules:
  path: ${path.config}/modules.d/*.yml
  reload.enabled: true
  reload.period: 15s

# Section Kibana =====================================
setup.kibana:
  host: "http://10.10.10.40:5601"
  username: "elastic"
  password: "changeme"

# Section Output =====================================
output.elasticsearch:
  hosts: ["http://10.10.10.40:9200"]
  username: "elastic"
  password: "changeme"

```

Voici une explication détaillée sur les options de configuration de Metricbeat utilisées :

- `metricbeat.config.modules` : Cette option inclut le paramètre `path`, qui indique l'emplacement des fichiers de configuration des modules Metricbeat, généralement situés dans le dossier `/etc/metricbeat/modules.d/`.  
Par défaut, Metricbeat utilise la regex `*.yml` pour cibler ces fichiers.  
De plus, il est possible d'activer ou non le rechargement automatique de la configuration via l'option `reload.enabled`, qui est désactivée (false) par défaut. Si tu la passes à `true` comme moi, Metricbeat surveillera périodiquement (toutes les 15 secondes dans cet exemple) les fichiers de configuration et rechargera l'ensemble de la configuration en cas de modifications.

- `setup.kibana` : Pour que les tableaux de bord fonctionnent, il faut spécifier le point de terminaison Kibana. Tu devras entrer l'URL de ton hôte Kibana ainsi que tes informations d'identification (nom d'utilisateur/mot de passe).

- `output.elasticsearch` : Cette option définit la sortie vers laquelle nous envoyons les métriques Metricbeat. Utilisant Elasticsearch, tu devras fournir l'hôte, le protocole et les informations d'identification d'Elasticsearch si nécessaire.

## 🍩 Modules Metricbeat

Comme pour Filebeat, Metricbeat propose une multitude de modules qui incluent des définitions de collecte et de connexion spécifiques à un service.

Ces modules spécifient quelles métriques doivent être collectées et envoyées, à quelle fréquence les collecter et comment se connecter au service concerné.

Metricbeat prend en charge un nombre croissant de modules pour expédier des métriques, tels que ceux pour Apache, Système, MySQL, Docker, etc.

Tu peux retrouver l'intégralité des modules sur cette page.  
[https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-modules.html](https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-modules.html)
{:.alert-info}

### Collecter et expédier les métriques d'un serveur Linux

Dans cet exemple, tu vas configurer Metricbeat pour utiliser le `module system` afin de surveiller et collecter les métriques système du serveur Linux, telles que l'utilisation du processeur et de la mémoire, le réseau, le disque, etc.

Par défaut, plusieurs métriques sont activées. Pour désactiver un ensemble de métriques par défaut, mets-les en commentaire dans le fichier de configuration `/etc/metricbeat/modules.d/system.yml`, pour en activer, décommente les lignes :

```bash
wilder@deb12:~$ sudo nano /etc/metricbeat/modules.d/system.yml

# Contenu du fichier system.yml
...
- module: system
  period: 10s
  metricsets:
    - cpu
    - load
    - memory
    - network
    - process
    - process_summary
    - socket_summary
    #- entropy
    #- core
    #- diskio
    #- socket
    - service
    - users
  process.include_top_n:
    by_cpu: 10      # include top 5 processes by CPU
    by_memory: 10   # include top 5 processes by memory
...
```

Dans mon cas, je récupère périodiquement, toutes les 10 secondes, des métriques de mon serveur sur le CPU, la mémoire, le réseau, les disques et les processus en cours d'exécution.  
J'obtiens également le top 10 (au lieu de 5 par défaut) des processus qui consomment le plus de CPU et de mémoire.

Pour configurer et exécuter le module system, lance la commande suivante :

```bash
wilder@deb12:~$ sudo metricbeat modules enable system
```

Pour voir la liste des modules activés et désactivés, exécute :

```bash
wilder@deb12:~$ sudo metricbeat modules list
Enabled:
system

Disabled:
activemq
aerospike
airflow
apache
aws
awsfargate
...
```

Ensuite, lance la commande `setup` pour charger les tableaux de bord dans Kibana (cela peut prendre un peu de temps) :

```bash
wilder@deb12:~$ sudo metricbeat setup
Overwriting lifecycle policy is disabled. Set `setup.ilm.overwrite: true` to overwrite.
Index setup finished.
Loading dashboards (Kibana must be running and reachable)
Loaded dashboards
```

## 👀 Visualisation dans Kibana

Comme pour Filebeat, pour explorer tes logs, rends-toi sur ton serveur Kibana (http://<ip_server>:5601/) et clique sur `Discover` dans le menu à gauche :

![](images/kibana-menu-discover.png)

Ensuite, sélectionne le pattern d'index `metricbeat-*` pour visualiser les logs du module system de Metricbeat :

![](images/kibana-index-metricbeat.png)

Il faut un peu de temps à Kibana pour récupérer les différents indicateurs.  
N'hésite pas à actualiser régulièrement en appuyant sur le bouton `refresh`.
{:.alert-info}

Tu peux aussi visualiser ton tableau de bord pour voir la collection de visualisations en temps réel générée par le module system de Metricbeat.

Pour ce faire, clique sur `Dashboard` dans le menu à gauche :

![](images/kibana-menu-dashboard.png)

Puis effectue un filtre sur les mots clés `metricbeat system` et enfin sélectionne `[Metricbeat System] Overview ECS` :

![](images/kibana-recherche-metricbeat-system.png)

Tu obtiens ainsi trois types de tableaux de bord.

Le premier, nommé `System Overview`, ressemble à l'image ci-dessous et te donne une vue d'ensemble de la consommation de ton ou de tes serveurs concernant le CPU, la mémoire, le réseau, le disque, ainsi que le nombre de machines utilisant le module system de Metricbeat :

![](images/dashboard-system-overview.png)

Le deuxième, appelé `Host Overview`, fournit les mêmes informations sur les ressources consommées que le premier tableau de bord, mais de manière plus détaillée, et inclut des informations sur les processus, comme le top 10 des processus qui consomment le plus de CPU et de mémoire, que tu as configuré plus haut dans le fichier de configuration du module system de Metricbeat :

![](images/dashboard-host-overview.png)

Le dernier, `Containers Overview`, affiche des informations sur les services qui tournent sur ta machine ainsi que les ressources qu'ils consomment :

![](images/dashboard-containers-overview.png)

Bravo, tu sais à présent installer et configurer un agent Metricbeat sur un système Linux Debian.  
Prends le temps d'observer les différents dashboards, ils sont une mine d'informations !

## 📊 Métriques Docker

Dans cet exemple, tu vas surveiller les métriques des conteneurs Docker exécutés sur un système hôte.  
Pour cela, tu utiliseras le module Docker de Metricbeat afin de disposer de configurations prédéfinies pour collecter et envoyer des métriques et des statistiques des services des conteneurs Docker vers Elasticsearch.

Pour récupérer les métriques des conteneurs Docker, nous utiliserons le module [docker Metricbeat](https://www.elastic.co/guide/en/beats/metricbeat/current/metricbeat-module-docker.html), qui inclut un ensemble de métriques par défaut nécessaires, telles que les informations sur les conteneurs et leur utilisation du CPU, de la mémoire, du disque et du réseau.

Installe l'environnement Docker sur la même machine Linux que précédemment.

```bash
wilder@deb12:~$ sudo su
root@deb12:/home/wilder# curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker.gpg
root@deb12:/home/wilder# echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" |tee /etc/apt/sources.list.d/docker.list > /dev/null
root@deb12:/home/wilder# apt update
root@deb12:/home/wilder# exit
wilder@deb12:~$ sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-compose
wilder@deb12:~$ sudo usermod -aG docker $USER
wilder@deb12:~$ docker --version
Docker version 26.1.2, build 211e74b
```

Une fois ton environnement Docker opérationnel, tu auras besoin d'au moins un conteneur en cours d'exécution pour envoyer des données utiles à Elasticsearch et Kibana.

Pour notre ressource, nous allons exécuter deux conteneurs :

```bash
wilder@deb12:~$ docker run -d -p 9000:80 --name nginx-meticbeat nginx
...
wilder@deb12:~$ docker run -d -p 9001:80 --name httpd-meticbeat httpd
...

wilder@deb12:~$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                   NAMES
ead588c08086   httpd     "httpd-foreground"       30 seconds ago   Up 28 seconds   0.0.0.0:9001->80/tcp, :::9001->80/tcp   httpd-meticbeat
9b9a38747afa   nginx     "/docker-entrypoint.…"   59 seconds ago   Up 56 seconds   0.0.0.0:9000->80/tcp, :::9000->80/tcp   nginx-meticbeat

```

Ensuite, active manuellement le `module Docker` puis vérifie les modules activés :

```bash
wilder@deb12:~$ sudo metricbeat modules enable docker
wilder@deb12:~$ sudo metricbeat modules list
Enabled:
docker
system

Disabled:
activemq
aerospike
...
```

Le module `docker` est bien activé. Modifie sa configuration. Voilà à quoi ressemble ma configuration :

```bash
wilder@deb12:~$ sudo cat /etc/metricbeat/modules.d/docker.yml
# Module: docker
# Docs: https://www.elastic.co/guide/en/beats/metricbeat/8.13/metricbeat-module-docker.html

- module: docker
  metricsets:
    - container
    - cpu
    - diskio
    - event
    - healthcheck
    - info
    - memory
    - network
  #  - network_summary
  period: 10s
  hosts: ["unix:///var/run/docker.sock"]

  # If set to true, replace dots in labels with `_`.
  #labels.dedot: false

  # Skip metrics for certain device major numbers in docker/diskio.
  # Necessary on systems with software RAID, device mappers,
  # or other configurations where virtual disks will sum metrics from other disks.
  # By default, it will skip devices with major numbers 9 or 253.
  #skip_major: []

  # To connect to Docker over TLS you must specify a client and CA certificate.
  #ssl:
    #certificate_authority: "/etc/pki/root/ca.pem"
    #certificate:           "/etc/pki/client/cert.pem"
    #key:                   "/etc/pki/client/cert.key"

```

Le module Docker doit accéder au démon Docker.  
Par défaut, Docker écoute sur le socket Unix `unix:///var/run/docker.sock`.  
Nous pouvons utiliser ce socket pour communiquer avec le démon depuis un conteneur.  
Grâce à ce point de terminaison, Docker expose son API, permettant d'obtenir un flux de tous les événements et statistiques générés par Docker.

Le champ `period` détermine la fréquence à laquelle Metricbeat accède à l'API Docker.

À présent, exécute Metricbeat :

```bash
wilder@deb12:~$ sudo metricbeat setup
Overwriting lifecycle policy is disabled. Set `setup.ilm.overwrite: true` to overwrite.
Index setup finished.
Loading dashboards (Kibana must be running and reachable)
Loaded dashboards
```

Puis redémarre le service :

```bash
wilder@deb12:~$ sudo systemctl restart metricbeat.service
```

### 👀 Visualisation

Comme pour l'exemple précédent, rends-toi sur l'interface de ton serveur Kibana et sur le menu à gauche clique sur Dashboard. Ensuite, recherche et clique sur les Dashboards du module Docker :

![](images/kibana-recherche-dashboards-docker.png)

Tu obtiens alors le tableau de bord suivant, avec les statistiques des conteneurs en cours d'exécution ainsi que des données sur leur utilisation de la mémoire et du processeur.

![](images/dashboard-docker-overview.png)

---

## 📝 Conclusion

Metricbeat est un expéditeur de métriques extrêmement facile à utiliser, efficace et fiable pour surveiller ton système et les processus qui y tournent. Comme les autres expéditeurs de la famille Beats, il a une faible empreinte sur les ressources et peut être installé et démarré rapidement.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est le rôle principal de Metricbeat ?", "options": ["Analyser les logs et les transformer", "Collecter et envoyer des métriques système à Elasticsearch ou Logstash", "Gérer les index dans Elasticsearch", "Visualiser les données dans Kibana"], "correct": 1}, {"question": "Où se trouve le fichier de configuration principal de Metricbeat sur une machine Debian ?", "options": ["/etc/metricbeat/config.yml", "/var/log/metricbeat/metricbeat.yml", "/etc/metricbeat/metricbeat.yml", "/usr/share/metricbeat/metricbeat.yml"], "correct": 2}, {"question": "Quel module Metricbeat doit être activé pour collecter les métriques système de base comme l'utilisation du processeur et de la mémoire ?", "options": ["docker", "apache", "system", "Kibana"], "correct": 2}, {"question": "Quelle commande permet d'activer le module system de Metricbeat ?", "options": ["sudo metricbeat enable module system", "sudo metricbeat modules enable system", "sudo metricbeat setup system", "sudo metricbeat modules list"], "correct": 1}, {"question": "Quelle section du fichier de configuration Metricbeat permet de spécifier la fréquence de collecte des métriques ?", "options": ["period", "setup.kibana", "output.elasticsearch", "metricbeat.config.modules"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data %}
