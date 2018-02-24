Welcome to the ZCryptoBot wiki!



- Refonte du code, création de plusieurs fonctions, pour éviter la duplication de code et améliorer la compréhension du code.
- Ajout de la possibilité de jouer avec des OCO (One Cancel Other), régler en vente à +11% ou -10%. Il suffit de choisir la valeur du booléen (tout en haut du code) CreationOCO. Tu le mets à true si tu veux jouer avec les OCOs.
- S'il est activé, et qu'une de tes monnaies n'a pas de stop-loss, il te créera un OCO, si tu as déjà un Stop-Loss, il ne te le remplacera pas par un OCO, donc si tu veux garder une monnaie en Stop-Loss et non OCO, créer un Stop-Loss avec un prix bidon, ça recalibrera après de toute manière.

- Concernant l'OCO, en fonction du prix, on fait comme avec les Stop-Loss et j'ajuste le prix du prix le plus bas pour qu'il soit à 10% du prix le plus haut depuis la création de l'OCO. Par contre le prix haut de l'OCO (le +11%) ne bouge pas sinon on vendrait jamais et ça serait bête.