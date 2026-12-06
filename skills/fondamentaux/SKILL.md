---
name: fondamentaux
description: "Use to put the basic functions (admin, users, rights, logs, backup, import/export…) and core NFRs in the cahier des charges. Triggers: \"vérifie les fondamentaux\", after `redaction`."
---

# Fondamentaux

**Plan d'avancement.** `avancement.py` = `<hosa> avancement <root>/.hosa/kb`. Before anything: `avancement.py start fondamentaux`; refused → name the missing stage to the user and stop; refused as already done → a re-run only on the user's request: the same `start` with `--rouvre "<their request>"`. Stopped on a user question: `block fondamentaux --detail "<question>"`. Once the stage's output is written and committed: `done fondamentaux`. Never skip these calls: without them a cut session can't resume (« reprends »), and `budget.js` can't apply the stage's `dispatch` rules (each agent's model, the agents at once) — they hold only while the stage is `en cours`.

**Tâches.** After `start`: `avancement.py task add fondamentaux couverture --agent hosa-product-owner` and `task add fondamentaux ecriture --agent hosa-product-owner`. `couverture` is done once `## Choix validés` is written (Step 3): `task done fondamentaux couverture --sortie kb/cdc/fondamentaux.md`; `ecriture` → `--sortie` the exigences it wrote and `kb/cdc/fondamentaux.md`. Stopped on an Open Question → `task block fondamentaux <id> --detail "<la question>"`, and `task add` the same id again once answered.

Personas describe what they need to *do*; they never ask for the plumbing that makes an application usable, operable and safe — an admin panel, user management, error logs, a change history, backups, exports. Making sure those are in the cahier des charges is the Product Owner's job, not the personas'. This stage checks `kb/cdc/` against a standard checklist and writes every missing basic as an `Exigence` — included by default, never silently dropped.

## Flow

```
Dispatch hosa-product-owner (Responsabilité 8) : checklist ×
kb/cdc/ → Couvert / Manquant, avec une recommandation et un
exemple concret pour ce projet par item manquant
        ↓
Présente TOUS les manquants d'un coup, inclus par défaut —
l'utilisateur ne raye que ce dont le projet n'a pas besoin
        ↓
Questions ciblées sur ce qui manque pour rédiger les items
retenus (chiffres NFR compris — "pas encore" est valide)
        ↓
Redispatch hosa-product-owner : écrit une Exigence (draft)
par item retenu + kb/cdc/fondamentaux.md (le bilan, item
par item)
        ↓
Log kb/cdc/log.md → enchaîne sur `ia` (`cadrage-ia`)
```

## Trigger

Manual: `/fondamentaux`. Auto: immediately after `redaction` in the pipeline — a `relecture` or `contestation` loop through `redaction` doesn't rerun it: `contestation` Step 0 checks it is still current —, or "vérifie les fondamentaux du cahier des charges", "le cahier des charges couvre-t-il les basiques (admin, utilisateurs, logs, sauvegarde, import/export...)", "assure-toi qu'on n'a pas oublié l'administration/la sauvegarde/les exports". `contestation` also invokes it itself if `kb/cdc/fondamentaux.md` is missing.

---

## Step 1: The Checklist

The standard list `hosa-product-owner` checks against — pass it as is. Don't drop an item without the user striking it out; an item this list doesn't name can be added by the PO when the project's domain clearly calls for it (it says why).

**Fonctionnel — administration et exploitation**
- **Front office et back office** : deux espaces distincts — celui des utilisateurs finaux et celui de l'équipe qui exploite l'application — avec leurs accès, leurs rôles et leur point d'entrée
- **Gestion back-office de chaque donnée du front** : pour tout ce que le front office affiche ou collecte, qui le crée, le valide/modère, le corrige, le supprime et le suit, depuis le back office
- **Interface d'administration** : back-office pour gérer contenus, données de référence, paramètres
- **Tableaux de bord et indicateurs** : pour chaque rôle qui pilote (responsable, gestionnaire, administrateur), la question qu'il se pose chaque jour ou chaque semaine et les indicateurs qui y répondent — calcul, source, période, cible ou seuil, action quand il dérive ; les indicateurs de `## Objectifs mesurables` de la fiche projet y figurent pour le commanditaire
- **Socle comptes** : invitation ou inscription, connexion avec limitation des tentatives et double authentification, session et déconnexion, mot de passe et mot de passe oublié, changement d'email, administration des comptes, rôles et droits, suppression, journal de sécurité — exigences standard déjà rédigées dans `${CLAUDE_PLUGIN_ROOT}/skills/fondamentaux/socle-comptes.md`, jamais réécrites projet par projet (voir Step 1b)
- **Paramétrage / configuration** : réglages modifiables sans redéploiement
- **Quotas et limites d'usage** : ce qu'un utilisateur ou un compte peut créer, envoyer ou stocker au plus, et ce qu'il voit à la limite
- **Notifications** : email/in-app sur les événements clés, préférences de notification

**Fonctionnel — données**
- **Reprise des données existantes** : ce qui vient de l'outil actuel au démarrage, volume, nettoyage, qui valide la reprise, ce qui se passe pour les données rejetées
- **Import de données** : formats, contrôle et rapport d'erreurs d'import
- **Fichiers et pièces jointes** : types et taille acceptés, stockage, analyse antivirus, qui les voit, quand ils sont supprimés
- **Export de données** : formats, périmètre, qui peut exporter
- **Sauvegarde et restauration** : fréquence, rétention, procédure de restauration testée
- **Archivage et purge** : ce qui est archivé/supprimé, quand, par qui
- **Recherche, filtres, tri et pagination** des listes

**Fonctionnel — traçabilité**
- **Journal d'audit** : qui a fait quelle action sensible, quand (connexions, droits, suppressions, exports)
- **Historique des modifications** : pour chaque donnée métier modifiable, qui l'a changée, quand, valeur avant/après, consultable
- **Journal des erreurs** : erreurs applicatives tracées avec contexte, consultables par un administrateur
- **Supervision et alertes** : état de santé de l'application, alerte en cas de panne ou d'erreurs répétées

**Fonctionnel — utilisateur final**
- **Messages d'erreur compréhensibles** : l'utilisateur sait ce qui s'est passé et quoi faire
- **Aide et documentation utilisateur** : aide en ligne, guide, contact support
- **Langues et fuseaux horaires** : langues de l'interface, format des dates, des nombres et des montants, fuseau de référence des dates affichées et des échéances

**Non fonctionnel (NFR)** — contraintes chiffrées, `tags: [nfr]` (le juridique et la sécurité ont leur propre étape juste après : `juridique`, puis `securite`. La protection des données personnelles — base légale, durée de conservation, droits d'accès et d'effacement — est décidée par `juridique` seul : jamais une exigence ici, pour ne pas avoir deux exigences sur le même sujet) :
- **Performance** : temps de réponse cible, volumétrie attendue
- **Disponibilité** : SLA visé, tolérance à l'indisponibilité, objectifs de reprise (RPO/RTO)
- **Accessibilité** : niveau visé (RGAA/WCAG), publics concernés
- **Compatibilité** : navigateurs, appareils, OS à supporter

## Step 1b: Socle comptes

Accounts are the same in every application, so they are not drafted here: `socle-comptes.md` holds the exigences, their security controls, their abuse cases and their ticket split. This stage only fills in what the project decides — 3 variants and a block of parameters with defaults — plus the project's matrice des rôles. Struck out only for an application with no accounts at all (a public site with no login), with that reason.

## Step 2: Coverage Check (PO)

Dispatch `hosa-product-owner` **with `model: opus`** — judging what the cahier des charges is missing is the PO's hardest call (Responsibility 8, `agents/product-owner.md`) with the checklist above, every `Exigence` in `kb/cdc/`, `kb/personnas/`, `kb/project/identity.md`, and the existing `kb/cdc/fondamentaux.md` if one exists (items already confirmed out of scope there aren't re-asked). It returns, per item: **Couvert** (citing the exigence that actually covers it — judged on content, not keywords) or **Manquant**, with a one-line example of what it means for *this* project, and its recommendation. For **Socle comptes**, it also returns the project exigences that already cover one of its processes (they get merged, not duplicated), the variants it recommends from the identity and personas, and the project's roles.

## Step 3: Confirm Once, Included by Default

Show the user every **Manquant** item at once, as one list: "Voici les fonctions de base absentes du cahier des charges. Je les ajoute toutes, sauf celles que tu rayes :" — each with the PO's project-specific example. One answer, not one question per item. An item struck out needs a one-line reason ("pas de données externes", "application mono-utilisateur"…), recorded as is. Silence on an item means it stays in.

With the same list, show the `espace` the PO proposes for any functional exigence that doesn't have one yet — confirmed together, corrected if wrong. Reopened by `back interface fondamentaux`: each `stable` exigence given its `espace` goes back to `status: draft` without `verified` — `done fondamentaux` refuses until each exigence the loop named (`[exigences : …]` in `## Boucles`) has its `espace` and is unsigned; `relecture` then `contestation` run again on them, and `done contestation` refuses until the user signs them again.

Then ask, grouped, only what's needed to write the items kept: the actor or rule the PO couldn't derive, the concrete target for each NFR (number, level, threshold — "pas encore de chiffre" is a valid answer, never invented) and how it is measured, the indicators of each dashboard kept as one proposed table per role (`| Indicateur | Calcul | Source | Période | Cible ou seuil | Action |`, the PO's proposal filled in from the processes and the objectives — the user confirms, strikes or corrects each line; a target not decided yet is « pas encore de cible », never invented), and the priority and lot of each kept item as one proposed table (`redaction`, frontmatter: a basic function is usually `indispensable`, in the lot of the first process that needs it).

For the socle comptes, in the same round: the 3 variants (`socle-comptes.md` § Variantes, the PO's recommendation as option a) and the whole parameter table with its defaults filled in — "je garde les valeurs par défaut" is one answer — then the matrice des rôles (roles × espace × what each sees and does), drafted by the PO from the personas for the user to correct. MFA, session lengths and the attempt limits are settled here: `securite` doesn't ask them again.

In the same round, ask the context `juridique` and `securite` will need, so the user is questioned once for the three stages: country or countries of use, B2B or B2C, sector, planned release date, AI vendor if any, data sensitivity and the risks the user is ready to accept. Record the answers in `kb/cdc/fondamentaux.md` under `## Contexte`.

Once the user has answered, before Step 4, write `kb/cdc/fondamentaux.md` (`type: Revue Fondamentaux`) with `## Contexte` and `## Choix validés`: the PO's bilan item by item (covered by which exigence, kept, struck out with its reason), each answer of this round (actors, NFR targets and measures, priorities and lots, the socle's variants, parameters and matrice des rôles). Then `avancement.py progress fondamentaux --detail "choix validés" --reprise "Step 4 : écriture depuis kb/cdc/fondamentaux.md ## Choix validés"`. A cut session resumes at Step 4 without asking again — this round is the longest of the cahier des charges.

## Step 4: Write (PO)

Redispatch `hosa-product-owner` with the `## Choix validés` of `kb/cdc/fondamentaux.md`; it moves them into the file's own sections (`## Socle comptes`, `## Bilan`) and removes `## Choix validés`. It writes:
- one `Exigence` per kept item, `status: draft`, in `redaction`'s structure — `tags: [fondamentaux]`, `espace`, `domaine`, `priorite` and `lot` set (most basics are `back-office`; login, account recovery, notifications or user help are usually `front-office` too; a backup or a purge with no screen is `hors-application`), `objectifs: [obligation]` when the item serves no business objective, `tags: [fondamentaux, nfr]` and the non-functional template (`## Exigence`, `## Mesure`…) for an NFR — linking a matching persona if one exists (e.g. an "Administrateur" for admin items), otherwise `Aucun — exigence transverse.` under `## Besoin(s) persona répondu(s)` — expected for most of this list, not a gap;
- for the socle comptes, every exigence the variants keep, copied from `socle-comptes.md` as its Rules of use say: text unchanged, parameters replaced by the chosen values, roles renamed, matrice des rôles filled in, `tags: [socle-comptes]`; a project exigence on the same process is merged, not duplicated;
- `kb/cdc/fondamentaux.md`, the record `contestation` checks for (`done fondamentaux` refuses it without its `## Bilan`):

```markdown
---
type: Revue Fondamentaux
title: Fonctions de base du logiciel
description: "Couverture du cahier des charges sur la checklist des fondamentaux"
tags: [fondamentaux]
generated: { by: hosa-product-owner/1.0, at: <ISO8601> }
---
## Contexte
- <pays / B2B-B2C / secteur / date de mise en production / fournisseur d'IA / sensibilité des données / risques acceptés> : <réponse>
## Socle comptes
- Version : socle-comptes/1.0
- Variantes : V1 <mot-de-passe / sso / lien-magique> · V2 <invitation / auto-inscription> · V3 <mono / multi-organisation>
- <paramètre> : <valeur> (défaut | choisi par l'utilisateur)
## Bilan
- <item> — Couvert : [exigence](<slug>.md)
- <item> — Ajouté : [exigence](<slug>.md)
- <item> — Partiel : [exigence](<slug>.md) — manque : <ce qui manque> — Qn
- <item> — Hors périmètre (confirmé par l'utilisateur) : <raison>
- <item> — Existant : `src/comptes/` — [exigence](<slug>.md)
- <item> — Supprimé — raison : <un `Dn` décidé `corriger`, ou le lien d'une exigence>
```

**Adopted code** (`kb/existant/inventaire.md`). Each line of `## Fondamentaux constatés` is a basic function the code already has. It is `Existant`, never `Manquant`: its exigence describes what the code does, and `backlog` tickets what it lacks. A drop needs a reason the user decided. `done fondamentaux` refuses an entry left out, one without its exigence, a drop for no decided reason (`existant_check fondamentaux`).

`Partiel`: an exigence covers part of the item (the attached files, with no size limit). `manque :` says what is missing; `Qn` is the open question of `kb/cdc/decisions.md` that decides it. Once answered, the line becomes `Couvert`, `Ajouté` or `Hors périmètre`. `done fondamentaux` refuses a `Partiel` without its `manque :` or with a question no longer open.

On a re-run, update this file in place — it always reflects the latest pass.

## Step 5: Log

`hosa-product-owner` appends every file written to `kb/cdc/log.md` — OKF §9.

## Commits

None here: the skill ends with the `hosa-git` checkpoint (`using-hosa`, Git checkpoints), then `done fondamentaux`.

## Output

```
## Fondamentaux
- [Item] — [Couvert : <exigence> / Ajouté : <exigence> / Hors périmètre : <raison>]

## Exigences écrites
- `kb/cdc/<slug>.md` — <titre> (status: draft)
- [If none: "Aucune — tout était déjà couvert ou hors périmètre"]

## Suite
Suite : `ia` (étape `cadrage-ia`), lancé sans attendre.
```
