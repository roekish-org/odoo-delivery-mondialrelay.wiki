# Mise en production

## Compte Mondial Relay

Une offre professionnelle Mondial Relay fournit deux jeux d'identifiants :

- le **code enseigne** et la **clé privée** du web service (API V1), pour la
  recherche de Points Relais ;
- un **login** et un **mot de passe** de l'API Connect (API V2), pour les
  expéditions et les étiquettes. Les nouveaux comptes sont ouverts sur l'API
  V2 uniquement.

L'API Connect dispose d'un bac à sable, activé par Mondial Relay sur vos
identifiants. Cochez **Bac à sable** sur le transporteur pendant la
validation. Le web service de recherche documente un compte de test public
(`BDTEST13`, clé `TestAPI1key`).

## Checklist

- [ ] `make init && make up`, vérifier que les transporteurs de démo se chargent.
- [ ] Saisir le code enseigne, la clé privée, le login et le mot de passe API
      Connect, cocher **Bac à sable**, cliquer sur **Tester la connexion**.
- [ ] Remplacer les grilles de démo par vos tarifs contractuels, aligner les
      zones.
- [ ] Créer une expédition de test de bout en bout, vérifier le PDF et le
      numéro d'expédition.
- [ ] Tester une sélection de Point Relais avec les vrais identifiants, puis
      une étiquette Point Relais avec ce point.
- [ ] Décocher **Bac à sable**.

Le détail technique est dans
[DEVELOPMENT.md](https://github.com/roekish-org/odoo-delivery-mondialrelay/blob/19.0/DEVELOPMENT.md).
