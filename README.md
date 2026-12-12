# Bureau des sept

**Sept agents Claude, un bureau de trading qui se contrôle.** Un seul peut proposer un trade, le gestionnaire du risque peut dire non, et c'est toi qui décides. Tu tapes « démarre le bureau », et il tourne.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Agent | Son travail |
|---|---|
| 👔 Le chef | dirige la séance et annonce la décision. Il ne trade pas |
| 📈 Les graphiques | lit les prix et les volumes |
| 📰 L'actu | comprend pourquoi le prix bouge, et ce qui arrive |
| 🎯 Le stratège | **le seul** qui peut proposer un trade : entrée, stop, objectif |
| 🛑 Le risque | contrôle le plan avec neuf règles. **Il peut dire non, et son non arrête tout** |
| 🧾 Les ordres | écrit la fiche à recopier à la main. Il n'envoie rien, il n'a accès à aucun compte |
| 📓 Le journal | note chaque séance et chaque trade |

Ils se parlent dans « la salle des marchés » : tu lis toute la discussion dans le rapport.

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre le bureau"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. Le bureau démarre sur le bitcoin (journée, risque 0,5 % par trade, deux plans par jour au maximum) et lance sa première séance. Compte deux à cinq minutes : les sept agents travaillent l'un après l'autre.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `/bureau` | une nouvelle séance |
| `/loop 30m /bureau` | une séance toutes les 30 minutes, tant que la fenêtre reste ouverte |
| `passe sur l'or` | le bureau change de marché (bitcoin, ethereum, solana, or, Nasdaq, CAC 40, euro / dollar...) |
| `style swing, risque 1 %` | le bureau change ton style (scalping, intraday, swing) et ton risque par trade |
| `j'ai pris le trade` / `il a gagné` / `il a perdu` | le journal complète la ligne |
| `bilan` | le résumé de toutes tes séances |

## Ce que tu reçois

À chaque séance, une seule décision :

- **PLAN VALIDÉ** : le stratège a proposé, le risque a dit oui, la fiche est prête (sens, entrée, stop, objectif, taille). Tu la recopies chez ton courtier si tu le décides.
- **REFUSÉ PAR LE RISQUE** : il y avait un plan, une des neuf règles a cassé. Tu vois laquelle.
- **RIEN À FAIRE** : pas de plan clair. C'est la réponse la plus fréquente, et c'est normal.

## Les neuf règles du risque

Une seule règle cassée, et c'est non.

1. Le marché est ouvert.
2. Pas plus de deux plans validés par jour.
3. Le gain visé vaut au moins 1,5 fois le risque.
4. Le stop n'est pas collé au prix.
5. Jamais plus que ton risque par trade, et jamais plus de 2 % du compte.
6. Pas d'annonce importante dans l'heure.
7. Les graphiques et l'actu ne vont pas contre le plan.
8. Deux pertes de suite dans la journée : on arrête jusqu'à demain.
9. On ne court pas après un prix déjà parti.

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/marche.py` ou enregistrer un fichier dans ce dossier. Réponds oui.
- **Pas de données pour un marché** : il est peut-être fermé, ou le nom n'est pas reconnu. Essaie un autre nom, ou son symbole.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Aucun abonnement de données, aucune clé, aucun compte de courtier : les prix viennent de Yahoo Finance, publics et gratuits, parfois en retard de quelques minutes.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun courtier ni portefeuille. La « fiche d'ordre » est un texte.
- **Ce n'est pas un conseil en investissement.** Aucun gain n'est promis. Le trading peut faire perdre de l'argent. C'est toi qui décides, toujours.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | les 7 agents, la commande `/bureau` et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | récupère prix et volumes ([détail](outils/README.md)) | non |
| `journal/` | chaque séance y est notée ([détail](journal/README.md)) | à lire |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` au premier démarrage | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
