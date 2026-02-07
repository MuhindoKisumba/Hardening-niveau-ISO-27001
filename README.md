Cisco Router Hardening (ISO/IEC 27001)
--------------------------------------
Description du projet
---------------------

Ce projet présente un durcissement (hardening) complet d’un routeur Cisco IOS, aligné sur la norme ISO/IEC 27001 et inspiré des bonnes pratiques CIS Benchmarks et NIST.

L’objectif est de garantir :
---------------------------

Confidentialité

Intégrité

Disponibilité

Traçabilité et auditabilité

Objectifs de sécurité
---------------------

Sécuriser l’accès administratif (AAA, SSH)

Limiter la surface d’attaque

Protéger contre attaques brute-force

Assurer la journalisation et la supervision

Garantir l’intégrité de la configuration

Être conforme aux exigences ISO 27001

Architecture cible
------------------

Routeur Cisco IOS

Réseau d’administration dédié

Serveur Syslog

Serveur NTP sécurisé

Sauvegarde automatique de configuration

Mesures de hardening implémentées
---------------------------------
1️ Gouvernance & contrôle des accès (ISO A.5 / A.9)
---------------------------------------------------

Activation du AAA

Comptes utilisateurs nominatifs

Privilèges différenciés

Interdiction des comptes partagés

2️Accès sécurisé (ISO A.9.4)
----------------------------

SSH v2 uniquement

Désactivation Telnet / HTTP

Timeout de session

ACL d’administration

3️ Protection contre attaques (ISO A.12.6)
------------------------------------------

Blocage après tentatives de connexion échouées

Délais anti brute-force

Journaux de connexions

4️ Cloisonnement réseau (ISO A.13)
----------------------------------

ACL pour accès VTY

Protection des interfaces

Désactivation des services inutiles

5️ Journalisation & supervision (ISO A.12.4)
--------------------------------------------

Logs locaux et distants

Horodatage précis (NTP sécurisé)

Centralisation Syslog

6️ Intégrité & continuité (ISO A.12.5 / A.17)
---------------------------------------------

Secure boot (image & configuration)

Sauvegarde automatique quotidienne

Archivage distant

Mapping ISO/IEC 27001
---------------------
Domaine ISO	Contrôle	Implémentation
A.5	Gouvernance	AAA activé
A.7	Sensibilisation	Bannière légale
A.9	Contrôle d’accès	SSH + ACL
A.12	Sécurité opérationnelle	Logs, NTP
A.13	Sécurité réseau	ACL, services off
A.17	Continuité	Backup config

 Prérequis techniques
 --------------------

Cisco IOS 15.x ou supérieur

Accès console initial

Réseau d’administration sécurisé

Serveur Syslog & NTP

Déploiement
-----------

Accéder au routeur via console

Copier les scripts de hardening

Adapter :

Adresses IP

Mots de passe

ACL réseau

Sauvegarder la configuration

Tester l’accès SSH et la journalisation

Bonnes pratiques
----------------

Modifier régulièrement les secrets

Limiter l’accès réseau d’administration

Superviser les logs quotidiennement

Tester les sauvegardes

Réaliser des audits périodiques

 Structure du projet
 -------------------
 cisco-iso27001-hardening/
│
├── hardening-basic.cfg
├── hardening-iso27001.cfg
├── acl-security.cfg
├── logging-ntp.cfg
├── backup-config.cfg
└── README.md

 Auteur
 ------
MUHINDO KISUMBA Abdiel
Administrateur Réseau & Sécurité
Spécialité : Cisco, ISO 27001, Sécurité des infrastructures
Projet démonstratif à usage professionnel et pédagogique.

Expert Cybersécurité & PostgreSQL | CEH • CISSP • CompTIA Security+ | Sécurité Réseaux, Systèmes & Bases de Données | Protection des Infrastructures Critiques
