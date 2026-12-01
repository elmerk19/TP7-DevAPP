# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** …  ·  **Membres :** …  ·  **Date :** 01/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml` (à la racine du dépôt `TP7-DevAPP`). Le projet est dans le dossier `TP7`.

Dernière ligne de `python -m pytest` après la mise en place :

```
(collez ici : attendu au départ « 8 failed, 42 passed »)
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP7/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TP7/models/
            TP7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | (collez le lien) |
| durée | 59 s |
| étape en échec | `ruff check maintai tests ui` |
| étapes et job « skipped » | le job `image` est ignoré (il a `needs: test`) ; les étapes après `ruff check` ne tournent pas |
| tests en échec (journal de l'étape rouge) | pas de test en échec : 2 erreurs ruff RUF100 (`noqa` inutiles) dans `maintai/api/main.py`, lignes 5 et 15 |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions montre « Premiers pas avec GitHub Actions » et aucun run. GitHub ne lit les workflows que dans `.github/workflows` à la racine du dépôt.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Parce que le code de `main` doit toujours passer les tests. Un run rouge veut dire qu'une étape a échoué : le code est cassé, et l'image n'est pas construite.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
(collez ici)
```

Réponse de `GET /stats` après vos essais :

```
(collez ici)
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | … (tous « ok ») | 0 |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | temperature_c : … DÉRIVE | 1 |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

(lien) · (durée) · vert, 50 tests passés

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/elmerk19/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://<IP>:8501` | (la page s'ouvre : oui / non) |
| `simulate --url ... --hotter 15` | `http://<IP>:8000` | (50 relevés envoyés, sans erreur 401) |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Sur le PC de déploiement, le journal est neuf et ne contient que des relevés chauds. Au sprint 2, il contenait aussi les 50 relevés normaux : la moyenne était donc diluée et l'écart plus petit.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/elmerk19/maintai:v0.5.0` | 0.5.0 | |
| version 2 | `ghcr.io/elmerk19/maintai:v0.5.1` | 0.5.1 | |
| retour arrière | `ghcr.io/elmerk19/maintai:v0.5.0` | 0.5.0 | (mesurez : environ 7 s) |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, `compose.yaml`, un `.env` (`MAINTAI_IMAGE` et la clé), et les dossiers `models/` et `data/` de l'artefact. Il n'y a ni Python, ni le