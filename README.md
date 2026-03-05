# Évaluation GNU/Linux — Problème 2

## Problème choisi

Problème 2 — Configuration d’une application web avec reverse proxy, gestionnaire de processus et détection d’activité malveillante.

Le guide de mise en place est disponible dans :

`probleme2/GUIDE.md`

---

## Membres du groupe

- Louen LE GAC

*(Travail réalisé individuellement)*

---

## Remarques / Commentaires / Motivations

J’ai choisi le problème 2 car il correspond davantage à mes compétences et à mes habitudes de développement. Je travaille déjà régulièrement sur des applications web, ce qui rend ce sujet plus naturel à aborder.

Ce problème permet également de mettre en pratique plusieurs notions importantes d’administration système : mise en place d’un reverse proxy avec **Caddy**, gestion d’un processus applicatif avec **PM2**, et sécurisation d’un service exposé grâce à **fail2ban**.

L’architecture choisie est simple mais réaliste. Elle permet de démontrer facilement le bon fonctionnement du système avec des tests simples (`curl`, logs, bannissement d’IP). Cela facilite également la vérification du guide en suivant les différentes étapes.

Enfin, j’ai préféré ce sujet au problème 1 car celui-ci demande davantage de justification autour de la gestion des données et des contraintes RGPD, ce qui pouvait rendre la rédaction plus complexe.

---

## Références

- Documentation Node.js : https://nodejs.org/en/docs
- Documentation Express : https://expressjs.com/
- Documentation PM2 : https://pm2.keymetrics.io/docs/
- Documentation Caddy : https://caddyserver.com/docs/
- Documentation Fail2ban : https://www.fail2ban.org/wiki/
- Documentation nftables : https://wiki.nftables.org/