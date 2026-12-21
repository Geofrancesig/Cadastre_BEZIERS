# GEOFRANCE SIG — Cadastre de Béziers · V45.2 hybride

Cette édition est dédiée à Béziers, dans l’Hérault (INSEE 34032). La carte s’ouvre place Jean-Jaurès. Le bouton maison revient à cette vue. La navigation reste limitée au rectangle englobant la commune et sa zone tampon de 200 m. La copie hors connexion couvre uniquement Béziers.

## Carte du PDF

La carte au 1/1 500 montre les parcelles et leur numérotation sur le fond disponible, sans les couleurs, limites ou prescriptions du PLU et du PSMV. Le zonage reste dans le tableau et sur la carte interactive. Le réglage d’opacité de la carte interactive n’affecte pas le PDF.

Si le site de Béziers existe déjà, remplacer `index.html` et `sw.js` ensemble à la racine du dossier publié. Une fois la publication terminée, rouvrir le site en ligne et vérifier la mention V45.2 dans le titre de l’onglet. Générer un nouveau PDF.

## Publier sur GitHub Pages

1. Créer un dépôt distinct, par exemple `cadastre-beziers`, pour conserver le site de Florensac.
2. Décompresser l’archive. Déposer les cinq fichiers à la racine du dossier publié. Vérifier que `index.html` et `sw.js` sont côte à côte. Conserver aussi `.nojekyll`, `LICENSE.txt` et ce guide.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, la branche contenant les fichiers et **/(root)**. Enregistrer.
4. Après le déploiement, ouvrir **Visit site**, vérifier que le titre indique Béziers et rechercher **MO 88**. Exporter un nouveau PDF pour contrôler le contact **geofrancesig@hotmail.com**.

La publication rend accessibles le code, le logo et les coordonnées de contact figurant dans le PDF. La version installée de Béziers utilise sa propre base de données et un cache distinct. Aucun changement de configuration n’est nécessaire sur le site de Florensac.

## Première ouverture

Ouvrir la page en HTTPS ou le fichier HTML autonome téléchargé séparément, dans un navigateur récent en mode normal. Internet est nécessaire au premier démarrage. Sur téléphone, ouvrir le menu pour afficher les réglages.

Attendre **Copie prête** dans **Béziers hors ligne**. La carte et les services en ligne restent utilisables pendant le téléchargement. Si le transfert s’interrompt avant la première sauvegarde, réessayer avec **Enregistrer**. Si le stockage du fichier local est bloqué, utiliser la version HTTPS.

Avant une sortie, activer **Utiliser la copie locale**, rechercher une parcelle puis fermer et rouvrir la page après avoir coupé le réseau. Garder la même adresse ou le même fichier, le même appareil et le même profil de navigateur. La suppression des données du site ou le manque d’espace peuvent effacer la copie.

## Consulter une parcelle

- Saisir une référence comme **MO 88** pour le centre historique ou **AB 1** pour un secteur couvert par le PLU. La touche Entrée valide le premier résultat. En ligne, la recherche d’adresse suit la commune survolée.
- Cliquer sur la carte pour ouvrir une fiche. La croix et Échap effacent la sélection. Les numéros s’affichent à partir du zoom 17 si la place le permet.
- Les curseurs ajustent le cadastre et le zonage. Le centre historique dispose d’un plan de sauvegarde et de mise en valeur (PSMV). Le périmètre est distingué en violet. La fiche décrit le zonage du point consulté. Pour une parcelle traversée par une limite, consulter le document officiel.
- Les superficies bâties sont estimées par intersection et réunion des emprises. La surface restante est la différence avec la contenance cadastrale. Aucune information sur les propriétaires n’est affichée.
- Pour conserver le 1/1 500, imprimer le PDF A4 à 100 % sans ajustement. Le cadre de 174 × 110 mm représente 261 × 165 m. Les très grandes parcelles peuvent dépasser le cadre.

## Fonctionnement hybride

Hors connexion, le plan cadastral, les emprises des bâtiments, les références, les superficies, les zonages et les PDF restent disponibles. Les prescriptions complémentaires, les photographies aériennes, les plans de rues, la recherche d’adresse, les données BDNB et les sites externes nécessitent un accès réseau. En ligne, la vue du PDF utilise OpenStreetMap France ou le Plan IGN selon disponibilité.

La version testée le 21 décembre 2026 a enregistré 32 384 parcelles, 40 570 géométries bâties, 231 zones du PLU et un périmètre PSMV. Le Parcellaire Express indiquait une édition au 1er juin 2026. La copie communale compressée occupe environ 6,65 Mo auxquels s’ajoutent les modules. Le volume transféré dépend des réponses et des fonds consultés.

L’application vérifie les éditions après 24 h à la réouverture, au retour dans l’onglet ou au contrôle périodique en ligne. Elle relit les zonages et recharge le cadastre si une édition plus récente est annoncée. **Actualiser** force une nouvelle récupération. La copie précédente est conservée si le transfert échoue. La date de relevé des zonages correspond à leur récupération.

## Sources

- [Contour communal](https://geo.api.gouv.fr/communes/34032?format=geojson&geometry=contour), [IGN et DGFiP – Parcellaire Express](https://data.geopf.fr/wfs?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities&NAMESPACE=CADASTRALPARCELS.PARCELLAIRE_EXPRESS), Géoplateforme IGN, BD TOPO et API Carto.
- Géoportail de l’urbanisme, [PLU de Béziers](https://www.geoportail-urbanisme.gouv.fr/document/by-id/00ad6978a9b56bd44b3362bbaafdc07e) et [PSMV de Béziers](https://www.geoportail-urbanisme.gouv.fr/document/by-id/a844aecc2fabefffc58832b882c068fa). Les couches sont relues via les partitions DU_34032 et PSMV_34032.
- [BDNB](https://bdnb.io/), [Géorisques](https://www.georisques.gouv.fr/), [OpenStreetMap et ses contributeurs](https://www.openstreetmap.org/copyright) et OSM France.
- Leaflet 1.9.4 (BSD-2-Clause), Turf 6.5.0 (MIT), jsPDF 2.5.2 (MIT) et police Manrope (OFL), via unpkg et jsDelivr. Les conditions des fournisseurs et les licences des données restent applicables. Voir `LICENSE.txt` pour les éléments originaux.
