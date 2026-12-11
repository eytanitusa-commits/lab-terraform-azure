# Lab Terraform Azure

Déploiement d'une petite infrastructure sécurisée sur Microsoft Azure avec Terraform (Infrastructure as Code).

## Ressources créées

- Groupe de ressources en France Centre
- Réseau virtuel (10.0.0.0/16) et sous-réseau (10.0.1.0/24)
- Groupe de sécurité réseau (NSG) avec une règle qui refuse tout le trafic entrant, associé au sous-réseau
- Compte de stockage sécurisé : TLS 1.2 minimum, accès public désactivé, nom unique généré avec le provider `random`

## Commandes utilisées

```
terraform init
terraform plan
terraform apply
```

Les ressources ont ensuite été supprimées pour éviter tout coût.

## Ce que ce lab m'a appris

- Décrire une infrastructure cloud en code, de façon reproductible
- Appliquer des bases de sécurité réseau et de stockage sur Azure
- Utiliser Terraform avec Azure Cloud Shell
- Ne pas publier le fichier d'état ni de secrets sur GitHub

## Pistes d'amélioration

- Ajouter des règles NSG précises plutôt qu'un refus global
- Utiliser des variables et un backend distant pour l'état Terraform
