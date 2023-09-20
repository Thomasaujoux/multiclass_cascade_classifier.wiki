# Data Type

## Presentation

This part concerns the type of data that can be presented to the package. All these rules must be respected to obtain good results. The input table must be in this form :

| Code_produit | Secteur | Famille | Nom | Denomination_de_vente | Conservation | Ingredient |
| - | - | - | - |  -| - | - |
| Must be unique for each product and must be a str | Can take any shape it wants | Can take any shape it wants |  |  |  | One ingredient per line and the rest of the table is copied for each line of the same product |
| No accents | No accents | No accents | The values "Nan" are replaced by "nul" and "error", "bug" or " " are replaced by "de". | The values "Nan" are replaced by "nul" and "error", "bug" or " " are replaced by "de". | The values "Nan" are replaced by "nul" and "error", "bug" or " " are replaced by "de". | The values "Nan" are replaced by "nul" and "error", "bug" or " " are replaced by "de". |
| No accents | No accents | No accents | No accents | No accents | No accents | No accents |
| No accents | No accents | No accents | No accents | No accents | No accents | No accents |
