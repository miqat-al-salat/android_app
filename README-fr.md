# Miqat al-Salat

[العربية](README.md) · [English](README-en.md)

**Un compagnon islamique complet pour Android, conçu pour fonctionner hors ligne.**

Horaires de prière, Coran, Dhikr, Qibla, jeûne et calendrier islamique — réunissant les outils islamiques essentiels dans une seule application.

[![Google Play](https://img.shields.io/badge/Google_Play-Download-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.miqatalsalat.app)
![Version](https://img.shields.io/badge/version-1.0.13-blue)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20FR%20%7C%20AR-purple)

Aucun compte. Aucune publicité. Aucune analyse. Aucune autorisation Internet.

Vos données personnelles restent sur votre appareil, à l'exception des services du système d'exploitation et des actions que vous initiez explicitement, comme l'explique la [politique de confidentialité](privacy-policy/fr.md).

<p align="center">
  <img src="user-guide/img/fr/home.png" alt="Écran d'accueil des horaires de prière" width="190">
  <img src="user-guide/img/fr/calendar.png" alt="Calendrier islamique" width="190">
  <img src="user-guide/img/fr/dhikr.png" alt="Dhikr et évocation" width="190">
  <img src="user-guide/img/fr/quran-page.png" alt="Lecteur de Coran" width="190">
</p>

## Téléchargement

Miqat al-Salat est disponible sur Google Play.

[**Télécharger Miqat al-Salat sur Google Play**](https://play.google.com/store/apps/details?id=com.miqatalsalat.app)

### Compatibilité

- Plateforme : Android
- Version minimale d'Android : Android 8.0 (API 26)
- Version actuelle : 1.0.13
- Package : `com.miqatalsalat.app`
- Langues : anglais, français et arabe

## Fonctionnalités

### Prière et adoration

- **Horaires de prière :** Fajr, lever du soleil, Dhuhr, Asr, Maghrib et Isha, calculés localement grâce aux calculs astronomiques de l'application. Six méthodes de calcul, dont la méthode de référence du ministère marocain des Habous et des Affaires islamiques, Asr standard ou hanafite, altitude, ajustements individuels des horaires et correction de la date hégirienne jusqu'à deux jours.
- **Qibla :** boussole indiquant la direction de la Kaaba.
- **Tasbih :** chapelet traditionnel 33 / 33 / 33 / 1 et compteur personnalisable avec votre propre formule et objectif.
- **Dhikr :** invocations du matin, du soir, du sommeil et après la prière, les 99 beaux noms, Ayat al-Kursi et la sourate Al-Kahf.

### Coran

- Lecture par sourate, juz ou hizb.
- Recherche par nom de sourate ou référence de verset (par exemple, `2:255`).
- Progression de lecture, point d'arrêt et signets.
- Plan de lecture personnel.
- Partage du contenu du Coran.
- Traductions en anglais et en français issues de QuranEnc.

### Calendrier islamique et jeûne

- Calendrier mensuel avec dates grégoriennes et hégiriennes.
- Occasions islamiques et dates importantes.
- Tableaux mensuels de prière aux formats grégorien ou hégirien, partageables sous forme d'images ou de PDF.
- Journal de jeûne pour le Ramadan, les jours de rattrapage, l'Aïd, Arafa, Achoura, les jours blancs et d'autres occasions.
- Rappels optionnels la veille au soir des occasions concernées.

### Notifications et rappels

- Notifications des horaires de prière et rappels anticipés.
- Notification de prière persistante qui reste affichée jusqu'à confirmation.
- Rappel de la sourate Al-Kahf le vendredi.
- Sons d'alerte personnalisés à partir de votre propre fichier audio, y compris un comportement sonore optionnel lorsque le téléphone est silencieux.
- Invocations optionnelles après chaque prière.
- Mode silencieux optionnel pour la prière du vendredi.
- Vérification de l'état des notifications pour identifier les alertes bloquées et expliquer comment les corriger.

### Fonctions d'écran d'accueil et d'écran de verrouillage

- Deux widgets pour l'écran d'accueil.
- Affichage optionnel des horaires de prière du jour sur l'écran de verrouillage.

### Personnalisation et gestion des données

- Anglais, français et arabe, avec prise en charge de l'écriture de droite à gauche pour l'arabe.
- 13 palettes de couleurs.
- Thème sombre automatique.
- Sauvegarde et restauration des paramètres, de la localisation, des compteurs de Tasbih, de la progression dans le Coran et des journaux de jeûne.

## Confidentialité dès la conception

Miqat al-Salat est conçu pour conserver vos informations personnelles sur votre appareil.

- Aucun compte utilisateur ni inscription.
- Aucune publicité ni analyse.
- Aucun rapport de plantage ni code de suivi tiers.
- Aucune autorisation Android `INTERNET`.
- La localisation est facultative et demandée uniquement lorsque vous choisissez d'utiliser votre position actuelle.
- Les calculs des horaires de prière et de la Qibla sont effectués localement.
- Les paramètres, journaux de jeûne, Dhikr et progression dans le Coran sont stockés dans l'espace privé de l'application.

**Détail technique important :** lorsque vous utilisez votre position actuelle, le service Geocoder d'Android peut demander un nom de lieu à un service externe afin d'afficher une ville au lieu de coordonnées. Cette requête est gérée par le système d'exploitation, pas par l'application elle-même.

Les sauvegardes d'appareil Android peuvent également inclure les données de l'application si vous avez activé les sauvegardes système.

Vous pouvez lire la [politique de confidentialité](privacy-policy/fr.md) complète pour plus de détails.

## Autorisations

L'application demande les autorisations Android nécessaires à ses fonctionnalités.

| Autorisation | Objectif |
|---|---|
| `ACCESS_COARSE_LOCATION` | Localisation approximative facultative. |
| `ACCESS_FINE_LOCATION` | Localisation précise facultative. |
| `POST_NOTIFICATIONS` | Afficher les rappels de prière et autres notifications. |
| `SCHEDULE_EXACT_ALARM` | Planifier les notifications aux heures prévues. |
| `RECEIVE_BOOT_COMPLETED` | Restaurer les alertes planifiées après le redémarrage de l'appareil. |
| `ACCESS_NOTIFICATION_POLICY` | Fonctionnalité « Ne pas déranger » facultative pour le mode silencieux du vendredi. |

L'application déclare également :

- `com.android.vending.CHECK_LICENSE` — autorisation liée aux licences Google Play.
- `com.miqatalsalat.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` — autorisation interne associée aux récepteurs de diffusion enregistrés dynamiquement.

Certaines autorisations et accès spéciaux nécessitent l'approbation explicite de l'utilisateur via les paramètres Android.

## Documentation

| Ressource | Arabe | Français | Anglais |
|---|---|---|---|
| Guide utilisateur | [العربية](user-guide/ar.md) | [Français](user-guide/fr.md) | [English](user-guide/en.md) |
| Politique de confidentialité | [العربية](privacy-policy/ar.md) | [Français](privacy-policy/fr.md) | [English](privacy-policy/en.md) |

## Précision des horaires de prière et orientation religieuse

Les horaires de prière sont calculés localement selon des méthodes astronomiques. Les résultats peuvent différer légèrement des horaires des mosquées locales ou des annonces officielles. Chaque horaire de prière peut être ajusté individuellement.

Les tables de référence du ministère marocain des Habous et des Affaires islamiques sont utilisées pour tester les calculs ; cela n'implique ni approbation officielle ni certification de l'application.

Les dates hégiriennes et les occasions islamiques peuvent également varier selon les pratiques locales d'observation du croissant lunaire.

L'application est un outil pratique et ne remplace pas l'avis d'autorités religieuses qualifiées.

## Sources et crédits

- **Texte du Coran et mise en page :** plateforme développeur du Complexe du Roi Fahd pour l'impression du Saint Coran. L'écran *Sources et licences* de l'application, accessible depuis « À propos », répertorie les sources individuelles et leurs licences.
- **Traduction anglaise du Coran :** `english_saheeh` de QuranEnc, par Noor International Center.
- **Traduction française du Coran :** `french_rashid` de QuranEnc, par Rachid Maach.
- **Traductions du Coran :** [QuranEnc.com](https://quranenc.com), reproduites sans modification selon leurs conditions applicables.
- **Police du texte arabe :** Scheherazade New, distribuée sous licence SIL Open Font License 1.1.
- **Référence des horaires de prière :** tables de référence du ministère marocain des Habous et des Affaires islamiques, utilisées pour tester les calculs.

Les contenus tiers restent soumis à leurs licences respectives et aux exigences d'attribution.

## Contact et commentaires

Pour toute question, suggestion ou signalement de bug, utilisez le lien **Envoyer des commentaires** dans l'écran « À propos » de l'application.

## Licence

Le code source de l'application Miqat al-Salat est propriétaire. Tous droits réservés par l'auteur.

Aucune licence open source n'a été accordée pour le code source. Les éléments tiers restent soumis à leurs licences respectives, listées ci-dessus et dans l'application.
