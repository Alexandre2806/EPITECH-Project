# Pipeto : audit d'un programme C

Premier audit, réalisé en 1re année à EPITECH (module G-SEC-210, 2025), avec Adama Traore.
Pipeto est une console fictive de réacteur nucléaire, fournie par l'école et volontairement vulnérable. Les secrets du sujet ont été retirés.

## Vulnérabilités relevées

| Vulnérabilité | Gravité | Approche |
|---|---|---|
| Mot de passe administrateur en clair dans le binaire | Critique | Boîte noire |
| Essais de mot de passe illimités | Critique | Boîte noire |
| Fuite d'un secret au chargement du combustible | Critique | Boîte noire |
| Secret écrit dans les journaux | Critique | Boîte noire |
| `gets()` devant un pointeur de fonction | Critique | Boîte blanche |
| Chiffrement de César | Élevée | Boîte noire |
| Clé exposée en mode debug | Élevée | Boîte noire |
| Contenu d'un fichier passé à `system()` | Élevée | Boîte blanche |
| Fuite d'un code pendant une simulation | Élevée | Boîte blanche |
| Dépassement d'entier avec `atoi()` | Élevée | Boîte blanche |
| Données sensibles seulement encodées en Base64 | Moyenne | Boîte noire |

## Limites de nos correctifs

C'était notre premier audit. Nos correctifs retiraient surtout les secrets affichés par le programme, sans toujours corriger la cause de la faille.

**Outils :** strings, Ghidra, Python.
