# Politique de confidentialité de Miqat al-Salat

**Dernière mise à jour : 23 décembre 2026**

Cette politique explique comment l'application Android Miqat al-Salat (« l'application ») traite les informations.

**Miqat al-Salat n'exploite pas ses propres serveurs pour collecter, stocker ou partager vos données personnelles.** Vos paramètres, votre progression de lecture, vos journaux de jeûne et les autres données de l'application sont stockés localement sur votre appareil.

Il existe quelques exceptions et distinctions importantes :
- Lorsque vous utilisez votre position actuelle, le service Geocoder d'Android peut traiter vos coordonnées via un service externe afin d'obtenir un nom de lieu lisible.
- Les sauvegardes système d'Android peuvent inclure les données de l'application si vous avez activé les sauvegardes de l'appareil.
- Les fichiers que vous exportez ou partagez sont gérés par la destination que vous sélectionnez.

Cette politique explique ces situations et la manière dont vos informations sont traitées.

**Application :** Miqat al-Salat  
**Package Android :** `com.miqatalsalat.app`  
**Développeur :** Mounir BENHAJJAJ  
**Contact :** miqatalsalat@gmail.com

## 1. Ce que fait l'application

Miqat al-Salat fournit les horaires de prière, la direction de la Qibla, des textes d'invocation (dhikr), un compteur de chapelet, le Coran avec traductions, un calendrier islamique et des journaux de jeûne.

Les horaires de prière et la direction de la Qibla sont calculés localement sur votre appareil à partir de votre position sélectionnée et de vos paramètres de calcul.

L'application ne nécessite ni compte ni inscription.

## 2. Informations utilisées par l'application

Le tableau suivant explique quelles informations l'application utilise, pourquoi elles sont nécessaires et comment elles sont traitées.

| Information | Pourquoi elle est utilisée | Comment elle est traitée |
|---|---|---|
| **Votre position** (approximative ou précise), uniquement lorsque vous choisissez « Utiliser ma position actuelle » | Pour calculer les horaires de prière et la Qibla pour votre lieu | Utilisée par l'application sur votre appareil. Votre ville ou position sélectionnée est enregistrée dans l'espace privé de l'application. Elle n'est pas envoyée au développeur. |
| **Un nom de lieu**, lorsque vous utilisez votre position actuelle | Pour afficher un nom de lieu lisible à la place des coordonnées | Le service Geocoder d'Android peut traiter les coordonnées via un service externe afin d'obtenir un nom de lieu. Ce traitement est géré par le service système d'Android, et non par un serveur exploité par le développeur de l'application. |
| **Vos paramètres**, y compris la méthode de calcul, la langue, le thème, le format de l'heure, les ajustements d'horaires et les options de notification | Pour mémoriser vos préférences | Stockés localement sur votre appareil. |
| **Votre progression**, y compris la progression du dhikr, les compteurs et formules de tasbih, la position de lecture du Coran, les repères de lecture, les signets et le plan de lecture | Pour conserver votre progression et faciliter les rappels | Stockée localement sur votre appareil. |
| **Votre journal de jeûne**, y compris les jours marqués comme jeûnés, non jeûnés ou rattrapés, et le nombre de jours à rattraper | Pour suivre vos enregistrements de jeûne | Stocké localement sur votre appareil. |
| **Un fichier audio que vous choisissez**, de manière facultative, pour les alertes de prière | Pour lire votre propre son d'alerte | Une copie est stockée dans l'espace privé de l'application. Elle n'est envoyée ni au développeur ni à un serveur de l'application. Vous pouvez la supprimer dans les paramètres. |
| **Les fichiers de sauvegarde** que vous exportez ou restaurez | Pour conserver vos informations ou les déplacer vers un autre appareil | Les fichiers sont écrits ou lus à l'emplacement que vous sélectionnez via le sélecteur de fichiers d'Android. L'application n'envoie pas ces fichiers au développeur. |
| **Les paramètres de notifications et d'alarmes** | Pour planifier les alertes et rappels de prière, y compris après un redémarrage de l'appareil | Gérés localement via les systèmes de notifications et d'alarmes d'Android. |
| **L'accès au mode Ne pas déranger**, de manière facultative, lorsque vous activez le mode silencieux du vendredi | Pour mettre votre téléphone en silence et restaurer ensuite son comportement sonore précédent | Utilisé localement sur votre appareil. L'application ne lit pas vos notifications. |

L'application ne demande ni n'utilise votre nom, votre adresse e-mail, votre numéro de téléphone, vos contacts, le microphone, l'appareil photo, le calendrier, l'identifiant publicitaire ou des comptes utilisateurs.

L'application ne comporte :
- Aucune connexion ni inscription.
- Aucune publicité.
- Aucune analyse.
- Aucun service de rapport de plantage.
- Aucun code de suivi tiers.
- Aucune autorisation Android `INTERNET`.

L'absence de l'autorisation Android `INTERNET` signifie que l'application elle-même ne peut pas établir de connexions Internet ordinaires pour envoyer vos informations vers ses propres serveurs. Toutefois, les services système d'Android peuvent effectuer leurs propres opérations réseau, comme l'explique cette politique.

## 3. Localisation

L'accès à la localisation est facultatif.

Vous pouvez sélectionner une ville manuellement et utiliser l'application sans accorder l'autorisation de localisation.

Si vous choisissez **« Utiliser ma position actuelle »**, Android fournit une position approximative ou précise selon l'autorisation accordée et les paramètres de votre appareil. L'application utilise cette position pour calculer les horaires de prière et la Qibla.

L'application demande votre position lorsque vous choisissez explicitement d'utiliser votre position actuelle. Elle ne demande pas de mises à jour continues de localisation en arrière-plan.

Vous pouvez révoquer l'autorisation de localisation à tout moment dans les paramètres de votre téléphone. Le lieu précédemment sélectionné reste enregistré dans l'application jusqu'à ce que vous choisissiez un autre emplacement ou effaciez les données de l'application.

### Service Geocoder d'Android

Pour afficher un nom de lieu lisible à la place des coordonnées, l'application peut utiliser le service Geocoder d'Android.

Geocoder est un service système d'Android dont l'implémentation dépend de l'appareil. Il peut contacter un service externe pour convertir des coordonnées en nom de lieu.

Cette requête est gérée par le service système d'Android plutôt que par un serveur exploité par le développeur de l'application. Son traitement est soumis aux pratiques de confidentialité applicables du fabricant de l'appareil ou du fournisseur du service Geocoder.

L'application demande un nom de lieu une fois pour chacune de ses trois langues prises en charge et enregistre le résultat localement. Cela permet à l'application de réutiliser le nom lorsque vous changez de langue. Si aucun nom de lieu ne peut être trouvé, l'application affiche les coordonnées et peut réessayer au démarrage.

## 4. Partage et services externes

Le développeur ne vend, ne loue ni ne partage les données personnelles de votre application avec des tiers.

L'application n'exploite pas de serveur externe recevant vos paramètres, l'historique de vos positions, votre progression dans le Coran, vos journaux de jeûne ou d'autres données personnelles de l'application.

Toutefois, certaines actions et certains services système peuvent impliquer d'autres fournisseurs :

- **Geocoder d'Android :** peut traiter vos coordonnées lorsque vous demandez un nom de lieu lisible.
- **Sauvegardes d'appareil Android :** peuvent inclure les données de l'application si vous avez activé les sauvegardes système.
- **Fichiers exportés ou partagés :** sont gérés par l'espace de stockage, l'application ou le destinataire que vous choisissez.
- **Sites web externes :** si vous ouvrez une adresse web depuis l'application, votre navigateur se connecte à ce site, qui dispose de sa propre politique de confidentialité.

Ces services ne sont pas exploités par le développeur de Miqat al-Salat. Leur traitement des informations est régi par leurs politiques de confidentialité et paramètres respectifs.

## 5. Où vos données sont stockées et comment les supprimer

L'application stocke ses paramètres et vos enregistrements personnels dans son espace privé sur votre appareil.

Android peut inclure les données privées de l'application dans la sauvegarde de votre appareil, par exemple si vous avez activé les sauvegardes associées à votre compte Google. La disponibilité et la gestion de ces sauvegardes dépendent de votre version d'Android, de la configuration de l'appareil et des paramètres de sauvegarde.

Vous pouvez supprimer les données locales de l'application via les paramètres de votre téléphone :

**Paramètres → Applications → Miqat al-Salat → Stockage → Effacer les données**

Vous pouvez également désinstaller l'application.

L'effacement des données de l'application ou sa désinstallation supprime ses données locales, mais ne supprime pas nécessairement :
- Les copies déjà incluses dans les sauvegardes d'appareil Android.
- Les fichiers de sauvegarde que vous avez exportés précédemment.
- Les copies de fichiers enregistrées ou partagées via d'autres applications ou services.

Ces copies doivent être gérées séparément via les paramètres du système, du stockage ou du service concerné.

Comme le développeur ne conserve pas de copie côté serveur des données de votre application, il n'existe aucune copie détenue par le développeur à supprimer.

## 6. Contenus provenant d'autres sources

L'application inclut le texte du Coran, des traductions publiées par QuranEnc.com et la police Scheherazade New de SIL Global.

La traduction anglaise du Coran est réalisée par Noor International Center, et la traduction française par Rachid Maach.

Ce contenu est intégré à l'application et stocké sur votre appareil.

L'écran **« Sources et licences »** de l'application répertorie les sources individuelles ainsi que leurs versions et licences applicables.

Si vous ouvrez un site web externe depuis l'application, le navigateur de votre téléphone accède à ce site. Sa propre politique de confidentialité s'applique à cette visite.

## 7. Enfants

Miqat al-Salat est une application grand public et n'est pas spécifiquement destinée aux enfants.

L'application ne nécessite pas de compte et ne demande pas aux utilisateurs de fournir des informations de profil personnel. La gestion de la localisation et des autres informations est décrite dans cette politique.

## 8. Sécurité

Les données de l'application sont stockées dans l'espace privé de l'application sur votre appareil.

Leur sécurité dépend également de la protection de votre appareil, notamment :
- Le verrouillage de l'écran et les paramètres d'accès à l'appareil.
- Les mises à jour du système d'exploitation et de sécurité.
- La configuration de sauvegarde de votre appareil.
- La sécurité physique de votre appareil.

L'application n'exploite pas de serveur recevant les données personnelles de votre application. Toutefois, aucune méthode de stockage électronique ou de traitement des données ne peut garantir une sécurité absolue.

Vous devez protéger votre appareil ainsi que tout fichier de sauvegarde que vous exportez.

## 9. Vos droits en matière de confidentialité

Le développeur ne tient pas de base de données côté serveur contenant les données personnelles de votre application.

Vous pouvez gérer vos informations stockées localement en modifiant les paramètres de l'application, en effaçant les données de l'application ou en la désinstallant.

Les informations traitées par les services système d'Android, les sauvegardes de l'appareil, les sites web externes ou d'autres applications sont soumises à la politique de confidentialité et aux contrôles du fournisseur concerné.

Pour toute question concernant cette politique ou la manière dont l'application traite les informations, contactez :

**Mounir BENHAJJAJ**  
**E-mail :** miqatalsalat@gmail.com

## 10. Modifications de cette politique

Cette politique peut être mise à jour si les fonctionnalités, les autorisations ou les pratiques de traitement des informations de l'application évoluent.

Si une nouvelle fonctionnalité introduit un traitement de données affectant cette politique, celle-ci sera mise à jour pour expliquer ce changement. La date figurant au début du document sera également révisée.

La version la plus récente de cette politique doit être mise à disposition via la page officielle de politique de confidentialité de l'application.