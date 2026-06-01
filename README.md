# LAB-16-Ma-triser-les-Services-dans-une-Application-Android
# Application Chronomètre Service - Android Java

Application Android démontrant l'utilisation des Foreground Services et Bound Services pour créer un chronomètre qui continue de tourner même lorsque l'application est fermée.

## Table des matières

- [Description](#description)
- [Objectifs pédagogiques](#objectifs-pédagogiques)
- [Fonctionnalités](#fonctionnalités)
- [Technologies utilisées](#technologies-utilisées)
- [Architecture](#architecture)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Structure du projet](#structure-du-projet)
- [Explication du code](#explication-du-code)
  - [ChronometreService.java](#chronometreservicejava)
  - [MainActivity.java](#mainactivityjava)
  - [activity_main.xml](#activity_mainxml)
  - [AndroidManifest.xml](#androidmanifestxml)
- [Test de l'application](#test-de-lapplication)
- [Bonnes pratiques](#bonnes-pratiques)
- [Dépannage](#dépannage)
- [Aller plus loin](#aller-plus-loin)

## Description

Cette application implémente un chronomètre qui continue de tourner en arrière-plan même lorsque l'utilisateur quitte l'application. Elle utilise :

- **Foreground Service** : Service visible avec notification persistante (obligatoire depuis Android 8.0)
- **Bound Service** : Communication bidirectionnelle entre l'Activity et le Service
- **Notification persistante** : Affiche le temps en temps réel

## Objectifs pédagogiques

- Comprendre le cycle de vie des Services Android
- Maîtriser les Foreground Services (startForeground)
- Implémenter un Bound Service avec Binder
- Gérer les notifications dynamiques
- Comprendre START_STICKY et la persistance
- Respecter les restrictions Android 8.0+

## Fonctionnalités

| Fonctionnalité | Description |
|----------------|-------------|
| Démarrage du chrono | Lance un Foreground Service avec notification |
| Arrêt du chrono | Arrête proprement le service et nettoie les ressources |
| Affichage temps | TextView qui affiche le temps (format MM:SS) |
| Notification live | La notification se met à jour chaque seconde |
| Persistance | Le chrono continue même si l'app est fermée |
| Compatibilité | API 24+ (Android 7.0 minimum) |

## Technologies utilisées

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Langage | Java | 1.8 |
| Service | Foreground Service + Bound Service | - |
| Notifications | NotificationCompat | AndroidX |
| Threading | ScheduledExecutorService | Java |
| UI | XML + ViewBinding | - |

## Architecture



## Prérequis

### Développement
- Android Studio Hedgehog (2023.1.1) ou supérieur
- JDK 11 ou supérieur
- SDK Android API 24 minimum

### Test
- Émulateur Android API 26+ recommandé
- Ou appareil physique Android 8.0+

## Installation

### 1. Créer le projet

```bash
Android Studio > File > New > New Project > Empty Activity
Nom : ServiceChronometreJava
Language : Java
Minimum SDK : API 24
Finish
