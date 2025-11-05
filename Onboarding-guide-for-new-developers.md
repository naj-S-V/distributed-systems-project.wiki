## 1. Objectif du Projet
L'objectif est de construire une application web **Flask** (Python) pour le cours de Systèmes Distribués. L'accent est mis sur la scalabilité, la résilience et les bonnes pratiques de déploiement. Pour cela, nous simulons un environnement de production complet (`dev`, `test`, `prod`) au sein d'un cluster Kubernetes local (Minikube).

## 2. Stack Technique

Votre environnement local fera tourner l'ensemble de la stack de production :

  * **Cluster :** Minikube (Kubernetes)
  * **Application :** Flask (Python)
  * **Base de Données :** **MongoDB**. Nous le déployons via le **MongoDB Community Operator** pour gérer des instances complexes (répliquées et shardées). #TODO Vérifier
  * **Cache :** **Redis** avec **Redis Sentinel**. Cela nous fournit une couche de cache répliquée (Primaire-Replica) et hautement disponible (HA). #TODO Vérifier
  * **Déploiement (Cache) :** Helm (via le chart Bitnami) #TODO Vérifier

## 3. Philosophie des Environnements

Nous isolons tout en utilisant des **Namespaces Kubernetes** (`dev`, `test`, `prod`, `mongodb`).

  * **`dev` :** Votre bac à sable personnel pour le **hot-reloading**. Les modifications de votre code local sont instantanées dans le cluster sans build Docker ni `git push`.
  * **`test` / `prod` :** Simulent un pipeline CI/CD. Déployer ici se fait via des images Docker versionnées pour valider le processus de "mise en production".

-----

## 4. Configuration Initiale (À faire une seule fois)

Ces étapes préparent votre cluster Minikube avec toutes les dépendances (BDD, cache).

### 4.1. Démarrer Minikube et créer les Namespaces

Assurez-vous que Minikube dispose de ressources suffisantes pour faire tourner nos bases de données.

```bash
# 8Go de RAM et 4 CPUs est un minimum confortable
minikube start --memory 8192 --cpus 4 #TODO vérifier
minikube start
```

```bash
kubectl create ns dev
kubectl create ns test
kubectl create ns prod
kubectl create ns mongodb
```

### 4.2. Déployer la Base de Données (MongoDB) #TODO vérifier

Nous utilisons l'opérateur MongoDB pour gérer nos déploiements.

1.  **Installer l'Opérateur** (il s'exécute dans le namespace `mongodb`) :

    ```bash
    # 1. Apprendre à Kubernetes ce qu'est un "MongoDBCommunity"
    kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-enterprise-kubernetes/main/deploy/crds.yaml

    # 2. Déployer l'opérateur et ses permissions
    kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-enterprise-kubernetes/main/deploy/rbac.yaml -n mongodb
    kubectl apply -f https://raw.githubusercontent.com/mongodb/mongodb-enterprise-kubernetes/main/deploy/operator.yaml -n mongodb

    # 3. Vérifier qu'il tourne (attendre le statut Running)
    kubectl get pod -n mongodb -w
    ```

2.  **Créer les Secrets Admin** (un par environnement) :
    *(Remplacez `VOTRE_MOT_DE_PASSE` par un mot de passe sécurisé)*

    ```bash
    kubectl create secret generic mongo-admin-secret-dev --from-literal=username=admin --from-literal=password='VOTRE_MOT_DE_PASSE' -n dev
    kubectl create secret generic mongo-admin-secret-test --from-literal=username=admin --from-literal=password='VOTRE_MOT_DE_PASSE' -n test
    kubectl create secret generic mongo-admin-secret-prod --from-literal=username=admin --from-literal=password='VOTRE_MOT_DE_PASSE' -n prod
    ```

3.  **Déployer les Bases de Données** :
    Appliquez les manifestes (présents dans `k8s/database/`) pour chaque environnement. L'opérateur s'occupera de tout créer.

      * `mongo-dev.yaml` (1 pod, léger)
      * `mongo-test.yaml` (1 pod, léger)
      * `mongo-prod.yaml` (4 pods, **shardé** pour répondre aux exigences du projet)

    <!-- end list -->

    ```bash
    kubectl apply -f k8s/database/mongo-dev.yaml
    kubectl apply -f k8s/database/mongo-test.yaml
    kubectl apply -f k8s/database/mongo-prod.yaml
    ```

    Laissez 5-10 minutes à l'opérateur pour tout provisionner. Vérifiez avec `kubectl get pods -n prod`.

### 4.3. Déployer le Cache (Redis) #TODO Vérifier

Nous utilisons Helm pour installer un cluster Redis répliqué avec Sentinel.

```bash
# 1. Ajouter le catalogue d'applications de Bitnami
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 2. Installer Redis (1 Primaire, 2 Replicas, 3 Sentinels)
helm install my-redis bitnami/redis \
  --set sentinel.enabled=true \
  --set sentinel.quorum=2 \
  --set replica.replicaCount=2 \
  --set auth.enabled=false # (Pas de mot de passe pour simplifier le dev)
```

-----

## 5. Démarrer le Développement (Workflow Quotidien)

Votre infrastructure (BDD et cache) est maintenant prête. Pour commencer à coder sur l'application Flask, vous devez lancer l'environnement `dev`. #TODO vérifier

Le guide complet pour :

1.  **Lancer l'environnement `dev` (hot-reloading)**
2.  **Déployer une image sur `test` et `prod`**

...se trouve sur la page dédiée du wiki :
**➡️ [Consulter le guide : Cluster setup instructions](https://github.com/naj-S-V/distributed-systems-project/wiki/Cluster-setup-instructions)**

Ce guide vous expliquera comment utiliser `minikube mount` et `kubectl port-forward` pour obtenir un feedback instantané lors de vos modifications de code.