# Configuration

Allez dans *Inventaire > Configuration > Méthodes d'expédition* et créez une
méthode avec le fournisseur **Mondial Relay**.

## Onglet Mondial Relay

- **Code enseigne** : votre code marchand Mondial Relay (8 caractères).
- **Clé privée du web service** : clé de l'API V1, utilisée pour signer la
  recherche de Points Relais. Lisible par le groupe *Administrateur Mondial
  Relay* uniquement.
- **Login et mot de passe API Connect** : identifiants de l'API V2, utilisés
  pour créer les expéditions et les étiquettes. Lisibles par les
  administrateurs uniquement.
- **Bac à sable** : crée les expéditions sur le bac à sable de l'API Connect.
  Cochez-le pendant la validation.
- **Mode de livraison** : Point Relais, Point Relais XL / Locker, domicile ou
  livraison chez le commerçant.
- **Mode de collecte** : collecte chez le commerçant ou dépôt en Point Relais.
- **Format d'étiquette** : PDF 10x15, A4, A5 ou ZPL selon votre imprimante.
- **Méthode de tarification** : grille Mondial Relay ou règles Odoo.

Cliquez sur **Tester la connexion** : le module lance une recherche de Points
Relais sur l'adresse de la société, puis valide le login et le mot de passe
de l'API Connect sans créer d'expédition. Un mauvais login renvoie le code
10001, une mauvaise clé privée le code 97.

## Niveau d'intégration

Réglez le niveau d'intégration sur **Calculer le tarif et créer l'expédition**
pour que l'étiquette se génère à la validation du bon de livraison.

## Adresse expéditeur

L'expéditeur est votre société. Renseignez une adresse complète (rue, code
postal, ville, pays).

## Données destinataire

- La livraison à domicile exige un numéro de téléphone sur le client.
- Le Point Relais et le Locker exigent un point choisi sur le bon de livraison
  (voir [[Points Relais|Points-Relais]]) et un téléphone ou un email.
