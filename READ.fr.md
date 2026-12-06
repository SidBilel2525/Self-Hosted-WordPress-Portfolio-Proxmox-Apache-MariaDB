# Portfolio WordPress auto-hébergé
### Proxmox, Apache et MariaDB

🌐 **Language:** English | [Français](README.md)
## Présentation

Ce projet consiste à héberger mon propre portfolio WordPress sur un serveur personnel utilisant Proxmox VE.

J’ai mis en place une machine virtuelle Ubuntu Server et configuré les composants nécessaires au fonctionnement du site : Apache2 pour traiter les requêtes Web, PHP pour exécuter WordPress et MariaDB pour conserver son contenu et sa configuration.

Le site fonctionne sur mon propre matériel. J’assure l’administration du système, la configuration du serveur Web, la gestion de la base de données et la maintenance des services.

Le site est accessible publiquement à l’adresse **https://billssid.com** grâce à Cloudflare Tunnel, sans redirection de ports sur mon routeur.

## Objectifs

- Héberger un site Web sur ma propre infrastructure.
- Déployer et comprendre une pile Web Apache2, MariaDB et PHP.
- Installer et administrer WordPress.
- Publier le site avec un domaine personnalisé et un accès HTTPS.
- Administrer la VM par SSH avec des clés.
- Documenter la configuration et les étapes de dépannage.

## Technologies et outils

| Technologie | Utilisation |
| --- | --- |
| Proxmox VE | Hébergement et gestion de la machine virtuelle |
| Ubuntu Server LTS | Système d’exploitation du serveur Web |
| Apache2 | Traitement des requêtes Web |
| PHP | Exécution de WordPress |
| MariaDB | Stockage du contenu et des paramètres |
| WordPress | Gestion du portfolio et de ses pages |
| Cloudflare DNS | Gestion des enregistrements DNS du domaine |
| Cloudflare Tunnel / cloudflared | Connexion entre Cloudflare et le serveur local |
| HTTPS | Chiffrement des connexions entre les visiteurs et Cloudflare |
| OpenSSH | Administration distante avec des clés SSH |
| systemd | Gestion des services et de leur démarrage |
| QEMU Guest Agent | Intégration de la VM avec Proxmox |

## Fonctionnement de l’hébergement

Les visiteurs accèdent au domaine billssid.com à travers Cloudflare. Le tunnel établit une connexion sortante depuis mon serveur et transmet les requêtes au service Apache2 de la VM.

Apache2 reçoit les requêtes Web. PHP exécute WordPress, qui consulte MariaDB pour récupérer les pages, les articles et les paramètres du site.

Les fichiers WordPress et la base de données restent hébergés dans mon homelab.

## Réalisation

### 1. Préparation de la machine virtuelle

- Création d’une VM Ubuntu Server dans Proxmox.
- Configuration d’une adresse IP locale stable.
- Installation du QEMU Guest Agent.
- Activation du démarrage automatique de la VM.
- Configuration de l’accès SSH avec mes clés publiques.

### 2. Installation de la pile Web

- Installation d’Apache2, de MariaDB et de PHP.
- Installation des extensions PHP nécessaires à WordPress.
- Configuration d’un VirtualHost Apache pour le site.
- Attribution des permissions nécessaires aux fichiers du site.

### 3. Configuration de WordPress

- Création d’une base de données dédiée.
- Création d’un utilisateur MariaDB disposant des droits sur cette base.
- Installation de WordPress et connexion à MariaDB.
- Création du compte administrateur.
- Configuration des pages, des médias et des permaliens.

### 4. Publication du site

- Configuration du domaine dans Cloudflare.
- Installation et configuration de cloudflared.
- Association du domaine au service Web local.
- Configuration du tunnel comme service systemd.
- Vérification de l’accès public en HTTPS.

## Vérifications

Les vérifications du déploiement portent sur :

- L’accès au site depuis le réseau local et un réseau externe.
- Le chargement des pages, des images et des liens.
- Le fonctionnement des permaliens WordPress.
- L’accès au tableau de bord WordPress.
- Le démarrage des services après un redémarrage de la VM.
- La consultation des journaux Apache pour analyser les requêtes et les erreurs.

## Administration et dépannage

J’utilise SSH pour administrer Ubuntu et systemd pour vérifier l’état des services.

Les journaux d’accès et d’erreurs Apache m’aident à identifier les problèmes de chargement, les chemins incorrects et les erreurs du serveur.

L’administration comprend également les mises à jour d’Ubuntu, de WordPress, des thèmes et des extensions.

Les mots de passe, les clés privées, les identifiants de base de données et les jetons Cloudflare ne sont pas publiés dans ce dépôt.

## Compétences développées

- Administration d’un serveur Linux.
- Configuration d’un serveur Web Apache.
- Gestion d’une base de données et de ses permissions.
- Déploiement et administration de WordPress.
- Configuration DNS et publication d’un service Web.
- Administration par SSH.
- Analyse de journaux et dépannage.

## Améliorations prévues

- Ajouter une supervision avec Uptime Kuma.
- Mettre en place et tester une procédure de sauvegarde et de restauration.
- Améliorer progressivement le contenu et l’accessibilité du portfolio.

## Auteur

**Bilel Sid**  
Étudiant en réseautique et sécurité
