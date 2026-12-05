# BadgeMaster Pro — Version 6.1 Professional

Application web professionnelle de **création et gestion de badges d'identification**.

Fonctionne entièrement dans le navigateur (PWA), sans serveur. Idéale pour :
- Conférences & salons
- Accueils d'entreprise
- Événements & séminaires
- Gestion des visiteurs

## Nouveauté v6.5 : Chauffeurs RICHOBOND

- Nouvel écran **🚛 Chauffeurs RICHOBOND** (menu latéral) : badge avec la **société de transport sur la bande (RICHOBOND = client)**, le **nom du chauffeur**, le **matricule du camion** et le **téléphone**.
- Mêmes formats que le reste de l'application : **CR80, CR79, CR100, 8.5×9, Perso. (20–300 mm), Compact (70–80 × 25–35 mm)**.
- Couleur de bande, logo optionnel, taille du texte et QR code réglables ; import / export Excel ; planche A4 (formats mixtes) ; export PDF et PNG.
- Nouveau store IndexedDB `chauffeurs` (base v4, données existantes conservées) inclus dans la sauvegarde JSON.

## Nouveautés v6.1 Professional

- ✅ **Page Paramètres** complète (organisation, logo, options d'impression)
- ✅ **Logo & organisation** appliqués automatiquement sur les nouveaux badges
- ✅ **Modales de confirmation** professionnelles (plus de `confirm()` navigateur)
- ✅ **Empty states** soignés avec actions contextuelles
- ✅ **PWA corrigée** : installation sur écran d'accueil, cache offline fiable
- ✅ **Service Worker v6** avec stratégie cache-first + mise à jour automatique
- ✅ **Store settings** (IndexedDB v3) pour persistance des préférences
- ✅ Interface et versioning professionnel

## Nouveauté : badge compact

- Format **🏷️ Compact** : largeur ajustable de **70 à 80 mm**, hauteur ajustable de **25 à 35 mm** (curseurs + saisie, valeurs bornées).
- Disponible à la création, à l'import Excel, à l'édition et à l'impression A4 / PDF.

## Fonctionnalités

| Module | Description |
|--------|-------------|
| 🏠 Tableau de bord | Stats en direct, actions rapides, événements récents |
| 🎪 Événements | Création, association badges, statut auto (passé / en cours / à venir) |
| ✏️ Créer un badge | Prévisualisation temps réel, photo webcam/import, QR code, formats CR80/CR79/CR100… |
| 📊 Import Excel | Création de badges en masse (.xlsx) |
| 📋 Tous les badges | Recherche, filtres, sélection multiple, impression |
| 🪪 Badges Visiteurs | Enregistrement entrée/sortie + badge dédié |
| 📓 Journal des visites | Stats, filtres date, export CSV / PDF |
| ⚙️ Paramètres | Organisation, logo, qualité impression, sauvegarde/restauration |
| 🖨️ Impression A4 | Grille multi-badges |
| 💾 Sauvegarde JSON | Export / import complet des données |

## Utilisation

1. Ouvrir `index.html` dans un navigateur moderne (Chrome, Edge, Firefox, Safari).
2. Pour une utilisation hors-ligne : installer en PWA (menu navigateur → « Installer l'application »).
3. Créer d'abord un **événement**, puis des badges associés.

## Technologies

- HTML / CSS / JS vanilla (mono-fichier)
- IndexedDB (stockage local)
- QRCode.js, html2canvas, jsPDF, SheetJS (CDN)
- PWA (manifest + service worker)

## Stockage

Toutes les données restent **localement** dans le navigateur.  
Pensez à exporter régulièrement une sauvegarde depuis **Paramètres**.

---

**BadgeMaster Pro v6.1 Professional** — Application de gestion de badges niveau pro.
