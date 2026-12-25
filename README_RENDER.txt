CHAKROUN VIEW - DEPLOIEMENT RENDER

Fichiers:
- app.py: application Flask adaptée à Render
- requirements.txt: dépendances Python et serveur Gunicorn
- render.yaml: configuration Blueprint Render

IMPORTANT - SECURITE:
L'application exige APP_USERNAME et APP_PASSWORD sur Render.
Ajoute ces deux variables dans Render > Environment avant d'utiliser l'URL publique.
Choisis un mot de passe unique et ne le partage pas dans un dépôt Git public.

Déploiement:
1. Décompresse ce dossier.
2. Envoie son contenu dans un dépôt GitHub privé.
3. Dans Render, crée un Web Service depuis ce dépôt.
4. Runtime: Python
5. Build Command: pip install -r requirements.txt
6. Start Command: gunicorn app:app --workers 1 --threads 8 --timeout 120
7. Health Check Path: /healthz
8. Region: Frankfurt
9. Plan: Free (si disponible)
10. Ajoute APP_USERNAME et APP_PASSWORD dans Environment, puis déploie.

LIMITES:
- Le connecteur MetaTrader5 natif ne fonctionne pas sur Render Linux; les fonctions MT5 ne seront pas disponibles.
- Les services gratuits peuvent s'endormir après inactivité et redémarrer à la demande.
- Les données d'état stockées localement peuvent être perdues lors d'un redéploiement/redémarrage si aucun disque persistant n'est configuré.
- Ce terminal est un outil d'affichage; vérifie chaque flux de données et n'expose jamais de clés API dans un dépôt public.
