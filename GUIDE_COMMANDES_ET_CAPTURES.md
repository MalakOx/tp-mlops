# TP MLOps — Guide des commandes et des captures

Terminal : PowerShell dans VS Code (dossier `tp-mlops`). Docker Desktop doit être lancé pour la partie 3.

## 0. Mise en place
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
git init
git branch -M main
dvc init
git add . ; git commit -m "Projet TP MLOps"
```
Si PowerShell bloque l'activation : `Set-ExecutionPolicy -Scope Process Bypass`.

## Partie 1 — DVC et qualité des données
```powershell
python src/preparer.py                                   # 178 lignes, 14 colonnes
python src/valider.py data/vins.csv                      # aucune sortie, code 0
python -c "import pandas as pd; df = pd.read_csv('data/vins.csv'); df.loc[:30, 'alcohol'] = None; df.to_csv('data/corrompu.csv', index=False)"
python src/valider.py data/corrompu.csv                  # ERREUR QUALITÉ : alcohol : 17 %
echo $LASTEXITCODE                                       # 1
dvc remote add -d stockage ../dvc-stockage
dvc repro                                                # 1re exécution complète (après la partie 2 si entrainer.py échoue avant)
dvc repro                                                # 2e fois : "didn't change, skipping"
git add dvc.yaml dvc.lock params.yaml .dvc data/.gitignore modeles/.gitignore metriques.json
git commit -m "Pipeline DVC"
dvc push
```
Q3 : modifier `max_depth` dans `params.yaml`, relancer `dvc repro` : seule l'étape `entrainer` se relance.
📸 **Capture 1** : `dvc repro` (étapes exécutées puis « skipping »).
📸 **Capture 2** : échec de `valider.py` sur `corrompu.csv` (+ code de sortie 1).

## Partie 2 — MLflow
Terminal 1 (le laisser ouvert) :
```powershell
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000
```
Terminal 2 :
```powershell
python src/entrainer.py          # ou dvc repro
python src/enregistrer.py        # registre + alias champion
```
Ouvrir http://localhost:5000 → expérience « vins-classification » → cocher les 9 runs → Compare → trier par `cv_mean`.
📸 **Capture 3** : tableau des 9 runs (acc_train, acc_test, cv_mean visibles).
📸 **Capture 4** : onglet Models → `classifieur-vins` v1 avec l'alias `champion`.
✍️ Choix de la meilleure configuration : à justifier avec VOS valeurs (cv_mean, écart train/test, simplicité).

## Partie 3 — API et Docker
```powershell
$env:MODEL_PATH="modeles/modele_final.pkl"
pytest tests/ -v                                         # 4 passed
uvicorn api.main:app --reload --port 8000                # test local, puis Ctrl+C
docker build -f api/Dockerfile -t api-modele-ml:1.0 .
docker run -d --name api-vins -p 8000:8000 api-modele-ml:1.0
curl.exe -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d "{\"features\": [13.2, 1.78, 2.14, 11.2, 100, 2.65, 2.76, 0.26, 1.28, 4.38, 1.05, 3.4, 1050]}"
docker images api-modele-ml                              # taille de l'image (Q1)
```
Supervision (terminal dédié) :
```powershell
python src/superviser.py         # OK toutes les 10 s
docker stop api-vins             # -> ALERTE
docker start api-vins            # -> RÉTABLI
```
📸 **Capture 5** : `pytest` (4 passed).
📸 **Capture 6** : build + run + réponse de /predict (ou Swagger http://localhost:8000/docs → POST /predict → Try it out).
📸 **Capture 7** : sortie de `superviser.py` avec ALERTE puis RÉTABLI.

## Partie 4 — Dérive
```powershell
python src/simuler_production.py
python src/surveiller.py data/production_normale.csv     # "Aucune dérive significative", code 0
python src/surveiller.py data/production_derive.csv      # ALERTE alcohol, color_intensity, code 2
echo $LASTEXITCODE
```
📸 **Capture 8** : les deux rapports (lot normal et lot avec dérive).

## Partie 5 — CI/CD/CT
```powershell
git remote add origin https://github.com/<compte>/tp-mlops.git
git add . ; git commit -m "Pipeline CI/CD/CT" ; git push -u origin main
```
Onglet Actions → workflow « CI-CD-CT modele vins » (vert). Si `livrer` échoue sur ghcr.io : Settings → Actions → General → Workflow permissions → Read and write.
Provoquer un refus de la porte de qualité : dans `params.yaml` mettre `max_depth: [1]`, puis
```powershell
git commit -am "Test porte de qualité" ; git push
```
Remettre `max_depth: [3, 6, 10]` ensuite et repousser.
📸 **Capture 9** : exécution verte (2 jobs).
📸 **Capture 10** : exécution rouge, étape « Porte de qualité » avec le message REFUS.
