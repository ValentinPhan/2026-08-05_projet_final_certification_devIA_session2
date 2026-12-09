# Script de démonstration live — NutriScan IA (S13)

Deux démonstrations distinctes, l'une pour E3 (service IA, focus résilience), l'autre pour E4 (application complète). Chacune tient en 5-8 minutes pour laisser du temps aux questions.

**Terminal utilisé** : toutes les commandes de ce script sont écrites pour **PowerShell** (terminal par défaut sur la machine de démo, Windows 10) et ont été vérifiées dans ce terminal. Ne pas les retaper telles quelles dans l'invite de commandes (`cmd.exe`) : la syntaxe de chaînage (`;` au lieu de `&&`) et certaines commandes (`Stop-Process`, `Get-Process`) sont spécifiques à PowerShell et n'existent pas dans `cmd.exe`. Préparer **3 onglets PowerShell** avant l'arrivée du jury (voir checklist ci-dessous) :

| Onglet | Rôle |
|---|---|
| **A** | Ollama, lancé en premier plan (`ollama serve`) — reste visible et actif toute la démo |
| **B** | Streamlit (`py -m streamlit run frontend/main.py`) — reste visible et actif toute la démo |
| **C** | Onglet de secours, inactif, prêt à taper uniquement la commande d'arrêt d'Ollama au moment voulu (§1, étape 4) |

## 0. Checklist avant la soutenance (à faire *avant* que le jury n'entre, pas en direct)

- [ ] **Dans CHAQUE nouvel onglet PowerShell (A, B et C)**, se placer d'abord dans le dossier du projet avant toute autre commande : `cd "C:\Users\valen\Documents\2026-08-05_projet_final_certification_devIA_session2"` — un PowerShell ouvert « en administrateur » démarre par défaut dans `C:\WINDOWS\system32`, et `docker compose` (ou `cd app` à l'étape Streamlit) échoue sinon (`no configuration file provided: not found`)
- [ ] **(PowerShell, n'importe quel onglet, depuis le dossier du projet)** `docker compose up -d postgres api_data api_ia app_backend` — attendre que les 4 conteneurs soient `Up`/`healthy` (`docker compose ps`)
- [ ] **(PowerShell, onglet A)** `ollama serve` (si pas déjà en service — sur Windows, Ollama tourne parfois déjà en arrière-plan via l'icône de la barre des tâches ; dans ce cas la commande renvoie une erreur de port déjà utilisé, c'est normal, passer à l'étape suivante) — laisser tourner au premier plan, ne pas fermer cet onglet. Dans un autre onglet : `ollama list` → vérifier que `llama3.2:3b` apparaît
- [ ] **Faire chauffer le modèle** : lancer une analyse de test quelconque *via l'app* (plus simple que `curl` : en PowerShell, `curl` est un alias d'`Invoke-WebRequest` et n'accepte pas la même syntaxe que le vrai `curl` — utiliser `curl.exe` explicitement si un appel direct est vraiment nécessaire) *avant* l'arrivée du jury. Ollama décharge le modèle de la mémoire après quelques minutes d'inactivité ; le premier appel après un rechargement à froid peut prendre jusqu'à une minute — un silence d'une minute devant le jury est évitable avec ce simple échauffement.
  - **Constaté en répétition** : sur le tout premier appel juste après `docker compose up` + `ollama serve` (conteneurs et modèle encore complètement froids), le délai a une fois dépassé les 90 s configurés côté API, provoquant une erreur visible dans l'app (`Le service n'a pas pu répondre : ... Read timed out (read timeout=90)`, puis `Produit introuvable ou service indisponible.`) — rien n'est cassé dans ce cas (un second essai juste après répond en ~1-2 s, modèle déjà chargé), mais **ne pas se fier à un seul essai** : relancer l'échauffement une seconde fois si le premier essai échoue, et ne considérer le modèle réellement chaud qu'après un essai réussi.
- [ ] **(PowerShell, onglet B, depuis le dossier du projet)** `cd app; py -m streamlit run frontend/main.py` (en PowerShell, utiliser `;` et non `&&` pour enchaîner deux commandes — `&&` provoque une erreur de syntaxe dans Windows PowerShell), vérifier que la page se charge sur `http://localhost:8501`
  - **Piège vérifié en répétition** : `frontend/main.py` est un chemin relatif à `app/` — il ne fonctionne QUE si le dossier courant est exactement `...\2026-08-05_projet_final_certification_devIA_session2\app`, ni le dossier du projet seul, ni `app\frontend` (les deux donnent `Error: Invalid value: File does not exist: frontend/main.py`). Taper les deux commandes en une fois (`cd app; py -m streamlit run frontend/main.py`) depuis le dossier du projet évite l'erreur.
- [ ] Avoir un compte de test déjà créé, avec un profil allergène déjà enregistré (« Lait » en intolérance par exemple) — évite de perdre du temps sur le formulaire d'inscription pendant la démo, sauf si le jury demande spécifiquement à le voir
- [ ] Réduire le zoom du navigateur/terminal pour que le texte soit lisible depuis le fond de la salle
- [ ] **(PowerShell, onglet C)** Garder cet onglet ouvert et inactif, prêt à taper la commande d'arrêt d'Ollama (voir §1, étape clé) — ne rien y taper avant le moment prévu

## 1. Démo E3 — Service IA et résilience (≈ 6 min)

**Objectif** : montrer que l'IA fonctionne réellement, ET que le système reste sûr quand elle tombe en panne — c'est le point le plus fort du projet, à mettre en valeur.

| # | Action | Ce qu'on montre / dit |
|---|---|---|
| 1 | Onglet navigateur sur l'app, page « Rechercher un produit » | *« Voici un produit réel importé depuis Open Food Facts, avec des ingrédients en allemand »* |
| 2 | Sélectionner le produit, cliquer « Analyser ce produit » | Attendre le résultat (quelques secondes, modèle déjà chaud grâce à l'échauffement du §0) : statut affiché avec icône + texte, section repliable « Détail de la détection » ouverte pour montrer IA vs mots-clés côte à côte — **c'est le seul moment de cette démo où une vraie inférence IA a lieu : en cas de lenteur inattendue, c'est ici, pas à l'étape 5 (voir filet de sécurité ci-dessous)** |
| 3 | Ouvrir le détail | *« On voit ici les deux sources de détection — c'est une architecture volontairement hybride, pas seulement l'IA »* |
| 4 | **(PowerShell, onglet C)** Basculer sur l'onglet de secours, taper `Stop-Process -Name "ollama" -Force` (commande vérifiée à l'avance — le nom de processus peut varier selon la version installée, le confirmer avant la soutenance avec `Get-Process -Name "ollama"`) | *« Je coupe maintenant volontairement le service IA pour montrer ce qui se passe en cas de panne réelle »* |
| 5 | Revenir sur l'app (navigateur, pas de terminal), relancer une analyse sur un texte contenant un allergène évident (onglet « Texte libre », ex. « lait, sucre, farine ») | Le résultat s'affiche quand même (`⚠️ Service IA temporairement indisponible`), l'allergène est détecté par le filet de mots-clés |
| 6 | Commenter (pas de terminal) | *« Avant le correctif trouvé en semaine 11, ce même scénario renvoyait une erreur 500 et aucun résultat — y compris pour l'allergène évident. C'est le bug le plus critique de tout le projet, corrigé et maintenant couvert par un test automatisé. »* |
| 7 | **(PowerShell, onglet A)** Revenir sur l'onglet où `ollama serve` avait été lancé (la commande s'est arrêtée d'elle-même à l'étape 4) et retaper `ollama serve` | *« Le service reprend normalement dès qu'Ollama est de nouveau disponible »* (pas besoin d'attendre le rechargement complet devant le jury si le temps presse — l'essentiel du message est déjà passé) |

**Filet de sécurité si l'étape 2 est plus lente que prévu** (modèle pas réellement chaud malgré l'échauffement du §0 — constaté en répétition, un échauffement peut échouer une première fois après un démarrage tout juste froid de `docker compose`/`ollama serve`) : annoncer explicitement *« l'inférence peut prendre jusqu'à une minute après un rechargement à froid, c'est documenté »* plutôt que de rester silencieux — transforme un temps mort en preuve de maîtrise du sujet. À l'inverse, **l'étape 5 doit rester rapide** : Ollama est déjà coupé à ce moment (étape 4), donc le filet de mots-clés répond sans attendre un éventuel rechargement du modèle — une lenteur à l'étape 5 signalerait un problème différent (ex. l'API n'a pas basculé en mode dégradé), à ne pas confondre avec une simple lenteur d'inférence.

## 2. Démo E4 — Parcours applicatif complet (≈ 7 min)

**Objectif** : montrer que l'application est un produit utilisable de bout en bout, pas une somme de scripts.

**Terminal** : aucun — toute cette démo se fait au navigateur, sur l'app déjà ouverte (onglet B de la checklist). Garder les onglets PowerShell A et B ouverts en arrière-plan, mais ne rien y taper.

| # | Action | Ce qu'on montre / dit |
|---|---|---|
| 1 | Page de connexion | Se connecter avec le compte de test préparé |
| 2 | Page « Mon profil » | Profil déjà rempli (persistant depuis la session précédente) — *« Ce profil est chiffré en base avec pgcrypto, jamais en clair »* |
| 3 | Cocher un nouvel allergène en direct, choisir un niveau, enregistrer | Montre l'interaction réelle (case à cocher individuelle, sélecteur de niveau qui apparaît dynamiquement) |
| 4 | Page « Rechercher une recette » | Choisir une recette, lancer l'analyse, montrer le score nutritionnel agrégé (Ciqual) sous le résultat |
| 5 | Page « Historique » | Montrer que les deux analyses réalisées pendant la démo apparaissent, avec date et statut |
| 6 | Page « Mes données (RGPD) » | Cliquer « Préparer mon export », télécharger le JSON — *« Droit à la portabilité, exécutable en un clic, pas seulement décrit dans un registre »* |
| 7 (optionnel, si le temps le permet) | Montrer l'écran de suppression de compte SANS le confirmer | Souligner la double validation (case à cocher + ressaisie de l'email) — *« Action irréversible, jamais accessible en un seul clic »* |

**Si le jury demande à voir l'inscription** : revenir à l'onglet « Créer un compte », montrer les deux cases de consentement RGPD non pré-cochées et le mot de passe robuste exigé — bon complément si le temps le permet, à ne déclencher que sur demande pour ne pas dépasser le temps imparti.

## 3. Ce qu'il ne faut jamais faire en démo

- Ne jamais promettre un temps de réponse précis pour l'IA (« ça va prendre 3 secondes ») — dire « quelques secondes à une minute selon l'état du modèle » évite toute surprise gênante.
- Ne jamais improviser un scénario non testé à l'avance : chaque étape de ce script a été exécutée réellement pendant le développement (voir les rapports E3/E4/E5) — s'en tenir au script minimise le risque d'un cas limite inattendu devant le jury.
- Si une erreur inattendue survient malgré tout : la commenter ouvertement plutôt que de paniquer (*« voilà un exemple concret de ce que le monitoring du bloc 3 est censé détecter »*) — cohérent avec la méthodologie du projet, qui documente les échecs réels plutôt que de les cacher.
