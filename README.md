# Ansible Role: maintenance_nginx

Ce rôle déploie une page de maintenance dynamique sur des serveurs NGINX (Ubuntu et Rocky Linux) en utilisant des templates Jinja2.

## Variables du Rôle

Les variables suivantes peuvent être modifiées dans `vars/main.yml` ou lors de l'appel du playbook :
* `nom_app`: Le nom de l'application en maintenance.
* `fin_maintenance`: L'heure prévue de fin (ex: "13h30").
* `email_contact`: L'adresse email du support.

## Exemple de Playbook

```yaml
---
- hosts: webservers
  become: true
  roles:
    - role: maintenance_nginx