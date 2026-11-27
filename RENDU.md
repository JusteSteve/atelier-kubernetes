# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : TEZEMPA Sylvain**
**Groupe : ING2-APP-RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds, tous Ready : `k3d-lab-server-0` est le control-plane, et `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les deux workers.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre un conteneur `rancher/k3s` pour chacun des trois nœuds : `server-0` correspond au control-plane et les deux conteneurs `agent-*` aux workers.
   > Dans k3d, un nœud Kubernetes est un conteneur Docker. Même sur un cluster sans application déployée, `kubectl get pods -A` montre déjà les composants système du namespace `kube-system` : CoreDNS, le provisionneur de stockage local, Metrics Server, Traefik et ses pods `svclb-traefik`. Les pods `helm-install-traefik` et `helm-install-traefik-crd` y apparaissent aussi, mais sont en état `Completed`.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment` crée un Deployment, qui crée à son tour un ReplicaSet et un Pod. La commande `kubectl expose deployment web --port=80`, lancée ensuite, crée aussi le Service `web` et `kubectl get all` affiche ces ressources.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod supprimé a été recréé automatiquement avec un nouveau nom. Le ReplicaSet, géré par le Deployment, maintient le nombre désiré de réplicas et recrée un pod pour remplacer celui qui a disparu.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le message avait été écrit directement dans le système de fichiers éphémère du conteneur. Le nouveau pod est recréé depuis l'image nginx d'origine, sans cette modification.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lancé vers le Service, le `port-forward` s'attache à un pod précis. Quand ce pod est supprimé, le tunnel se ferme. Il faut attendre le nouveau pod puis relancer le `port-forward`.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` crée une ressource et échoue si elle existe déjà. `kubectl apply -f` applique l'état décrit dans un manifeste, il crée la ressource ou la met à jour, ce qui permet de réappliquer le même fichier après des changements.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` identifie les pods auxquels le Service envoie le trafic en faisant correspondre leurs labels. S'il ne correspond à aucun pod, le Service n'a aucun endpoint et ne peut transmettre les requêtes à aucune application.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   > Kubernetes a réparti un pod sur chacun des trois nœuds : `k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1`.
   ```text
   NAME                   READY   STATUS    RESTARTS   AGE    IP          NODE
   site-75775484b-2mdhz   1/1     Running   0          15s   10.42.2.8   k3d-lab-server-0
   site-75775484b-d8w78   1/1     Running   0          15s   10.42.1.6   k3d-lab-agent-1
   site-75775484b-tf5dv   1/1     Running   0          10m    10.42.0.5   k3d-lab-agent-0
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod passait en `ErrImagePull`, puis en `ImagePullBackOff`, car l'image/tag `nginx:9.99` ne pouvait pas être téléchargé. `kubectl describe pod <nom-du-pod>` permet de voir dans les événements l'erreur de récupération de l'image.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Les anciennes réplicas saines continuaient de servir le trafic pendant que le nouveau pod échouait à démarrer. Le Service envoyait donc les requêtes vers les pods prêts.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://musical-space-happiness-6pvqqw4jv6j2r6r6-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario -o wide` affiche le Deployment `mario` (1/1 disponible). Oui : Portainer et `kubectl` communiquent tous deux avec l'API Server de Kubernetes, qui gère les ressources du cluster.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > A. Ingress Traefik configuré sur le Service `site` (port 80), accessible via le port 8081. Après suppression d'un pod `site`, le site est resté accessible par l'Ingress pendant que le Deployment recréait le pod.

    > B. Ajout d'une readinessProbe HTTP sur `/` et de ressources (requests : 50m CPU/32Mi, limits : 100m CPU/64Mi). Avec une probe sur `/nope`, nginx renvoie 404 : le pod devient NotReady et est retiré des endpoints du Service, sans redémarrage du conteneur.

    > C. Lors du drain de `k3d-lab-agent-0`, le pod `site` évincé a été recréé sur `k3d-lab-server-0`. L'uncordon ne rapatrie pas les pods déjà replanifiés, il rend seulement le nœud éligible aux prochains placements (le pod Portainer, resté Pending pendant le drain, a ensuite été placé sur `agent-0`).

    > D. Création du namespace `prod` et déploiement d'une seconde copie : chaque namespace possède ses propres Deployment, Service, ConfigMap et pods `site`. Les deux Services ont des IP et des endpoints distincts.

---

**Score obtenu avec `./scripts/check.sh` :** 17 / 18
