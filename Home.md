# roekish_delivery_mondialrelay

Module Odoo 19 pour expédier avec Mondial Relay : Point Relais, Locker et
domicile (tarification, étiquettes, suivi, Points Relais).

## Pages

- [[Installation]]
- [[Configuration]]
- [[Tarification]]
- [[Points Relais|Points-Relais]]
- [[Mise en production|Mise-en-production]]

## En bref

Le module ajoute un type de transporteur `mondialrelay` au framework de
livraison natif d'Odoo. La tarification vient d'une grille éditable ou des
règles Odoo. Les expéditions et étiquettes passent par l'API Connect (API V2)
de Mondial Relay, sans librairie supplémentaire. La recherche de Points
Relais passe par le web service Mondial Relay (`zeep`).

Une seule dépendance de module (`stock_delivery`). La librairie `zeep` est
optionnelle et importée à la demande.

Le dépôt : https://github.com/roekish-org/odoo-delivery-mondialrelay

Modules frères : [odoo-delivery-laposte](https://github.com/roekish-org/odoo-delivery-laposte)
et [odoo-delivery-dpd](https://github.com/roekish-org/odoo-delivery-dpd).
