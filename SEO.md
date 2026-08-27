# SEO local — Chez Renata

## À vérifier avant mise en ligne

1. **HTTPS** : tout le balisage est construit sur `https://www.chezrenata.fr` (domaine repris du
   pied de page du site). Le lien du footer pointe encore vers `http://` — confirmer que le
   certificat est actif, forcer la redirection http → https et `chezrenata.fr` → `www`,
   puis passer le lien du footer en `https`. Si le domaine servi est `chezrenata.fr` sans
   `www`, remplacer partout (5 pages, `robots.txt`, `sitemap.xml`).
2. **Coordonnées GPS** (réglé) : une seule paire fait foi sur tout le site — `48.930947 / 2.494457` (relevé par le client sur Google Maps)
   (3 B rue Edouard Cornefert). Elle est **provisoire** : elle place le point dans le bon îlot,
   à ~150 m au nord-ouest de la gare, mais n'a pas été relevée sur la façade.
   Récupérer la valeur exacte sur la fiche Google Business Profile et la reporter aux
   **6 endroits** : `RESTO` dans `plan-acces.html` (le pin visible) + `geo.position`, `ICBM`,
   `place:location:latitude`, `place:location:longitude` et le nœud `geo` du JSON-LD,
   sur les 5 pages. Le pin de la carte et le `geo` du JSON-LD doivent toujours être identiques :
   un écart est un signal d'incohérence NAP pour Google.
   `GARE` (`48.9317732 / 2.4940414`) est géocodé sur la gare d'Aulnay-sous-Bois ; c'est de là que
   vient le « 165 m · 3 min à pied » du pied de page.
3. **Téléphone principal** : le fixe `09 86 44 94 14` est déclaré comme `telephone` (numéro
   de référence NAP) et le mobile `07 77 95 42 44` comme second `contactPoint`. Le numéro
   déclaré sur Google Business Profile doit être le même que `telephone`.
4. **`sameAs` / `hasMap`** : seul Facebook est listé, et `hasMap` utilise une URL de
   recherche Google Maps. Remplacer par l'URL de fiche stable (bouton « Partager » sur la
   fiche GBP) et ajouter Tripadvisor + la fiche Google.

## URLs cibles (à configurer côté hébergement)

| Fichier | URL publique |
|---|---|
| `Chez Renata.dc.html` | `/` |
| `Menu.dc.html` | `/menu` |
| `Galerie.dc.html` | `/galerie` |
| `Avis.dc.html` | `/avis` |
| `Reserver.dc.html` | `/reserver` |

Les noms de fichiers actuels contiennent des espaces : servir ces chemins propres
(réécriture ou renommage au déploiement). Les canonicals et le sitemap pointent déjà dessus.

## Ce qui est en place

**Par page** : `<title>` unique (55-65 car.), meta description unique (150-160 car.),
canonical, `hreflang="fr-FR"`, `robots` (index, follow, max-image-preview:large),
Open Graph complet (+ `restaurant:contact_info:*` et `place:location:*`),
Twitter `summary_large_image`, meta géo (`geo.region FR-93`, `geo.placename`, `geo.position`, `ICBM`),
`theme-color`, `lang="fr"` sur `<html>`.

**JSON-LD (`@graph`, sur chaque page)** :
- `Restaurant` (@id partagé) — NAP complet, `geo`, `hasMap`, `sameAs` Facebook,
  `openingHoursSpecification` (mardi–dimanche midi, jeudi–samedi soir, lundi fermé),
  `servesCuisine` polonaise, `priceRange €€`, `paymentAccepted`, `acceptsReservations`,
  `hasMenu`, `areaServed` (Aulnay + communes limitrophes), `potentialAction` → `ReserveAction`.
- `WebSite` + `WebPage` par page, `BreadcrumbList` sur les pages internes,
  `Menu` sur /menu, `ImageGallery` sur /galerie.

**Fichiers** : `robots.txt` (sitemap déclaré, uploads/screenshots exclus), `sitemap.xml` (5 URLs).

**Déjà bon dans les pages** : un seul `<h1>` par page, `alt` descriptifs en français sur
toutes les photos, adresse + téléphone cliquable (`tel:+33986449414`) dans le footer de
chaque page, horaires en texte sur l'accueil.

## Volontairement absent

`aggregateRating` n'est **pas** dans le JSON-LD. La page Avis affiche « 4,7 ★ Google » et
« 199 avis Tripadvisor » : mélanger deux sources dans un même `aggregateRating` est un motif
de pénalité rich-results. À ajouter uniquement avec une note + un nombre d'avis provenant
d'une seule source vérifiable.

## Suite recommandée (hors site)

1. **Google Business Profile** : catégorie principale « Restaurant polonais », horaires
   identiques à ceux du site, photos (intérieur, devanture, plats), lien « Réserver » vers `/reserver`,
   lien « Menu » vers `/menu`, réponses aux avis.
2. **Cohérence NAP** sur Facebook, Tripadvisor, Pages Jaunes, TheFork, annuaires locaux
   (93600, Aulnay-sous-Bois) — orthographe et téléphone à l'identique.
3. **Requêtes locales visées** : « restaurant polonais Aulnay-sous-Bois », « pierogi 93 »,
   « restaurant polonais proche RER B », « traiteur polonais Seine-Saint-Denis »,
   « menu du midi Aulnay-sous-Bois ».
4. **Contenu à créer** (fort effet local) : une page « Nous trouver » (accès RER B, bus,
   stationnement), une page « Traiteur / à emporter », un bloc FAQ visible (horaires,
   groupes, allergies) doublé d'un balisage `FAQPage`.
5. **Performance** : compresser les JPEG du dossier `assets/` (WebP, ~200 Ko max) et ajouter
   `loading="lazy"` aux photos hors écran — Core Web Vitals pèsent sur le classement local.
