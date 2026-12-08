---
name: propale
description: Fabrique de A à Z la proposition commerciale d'un prospect à partir de tout ce qui existe déjà sur le deal (calls enregistrés, fiche CRM, fil de mails, notes internes, bases de données, site du prospect), dans la charte graphique de l'entreprise absorbée une fois pour toutes. Sort un deck de 4 à 5 slides en HTML et PDF, un calcul de ROI modifiable, le dossier client rangé, le mail d'accompagnement en brouillon et la mise à jour du CRM. N'envoie jamais rien. Use when the user says "fais la propale de X", "prépare le devis de X", "proposition commerciale pour X", "/propale X".
---

# /propale

Une commande, « fais la propale de [client] », et Claude refait tout le travail
qu'un commercial fait à la main après un call : il retrouve les bonnes infos, les
recoupe, chiffre, met en page dans ta charte, range et prépare le mail. Toi, tu relis
et tu envoies.

Règle de fond : **rien n'est inventé.** Chaque chiffre du deck, du ROI et du mail
vient d'une source citée (un call, un mail, la fiche, la grille, une base). Ce qui
manque est listé à la fin, jamais comblé par une supposition.

---

## 0. Réglages, une seule fois (au premier lancement)

Si le fichier `reglages.md` n'existe pas à côté de ce SKILL.md, le créer avec
l'utilisateur en posant les questions ci-dessous, en une seule fois, puis ne plus
jamais les reposer.

```
# reglages.md
Entreprise : <nom>, <site web>
Ce qu'on vend : <une phrase>
Unité de vente : <licence, jour, ligne, siège, projet…>
Grille de prix : <3 formules, avec pour chacune : prix, ce qui est inclus, options payantes, frais de mise en place>
Formule à mettre en avant : celle du milieu
Validité d'une propale : 30 jours
Enregistreur de calls : <Fathom, Granola, tl;dv, Gong, Modjo, Allo…>
CRM : <Notion, HubSpot, Pipedrive, Salesforce, Google Sheet…> + nom de la base deals
Messagerie : <Gmail ou Outlook>
Stockage : <Google Drive, SharePoint, Dropbox> + dossier parent des clients
Autres sources internes : <Slack (canaux), GitHub (dépôt et dossier), Sheets de comptage, base produit…>
Réassurance : <médias qui ont parlé de vous, avec le lien de chaque article> et/ou <clients dont on peut montrer le logo>
Ton du mail : <vouvoiement par défaut, tutoiement si le call l'était>
Signature : <aucune si la messagerie l'ajoute>
```

Les connecteurs (MCP) de chaque outil doivent être branchés à Claude. Si l'un
manque, le dire et continuer avec les autres.

---

## 1. Absorber la charte graphique, une seule fois

Le deck doit avoir l'air de sortir du même atelier que le site et les autres
supports. Si `charte.json` n'existe pas à côté de ce SKILL.md, le construire :

1. **Lire les sources, dans cet ordre** : le site web (page d'accueil et page
   tarifs), puis 2 ou 3 supports déjà envoyés (deck commercial, ancienne propale,
   one-pager en PDF), puis le dépôt GitHub du site s'il existe (fichiers de
   thème : `tailwind.config`, `globals.css`, variables CSS `--color-*`, `theme.ts`).
   Le code est plus fiable qu'une capture : prendre les valeurs exactes quand il
   existe.
2. **Extraire** :
   - couleurs avec leur rôle : fond, fond secondaire, texte, texte atténué,
     accent, accent foncé, fond sombre (couverture), filets ;
   - polices : titres, texte, chiffres (souvent une mono), avec une police de
     secours Google Fonts si la police est payante ;
   - logo : version claire et version foncée (SVG de préférence, sinon PNG
     détouré) ;
   - formes : arrondis des cartes, épaisseur des filets, ombres ou non ;
   - composants récurrents : surlignage de mot-clé, étiquettes, cartes, tableaux ;
   - ton : tutoiement ou vouvoiement, longueur des phrases, mots maison ;
   - **logos de réassurance** : les médias qui ont parlé de vous (page presse du
     site, bandeau « Ils parlent de nous ») et les clients affichés sur le site
     ou dans les decks (« Ils nous font confiance »). Les récupérer en SVG ou en
     PNG détouré, les passer dans une seule teinte (gris de la charte) pour
     qu'aucun ne crie plus fort que les autres, et noter pour chacun le lien
     de l'article ou la source.
3. **Écrire `charte.json`** (valeurs hexadécimales, noms de polices, chemins des
   logos) et une **page de test HTML** qui montre une couverture, une carte, un
   tableau et une carte de prix avec cette charte. La montrer à l'utilisateur et
   corriger jusqu'à son accord.
4. Ensuite, toute propale part de `charte.json`. On ne repose plus la question de
   la mise en page : moins on se laisse de choix, plus on va vite. Une règle
   changée une fois dans la charte vaut pour toutes les propales suivantes.

---

## 2. Retrouver le deal

1. Chercher le client dans le CRM (nom de l'entreprise, puis nom du contact, puis
   domaine de l'adresse e-mail). Homonymes ou plusieurs deals ouverts : prendre le
   plus récent et le dire.
2. Noter : l'entreprise, le ou les contacts, leur rôle, l'étape du deal, la date du
   dernier échange, la prochaine étape prévue.
3. Créer ou retrouver le dossier du client dans le stockage :
   « <Client> x <Entreprise> ». Jamais un second dossier, jamais un raccourci.

---

## 3. Réunir toute la matière (en parallèle)

Lire **tout l'historique**, pas seulement le dernier call. Pour chaque source,
garder la date : en cas de contradiction, **le plus récent écrit l'emporte**
(un mail d'hier corrige un call de la semaine dernière, qui corrige la fiche CRM).

| Source | Ce qu'on y cherche |
|---|---|
| **Enregistreur de calls** : tous les transcripts avec ce client | Le besoin dans ses mots exacts (à citer), les volumes, la zone, les segments demandés et exclus, les objections, le budget évoqué, le calendrier, qui décide, ce qu'on a promis d'envoyer |
| **Fiche CRM** du deal, du contact, de l'entreprise | Le profil client, le périmètre validé, les notes internes, la prochaine étape, l'historique des propales déjà envoyées |
| **Fil de mails** complet (envoyés et reçus, pièces jointes comprises) | Les précisions écrites après le call, les promesses (« je vous envoie un devis jeudi »), la dernière demande, l'adresse exacte du destinataire |
| **Notes internes** (Slack, commentaires CRM) | Ce que l'équipe a livré ou corrigé depuis (un comptage mis à jour, un échantillon envoyé) |
| **Bases et fichiers internes** (GitHub, Sheets de comptage, base produit) | Les vrais chiffres de ce qu'on peut livrer : volumes réels, couverture, délais. **Jamais un volume dit au téléphone s'il existe un comptage.** |
| **Site du prospect** | Ce qu'il vend, à qui, ses prix publics (utiles au ROI), son logo officiel |
| **Agenda** | La date du prochain point, pour proposer des créneaux réels dans le mail |

Puis écrire pour soi une **fiche de propale** : chaque fait, sa valeur, sa source,
sa date. C'est elle qui alimente tout le reste.

**Contrôle bloquant** avant d'aller plus loin : relire le périmètre demandé
(segments inclus, segments exclus) dans les calls et les mails, et le comparer à la
fiche CRM et à la dernière propale envoyée. Une contradiction, un segment sans
volume, ou un prix demandé hors grille : montrer le tableau à l'utilisateur et
attendre sa réponse.

---

## 4. Construire le contenu

### Le périmètre
- Décrire le besoin **dans les mots du client**, avec la date où il l'a exprimé
  (« Ce que vous nous avez demandé le 03/12 »).
- Chiffrer ce qu'on livre **en tableau**, découpé comme le client l'a demandé
  (par zone, par segment, par site, par équipe), la partie qu'il vise en premier
  en tête, une ligne de total.
- Volumes arrondis (à la centaine, à la dizaine sous 1 000). Les chiffres d'un
  échantillon réellement livré restent exacts.
- Ce qui est **inclus** à gauche, ce qui est **en option** à droite.
- Plusieurs périmètres demandés : **un seul document**, les périmètres en plus
  apparaissent comme options dans la même grille.

### Le ROI
Le ROI se calcule avec **les chiffres du client**, jamais avec des moyennes
génériques. Un ROI construit avec ses chiffres se discute beaucoup moins.

1. Chercher dans les calls et sur son site : revenu moyen par client (prendre le
   plancher, son offre d'entrée), nombre de commerciaux, volume d'activité
   actuel, clients perdus par an, taux de conversion s'il le connaît.
2. Produit vendu par le prospect : calculer en **marge** (taux de marge du secteur,
   sourcé). Service : en **chiffre d'affaires**.
3. Trois leviers maximum, chacun lisible en une phrase (exemples : temps gagné
   réalloué à la vente, meilleure conversion, marché nouveau touché). Ne jamais
   compter deux fois le même gain.
4. Hypothèses prudentes, écrites noir sur blanc.
5. Mettre le calcul dans un **tableur partagé que le client peut modifier**
   (cases à remplir en couleur, une colonne Source), rangé dans son dossier.
6. Le résultat en gros : « × 8,4 », puis « <gain> € par an pour <coût> € investis ».
7. Une donnée clé manque (revenu par client, taille d'équipe) : le dire plutôt que
   de l'inventer. Sans elle, pas de slide ROI.

### Le prix
- **Uniquement la grille de `reglages.md`.** Aucun prix hors grille sans accord
  de l'utilisateur.
- Trois formules, **celle du milieu mise en avant**, toujours, même si le client a
  parlé de démarrer petit.
- Chaque carte : ce qui est inclus, les options avec un seul prix, la mise en place,
  puis « Dû la première année ».
- Sous les cartes, le prix ramené à l'unité qui parle au client (par utilisateur et
  par mois, par ligne, par site), « à partir de ».
- Pied de slide : « Montants HT · devis indicatif · valable jusqu'au JJ/MM/AAAA ».

---

## 5. Générer le deck

Un seul fichier HTML, 1600 × 900 par slide, aux couleurs et polices de
`charte.json`, logo inliné pour qu'il voyage seul. Ordre :

1. **Couverture** (fond sombre de la charte) : logo du client dans un badge,
   titre avec un mot surligné, encart « Ce que vous nous avez demandé le JJ/MM »,
   date de validité, contact, et **un bandeau de réassurance en bas** :
   « Vu dans » suivi de 3 à 5 logos de médias (chacun lié à son article), ou
   « Ils nous font confiance » suivi de 3 à 5 logos de clients. Le prospect
   doit voir dès la première page que d'autres ont déjà fait confiance.
   Choisir les logos les plus proches de son secteur. Jamais un logo de client
   sans son accord, jamais un média qui n'a pas réellement publié. Aucun logo
   disponible : pas de bandeau, plutôt qu'un bandeau vide ou inventé.
2. **Le périmètre** : le tableau de ce qu'on livre, une carte de synthèse à côté.
3. **Inclus / en option** : deux colonnes.
4. **Le retour sur investissement** : trois cartes (un levier chacune), le
   multiple en gros, le lien vers le tableur.
5. **Les tarifs** : trois formules, celle du milieu encadrée.

Puis :
- export PDF (navigateur sans interface, Playwright ou Chrome headless, une slide
  par page) ;
- captures PNG de chaque slide et **les regarder** : rien ne déborde, aucun prix
  sur deux lignes, logo du client lisible au premier coup d'œil (un logo blanc
  passe en gris foncé), aucun tiret cadratin ;
- ranger dans le dossier client, fichiers numérotés dans l'ordre où le client doit
  les ouvrir : « 1 - <échantillon ou annexe> », « 2 - Proposition <Client>.pdf »,
  « 3 - ROI <Client> ». Une nouvelle version remplace l'ancienne au même lien.

---

## 6. Le mail d'accompagnement (300 mots maximum)

Brouillon **en réponse au dernier message du fil** existant, jamais un nouveau fil
si un fil existe. **N'envoie jamais.**

Ordre imposé, le prix ne vient jamais en premier :

1. **Une phrase d'accroche** qui renvoie au dernier échange (« Merci pour notre
   échange de mardi. »).
2. **Ce que comprend la proposition** : le périmètre en 3 ou 4 puces, dans les
   mots du client, volumes compris.
3. **Ce que vous y gagnez** : la phrase en gras commence par le ROI (« Un retour
   de 8,4 fois : 120 000 € de marge par an pour 14 000 € investis »), puis une puce
   par levier, calcul en clair. Ajouter si les faits existent : le coût rapporté à
   son équipe (« moins de 300 € par commercial et par an »), le coût face à sa
   solution actuelle, le nombre de clients qui remboursent la proposition.
4. **Le prix** : « à partir de <formule la plus basse> », la formule recommandée
   et pourquoi en une phrase.
5. **La suite** : deux ou trois créneaux datés pris dans l'agenda, et une
   ouverture si le budget coince (« si le budget est le seul point qui bloque,
   dites-moi ce qui coince »).
6. **Le dossier en dernier**, une ligne par document : s'il arrive avant, le
   prospect clique et ne lit pas le mail.

Forme : phrases simples, gras sur les chiffres clés, pas de jargon, pas de tiret
cadratin, pas de « ce n'est pas X, c'est Y », pas de signature si la messagerie
l'ajoute. Objet : « <Client> x <Entreprise> - Proposition ».

---

## 7. Mettre à jour le CRM

Sur la fiche du deal : étape « Proposition envoyée » (ou « à envoyer » tant que
l'utilisateur n'a pas cliqué), montant de la formule recommandée, lien du dossier,
date de relance à J+7. Sur la fiche du dernier meeting : une ligne « propale
préparée le JJ/MM ».

---

## 8. Compte rendu à l'utilisateur

Court, dans cet ordre :
1. Les liens : deck PDF, tableur ROI, dossier, brouillon.
2. Le prix proposé et la formule mise en avant.
3. **Les hypothèses** : tout ce qui a été déduit faute d'information, avec la
   source manquante.
4. **Ce qu'il faut valider avant d'envoyer** : contradiction entre sources, prix
   hors grille, donnée ROI estimée.

---

## Garde-fous

- **Brouillon, toujours.** Aucun mail ne part sans le clic de l'utilisateur.
- **Grille verrouillée.** Un prix absent de la grille est validé par l'utilisateur.
- **Aucun chiffre inventé.** Pas de source : le dire, ne pas le combler.
- **Le plus récent écrit l'emporte** entre deux sources qui se contredisent.
- **Un dossier par client**, un seul lien à partager, les versions se remplacent.
- **Une règle apprise s'écrit ici.** Quand l'utilisateur corrige une propale
  (« la formule du milieu toujours en avant », « jamais de prix par bloc »),
  ajouter la règle dans ce fichier, datée, pour qu'elle vaille pour toutes les
  suivantes.
