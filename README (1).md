# Rapport d'Audit - Lab 2 : Rooting Android & Analyse des Impacts
 
**Auditeur :** BENNANI YAHYA
---

## 1. Fiche Périmètre
* **Application / Version :** UnCrackable Level 1 (`UnCrackable-Level1.apk`)
* **Environnement de test :** AVD (Medium Phone) - Android 36.1 - Google APIs (x86_64)
* **Objectif de l'audit :** Comprendre le rooting, évaluer ses impacts sur la sécurité et observer les mécanismes de détection de root implémentés par l'application.
* **Typologie des données :** Fictives (environnement d'entraînement).
* **Contexte réseau :** Réseau de test (Sandbox isolée).

---

## 2. Définition du Rooting
Le rooting consiste à obtenir les privilèges "super-utilisateur" (root) sur un système Android, modifiant ainsi en profondeur les protections natives et la chaîne de confiance de l'OS. En environnement de laboratoire, cet accès privilégié est particulièrement utile pour observer le comportement de l'application à bas niveau, contourner des restrictions (bypasses) et analyser les données stockées. Cependant, cette pratique est intrinsèquement risquée car elle fait sauter les barrières de sécurité (sandboxing). C'est pourquoi ces tests nécessitent un isolement strict du réseau, une traçabilité précise des actions, et une remise à zéro complète de l'appareil après l'audit.

---

## 3. Sécurité Android & Verified Boot (AVB)

**Architecture de sécurité (Résumé) :**
La sécurité d'Android repose sur le sandboxing, qui isole chaque application dans son propre espace d'exécution. L'accès aux ressources sensibles est strictement régi par un modèle de permissions granulaire. Enfin, l'intégrité globale de l'OS est protégée contre les modifications non autorisées par des mécanismes de vérification au démarrage.

**Chaîne de confiance (Verified Boot) :**
L'objectif principal du Verified Boot est de garantir que le système qui démarre est authentique et n'a subi aucune modification malveillante. La chaîne de confiance est une série de vérifications cryptographiques où chaque composant valide l'authenticité du composant suivant avant de lui passer le relais.
* **AVB (Android Verified Boot) :** L'AVB ajoute une vérification d'intégrité moderne et intègre une protection anti-rollback (empêchant la réinstallation d'anciennes versions vulnérables).

```text
[Hardware Root of Trust] → vérifie → [Bootloader] → vérifie → [Kernel (Boot)] → vérifie → [OS Android (System)]
```

---

## 4. Matrice des Risques et Contre-mesures

| Risque identifié | Mesure défensive appliquée en Lab |
| :--- | :--- |
| **Intégrité non garantie :** Les résultats des tests peuvent être faussés. | **Journalisation détaillée :** Documenter l'état de la configuration (`logcat`). |
| **Surface d'attaque accrue :** Vulnérabilité de l'appareil face aux menaces. | **Environnement dédié :** Utilisation d'un AVD jetable exclusivement pour l'audit. |
| **Données sensibles exposées :** Accès non autorisé aux informations privées. | **Données fictives :** Injection de fausses données (aucun compte réel). |
| **Instabilité système :** Impossibilité de reproduire les vecteurs d'attaque. | **Contrôle des binaires :** Installation limitée à l'APK ciblé. |
| **Mélange de contextes :** Fuite d'informations personnelles du testeur. | **Absence de compte personnel :** AVD vierge de toute connexion Google. |
| **Persistance des données :** Rémanence d'artefacts sensibles après le test. | **Wipe systématique :** Remise à zéro de l'AVD en fin de séance. |
| **Réseau non isolé :** Interactions involontaires avec des serveurs de production. | **Isolation réseau :** Environnement de test cloisonné. |
| **Défaut de traçabilité :** Impossibilité d'auditer la méthodologie de test. | **Horodatage et Preuves :** Captures d'écran et logs des commandes. |

---

## 5. Exigences et Tests OWASP Mobile

**OWASP MASVS :**
* **STORAGE-1 :** Les données critiques (clés, tokens, chaînes secrètes) doivent être protégées par un chiffrement fort et ne jamais être stockées en clair.
* **NETWORK-1 :** Les échanges réseau doivent transiter exclusivement via TLS avec une validation correcte de la chaîne de certificats.

**OWASP MASTG (Idées de tests) :**
* **Test de détection Root (Resilience) :** Vérifier si l'application implémente des contrôles anti-root (ex: recherche du binaire `su`, des packages Magisk, ou des tags de test keys) et tenter de les contourner (Hooking avec Frida, par exemple).
* **Analyse Dynamique (Logs) :** Lancer `adb logcat` durant la manipulation de l'application pour identifier d'éventuelles fuites d'informations (comme la validation du *Secret String* dans UnCrackable) dans les journaux système.

---

## 6. Fiche Environnement & Observations

* **Version Android / OS :** Android 36.1 (Architecture x86_64)
* **Résultat `adb devices` :** `emulator-5554 device` *(Capture jointe)*
* **Résultat `adb shell id` :** `uid=0(root) gid=0(root)...` *(Capture jointe confirmant l'élévation de privilèges)*
* **État `ro.boot.verifiedbootstate` :** `orange` (L'intégrité de la chaîne de démarrage est modifiée en raison de l'accès root sur l'émulateur).

### Scénarios de test :
1.  **Lancement de l'application :** Démarrage de l'application UnCrackable Level 1. *(Observation : Contrairement à l'application précédente, celle-ci implémente des protections. Un message d'alerte s'affiche indiquant que l'environnement est rooté ("Root detected!"), ce qui force souvent la fermeture de l'app si aucune technique de bypass n'est utilisée).*
2.  **Inspection du champ de saisie :** Tentative de saisie d'une chaîne arbitraire dans le champ "Secret String". *(Observation : Si le bypass root est en place, l'application rejette la chaîne incorrecte).*
3.  **Analyse des fichiers de l'application :** Utilisation de l'accès root pour explorer le répertoire privé `/data/data/owasp.mstg.uncrackable1/` de l'application afin de chercher d'éventuels indices locaux ou bases de données.

* **Limites techniques :** L'application a des sécurités anti-root intégrées. L'analyse dynamique complète de cette application nécessitera des outils avancés (comme Frida) pour hooker et neutraliser les fonctions de détection de l'environnement (Root & Debugging).

---