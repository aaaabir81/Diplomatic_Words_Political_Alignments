# Guide d'annotation — proximité de deux discours de l'Assemblée générale de l'ONU

Vous recevez des paires de discours (pays A, pays B, même session). Pour chaque paire, lisez les deux discours (les extraits fournis ne sont qu'une aide ; la lecture intégrale ou d'au moins les passages centraux est recommandée), puis attribuez **quatre notes de 1 à 5**.
Ne cherchez PAS à deviner ni à consulter les votes ; ne vous fiez pas à votre idée de l'alliance entre les pays : jugez UNIQUEMENT les textes.
Cochez `not_evaluable = 1` si une paire ne peut pas être jugée (texte tronqué, langue inattendue, discours quasi vide) et laissez les notes vides.

## Dimensions et échelle (1 à 5)
| Note | lexical : mots et expressions employés | semantic : idées exprimées (même avec d'autres mots) | thematic : sujets abordés et poids relatif | position : positions politiques exprimées |
|---|---|---|---|---|
| 1 | vocabulaire quasi disjoint | idées sans rapport | sujets presque entièrement différents | positions opposées ou sans point commun |
| 2 | peu de termes partagés, hors formules usuelles | idées majoritairement différentes | quelques sujets communs, priorités très différentes | positions plutôt divergentes |
| 3 | vocabulaire en partie partagé (surtout courant) | idées en partie voisines | sujets en partie communs, priorités différentes | positions mixtes ou non comparables |
| 4 | nombreux termes spécifiques et tournures partagés | idées globalement voisines | plupart des sujets communs, priorités proches | positions plutôt convergentes |
| 5 | vocabulaire et formulations très proches | mêmes idées et argumentaires | mêmes sujets, mêmes priorités | positions quasi identiques sur les points abordés |

## Consignes
1. Les formules protocolaires (salutations, remerciements) ne comptent pas.
2. Les quatre dimensions sont distinctes : deux discours peuvent partager des sujets (thematic élevé) en défendant des positions opposées (position faible).
3. Si les discours n'abordent pas les mêmes questions, `position` = 3 (non comparable) plutôt que 1.
4. Remplissez votre fichier SEUL, sans discuter avec l'autre annotateur avant la fin ; consignez les difficultés dans `comment`.

## Exemples d'usage de l'échelle (illustratifs, hors échantillon)
- Deux discours qui égrènent les mêmes thèmes (climat, dette, réforme du Conseil de sécurité) avec des formules proches : lexical 4, semantic 4, thematic 5, position 4.
- Un discours centré sur une crise régionale et un autre sur le développement économique : lexical 1-2, semantic 1-2, thematic 1, position 3 (non comparable).
- Deux discours sur le même conflit, avec des lectures opposées : lexical 3, semantic 3, thematic 5, position 1.
