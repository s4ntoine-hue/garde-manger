# Style « Bocal » — Garde-manger

**Mode :** opérer (on retrouve et on modifie vite un produit). Sobriété, précision, lisibilité.

**Ambiance :** l'étiquette d'un bocal d'épicerie. Papier blanc froid, encre noire, et un seul accent : le rouge d'un tampon. Les quantités sont des sceaux ronds, les alertes sont des tampons légèrement inclinés, les emplacements sont des étagères (un filet de chaque côté du nom).

## Couleurs (design tokens, variables CSS)
| Variable | Clair | Sombre | Rôle |
|---|---|---|---|
| `--bg` | #F5F6F3 | #121413 | fond de page |
| `--surface` | #FBFBF9 | #1A1D1B | panneaux, fenêtre de saisie |
| `--field` | #FFFFFF | #121413 | champs et boutons secondaires |
| `--ink` / `--accent` | #1D1F1E | #ECEEEA | texte, contours, bouton principal |
| `--muted` | #5F6663 | #A2AAA6 | texte secondaire |
| `--line` | #D4D8D3 | #2E3431 | filets fins |
| `--crit-fg` | #B8321F | #FF9C8A | tampon rouge : épuisé, périmé |
| `--warn-fg` | #7A5200 | #E9C46A | tampon ocre : stock bas, à consommer vite |
| `--ok-fg` | #2E5B45 | #9FD3B5 | confirmations |

Le mode clair ou sombre suit le réglage du téléphone.

## Polices (Google Fonts)
- Titres et noms de produits : **Bitter** 500–700 (empattements épais).
- Texte et interface : **Source Sans 3** 400–800.
- Chiffres alignés (`tabular-nums`) pour les quantités.

## Formes
- Boutons : pilule (coins ronds), contour d'encre de 1,5 px ; le bouton principal est plein.
- Quantité : sceau rond de 60 px, double cercle, légèrement incliné (−4°). Rouge si le stock est épuisé.
- Tampons (badges) : cadre de 1,5 px, majuscules espacées, rotation −2°, coins presque droits.
- Boutons + et − : ronds de 38 px, empilés à droite de la ligne.
- Champ « Ai-je déjà ce produit ? » : simple filet souligné, sans cadre.

## Interdits (règles anti-look-IA)
1. Pas de cartes identiques « icône + titre + texte ».
2. Pas de dégradés, de halos ni de verre dépoli.
3. Pas de bande de couleur sur le côté d'un rectangle arrondi.
4. Pas d'emoji à la place d'icônes.
5. Pas de gros chiffre « statistique » en tête de page.

## Ton des textes
Tutoiement, phrases courtes. Un bouton nomme son action (« Scanner », « + Ajouter »). Une erreur dit le problème et ce qu'on peut faire.
