# TP6 — Réponses

**Nom Prénom :** Mohamed Hammami

> Répondez sous chaque question, avec vos mots. Appuyez-vous sur ce que vous avez **observé** (valeurs, captures).

## Partie 1 — La stack de monitoring

**Q1.** Listez les pods du namespace `monitoring` et donnez le rôle de chacun en une ligne (qui expose des métriques, qui les collecte, qui les affiche).

| Pod (préfixe) | Rôle |
|---|---|
| `monitoring-prometheus-node-exporter-…` | **Expose** les métriques du nœud (CPU, RAM, disque, réseau). |
| `monitoring-kube-state-metrics-…` | **Expose** l'état des objets Kubernetes (réplicas, redémarrages…). |
| `prometheus-monitoring-kube-prometheus-prometheus-0` | **Collecte** les métriques toutes les 30 s et les stocke. |
| `monitoring-grafana-…` | **Affiche** les métriques dans des dashboards. |
| `alertmanager-monitoring-kube-prometheus-alertmanager-0` | Achemine les alertes envoyées par Prometheus (mail, Slack…). |
| `monitoring-kube-prometheus-operator-…` | Configure Prometheus et Alertmanager à partir d'objets Kubernetes. |

cAdvisor n'a pas de pod à lui : il est intégré au kubelet et **expose** le CPU et la mémoire de chaque conteneur.

**Q2.** Pourquoi installer cette stack avec un chart Helm plutôt qu'avec des manifests écrits à la main, comme `k8s/` ? Qu'est-ce qu'une *release* ?

La stack contient une dizaine de composants et des centaines d'objets Kubernetes (Deployments, Services, Secrets, droits RBAC, CRD, dashboards…). Les écrire et les maintenir à la main serait long et source d'erreurs. Le chart les fournit prêts à l'emploi et paramétrables, et Helm permet de les installer, mettre à jour ou désinstaller en une commande. Une *release* est une installation d'un chart dans le cluster, sous un nom donné (ici `monitoring`).

**Q3.** Combien de mémoire la stack de monitoring consomme-t-elle, comparée à l'application `cours` ? Indiquez comment vous l'avez mesuré (Grafana, ou `kubectl top pods -A` après `minikube addons enable metrics-server`).

Mesure faite dans Prometheus avec la requête :

```
sum by (namespace) (container_memory_working_set_bytes{namespace=~"cours|monitoring", container!=""})
```

- `monitoring` : **[À COMPLÉTER] Mio**
- `cours` : **[À COMPLÉTER] Mio**

La stack de monitoring consomme donc environ **[À COMPLÉTER]** fois la mémoire de l'application.

## Partie 2 — Prometheus et PromQL

**Q4.** Prometheus *va chercher* les métriques (modèle *pull*). Qu'est-ce qu'une cible (*target*) ? Que signifie une série `up` qui vaut `0` ?

Une cible est une adresse (IP, port et chemin, souvent `/metrics`) que Prometheus interroge à intervalle régulier pour lire des métriques. `up = 0` signifie que la dernière collecte sur cette cible a échoué : elle est injoignable ou n'a pas répondu correctement. Cela ne prouve pas forcément que le composant est arrêté. Dans minikube, `kube-etcd`, `kube-scheduler` et `kube-controller-manager` sont DOWN parce qu'ils n'écoutent que sur la machine elle-même.

**Q5.** Pourquoi `container_cpu_usage_seconds_total` affichée seule est-elle peu lisible ? Que calcule `rate(...[2m])`, et quelle est son unité ici ?

C'est un *counter* : il cumule les secondes CPU consommées depuis le démarrage du conteneur et ne fait que monter (sauf remise à zéro au redémarrage). La courbe montre un total, pas la consommation à un instant donné. `rate(...[2m])` calcule la vitesse moyenne d'augmentation par seconde sur les 2 dernières minutes. L'unité est la seconde CPU par seconde, c'est-à-dire un nombre de **cœurs** (0,25 = un quart de cœur).

**Q6.** Parmi les requêtes b à e de la partie 2, lesquelles viennent de cAdvisor (via le kubelet), lesquelles de kube-state-metrics ? Quelle différence de nature entre les deux sources ?

- **cAdvisor** : b (`container_memory_working_set_bytes`) et c (`container_cpu_usage_seconds_total`).
- **kube-state-metrics** : d (`kube_pod_container_status_restarts_total`) et e (`kube_deployment_status_replicas_available`).

cAdvisor mesure la **consommation réelle** des conteneurs en cours d'exécution. kube-state-metrics lit l'API Kubernetes et décrit l'**état des objets** (réplicas, redémarrages), sans mesurer de ressources.

**Q7.** À quoi sert le filtre `container!=""` ? Retirez-le d'une requête : qu'est-ce qui change ?

Il garde uniquement les séries qui correspondent à un conteneur nommé. cAdvisor publie aussi des séries au label `container` vide, qui représentent le cgroup du pod entier. Sans le filtre, des séries supplémentaires apparaissent, et avec `sum by (pod)` la consommation est comptée en double (valeurs à peu près doublées).

## Partie 3 — Grafana

**Q8.** D'où Grafana tire-t-il ses données (*Connections → Data sources*) ? Grafana stocke-t-il lui-même les métriques ?

Grafana lit ses métriques dans la data source **Prometheus**, configurée automatiquement par le chart (une source Alertmanager est aussi présente pour les alertes). Il ne stocke pas les métriques : à chaque affichage, il envoie des requêtes PromQL à Prometheus, qui les conserve. Grafana ne garde que sa configuration (utilisateurs, dashboards…).

**Q9.** Qu'apporte un dashboard Grafana par rapport à `kubectl get pods` ou `kubectl top pods` ?

`kubectl get pods` et `kubectl top pods` donnent une photo de l'instant présent. Grafana montre l'**historique** sous forme de courbes : on voit quand un problème a commencé, combien de temps il a duré et avec quelle intensité. Il réunit aussi plusieurs métriques sur un même écran, se rafraîchit seul et permet de les comparer aux `requests` et `limits`.

## Partie 4 — Observer

**Q10.** Pendant la charge, quels pods ont vu leur CPU monter ? Pourquoi Strapi aussi, alors que le script n'interroge que le front ?

Les pods `front-…` et le pod `strapi-…` ont vu leur CPU monter. Le script ne demande que la page d'accueil, mais pour la construire (liste des cours), le front interroge l'API de Strapi. Chaque visite provoque donc du travail côté Strapi, qui lit lui-même ses données dans PostgreSQL.

**Q11.** Les courbes réagissent avec un décalage. D'où vient-il (pensez à l'intervalle de collecte et à la fenêtre de `rate`) ?

Prometheus ne collecte que toutes les 30 s : un changement n'est vu qu'à la collecte suivante. De plus, `rate(...[2m])` fait une moyenne sur 2 minutes : juste après le début de la charge, la fenêtre contient encore surtout des valeurs d'avant, donc la courbe monte progressivement (et redescend de même). Le rafraîchissement de Grafana (10 s) ajoute un petit délai.

**Q12.** Après `kubectl delete pod` sur un pod du front, pourquoi une **nouvelle** courbe est-elle apparue au lieu que l'ancienne continue ?

Une série temporelle est identifiée par le nom de la métrique et ses labels, dont le nom du pod. Le Deployment (via son ReplicaSet) ne ressuscite pas le pod supprimé : il en crée un **nouveau**, avec un autre nom. Les labels changent, donc Prometheus crée une nouvelle série, et l'ancienne s'arrête.

## Partie 5 — Synthèse

**Q13.** Ce TP observe l'infrastructure (CPU, mémoire, pods), pas le métier du site. Que faudrait-il ajouter pour voir le nombre de pages servies ou les erreurs 500 du front ? Et pour être **prévenu** automatiquement quand le front tombe à 0 pod ? (Citez les objets ou composants concernés.)

**Pages servies et erreurs 500 :**
- instrumenter le front pour qu'il expose un endpoint `/metrics` (par exemple avec la bibliothèque `prom-client` en Node.js), avec un counter `http_requests_total` ayant un label `status` ;
- créer un objet **ServiceMonitor** qui vise le Service du front, pour que Prometheus le scrape (avec le label `release: monitoring`, attendu par défaut par la stack) ;
- ajouter des panneaux Grafana, par exemple `sum(rate(http_requests_total{status="500"}[5m]))`.

**Alerte quand le front tombe à 0 pod :**
- créer un objet **PrometheusRule** (lui aussi avec `release: monitoring`) contenant l'expression `kube_deployment_status_replicas_available{namespace="cours", deployment="front"} == 0`, avec par exemple `for: 1m` ;
- configurer **Alertmanager** (par exemple avec un objet **AlertmanagerConfig**) pour envoyer la notification par mail ou Slack.