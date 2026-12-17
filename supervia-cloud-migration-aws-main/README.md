<div align="center">
 
# Plateforme de supervision Big Data intelligente
 
**Collecte, transport, stockage et analyse par IA des métriques de serveurs, déployées sur AWS**
 
![AWS](https://img.shields.io/badge/AWS-us--east--1-FF9900)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-streaming-231F20)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-base%20de%20donn%C3%A9es-4169E1)
![FastAPI](https://img.shields.io/badge/FastAPI-API%20REST-009688)
![Flutter](https://img.shields.io/badge/Flutter-SupervIA%20web-02569B)
![Docker](https://img.shields.io/badge/Docker-conteneurs-2496ED)
![Python](https://img.shields.io/badge/Python-3-3776AB)
 
</div>
 
---
 
## Sommaire
 
- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Technologies et justification des choix](#technologies-et-justification-des-choix)
- [Structure du dépôt](#structure-du-dépôt)
- [Déploiement sur AWS](#déploiement-sur-aws)
- [API](#api)
- [Tests et validation](#tests-et-validation)
- [Supervision, alertes et sauvegarde](#supervision-alertes-et-sauvegarde)
- [Sécurité](#sécurité)
- [Coûts](#coûts)
- [Limites et perspectives](#limites-et-perspectives)
- [Équipe](#équipe)
- [Références](#références)
 
---
 
## Présentation
 
Cette plateforme **collecte en continu les métriques de plusieurs serveurs** (CPU, mémoire, disque), les transporte dans un bus de messages **Apache Kafka**, les enregistre dans **PostgreSQL**, les expose par une **API REST FastAPI** et une application web **SupervIA** (Flutter), et **détecte automatiquement les anomalies** grâce à un modèle d'intelligence artificielle.
 
Elle est déployée sur **Amazon Web Services** avec une architecture pensée pour la production :
 
- un **seul point d'entrée public** (Application Load Balancer) ;
- **aucune machine virtuelle avec IP publique** ;
- **aucun port SSH ouvert** (accès administrateur par AWS Systems Manager Session Manager) ;
- **aucun mot de passe en clair** (AWS Secrets Manager et rôle IAM à moindre privilège) ;
- **alerte e-mail** en cas de surcharge CPU et **sauvegarde** de la base dans Amazon S3.
 
## Fonctionnalités
 
| Fonctionnalité | Description |
|---|---|
| Collecte | Agents Python légers sur chaque serveur supervisé (CPU, RAM, disque, horodatage) |
| Transport | Publication des mesures dans un topic Kafka, découplée de la base |
| Stockage | Consumer Kafka qui insère les mesures dans PostgreSQL (`serveurs`, `metriques`, `anomalies`) |
| API REST | Consultation des métriques et documentation Swagger interactive |
| Détection d'anomalies | Modèle d'IA appliqué aux mesures, avec score et indicateur d'anomalie |
| Application web | Tableau de bord **SupervIA** : Dashboard, Serveurs, Anomalies, Profil |
| Alertes | Alarme CloudWatch (CPU > 80 % pendant 5 min) et notification e-mail via SNS |
| Sauvegarde | Export `pg_dump` compressé vers Amazon S3 |
 
## Architecture
 
![Architecture AWS](docs/images/Architecture_AWS_icones_officielles.jpg.jpeg)
 
### Plan d'adressage
 
| Sous-réseau | CIDR | Zone | Contenu |
|---|---|---|---|
| Public 1 | `10.0.1.0/24` | us-east-1a | Nœud ALB, NAT Gateway |
| Public 2 | `10.0.3.0/24` | us-east-1b | Nœud ALB |
| Privé 1 | `10.0.2.0/24` | us-east-1a | `data-vm` (10.0.2.10), `app-vm-1`, `serveur-01` |
| Privé 2 | `10.0.4.0/24` | us-east-1b | `app-vm-2`, `serveur-02` |
 
### Instances EC2
 
| Instance | Type | Zone | Groupe de sécurité | Rôle |
|---|---|---|---|---|
| `data-vm` | t3.medium | 1a | `sec-data` | Kafka, Zookeeper, PostgreSQL (Docker), consumer, disque gp3 30 Go |
| `app-vm-1` | t3.small | 1a | `sec-app` | Nginx, FastAPI, application web, gp3 20 Go |
| `app-vm-2` | t3.small | 1b | `sec-app` | Nginx, FastAPI, application web, gp3 20 Go |
| `serveur-01` | t3.micro | 1a | `sec-agent` | Serveur supervisé et agent de collecte |
| `serveur-02` | t3.micro | 1b | `sec-agent` | Serveur supervisé et agent de collecte |
 
### Chaîne de confiance des groupes de sécurité
 
| Groupe | Règle entrante |
|---|---|
| `sec-alb` | HTTP 80 depuis Internet (`0.0.0.0/0`) |
| `sec-app` | HTTP 80 depuis `sec-alb` uniquement |
| `sec-data` | TCP 5432 depuis `sec-app`, TCP 9094 depuis `sec-agent` |
| `sec-agent` | Aucune |
 
`Internet → sec-alb → sec-app → sec-data ← sec-agent` : le port 22 n'est ouvert nulle part.
 
## Technologies et justification des choix
 
| Technologie | Rôle | Pourquoi ce choix |
|---|---|---|
| **AWS (us-east-1)** | Cloud public | Compétences de l'équipe, catalogue complet, écosystème de services intégrés |
| **VPC, sous-réseaux publics/privés** | Isolation réseau | Une seule porte d'entrée publique, toutes les VM en privé |
| **NAT Gateway + Gateway Endpoint S3** | Sortie Internet, accès S3 | Installations sans exposer les VM ; trafic S3 privé et gratuit |
| **Application Load Balancer** | Point d'entrée | Répartition de charge, contrôle de santé, multi-zone |
| **EC2 (t3) + Amazon Linux 2023** | Calcul | Contrôle total, économique, agent SSM inclus |
| **Apache Kafka** | Bus de messages | Découple collecte et base : aucune mesure perdue si la base ralentit |
| **PostgreSQL** | Base de données | Relationnelle, robuste, open source, adaptée aux requêtes SQL |
| **Docker** | Conteneurs | Installation reproductible de Kafka et PostgreSQL par script |
| **Python + FastAPI** | Agents, consumer, API | Écosystème data/IA, documentation Swagger générée automatiquement |
| **Nginx** | Serveur web / proxy | Léger ; sert l'application web et relaie l'API |
| **Modèle d'IA (`.pkl`)** | Détection d'anomalies | Chargé directement dans l'API, sans service d'inférence dédié |
| **Flutter (web)** | Application SupervIA | Une base de code web et mobile, fichiers statiques servis depuis S3 |
| **Groupes de sécurité** | Pare-feu | Règles par référence de groupe, chaîne de confiance |
| **IAM + Secrets Manager** | Identités et secrets | Aucune clé ni mot de passe en clair |
| **Session Manager + MFA** | Accès administrateur | Pas de SSH ni de clé ; second facteur sur le compte |
| **S3 + EBS gp3** | Stockage | Durable et peu coûteux ; disques performants |
| **CloudWatch + SNS + Budgets** | Alertes et coûts | Intégrés à AWS, sans agent à installer |
 
## Structure du dépôt
 
```text
.
├── backend_api/     # API REST FastAPI (Swagger, métriques, détection d'anomalies)
├── database/        # Schéma PostgreSQL (serveurs, metriques, anomalies)
├── collecte/        # Agent de collecte (agent_metrics.py) et simulateur de charge
├── traitement/      # Consumer Kafka → PostgreSQL
├── ia/              # Modèle de détection d'anomalies (.pkl)
├── mobile_app/      # Application Flutter SupervIA (build web déployée via S3)
├── scripts/         # setup_data_vm.sh · setup_app_vm.sh · setup_agent.sh
└── docs/images/     # Schéma d'architecture et captures d'écran
```
 
## Déploiement sur AWS
 
Le déploiement est réalisé depuis la console AWS, puis chaque machine est configurée par un script récupéré dans S3 (accès via Session Manager).
 
### 1. Prérequis
 
- Un compte AWS avec **MFA** activée et un **budget** (AWS Budgets) pour éviter les mauvaises surprises ;
- Région **us-east-1** ;
- Le code compressé dans `deploy.zip` (`backend_api`, `database`, `collecte`, `traitement`, `ia`) et le build web de Flutter compressé dans `web.zip`.
 
### 2. Ordre de création des ressources
 
1. **VPC** `supervision-vpc` (10.0.0.0/16) avec l'assistant « VPC et plus encore » : 2 zones, 2 sous-réseaux publics, 2 privés, 1 NAT Gateway, Gateway Endpoint S3, DNS activé.
2. **Groupes de sécurité** dans l'ordre : `sec-alb` → `sec-app` → `sec-agent` → `sec-data`.
3. **Bucket S3** privé (accès publics bloqués) : y déposer `deploy.zip`, `web.zip` et les trois scripts `setup_*.sh`.
4. **Secret** `supervision/db` dans Secrets Manager avec la clé `POSTGRES_PASSWORD`.
5. **Rôle IAM** `ec2-supervision-role` : politique `AmazonSSMManagedInstanceCore` et politique en ligne limitée au bucket et au secret.
6. **Instances EC2** (Amazon Linux 2023, sans IP publique, rôle attaché) : `data-vm`, `app-vm-1`, `app-vm-2`, `serveur-01`, `serveur-02`.
7. **Groupe cible** `tg-app` (HTTP 80, vérification sur `/`) puis **Application Load Balancer** `alb-supervision` (accessible sur Internet, sous-réseaux publics, `sec-alb`).
8. **Alarme CloudWatch** sur `CPUUtilization` > 80 % (5 min) avec rubrique SNS et abonnement e-mail confirmé.
 
### 3. Configuration des machines (via Session Manager)
 
Remplacer `NOM-BUCKET` par le nom du bucket.
 
**data-vm** (Kafka, PostgreSQL et consumer) :
 
```bash
export AWS_DEFAULT_REGION=us-east-1
aws s3 cp s3://NOM-BUCKET/setup_data_vm.sh .
sudo bash setup_data_vm.sh NOM-BUCKET
sudo docker exec postgres_db psql -U admin -d supervision_db -c "\dt"
```
 
**app-vm-1 et app-vm-2** (API et application web) :
 
```bash
export AWS_DEFAULT_REGION=us-east-1
aws s3 cp s3://NOM-BUCKET/setup_app_vm.sh .
sudo bash setup_app_vm.sh NOM-BUCKET 10.0.2.10
```
 
**serveur-01 et serveur-02** (agents de collecte) :
 
```bash
export AWS_DEFAULT_REGION=us-east-1
aws s3 cp s3://NOM-BUCKET/setup_agent.sh .
sudo bash setup_agent.sh NOM-BUCKET serveur-01 10.0.2.10   # serveur-02 sur la seconde VM
```
 
> `10.0.2.10` est l'adresse IP privée fixe de `data-vm`, utilisée par les API et les agents.
 
## API
 
Accessible via le nom DNS du Load Balancer (`http://<DNS-DU-ALB>`).
 
| Route | Méthode | Description |
|---|---|---|
| `/` | GET | Message d'accueil : vérifie que l'API est opérationnelle (contrôle de santé de l'ALB) |
| `/docs` | GET | Documentation interactive Swagger UI |
| `/metrics/` | GET | Métriques enregistrées pour les serveurs supervisés |
| `/anomalies/detecter/{serveur}` | GET | Applique le modèle d'IA aux mesures d'un serveur |
 
Exemple de réponse de `/anomalies/detecter/serveur-01` :
 
```json
{
  "serveur_nom": "serveur-01",
  "nombre_mesures_analysees": 100,
  "nombre_anomalies_detectees": 53,
  "anomalies": [
    {
      "cpu_percent": 100,
      "ram_percent": 36.8,
      "disque_percent": 21.3,
      "horodatage": "2026-12-10T00:49:33",
      "anomalie": true,
      "score": -0.1585
    }
  ]
}
```
 
## Tests et validation
 
| Test | Procédure | Résultat |
|---|---|---|
| Accès public | Ouvrir `http://<DNS-DU-ALB>/` | Réponse HTTP 200 de l'API |
| Documentation | Ouvrir `/docs` | Swagger UI affiché via le Load Balancer |
| Ingestion | Journaux du consumer sur `data-vm` | Mesures de `serveur-01` et `serveur-02` enregistrées en continu |
| Application web | Ouvrir l'URL du Load Balancer | Dashboard, Serveurs, Anomalies, Profil |
| Détection IA | Simulation de charge CPU puis `/anomalies/detecter/serveur-01` | Anomalies détectées (score négatif, `anomalie: true`) |
| Alerte | Surcharge CPU de `serveur-01` | E-mail d'alerte CloudWatch reçu |
| Sauvegarde | `pg_dump` vers S3 | Fichier `pg-sauvegarde.sql.gz` dans `backups/` |
 
Pour simuler une surcharge (600 secondes) sur un serveur supervisé :
 
```bash
python3 /opt/agent/collecte/simulate_load.py
```
 
### Captures d'écran
 
<table>
  <tr>
    <td align="center"><img src="docs/images/dashboard-supervia.jpg" width="420"><br><sub>Dashboard SupervIA</sub></td>
    <td align="center"><img src="docs/images/liste-serveurs.jpg" width="420"><br><sub>Serveurs supervisés</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/anomalies-web.jpg" width="420"><br><sub>Anomalies détectées par l'IA</sub></td>
    <td align="center"><img src="docs/images/detection-anomalies-ia.jpg" width="420"><br><sub>Réponse de l'API de détection</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/swagger-metriques.jpg" width="420"><br><sub>Swagger via le Load Balancer</sub></td>
    <td align="center"><img src="docs/images/acces-public-alb.jpg" width="420"><br><sub>Accès public via l'ALB</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/vpc-carte-ressources.jpg" width="420"><br><sub>Carte des ressources du VPC</sub></td>
    <td align="center"><img src="docs/images/groupes-securite.jpg" width="420"><br><sub>Groupes de sécurité</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/consumer-kafka-logs.jpg" width="420"><br><sub>Consumer Kafka → PostgreSQL</sub></td>
    <td align="center"><img src="docs/images/tables-postgresql.jpg" width="420"><br><sub>Tables de supervision_db</sub></td>
  </tr>
</table>
 
## Supervision, alertes et sauvegarde
 
- **CloudWatch** surveille `CPUUtilization` ; l'alarme passe en état *En alarme* quand la moyenne dépasse **80 %** sur **5 minutes**.
- **SNS** envoie la notification par e-mail (abonnement à confirmer).
- **AWS Budgets** alerte avant le dépassement du budget mensuel.
 
<table>
  <tr>
    <td align="center"><img src="docs/images/alarme-cloudwatch.jpg" width="420"><br><sub>Alarme CloudWatch</sub></td>
    <td align="center"><img src="docs/images/alerte-email.jpg" width="200"><br><sub>Alerte e-mail</sub></td>
  </tr>
</table>
 
**Sauvegarde de la base vers S3** (depuis `data-vm`) :
 
```bash
sudo docker exec postgres_db pg_dump -U admin supervision_db | gzip > /tmp/pg.sql.gz
aws s3 cp /tmp/pg.sql.gz s3://NOM-BUCKET/backups/pg-sauvegarde.sql.gz
aws s3 ls s3://NOM-BUCKET/backups/
```
 
## Sécurité
 
| Domaine | Mesure |
|---|---|
| Réseau | Toutes les VM en sous-réseaux privés, sans IP publique |
| Filtrage | Groupes de sécurité chaînés, aucun port 22 |
| Administration | Session Manager (pas de SSH, pas de clé) |
| Identités | Rôle IAM `ec2-supervision-role` à moindre privilège, pas de clés d'accès sur les VM |
| Secrets | Mot de passe PostgreSQL dans Secrets Manager (chiffré par KMS) |
| Compte | MFA sur le compte racine |
| Stockage | Bucket S3 privé, accès publics bloqués |
 
## Coûts
 
Avec toutes les ressources allumées, comptez **environ 5 $ par jour** (ordre de grandeur à vérifier dans la console de facturation). Les postes principaux sont la **NAT Gateway**, l'**Application Load Balancer** et les **5 instances EC2**.
 
**Nettoyage en fin de projet**, dans cet ordre : Load Balancer et groupe cible, instances EC2, NAT Gateway et adresse Elastic IP, VPC, secret, puis contenu et bucket S3.
 
## Limites et perspectives
 
| Limite actuelle | Amélioration possible |
|---|---|
| `data-vm` est un point unique de défaillance | Amazon RDS Multi-AZ pour PostgreSQL ; Kafka en cluster ou Amazon MSK |
| Une seule NAT Gateway | Une NAT par zone de disponibilité |
| Trafic public en HTTP | Certificat ACM et écouteur HTTPS 443 |
| Pas de mise à l'échelle automatique | Auto Scaling Group derrière `tg-app` |
| Déploiement manuel | Infrastructure as Code (Terraform ou CloudFormation) |
| Sauvegarde manuelle | Tâche planifiée (EventBridge) avec politique de rétention |
| Authentification limitée à un profil administrateur | Gestion des utilisateurs (Amazon Cognito ou Keycloak) |
| Modèle d'IA entraîné une fois | Réentraînement périodique sur les données collectées |
 
## Équipe
 
- KRACHEL Fahd
- OMARI Abdelhadi
- BAADI Khaoula
- EL-AARAJ Nawal
 
## Références
 
- [Documentation AWS](https://docs.aws.amazon.com)
- [Apache Kafka](https://kafka.apache.org/documentation)
- [PostgreSQL](https://www.postgresql.org/docs)
- [FastAPI](https://fastapi.tiangolo.com)
- [Flutter](https://docs.flutter.dev)
- [Docker](https://docs.docker.com)
 