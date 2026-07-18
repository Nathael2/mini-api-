# TP — Conteneuriser une mini API Flask

## Objectif

Écrire un `Dockerfile` pour une petite API Flask et exécuter le cycle complet
**build → run → test → debug → nettoyage**.

## Structure du projet

```
mini-api/
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```


---

## Étape 1 — Build de l'image

**Commande :**
```bash
docker build -t mini-api:1.0 .
```

**Résultat obtenu :**
```
[+] Building 11.5s (11/11) FINISHED
 => [1/5] FROM docker.io/library/python:3.12-slim
 => [2/5] WORKDIR /app
 => [3/5] COPY requirements.txt .
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt      4.4s
 => [5/5] COPY . .
 => exporting to image
 => => naming to docker.io/library/mini-api:1.0
```

**Observations :**
- Build réussi du premier coup, 11 étapes / 11 terminées en 11.5s.
- Téléchargement de l'image de base `python:3.12-slim` : ~3s (première fois,
  pas encore en cache local).
- Étape la plus longue : `RUN pip install` (4.4s), logique puisque c'est la
  seule étape qui télécharge et installe réellement un package.
- Image finale taguée `mini-api:1.0`.

---

## Étape 2 — Lancement du conteneur

**Commande :**
```bash
docker run -d -p 5000:5000 --name api mini-api:1.0
```

**Résultat obtenu :**
```
fc2efe3ca9752095403afd2bf8aecfb749b3725ef70a9ff95f0fd14d54ab81f9
```

**Observations :**
- Le conteneur démarre en arrière-plan (`-d`) et renvoie son ID complet.
- Aucune erreur au lancement.

---

## Étape 3 — Vérification du statut

**Commande :**
```bash
docker ps
```

**Résultat obtenu :**
```
CONTAINER ID   IMAGE          COMMAND           CREATED          STATUS          PORTS                                         NAMES
fc2efe3ca975   mini-api:1.0   "python app.py"   40 seconds ago   Up 40 seconds   0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp   api
```

**Observations :**
- Statut `Up 40 seconds` → le conteneur tourne correctement.
- Le port 5000 

---

## Étape 4 — Test de l'API

**Commande :**
```bash
curl http://localhost:5000/health
```

**Résultat obtenu :**
```json
{"hostname":"fc2efe3ca975","status":"ok"}
```

**Observations :**
- L'API répond correctement en JSON.
- Le `hostname` renvoyé correspond exactement à l'ID court du conteneur
  (`os.uname().nodename` retourne le hostname du conteneur, pas celui de la
  machine hôte).

---

## Étape 5 — Consultation des logs

**Commande :**
```bash
docker logs api
```

**Résultat obtenu :**
```
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://172.17.0.2:5000
Press CTRL+C to quit
172.17.0.1 - - [18/Jul/2026 14:41:34] "GET /health HTTP/1.1" 200 -
```

**Observations :**
- Le serveur Flask a démarré correctement (mode debug off, écoute sur
  `0.0.0.0:5000`).
- Le `WARNING` sur le serveur de développement est normal en environnement
  de test — à ne jamais utiliser tel quel en production (préférer un WSGI
  comme Gunicorn).
- La requête `curl` apparaît avec le code `200`, et provient de l'IP
  `172.17.0.1` : c'est l'adresse de la passerelle du réseau bridge Docker
  (la machine hôte vue depuis l'intérieur du conteneur), pas `127.0.0.1`.

---

## Étape 6 — Entrer dans le conteneur

**Commande :**
```bash
docker exec -it api bash
ls /app
```

**Résultat obtenu :**
```
root@fc2efe3ca975:/app# ls /app
Dockerfile  app.py  requirements.txt
```

**Observations :**
- Les trois fichiers du projet sont bien présents dans `/app`.
- Le `Dockerfile` lui-même est aussi copié à l'intérieur de l'image, car
  aucun `.dockerignore` ne l'exclut du contexte de build (sans impact sur le
  fonctionnement de l'API, mais à garder en tête pour alléger l'image si
  besoin).
- Le prompt `root@fc2efe3ca975` confirme que le hostname du conteneur = son
  ID court, cohérent avec la réponse de `/health`.

---

## Étape 7 — Modification et rebuild

**Modification apportée dans `app.py` :**
```python
# avant
return jsonify(status="ok", hostname=os.uname().nodename)

# après
return jsonify(status="ok", version="1.1", hostname=os.uname().nodename)
```

**Commande :**
```bash
docker build -t mini-api:1.0 .
```

**Résultat obtenu (cache Docker) :**
```
=> CACHED [2/5] WORKDIR /app
=> CACHED [3/5] COPY requirements.txt .
=> CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
=> [5/5] COPY . .                                              <- rejoué (non caché)
```
---

## Étape 8 — Nettoyage

**Commandes :**
```bash
docker stop api && docker rm api
docker rmi mini-api:1.0
```

**Résultat obtenu :**
```
api
api
Untagged: mini-api:1.0
Deleted: sha256:dc7c7f5ac3b12ece14347262ea20977e01e171fef89ce3321e94f6bda2ac4098
```

**Vérification finale :**
```bash
docker ps -a
docker images
```
```
CONTAINER ID   IMAGE        COMMAND                  CREATED      STATUS                        PORTS     NAMES
50fc5d33816e   neo4j:2026   "tini -g -- /startup…"   3 days ago   Exited (137) 38 minutes ago             election
```
```
IMAGE          ID             DISK USAGE   CONTENT SIZE
mongo:latest   7abfba0d07c9        1.3GB          341MB
neo4j:2026     efa8c2a9f570       1.07GB          396MB
neo4j:latest   e1f6d09837eb       1.03GB          376MB
```



