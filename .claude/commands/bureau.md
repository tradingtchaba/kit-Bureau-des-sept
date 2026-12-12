---
description: Lance une séance du bureau des sept (7 agents, un seul propose, le risque peut dire non)
---

Lance une séance du bureau. Suis ces étapes dans l'ordre. Tout ce que les agents se disent est recopié dans « la salle des marchés » du rapport.

1. **Données.** Lance `python outils/marche.py` (sur Mac : `python3`). Garde le JSON. Lis `config.json` et, s'il existe, le fichier du jour dans `journal/`.
2. **Chef, ouverture.** Donne à l'agent `chef` le JSON, `config.json` et le journal du jour. Il ouvre la séance en trois lignes : le marché, ce qu'il veut savoir, et s'il reste un plan possible aujourd'hui (`plans_par_jour_max`). Si le quota est atteint ou si `marche_ferme` est vrai, la séance continue en observation : aucun plan ne pourra être validé.
3. **Graphiques et actu en même temps.** Lance les agents `graphiques` et `actu` en parallèle (outil Task / Agent), avec le JSON et `config.json`.
4. **Stratège.** Donne au `stratege` le JSON, `config.json` et les deux rapports. Il est le seul à pouvoir proposer un trade. S'il répond « PAS DE TRADE », saute les étapes 5 et 6.
5. **Risque.** Donne au `risque` TOUT ce qui précède, plan compris, plus le journal du jour. Il répond OUI ou NON. Un NON arrête le plan : saute l'étape 6.
6. **Ordres.** Seulement si le risque a dit OUI : l'agent `ordres` écrit la fiche d'ordre à recopier à la main.
7. **Chef, décision.** Redonne tout au `chef`. Il annonce une seule décision :
   - `PLAN VALIDÉ` : le stratège a proposé, le risque a dit oui, la fiche est prête. C'est l'utilisateur qui décide de la recopier ou non.
   - `REFUSÉ PAR LE RISQUE` : le plan existe mais le risque a dit non.
   - `RIEN À FAIRE` : pas de plan.
8. **Journal.** L'agent `journal` ajoute la séance dans `journal/AAAA-MM-JJ.md` (heure locale).
9. **Affiche le rapport :**

```
# Bureau des sept · <marché> · <date heure>
## Décision : <PLAN VALIDÉ | REFUSÉ PAR LE RISQUE | RIEN À FAIRE>
## La salle des marchés
**Chef :** ...
**Graphiques :** ...
**Actu :** ...
**Stratège :** ...
**Risque :** OUI / NON · ...
**Ordres :** ... (ou « rien à préparer »)
**Journal :** noté · séance n° ... du jour
## La fiche (si PLAN VALIDÉ)
Sens ... · Entrée ... · Stop ... · Objectif ... · Risque ... % du compte · Gain / risque ...
## Ce qui ferait changer d'avis
- ...
Analyse automatique, pas un conseil. C'est toi qui décides.
```

N'envoie jamais d'ordre, ne te connecte à aucun courtier. Si `config.json` contient plusieurs marchés : une séance par marché, l'une après l'autre.
