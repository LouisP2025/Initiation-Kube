## Exercice 1 : Prise en main de Helm et CloudNativePG

**Installation**
- *helm version* : Helm disponible sur le VsCode d'Onyxia
- *helm repo add cnpg https://cloudnative-pg.github.io/charts* puis *helm repo update* : ajout du dépôt CNPG
- *helm search repo cnpg* : 5 charts, dont 2 utiles au TP
    - *cnpg/cloudnative-pg* : l'opérateur, déjà installé sur le SSP Cloud
    - *cnpg/cluster* (version 0.9.0) : un cluster PostgreSQL géré par l'opérateur

**Pattern opérateur** : CNPG ajoute un type d'objet *Cluster* (CRD) ; on décrit la base voulue, l'opérateur crée et gère les Pods, volumes, Services et Secrets

**Valeurs importantes de cnpg/cluster** (*helm show values cnpg/cluster*) indiquées par Claude
- *cluster.instances* : 3 par défaut changé en 1 dans le TP (pas de haute disponibilité)
- *cluster.storage.size* : 8Gi par défaut changé 1Gi
- *cluster.initdb* : base *app* par défaut changé base *reviews*, propriétaire *admin*
- Le reste (sauvegardes, restauration, réplication, supervision) n'est pas utilisé

## Exercice 2 : Un chart pour le backend

### 2.1 Squelette
- *helm create backend-app* : génération du chart
- Suppression des templates inutiles et conservation de *deployment.yaml*, *service.yaml*, *_helpers.tpl*, *NOTES.txt*

### 2.2 Développement
- *Chart.yaml* : *version: 0.1.0* (celle du chart), *appVersion: "1.1"* (celle de l'application, utilisée comme tag par défaut)
- *values.yaml* :
    - modifié : image *hugosmn5/backend-3-tier*, port 5000, probes *tcpSocket* comme TP5 
    - ajouté : *appName: backend* (nom du composant, pour réutiliser le chart), *containerPort*, *env* (*DB: reviews*)
    - supprimé : sections *ingress*, *serviceAccount*, *httpRoute*
- *deployment.yaml* :
    - nom : *{{ include "backend-app.fullname" . }}-{{ .Values.appName }}*
    - suppression de la ligne *serviceAccountName*
    - nom du conteneur : *{{ .Values.appName }}*
    - *containerPort* lu dans *.Values.containerPort*
    - ajout d'un bloc *env*
- *service.yaml* : nom identique au Deployment ; *targetPort: http* 
- *NOTES.txt* : remplacé par un message simple (nom du Service, commande pour les logs, fourni par Claude)

### 2.3 Validation et déploiement
- *helm lint ./backend-app* donne *0 chart(s) failed*, pas d'erreur de syntaxe
- *helm template ma-release ./backend-app* : les manifests générés sont conformes

![helm template](captures/Capture_tp7(1).png)

- *helm install ma-release ./backend-app* : release installée (REVISION 1), affichage du NOTES.txt
- *kubectl get deployments,svc,pods* : Deployment et Service créés ; Pod en *CrashLoopBackOff*
- *kubectl logs* : échec de connexion à PostgreSQL, attendu

![helm install et logs](captures/Capture_tp7(2).png)

### Difficultés rencontrées
- Très fastidieux de chercher les lignes à modifier. J'ai mis longtemps à gérer la syntaxe Go. J'ai indiqué quelques erreurs, mais il y en a eu beaucoup plus !
- *helm lint* : *NOTES.txt* utilisait des sections supprimées de *values.yaml* simplifié par Claude.
- *helm lint* : *mapping values are not allowed* dans *deployment.yaml* : faute de frappe dans le template, corrigée
- Probes par défaut sur */* : remplacées par des probes TCP (vues en cours) problème rencontré dans l'exercice 3, demandé à Claude.


## Exercice 3 : Intégration de PostgreSQL via CNPG

### 3.1 Dépendance
- *Chart.yaml* : dépendance *cluster* (dépôt CNPG), alias *postgresql*
- *helm dependency update* : téléchargement de *cluster-x.tgz* dans *charts/* et création de *Chart.lock* 

### 3.3 Mise à jour du chart
- *values.yaml* :
    - section *postgresql.cluster* : *instances: 1*, *storage.size: 1Gi*, *initdb*
    - *env* transformé en dictionnaire (*env.DB*)
- *deployment.yaml* :
    - *DB_HOST* = *{{ printf "%s-postgresql-rw" .Release.Name }}* devient *ma-release-postgresql-rw*
    - *DB_USER* / *DB_PASS* lus dans le secret *ma-release-postgresql-app* via *secretKeyRef* : aucun mot de passe dans le chart

### 3.4 Déploiement
- *helm upgrade ma-release ./backend-app*
- *kubectl describe cluster ma-release-postgresql* : *Cluster in healthy state*, 1 instance, 1Gi, base *reviews*, primaire *ma-release-postgresql-1*
- Ressources créées par l'opérateur : Services *-rw*, *-ro*, *-r* ; secrets *-app*, *-superuser*, certificats TLS ; PodDisruptionBudget, ServiceAccount
- Backend en *1/1 Running* (2 redémarrages en attendant la base), logs sans erreur de connexion

![Cluster](captures/Capture_tp7(3).png)


### Difficultés rencontrées
- *helm repo* perdu au redémarrage du service VS Code (*no repositories configured*) : dépôt CNPG ré-ajouté
- *helm upgrade* en échec avec le chart *cluster* 0.0.9 : champs *null* refusés. Dépendance passée en 0.9.0
- Démarrage du backend : *CreateContainerConfigError* (secret pas encore créé) puis redémarrages, le temps que la base soit prête


## Exercice 4 – Mise à jour et rollback

### 4.1 Mise à jour
- *replicaCount: 2* dans *values.yaml*, puis *helm upgrade ma-release ./backend-app* donne révision 4
- *kubectl get pods* : 2 Pods backend, avec le même préfixe (*7765c7f7db*) : simple ajout d'une copie, pas de nouvelle version des Pods
- *helm history ma-release* : révisions 1 (install), 2 (upgrade en échec, chart CNPG 0.0.9), 3 (ajout de PostgreSQL), 4 (2 replicas, *deployed*)

![Upgrade à 2 replicas](captures/Capture_tp7(4).png)

### 4.2 Rollback
- *helm rollback ma-release 3* (et non 2 comme dans l'énoncé : la révision 2 est l'upgrade en échec)
- Le second Pod passe en *Terminating* puis disparaît : retour à 1 replica
- *helm history* : nouvelle révision 5 *Rollback to 3* ; l'historique est conservé, la révision 4 passe en *superseded*
- Le rollback modifie le cluster mais pas les fichiers : *replicaCount* remis à 1 dans *values.yaml*

![Rollback](captures/Capture_tp7(5).png)

### 4.3 Surcharge de valeurs
- *values-prod.yaml* (hors du chart) : copie de *values.yaml* avec *replicaCount: 3*
- *helm upgrade ma-release ./backend-app -f values-prod.yaml* donne révision 6
- *kubectl get pods* : 3 Pods backend ; *kubectl get cluster* : PostgreSQL toujours à 1 instance, en *healthy state*

![Surcharge avec values-prod.yaml](captures/Capture_tp7(6).png)

### Difficultés rencontrées
- Numéro de révision du rollback différent de l'énoncé, à cause de l'upgrade en échec de l'exercice 3 : vérification avec *helm history* avant le rollback
- Faute de frappe dans le nom de *values-prod.yaml* : renommé avec *mv*
- penser à nettoyer *helm uninstall ma-release* et vérifier *kubectl get all*