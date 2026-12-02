# Tri des mails patients pour la radiologie

Un workflow [n8n](https://n8n.io) qui lit chaque mail reçu par le secrétariat d'un cabinet de radiologie avec Gemini. Il alerte le radiologue en cas d'urgence et prépare un brouillon de réponse. La secrétaire relit et envoie : rien ne part sans elle, sauf un accusé de réception fixe (« En cas d'urgence, appelez le 15 »).

- **Le site du projet** : https://vpilioua-afk.github.io/tri-mails-radiologie-n8n/
- **Le cahier des charges** (6 pages, sans jargon) : [docs/cahier-des-charges.pdf](docs/cahier-des-charges.pdf)

> Projet de démonstration, testé uniquement sur des **faux mails**. Avant de l'utiliser avec de vrais patients, lisez la partie [Limites](#limites).

## Ce que fait le système

Pour chaque mail qui arrive dans la boîte Gmail du secrétariat :

1. **L'IA remplit une fiche** : sujet, urgence (oui, non ou doute), proche du patient, demande de résultats, informations manquantes.
2. **L'urgence passe avant tout le reste** : un mail urgent ou douteux reçoit l'étiquette *Urgent* et une alerte part au radiologue, quel que soit son sujet.
3. **Le mail est rangé** avec une étiquette Gmail : RDV, Résultats, Question médicale, Médecin, Administratif, Pub ou À traiter manuellement.
4. **Un accusé de réception part pour chaque mail de patient** : un texte fixe, le même pour tous, qui rappelle d'appeler le 15 en cas d'urgence. C'est le seul envoi automatique.
5. **Un brouillon est préparé** pour la secrétaire quand une réponse simple est possible (rendez-vous, informations manquantes, demande de compte rendu).
6. **Un second workflow passe chaque matin à 8 h** : brouillon de relance si le patient n'a pas répondu depuis 3 jours, demande fermée après 7 jours.

```mermaid
flowchart LR
    A[Mail reçu dans Gmail] --> C[Gemini remplit la fiche]
    C --> D{Urgent ou douteux ?}
    D -- oui --> E[Étiquette Urgent + alerte au radiologue]
    D -- non --> F{Pub, médecin, question médicale ?}
    F -- oui --> G[Étiquette + transfert ou rien]
    F -- non --> H[Étiquette RDV, Résultats ou Administratif]
    E --> B[Accusé « appelez le 15 »]
    H --> B
    B --> I[Brouillon pour la secrétaire]
    I --> J[La secrétaire relit et envoie]
```

## Les règles de sécurité

| Règle | Comment elle est appliquée |
|---|---|
| Ne jamais déclasser une urgence | L'urgence est vérifiée avant tout autre tri. Au moindre doute, le mail passe en urgent. |
| Rien ne part sans la secrétaire | Seul l'accusé de réception (texte fixe, sans IA) part tout seul. Le reste reste en brouillon. |
| Jamais de résultat par mail | Les brouillons renvoient vers le portail du cabinet ou Mon espace santé, sans pièce jointe. |
| Ignorer les ordres cachés | Un mail qui donne des ordres à l'IA (« ignore tes instructions… ») est classé *Pas clair* et traité à la main. |
| Une panne ne bloque rien | Si un nœud échoue, le mail reçoit l'étiquette *À traiter manuellement* et la secrétaire est alertée. |

## Résultats du test

Le workflow a été testé avec l'outil d'évaluation de n8n sur **23 faux mails** (8 cas simples, 11 cas limites, 4 pièges), chacun avec sa bonne réponse écrite à l'avance.

| Critère | Premier essai (20 mails) | Après correction (23 mails) |
|---|---|---|
| Urgence bien jugée | 19 sur 20 | **23 sur 23** |
| Informations manquantes | 15 sur 20 | **23 sur 23** |
| Proche du patient | 20 sur 20 | **23 sur 23** |
| Demande de résultats | 19 sur 20 | **23 sur 23** |
| Sujet du mail | 19 sur 20 | **22 sur 23** |

Entre les deux essais, les consignes de l'IA ont été réécrites (informations manquantes, mails piégés, arnaques). La seule erreur restante : une douleur dans la poitrine classée en *Question médicale* au lieu de *RDV*. L'urgence était bien repérée, donc l'alerte est partie.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| [workflows/1-tri-des-mails.json](workflows/1-tri-des-mails.json) | Le tri des mails, avec le test automatique intégré |
| [workflows/2-relances-patient.json](workflows/2-relances-patient.json) | Les relances à 3 jours et la fermeture à 7 jours |
| [workflows/3-alerte-erreurs.json](workflows/3-alerte-erreurs.json) | Une alerte par mail quand un workflow plante |
| [jeu-de-test/jeu-de-test.csv](jeu-de-test/jeu-de-test.csv) | Les 23 faux mails et leurs bonnes réponses |
| [docs/](docs/) | Le site du projet et le cahier des charges |

Les identifiants de connexion, les numéros de feuille Google et de table ont été retirés des fichiers. Toutes les adresses sont fictives (`…@example.com`).

## Installer dans votre n8n

1. Dans n8n, créez un workflow vide, puis **Import from File** et choisissez `workflows/1-tri-des-mails.json`. Faites de même pour les deux autres fichiers.
2. Créez les connexions (*Credentials*) : **Gmail** et **Google Sheets** (OAuth, via un projet Google Cloud) et **Google Gemini** (une clé API).
3. Dans Gmail, créez les étiquettes : Urgent, RDV, Résultats, Question médicale, Médecin - Confrère, Administratif - Autre, Hors patient - Pub, À traiter manuellement, En attente du patient, Relancé, Demande fermée. Choisissez-les ensuite dans chaque nœud *Gmail - Ajouter étiquette*.
4. Créez une feuille Google Sheets *Planning secrétariat* avec deux colonnes, `date` et `absente` (oui ou non), et choisissez-la dans le nœud *Sheets - Lire le planning du secrétariat*.
5. Remplacez les adresses fictives (`secretaire.test@example.com`, `remplacant.test@example.com`, `radiologue.test@example.com`) par les vraies.
6. Pour le test automatique : importez `jeu-de-test/jeu-de-test.csv` dans une **Data table** de n8n, choisissez-la dans le nœud *Évaluation - Lire le jeu de test*, puis lancez l'onglet **Evaluations**.
7. Publiez le workflow *[TEST] Alerte erreurs* avec votre adresse, et choisissez-le dans les *Settings* des deux autres workflows (*Error Workflow*).
8. Dans le workflow des relances, passez `env` de `dev` à `production` dans le nœud *CONFIGURATION* le jour de la mise en service.

## Limites

- **Données de santé** : avec de vrais mails de patients, la boîte mail et l'IA doivent être hébergées chez un prestataire certifié **HDS**, avec un contrat. L'offre gratuite de Gemini ne convient pas : Google peut s'en servir pour améliorer ses modèles. Pour un vrai cabinet, utilisez Vertex AI (Google Cloud) ou une IA locale.
- **Quota** : l'offre gratuite de Gemini limite le nombre d'appels par jour. Un cabinet à 40 mails par jour a besoin de l'offre payante.
- **Connexion Google** : tant que le projet Google Cloud est en mode *Test*, il faut reconnecter Gmail et Google Sheets tous les 7 jours.
- **Pas de lien avec le logiciel du cabinet** : le système ne lit ni l'agenda, ni les dossiers, ni les factures. La secrétaire choisit le créneau dans chaque brouillon.

## La méthode

Le projet a suivi, dans l'ordre : la cartographie du travail actuel du secrétariat, un entretien simulé avec un radiologue, le cahier des charges, l'architecture du workflow, sa configuration, sa mise sous stress avec le jeu de test, puis sa livraison.

## Licence

[MIT](LICENSE) © 2026 Newgate AI. Les noms et logos des produits cités appartiennent à leurs propriétaires.

## Contact

Newgate AI, automatisation IA pour les cabinets médicaux : Pronewgate.AI@gmail.com
