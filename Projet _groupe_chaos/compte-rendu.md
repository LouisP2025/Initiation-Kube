# Projet ENSAI-cloud – Groupe chaos

## Installation
- Nœud : VM Ubuntu (Multipass) *lpellot-node1*, agent k3s, label *groupe=chaos*
- Chaos Mesh via Helm dans *chaos-mesh* : socket containerd k3s, dashboard sans authentification, contrôleur et dashboard sur nos nœuds
- Le contrôleur envoie les ordres au *chaos-daemon* (un par nœud), qui agit sur le conteneur via containerd

## Fichiers : experience détaillée dans chaque fichier
- *cible.yaml* : nginx ×4 + Service + client *wget* toutes les 0,5 s
- *exp1-podchaos.yaml* : pod tué → recréé, aucune coupure ✅
- *exp1-schedule.yaml* : un pod tué chaque minute → aucune coupure avec 4 replicas, *ECHEC* ponctuels avec 1 replica
- *exp2-networkchaos.yaml* : latence 300 ms → réponse 0,02 s → 0,69 s, sans échec ✅
- *exp2b-networkchaos-5s.yaml* : latence 5 s → 10 s, client en *ECHEC* ✅
- *exp3-stresschaos.yaml* : un pod à 1000m CPU, les autres à 1m, service intact ✅ ; un HPA ajouterait des pods inutilement (TP8)

## Difficultés
- Kubeconfig non chargé dans les nouveaux terminaux → *~/.bashrc*
- Nœud *k3s-marine* en *DiskPressure* (disque trop petit)
- Expérience non modifiable après création → nouvelle expérience pour 5 s
- Pod *client* perdu à l'extinction d'un nœud (Pod seul, sans Deployment) → recréé