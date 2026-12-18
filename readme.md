# hunt

Outil en ligne de commande (CLI) de **CRM et de prospection commerciale** écrit en **Hare**.

Conçu pour rester sobre, rapide et local : **hunt** centralise le suivi des entreprises, des contacts, des statuts et des relances sans dépendance lourde et **sans envoi automatique de messages**.

## Objectifs

* Centraliser les fiches **entreprises** et **contacts**.
* Suivre l'avancement commercial via des **statuts** (prospect, contacté, en discussion, client, etc.).
* Planifier et tracer les **actions de relance**.
* Conserver toutes les données localement dans un **stockage binaire maison** accompagné de structures d'index pour des recherches rapides.

## Philosophie

* **Local-first & minimaliste** : un seul binaire natif, pas de serveur, pas de base de données externe.
* **Contrôle humain** : l'outil organise la prospection et les relances, mais n'automatise jamais l'envoi d'e-mails ou de messages.
* **Portabilité** : développé en [Hare](https://harelang.org/) (ciblant principalement Linux / systèmes de type Unix).

## Prérequis & compilation

* Compilateur [Hare](https://harelang.org/) installé sur un système compatible (Linux / BSD).

Compiler depuis la racine du dépôt :

```sh
hare build -o hunt .
```

Ou lancer directement :

```sh
hare run .
```

## Utilisation

> *À compléter selon les sous-commandes et options exactes de ton implémentation.*

Exemples de flux courants :
* Ajouter / lister des entreprises et des contacts.
* Mettre à jour le statut d'un prospect.
* Enregistrer une interaction et planifier la prochaine relance.
