# Points Relais

Pour les transporteurs Point Relais et Locker, un bouton **Choisir un Point
Relais** apparaît sur le devis et sur le bon de livraison.

## Fonctionnement

1. Le bouton ouvre un assistant, pré-rempli avec le code postal du client.
2. **Rechercher** interroge le web service Mondial Relay
   (`WSI4_PointRelais_Recherche`), signé avec la clé privée.
3. L'utilisateur sélectionne un point dans la liste.
4. Le point est enregistré (numéro et pays) et envoyé à Mondial Relay comme
   lieu de livraison sur l'expédition.

## Sans identifiants

Sans code enseigne ni clé privée configurés, l'assistant renvoie trois points
de démonstration. Le flux reste testable sans compte.

## Propagation devis vers livraison

Un point choisi sur le devis est recopié sur le bon de livraison à la
confirmation de la commande, sauf si un point y est déjà défini.
