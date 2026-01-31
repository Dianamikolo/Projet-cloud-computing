# ☁️ Mini Cloud Privé avec Docker & Ansible

## 📌 Description du projet

Ce projet consiste à mettre en place un **mini cloud privé local** en utilisant :

- **Docker** pour la conteneurisation  
- **Ansible** pour l’automatisation du déploiement  

L’objectif est de créer une infrastructure capable d’héberger et gérer plusieurs services comme dans un environnement cloud, mais sur une machine locale.

---

## 🎯 Objectifs

✔ Automatiser l’installation de Docker  
✔ Déployer des services conteneurisés  
✔ Créer un réseau interne pour la communication entre services  
✔ Assurer la persistance des données  
✔ Gérer l’infrastructure via une interface web  

---

## 🧰 Technologies utilisées

| Outil | Rôle |
|------|------|
| **Ansible** | Automatisation de l’installation et du déploiement |
| **Docker** | Exécution des services en containers |
| **PostgreSQL** | Base de données |
| **pgAdmin** | Interface web d’administration PostgreSQL |
| **Portainer** | Interface de gestion des containers Docker |

---

## 🏗️ Architecture du projet

Le système est composé de :

- Un **poste client** (WSL + Ansible)
- Un **serveur Ubuntu** jouant le rôle de cloud privé
- Plusieurs containers Docker connectés via un réseau interne

Services déployés :

- PostgreSQL  
- pgAdmin  
- Portainer  

Chaque service utilise des **volumes Docker** pour garantir la persistance des données.

---

## ⚙️ Prérequis

Avant d’exécuter le projet :

- Ubuntu / WSL Linux  
- Python installé  
- Ansible installé  
- Accès SSH au serveur cible  

Installation d’Ansible :
```bash
sudo apt update
sudo apt install ansible -y
```

## Commande pour executer le playbook:
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass