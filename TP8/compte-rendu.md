# TP 8 : Autoscaling avec le HPA

## Application ciblée : l'API Python (*python-api*) des TP3 et 5.
- *TP8/deployment.yaml* : copie du Deployment du TP 5
- Ajout d'un bloc *strategy* explicite (*RollingUpdate*, *maxUnavailable: 1*, *maxSurge: 1*)
- Ajout d'un bloc *resources* :
    - *requests* : *cpu: 100m*, *memory: 128Mi* (ressources garanties, utilisées par le scheduler et par le HPA)
    - *limits* : *cpu: 500m*, *memory: 256Mi* (maximum autorisé)
- *kubectl apply* donne RollingUpdate (nouveau préfixe de Pods *6c65c85b9d*)
- Vérification : *kubectl describe pod* affiche Requests et Limits ; classe QoS *Burstable* (requests < limits)

## Étape 1 : metrics-server
- *kubectl top pods* : consommation CPU et mémoire de chaque Pod, quelques millicores au repos
- *kubectl top nodes* refusé (*Forbidden*) : les nœuds sont des ressources du cluster entier, je n'ai pas les droits

## Étape 2 : HPA
- *TP8/hpa.yaml* : *autoscaling/v2*, cible *Deployment/python-api*, *minReplicas: 3*, *maxReplicas: 10*, métrique CPU *Utilization* à 70 %
- *kubectl get hpa* donne *cpu: 3%/70%* au repos 

![Requests et limits](captures/Capture_tp8(1).png)

## Étape 3 : Génération de charge
- Pod *busybox* *load-generator* : boucle infinie de *wget* sur *http://python-api/hello*

## Étape 4 : Scale-up
- *kubectl get hpa --watch* :
    - 158 % / 70 % donne un passage de 3 à 6 replicas
    - 108 % / 70 % donne un passage à 7 replicas
    - puis stabilisation entre 68 % et 76 % avec 7 replicas
- *kubectl get pods --watch* : 3 Pods d'origine, une vague de 3 Pods, puis un 7e ; même préfixe, ce sont copies supplémentaires, pas une nouvelle version
- Calcul (formule du cours) : ceil(3 × 158 / 70) = ceil(6,8) = 7 replicas
- Pas d'ajustement entre 68 % et 76 % : tolérance de 10 % autour de la cible, pour éviter des changements à chaque petite variation (demandé à Claude)

![Scale-up HPA](captures/Capture_tp8(3).png)

## Étape 5 – Scale-down
- Suppression du générateur : *kubectl delete pod load-generator*
- CPU retombé à 3% en environ une minute
- Replicas maintenues à 7 pendant environ 5 minutes (fenêtre de stabilisation), puis retour à 3 (*minReplicas*) après 16 min
- Intérêt de l'attente : éviter de supprimer des Pods si la charge revient aussitôt ? 

![Scale-down](captures/Capture_tp8(4).png)

## Remarque
- Sans *requests.cpu*, le HPA ne peut pas calculer de pourcentage et affiche *<unknown>* (explication du prof)

## Difficultés rencontrées
- Bloc *strategy* absent du Deployment du TP 5 : ajouté puisque c'était demandé dans l'énoncé.
- Commande de charge de l'énoncé lancée avec *<nom-service>* non remplacé : aucune requête n'atteignait l'API, CPU resté à 3 %
- Du coup j'ai du le supprimer et le recréer avec le chemin de l'API, mais *AlreadyExists: object is being deleted*, j'ai attendu 3 min et relancé. 