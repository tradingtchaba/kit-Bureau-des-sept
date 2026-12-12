# .claude/

Les consignes que Claude suit dans ce dossier. **Tu n'as rien à faire ici.**

| Fichier | À quoi il sert |
|---|---|
| `agents/chef.md` | l'agent qui dirige la séance et annonce la décision |
| `agents/graphiques.md` | l'agent qui lit les prix et les volumes |
| `agents/actu.md` | l'agent qui cherche pourquoi le prix bouge |
| `agents/stratege.md` | le seul agent qui peut proposer un trade |
| `agents/risque.md` | l'agent qui contrôle le plan et peut dire non (neuf règles) |
| `agents/ordres.md` | l'agent qui écrit la fiche à recopier à la main. Il n'envoie rien |
| `agents/journal.md` | l'agent qui note chaque séance et chaque trade |
| `commands/bureau.md` | le déroulé d'une séance |
| `settings.json` | ce que Claude peut faire sans te demander : lancer `outils/marche.py`, chercher l'actu, écrire `config.json` et le journal. Rien d'autre |

Tu veux un risque plus strict, ou une règle en plus ? Ces fichiers sont du texte simple, tu peux les modifier.
