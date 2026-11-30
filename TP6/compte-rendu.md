# TP 6 : Amélioration de l'application 3 tiers

## Point de départ : manifests du TP 3 (backend, frontend, Ingress) et StatefulSet PostgreSQL du TP 4, copiés dans *TP6/*.

## Secret
- *secret.yaml* : Secret *db-secret* (*stringData* : *username*, *password*)
- PostgreSQL (*POSTGRES_USER*, *POSTGRES_PASSWORD*) et backend (*DB_USER*, *DB_PASS*) lisent les identifiants avec *secretKeyRef*
- Vérification du Secret : *kubectl get secret db-secret* affiche *DATA 2*, c'est-à-dire les deux informations stockées (*username* et *password*)
- Vérification de son utilisation : dans *kubectl describe pod* du backend, la variable *DB_USER* affiche *set to the key 'username' in secret 'db-secret'* au lieu d'une valeur en clair : elle est bien lue dans le Secret
- Limite : un Secret est encodé en base64, pas chiffré, et *secret.yaml* contient le mot de passe en clair

## Init container (fait avec Claude, je ne voyais pas comment adapter l'exemple du cours après plusiuers échecs)
- *wait-for-db* (image *postgres:13*) dans le backend : boucle *pg_isready -h postgres* jusqu'à ce que la base réponde
- Le backend reste en *Init:0/1* puis *PodInitializing* : il ne démarre qu'une fois la base prête, sans redémarrage (contrairement aux TP 3 et 7)
- Logs (*kubectl logs deployment/backend -c wait-for-db*) : six *no response*, puis *accepting connections*
- Aucun script SQL : l'init container prépare le démarrage mais n'alimente pas la base. J'ai fait au plus simple après plusieurs échecs avec le model du cours.
- Version complète envisagée après la correction : ConfigMap contenant un script *init.sql* et init container exécutant *psql* après *pg_isready*, avec le mot de passe lu dans le Secret ; non réalisée car je ne savais pas comment trouver la structure de la table créée par le backend au démarrage (peut être consultée avec *psql* : *\dt* puis *\d <table>*)

## Probes
- PostgreSQL : TCP sur 5432 ; backend : TCP sur 5000  ; frontend : HTTP sur */*
- Observé au démarrage du backend : Flask, limité à 0,1 CPU, a mis plus de 10 s à ouvrir son port
    - *Readiness probe failed* (x4) : sans conséquence, le Pod est simplement resté hors du trafic (*0/1*) jusqu'à ce qu'il soit prêt
    - *Liveness probe failed* (x2) : à un échec près du seuil (*failureThreshold: 3*) qui aurait provoqué un redémarrage, sans autre raison que sa lenteur
    - Amélioration possible : *initialDelaySeconds* de la liveness porté à 30 s, pour ne la lancer qu'une fois le démarrage terminé

## QoS Guaranteed
- *requests* = *limits* (CPU et mémoire) sur chaque conteneur,
- Vérification : *postgres-0*, *backend* et *frontend* en *Guaranteed*

## Headless service
- Service *postgres* avec *clusterIP: None*, associé au StatefulSet (*serviceName: postgres*)
- Le nom *postgres* pointe directement vers l'IP du Pod, et chaque Pod a un nom stable (*postgres-0.postgres*)
- Vérification : *kubectl get svc postgres* donne *CLUSTER-IP None* ; *DB_HOST: postgres* inchangé côté backend

## Test
- *kubectl apply -f .* : déploiement de tous les fichiers en une commande
- Ouverture de l'application dans le navigateur (*reviews-lpellot.lab.sspcloud.fr*)
- Ajout d'un avis via le formulaire, puis affichage de la liste avec *Read Reviews* : l'avis apparaît

![Test](captures/Capture_tp6(2).png)

![Test final](captures/Capture_tp6(1).png)