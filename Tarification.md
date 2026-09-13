# Tarification

Le prix de livraison se calcule dans cet ordre :

1. Les destinations non desservies, le Point Relais hors pays couverts et les
   colis trop lourds (30 kg, 20 kg en Locker) sont refusés.
2. Un point d'extension `_mondialrelay_get_live_price` (vide par défaut, car
   Mondial Relay n'expose pas d'API de cotation en temps réel).
3. Si la méthode est **grille**, le prix vient de la grille tarifaire du
   transporteur, par zone et tranche de poids.
4. Si la méthode est **règles Odoo**, le moteur `base_on_rule` s'applique.

Le prix est exprimé dans la devise de la société.

## Zones

La zone de destination est déduite du pays :

| Zone | Contenu |
|---|---|
| FR | France métropolitaine, Monaco |
| EU1 | Belgique, Luxembourg, Pays-Bas, Allemagne |
| EU2 | Espagne, Royaume-Uni |
| EU3 | Italie, Portugal, Autriche |

La livraison en Point Relais est disponible en France, Belgique, Luxembourg,
Pays-Bas, Espagne et Portugal. Ailleurs, utilisez un transporteur domicile.

## Éditer la grille

La grille est éditable directement sur le transporteur (onglet Mondial Relay,
tableau des tarifs). Les données de démo contiennent la grille publique 2026
de mondialrelay.fr pour la France et des relevés de comparateurs pour
l'Europe. Les tarifs professionnels sont négociés par contrat : remplacez-les
par les vôtres.

Une ligne = une zone + un poids maximum + un prix. La recherche prend la
première ligne dont le poids maximum couvre le colis.

Le mapping des zones est dans `models/delivery_carrier.py`. Alignez-le sur
votre contrat avant de figer vos prix internationaux.
