# Projet-personnel-4

Projet personnel : marché de Noël anglais interactif

Une scène hivernale interactive mettant en valeur les symboles emblématiques d'un marché de Noël londonien, réalisée entièrement en **HTML5**, **CSS3** et **JavaScript vanilla** (sans aucune dépendance externe).

---

## ✨ Fonctionnalités

* **Panorama londonien animé** :
  * **Arrière-plan** : *Elizabeth Tower (Big Ben)* avec aiguille des minutes animée et *Winter Wonderland Wheel* (grande roue rotative à 16 capsules générées dynamiquement).
  * **Plan intermédiaire** : Sapin de Trafalgar Square et ses guirlandes verticales norvégiennes, panneau *Mind the Gap*, cabine téléphonique rouge (K6) et boîte aux lettres *Royal Mail*.
  * **Premier plan** : Trois chalets thématiques (*Mulled Wine*, *Pudding & Choc*, *Crackers & More*) accompagnés d'un rouge-gorge animé (*Christmas Robin*).
  * **Circulation** : Passage d'un bus à impériale rouge (*Double-Decker*) et d'un taxi noir londonien (*Black Cab*) sur la chaussée.
* **Interactions au clic & modale culturelle** :
  * Cliquer sur n'importe quel monument, véhicule, élément de décor ou chalet ouvre une **carte d'information** détaillant son histoire ou sa tradition britannique.
  * **Chalets ouvrants** : Ouverture et fermeture individuelle ou globale des volets et du comptoir avec éclairage intérieur.
  * **Boîte aux lettres vers la Laponie** : Formulaire intégré permettant d'écrire et d'envoyer un vœu de Noël.
* **Panneau de contrôle (HUD)** :
  * `🚪 Chalets` : Ouvrir ou fermer simultanément tous les stands.
  * `🚌 Véhicules` : Déclencher le passage du bus et du taxi.
  * `❄️ Neige` : Basculer entre trois intensités de chute de neige (*Légère*, *Normale*, *Tempête*) rendues via `<canvas>`.
  * `✨ Lumières` : Allumer ou éteindre les illuminations de la scène.
  * `🔔 Carillon` : Activer ou couper la mélodie de Noël synthétisée.
* **Audio généré par code (Web Audio API)** :
  * Carillon de Westminster au clic sur Big Ben.
  * Mélodie hivernale en boucle sans fichier audio externe.

---

## 🛠️ Technologies utilisées

* **HTML5** : Structure sémantique et élément `<canvas>` pour les particules de neige.
* **CSS3** : Variables personnalisées (`:root`), dégradés, formes géométriques (`clip-path`), transitions 3D pour l'ouverture des volets et animations `@keyframes`.
* **JavaScript (ES6+)** : Manipulation du DOM, animation `requestAnimationFrame` et synthèse sonore via l'**API Web Audio**.

---

## 🚀 Installation et lancement

Aucune installation ni serveur de build n'est requis :

1. Cloner ou télécharger ce dépôt.
2. Ouvrir directement le fichier `index.html` dans un navigateur web moderne (Chrome, Firefox, Edge, Safari).

---

## 📂 Structure du projet

```text
.
├── index.html   # Code complet (structure HTML, styles CSS et logique JS)
└── README.md    # Documentation du projet
