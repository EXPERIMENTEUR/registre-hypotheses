# registre-hypotheses

Registre public d'hypothèses testables sur des textes anciens et sacrés. Les textes sont dans [sacred-texts-json-v2](https://github.com/EXPERIMENTEUR/sacred-texts-json-v2) ; les outils d'analyse et l'application sont dans [sacred-texts-analyzer](https://github.com/EXPERIMENTEUR/sacred-texts-analyzer).

Le but est la neutralité et la falsifiabilité : chaque hypothèse est écrite, avec son critère de réfutation, **avant** toute mesure. Les résultats, y compris les réfutations et les cas non concluants, restent publics.

## Contenu

`hypotheses.json` contient les fiches. Chaque fiche a les champs suivants : `id`, `exemple`, `titre`, `enonce`, `corpus`, `prediction`, `refutation`, `methode`, `donnees`, `resultat`, `limites`, `statut`, `historique`.

Statuts possibles : `non_testee`, `en_cours`, `corroboree`, `refutee`, `non_concluante`. Un statut conclusif exige un résultat, des données et un historique daté. Le critère de réfutation est obligatoire (20 caractères au moins). `valider_hypotheses.py` vérifie ces règles à chaque proposition de modification.

## Procédure

1. **Enregistrement.** Une première modification ajoute la fiche complète, avec le statut `en_cours`, sans résultat, avec les commits des données et du code épinglés, et une entrée datée de l'historique. Elle est fusionnée avant toute mesure.
2. **Mesure.** Le script de mesure est publié dans le dépôt des outils.
3. **Résultat.** Une seconde modification renseigne `resultat`, le statut et l'historique.

Toute modification passe par une demande de fusion (pull request) dont le contrôle `valider` est vert.

## Règles de rigueur

- Le texte d'une fiche enregistrée n'est pas modifié après coup. Un écart de mise en œuvre (code, données, règle) est consigné dans `resultat` et dans `historique`, avec la date.
- Le champ `limites` indique ce que l'auteur sait déjà du résultat au moment de l'enregistrement.
- Une égalité n'est pas une réfutation, sauf règle contraire écrite à l'avance ; elle est signalée comme telle.
- Une analyse ajoutée après la mesure est étiquetée « non pré-enregistrée » et reste hors verdict.
- Une hypothèse qui en reprend une autre avec une méthode corrigée est une nouvelle fiche, enregistrée avant sa mesure (H004 reprend H003).

## Contrôles négatifs

Un contrôle négatif vérifie que la méthode ne « trouve » rien quand la relation testée n'existe pas.

1. **Il casse exactement la dépendance testée, et rien d'autre.** Pour une co-occurrence de noms dans des blocs, on redistribue la présence de chaque nom indépendamment des autres. Déplacer tous les noms ensemble conserve les co-occurrences : un tel contrôle ne peut rien détecter. C'est l'erreur du contrôle 2 de H005, où la statistique d'Enkidu–Gilgamish restait identique (34) après redistribution.
2. **Il est essayé avant l'enregistrement sur des données simulées.** Il doit détecter une structure introduite à dessein, et ne rien détecter quand cette structure est cassée. Le résultat de cet essai est consigné.
3. **La fiche écrit à l'avance ce qui est attendu** (par exemple un nombre de détections proche de zéro) et la conséquence si le contrôle se déclenche.
4. **Un contrôle déclenché ne s'écarte pas en silence.** Si le contrôle se révèle ensuite mal conçu, le statut reste celui que la règle écrite impose. Un contrôle de remplacement peut être ajouté, étiqueté « non pré-enregistré ». Le statut ne change que par une nouvelle fiche qui pré-enregistre le contrôle corrigé.

## Protection du dépôt

La branche principale n'accepte les changements que par demande de fusion, avec le contrôle `valider`. Les poussées forcées et les suppressions de la branche sont interdites. L'application lit `hypotheses.json` en lecture seule.
