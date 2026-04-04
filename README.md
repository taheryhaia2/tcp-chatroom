# TCP Chatroom — Python

Serveur de chat multi-clients en temps réel via sockets TCP.

## Fonctionnalités

- Connexion multi-clients simultanés
- Identification par nickname
- Broadcast des messages à tous les clients
- Gestion des déconnexions

## Architecture

- Un thread par client connecté
- Protocole custom : handshake NICK à la connexion
- Listes partagées clients/nicknames

## Lancer le projet

# Terminal 1 — Serveur
python src/server.py

# Terminal 2+ — Clients
python src/client.py

## Stack

Python · socket · threading
