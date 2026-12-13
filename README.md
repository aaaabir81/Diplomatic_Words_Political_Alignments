# Diplomatic Words, Political Alignments

Comparaison de la similarité des discours et du comportement de vote à l'Assemblée générale des Nations unies (sessions 75 à 80).

Projet de NLP, Master 2 Management et Intelligence Artificielle, Université Paris Dauphine-PSL.
**Aabir HAMDAOUI & Yasmine DRIRA**

## Problématique

Dans quelle mesure la proximité lexicale et sémantique des discours des États à l'ONU est-elle associée à la similarité de leurs comportements de vote ?

L'étude mesure une **association statistique**, pas une relation causale.

## Données

| Corpus | Source | Emplacement |
|---|---|---|
| Discours | United Nations General Debate Corpus (UNGDC) | `data/raw/Discours/TXT/` |
| Intervenants | Métadonnées associées au corpus | `data/raw/Discours/Speakers_by_session.xlsx` |
| Votes | UN General Assembly Voting Data | `data/raw/Votes/2026_10_15_votes_ga.xlsx` |

Si les données sont absentes, le notebook télécharge `raw.zip` depuis ce dépôt et l'extrait dans `data/`.

## Méthodes

| Indicateur | Proximité mesurée |
|---|---|
| Bag of Words (baseline) | Lexicale |
| TF-IDF | Lexicale pondérée |
| Embeddings (`all-MiniLM-L6-v2`) | Sémantique |
| LDA (5 topics) | Thématique |
| Similarité de vote | Part des votes identiques (Y, N, A) |

L'analyse comprend des corrélations de Spearman, des tests de permutation de type Mantel, un bootstrap par pays, un clustering, des analyses de robustesse et une validation humaine.

## Installation

Python 3.11 ou plus récent est recommandé.

```bash
git clone https://github.com/aaaabir81/Diplomatic_Words_Political_Alignments.git
cd Diplomatic_Words_Political_Alignments

pip install jupyter numpy pandas scipy scikit-learn matplotlib seaborn openpyxl nltk sentence-transformers tqdm requests spacy
python -m spacy download en_core_web_sm
```

## Exécution

Lancer le notebook **depuis la racine du projet** :

```bash
jupyter notebook Diplomatic_Words_Political_Alignments.ipynb
```

Puis choisir *Restart & Run All*. Une connexion internet est nécessaire au premier lancement pour télécharger les données manquantes et les modèles. Les calculs intermédiaires sont mis en cache dans `cache/`.

Les graphiques et les tableaux s'affichent dans le notebook.

## Validation humaine (section 16)

Si le dépôt n'a pas été récupéré en entier, les fichiers `annotation_aabir.xlsx` et `annotation_yasmine.xlsx` sont générés **vides** à la première exécution. Récupérer alors les [fichiers remplis](https://github.com/aaaabir81/Diplomatic_Words_Political_Alignments/tree/main/results/validation_humaine), les placer dans `results/validation_humaine/`, puis relancer la section 16.2.

## Structure du projet

```text
.
├── Diplomatic_Words_Political_Alignments.ipynb
├── README.md
├── raw.zip
├── data/
│   ├── raw/                  # données sources
│   └── processed/            # données nettoyées (générées)
├── results/
│   └── validation_humaine/   # annotations Excel
└── cache/                    # calculs intermédiaires (généré)
```

## Principaux résultats

| Indicateur | ρ moyen avec les votes | IC 95 % |
|---|---:|---|
| Embeddings | 0,283 | [0,244 ; 0,320] |
| LDA | 0,213 | [0,177 ; 0,248] |
| Bag of Words | 0,198 | [0,159 ; 0,235] |
| TF-IDF | 0,170 | [0,135 ; 0,210] |

La proximité des discours est positivement associée à la concordance des votes, mais cette association reste limitée. Les embeddings obtiennent la corrélation la plus élevée avec les votes, sans être les plus proches des jugements humains.

## Limites

- Les discours sont analysés en anglais et proviennent uniquement du débat général.
- Une proximité de sujets ne signifie pas un accord sur les positions.
- La validation humaine est exploratoire : 12 paires, deux annotatrices, une session et les 250 premiers mots de chaque discours.
- Les résultats ne permettent aucune conclusion causale.
