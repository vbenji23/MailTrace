# MailTrace

Analyseur d'en-têtes d'email qui tourne entièrement dans le navigateur. Colle les en-têtes bruts d'un message : MailTrace refait le trajet des serveurs, lit SPF, DKIM et DMARC, et calcule un score de risque d'usurpation ou de phishing.

## Fonctionnalités

- Lecture des résultats SPF / DKIM / DMARC (`Authentication-Results`)
- Score de risque sur 100 avec verdict (légitime, à vérifier, probablement frauduleux)
- Détections : Return-Path ou Reply-To vers un autre domaine, adresse déguisée dans le nom affiché, domaine sosie, Message-ID étranger, logiciel d'envoi de masse, sujet alarmiste, serveur d'origine douteux, délais anormaux
- Trajet chronologique des en-têtes `Received` (IP, réseaux privés, délais entre sauts)
- Rapport texte copiable
- Trois exemples intégrés (légitime, usurpé, phishing) avec des domaines et IP fictifs

## Utilisation

Ouvre `index.html` dans un navigateur, ou active GitHub Pages sur la branche `main`. site est en ligne à https://vbenji23.github.io/MailTrace/

## Limites

MailTrace lit ce que les serveurs ont écrit dans les en-têtes. Il ne refait pas les requêtes DNS : un en-tête forgé avant ton serveur de réception peut tromper l'analyse.

## Confidentialité

Aucune donnée n'est envoyée : tout le traitement est fait en JavaScript, en local.

---
Projet de Benjamin Vincenti — Guardia Cyber School
