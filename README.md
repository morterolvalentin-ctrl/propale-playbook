# Playbook Propale

Un skill Claude qui fabrique ta proposition commerciale de A à Z, à partir de tout
ce qui existe déjà sur le deal : les calls enregistrés, la fiche CRM, le fil de
mails, tes bases internes et le site du prospect. Le deck sort dans ta charte
graphique, avec un ROI calculé sur les chiffres du client, et le mail
d'accompagnement attend en brouillon.

C'est la version publique de ce qu'on utilise tous les jours chez
[Scalon](https://scalon.fr) sur plus de 100 deals en cours.

👉 **[Télécharger le skill (.zip)](https://github.com/morterolvalentin-ctrl/propale-playbook/raw/main/propale-skill.zip)**
👉 **[Lire le playbook (PDF, 8 pages)](playbook-propale.pdf)**
👉 **[Prendre 30 minutes avec Valentin](https://cal.com/valentin-morterol-ezc5qn/30min)**

---

## Installation

**Claude Code** : dézippe le fichier dans ton dossier de skills.

```bash
unzip propale-skill.zip -d ~/.claude/skills/
```

**Claude (app ou web)** : dans les réglages, section Skills, importe
`propale-skill.zip` tel quel.

Puis :

```
fais la propale de [client]
```

Au premier lancement, Claude te pose ses questions une seule fois : ta grille de
prix, tes outils (enregistreur de calls, CRM, messagerie, stockage), et il
absorbe ta charte graphique depuis ton site, tes anciens decks et le thème de ton
site sur GitHub. Ensuite, tu tapes juste le nom du client.

## Ce que fait le skill

| Étape | Ce qu'il se passe |
|---|---|
| **0. Réglages** | Une fois : grille de prix, outils, ton du mail |
| **1. Charte** | Une fois : couleurs, polices, logo, ton, et tes logos presse ou clients pour la réassurance, lus sur tes supports et validés sur une page de test |
| **2. Deal** | Il retrouve le deal dans le CRM et le dossier du client |
| **3. Matière** | Tous les calls, la fiche, le fil de mails, les notes internes, les bases chiffrées, le site du prospect. Chaque fait garde sa source et sa date |
| **4. Contenu** | Le périmètre dans les mots du client, un ROI en 3 leviers dans un tableur modifiable, les prix de ta grille |
| **5. Deck** | 5 slides en HTML et PDF, avec en couverture un bandeau « Vu dans » ou « Ils nous font confiance », relues sur captures, rangées dans le dossier client |
| **6. Mail** | 300 mots en brouillon : l'offre, le gain, le prix, la suite, le dossier en dernier |
| **7. CRM** | Étape, montant, lien du dossier, relance à J+7 |
| **8. Compte rendu** | Les liens, les hypothèses, ce qu'il faut valider avant d'envoyer |

## Les garde-fous

- Claude n'envoie jamais rien : le mail reste en brouillon.
- Aucun prix hors de ta grille sans ton accord.
- Aucun chiffre inventé : ce qui manque est listé, jamais comblé.
- Chaque correction que tu lui fais s'écrit dans le skill et vaut pour la suite.

## Prérequis

Ton enregistreur de calls, ton CRM, ta messagerie et ton stockage branchés à
Claude (connecteurs ou serveurs MCP).

Licence MIT.
