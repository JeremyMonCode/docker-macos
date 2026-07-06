Markdown

# Docker macOS (Sequoia)

Ce dépôt contient la configuration nécessaire pour faire tourner un environnement macOS Sequoia dans un conteneur Docker sous Linux (Kubuntu).

---

## 📁 Fichiers inclus

* `docker-compose.yml` : Gère la configuration, l'allocation des ressources et le cycle de vie du conteneur.
* `macos.conf` : Fichier de configuration système associé.

---

## 🚀 Utilisation classique

### Lancement
Pour démarrer le conteneur en arrière-plan :
```bash
docker compose up -d

```
Arrêt

Pour arrêter proprement le conteneur :
```bash

docker compose down
```

🛠️ Raccourcis Terminal (Alias de lancement rapide)

Pour piloter votre conteneur en un clin d'œil depuis n'importe où dans votre terminal, vous pouvez ajouter ces deux alias pratiques à la fin de votre fichier de configuration ~/.bashrc :
```bash

# Lancer macOS en arrière-plan
alias macos='cd /mnt/DISQUESUPP/macos/ && docker compose up -d'

# Arrêter macOS proprement
alias macos-stop='cd /mnt/DISQUESUPP/macos/ && docker compose down'
```
Activation des raccourcis

Après avoir enregistré votre fichier ~/.bashrc, appliquez les changements immédiatement en tapant :
```bash

source ~/.bashrc
```
Commandes disponibles

Il vous suffit désormais de taper simplement :

    macos : pour démarrer le système d'où que vous soyez.

    macos-stop : pour l'éteindre proprement.
