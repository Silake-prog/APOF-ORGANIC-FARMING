# APOF — planifier une ferme maraîchère bio

APOF aide une petite ferme maraîchère diversifiée en agriculture biologique à **planifier ses cultures semaine par semaine**, à
**placer chaque culture sur ses planches**, à **bâtir son prévisionnel** et à **tenir sa comptabilité** : ventes, factures,
banque, clôture de l'exercice. Tout reste sur votre ordinateur.

Ce dépôt ne contient que **l'application à télécharger et son mode d'emploi**.

## Télécharger

Ouvrez la page **[Releases](../../releases/latest)** et prenez le fichier de votre système :

| Système | Fichier |
|---|---|
| Windows 10 ou 11 | `APOF-Setup-<version>.exe` |
| Mac à puce Apple (M1, M2, M3…), macOS 11 ou plus récent | `APOF-macos-apple.zip` |
| Mac à processeur Intel, macOS 11 ou plus récent | `APOF-macos-intel.zip` |

Il n'y a rien d'autre à installer : ni Python ni terminal. L'application contient le calcul, le catalogue des cultures avec ses
sources et les pages.

## Installer

### Windows

1. Lancez `APOF-Setup-<version>.exe`. L'installateur n'est pas signé (une signature est payante) : Windows affiche « Windows a
   protégé votre ordinateur ». Cliquez **Informations complémentaires**, puis **Exécuter quand même**.
2. L'installation se fait pour vous seul, sans mot de passe administrateur. APOF apparaît dans le menu Démarrer.
3. La fenêtre utilise Microsoft Edge WebView2, présent sur Windows 11 et sur la plupart des Windows 10 ; s'il manque,
   l'installateur l'ajoute.

### Mac

Pour savoir quel fichier prendre : menu Apple  › **À propos de ce Mac**. « Puce Apple M… » → `APOF-macos-apple.zip` ;
« Processeur … Intel » → `APOF-macos-intel.zip`. Le mauvais fichier donne « n'est pas pris en charge sur ce Mac ».

1. Décompressez le fichier `.zip` et glissez **APOF** dans le dossier **Applications**.
2. Au premier lancement, macOS dit « Apple n'a pas pu confirmer… » (l'application n'est pas notarisée par Apple). Cliquez
   **Terminé**, ouvrez **Réglages Système › Confidentialité et sécurité**, descendez jusqu'à « APOF a été bloquée… », cliquez
   **Ouvrir quand même** et confirmez. Une fois suffit.

## La première ouverture

- **Le parcours de création** s'ouvre de lui-même : la ferme et son lieu, les terres, le travail, les débouchés, les cultures,
  l'argent, puis, si vous le souhaitez, l'administratif. Choisissez **Simple** (l'essentiel, le reste prend des valeurs par défaut
  sourcées) ou **Complet**. Vous pouvez aussi **explorer la ferme démo** avant de créer la vôtre.
- **Le plan** se calcule en quelques secondes à quelques minutes selon la taille de la ferme ; le plan sur dix ans est plus long.
- **Les PDF** (factures, livres comptables, prévisionnel, dossier) demandent un outil gratuit, TinyTeX (environ 70 Mo) :
  **Réglages › Outil des PDF › Installer**. Sans lui, chaque document est donné en fichier source `.tex`.

## Où sont vos données

- **Vos papiers** (factures, justificatifs, livres, déclarations, dossiers, sauvegardes) sont rangés dans **Documents › APOF ›
  le nom de votre ferme**, par thème, année et mois.
- **Les registres de la ferme** (ventes, dépenses, banque) restent dans le dossier de l'application : ne les déplacez pas.
  - Mac : `~/Library/Application Support/APOF`
  - Windows : `%APPDATA%\APOF`
- **Rien ne part de votre ordinateur sans votre geste.** APOF ne se connecte à internet que lorsque vous le demandez : la météo de
  la ferme (Open-Meteo, interrupteur éteint par défaut), la recherche de la commune, l'installation de l'outil des PDF et la
  recherche de mise à jour. Aucune donnée de la ferme n'est envoyée.

## Mettre à jour

**Réglages › Mises à jour › Rechercher une mise à jour** compare votre version à la dernière publiée ici. Pour mettre à jour,
téléchargez la nouvelle version et installez-la par-dessus l'ancienne. **Vos données sont gardées** : avant qu'une nouvelle
version touche vos registres, APOF en fait une copie dans **Documents › APOF › … › Sauvegardes**.

## Le téléphone au marché

Sur le Wi-Fi de la ferme, APOF peut servir une page de saisie des ventes pour le téléphone (lien éteint par défaut).

- Mac : lancez `open /Applications/APOF.app --args --lan`
- Windows : le raccourci **« APOF — téléphone de marché »** du menu Démarrer ; au message du pare-feu, cochez **Réseaux privés**
  seulement.

## Signaler un problème

Ouvrez une **[Issue](../../issues)** en décrivant ce que vous faisiez, ce que vous attendiez et ce qui s'est passé, avec votre
système et la version d'APOF (Réglages › Mises à jour). **N'y mettez aucune donnée de votre ferme**, ni capture d'écran de vos
comptes.

## Conditions

APOF est **gratuit** et le reste ; tous droits réservés. Les conditions complètes sont dans [LICENCE.md](LICENCE.md).

## Avertissement

APOF est un outil d'aide à la décision. Les rendements, les prix, les aides et les règles fiscales viennent de sources publiques
citées dans l'application ; ils ne remplacent ni votre expérience ni l'avis de votre comptable, de votre centre de gestion ou de
votre organisme certificateur.
