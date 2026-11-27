# Architecture hautement disponible et auto-scalée sur AWS

**Projet Cloud, Proposition 3** : EC2 · Application Load Balancer · Auto Scaling Group · Launch Template · test de charge

| | |
|---|---|
| **Équipe** | Chouchène Mansour, Kortli Mohamed Emin, Chakour Walid, Achouri Aziz |
| **Plateforme** | AWS Academy Learner Lab, région `us-east-1` |

---

## 1. Ce qui a été réalisé

Un site web minimal (« Boutique ESSTHS ») servi par une flotte d'instances EC2 identiques derrière un ALB. L'ASG garde **2 à 4 instances** sur **2 zones de disponibilité** et applique une politique de suivi de cible à **70 % de CPU moyen**. Nous avons soumis la flotte à un test de charge et observé le cycle complet **2 → 3 → 4 → 3 → 2**, ainsi que le remplacement automatique d'instances retirées du service.

## 2. Architecture

```
  Navigateurs / ab (instance « testeur »)
                   │  HTTP 80
                   ▼
        ALB  alb-boutique  (internet-facing, 2 AZ)
                   │  Target Group tg-boutique · health check GET /
          ┌────────┴────────┐
          ▼                 ▼
   EC2 us-east-1a     EC2 us-east-1b      ← ASG asg-boutique
   t2.micro           t2.micro              min 2 · souhaité 2 · max 4
                                            Launch Template lt-boutique → AMI ami-boutique-esssths
                   ▲
                   │ CPUUtilization (moyenne du groupe)
              CloudWatch : AlarmHigh (> 70 %, 3 min) · AlarmLow (< 49 %, 15 min)
```

| Ressource | Paramètres |
|---|---|
| `web-sg` | Entrée HTTP 80 et SSH 22 depuis `0.0.0.0/0` (partagé ALB et instances) |
| `ami-boutique-esssths` | Image de `serveur-modele` : Amazon Linux 2023, Apache, page de charge (annexe A) |
| `lt-boutique` | AMI ci-dessus, `t2.micro`, `web-sg`, *user data* qui écrit l'ID de l'instance dans `index.html` (annexe B) |
| `tg-boutique` | Cibles de type instance, HTTP 80, health check `GET /` |
| `alb-boutique` | Internet-facing, 2 AZ, écouteur HTTP 80 → `tg-boutique` |
| `asg-boutique` | Min 2 / souhaité 2 / max 4 ; 2 AZ ; health checks ELB ; métriques de groupe CloudWatch activées |
| `cpu-70` | Suivi de cible, CPU moyen = 70 %, préchauffage 60 s |
| `testeur` | `t2.micro` générant la charge avec Apache Bench (`httpd-tools`) |

## 3. Choix de conception

| Décision | Justification |
|---|---|
| **Min 2, sur 2 AZ** | Aucun point de défaillance unique : la perte d'une instance ou d'une AZ laisse au moins un serveur en service |
| **Max 4** | Plafond de coût ; suffisant pour absorber notre charge de test |
| **Suivi de cible plutôt que step scaling** | Une seule valeur à régler ; AWS gère lui-même les alarmes et la proportionnalité de la réaction |
| **Cible 70 %** | Garde une marge avant saturation ; un `t2.micro` n'a qu'un vCPU et une page CPU-bound sature vite |
| **Health checks ELB sur l'ASG** | L'ASG remplace une instance que l'ALB juge défaillante, pas seulement une instance arrêtée côté EC2 |
| **Contenu dans l'AMI, identité dans le Launch Template** | L'AMI contient ce qui est commun (Apache, page de charge) ; l'ID d'instance est écrit au démarrage de chaque clone, sinon tous afficheraient celui du serveur modèle |
| **Page de charge CGI dédiée** | Une page statique ne fait pas monter le CPU : `/cgi-bin/charge.sh` calcule une somme de 300 000 carrés (Python) par requête |
| **Générateur de charge dans AWS** | `testeur` est dans la même région : le débit mesuré n'est pas limité par notre connexion |

## 4. Mise en œuvre et vérifications

Le serveur de référence a été validé **avant** la création de l'AMI : la page de charge répond.

![Page de charge sur le serveur modèle](captures/01-page-charge.png)
*Capture 1 : `/cgi-bin/charge.sh` sur `serveur-modele`, avant création de l'AMI.*

État initial de l'ASG, une fois créé : 2 instances saines, modèle `lt-boutique`, min 2 / max 4.

![État initial de l'ASG](captures/02-asg-etat-initial.png)
*Capture 2 : ASG « à la capacité souhaitée », 2/2 saines.*

Les instances sont réparties sur deux AZ et enregistrées automatiquement dans le Target Group de l'ALB.

![Instances de l'ASG](captures/03-asg-instances-2-zones.png)
*Capture 3 : `InService` / `Healthy`, `lt-boutique` version 1, `us-east-1a` et `us-east-1b`.*

![Target Group](captures/04-target-group-alb.png)
*Capture 4 : `tg-boutique` rattaché à `alb-boutique`, 2 cibles saines (l'identifiant de compte de l'ARN est masqué).*

![Politique cpu-70](captures/05-politique-cpu-70.png)
*Capture 5 : politique `cpu-70`, suivi de cible, CPU moyen 70, préchauffage 60 s, mise à l'échelle horizontale activée.*

![Site via l'ALB](captures/06-site-via-alb.png)
*Capture 6 : le site via le DNS de l'ALB ; l'identifiant affiché est celui de l'instance qui a répondu.*

## 5. Test de charge et résultats

Depuis `testeur`, vers l'ALB :

```bash
ab -t 600 -c 50 http://alb-boutique-1242704067.us-east-1.elb.amazonaws.com/cgi-bin/charge.sh
```

| Mesure | Valeur |
|---|---|
| Requêtes traitées | **25 487** en 600 s |
| Débit | **42,48 req/s** |
| Latence moyenne / médiane | 1 177 ms / 1 145 ms |
| p90 / p95 / p99 | 2 343 / 2 401 / 2 497 ms |
| Maximum | 3 188 ms |
| Échecs | **3** (≈ 0,012 %), toutes des réponses non-2xx |

![Résultats Apache Bench](captures/07-apache-bench.png)
*Capture 7 : sortie complète d'`ab`.*

### Scaling observé (journal d'activité de l'ASG, UTC)

| Heure | Événement | Déclencheur |
|---|---|---|
| 16:59 | Création : 0 → 2 | Création du groupe |
| **20:07** | **2 → 3** | `AlarmHigh` (CPU > 70 %) |
| **20:09** | **3 → 4** (max) | `AlarmHigh` |
| **20:26** | **4 → 3** | `AlarmLow` (CPU < 49 %, 15 min) |
| **20:29** | **3 → 2** (min) | `AlarmLow` |

![Journal d'activité, scale out](captures/08-activite-scale-out.png)
*Capture 8 : page 2 du journal : création du groupe, puis `AlarmHigh` fait passer le groupe de 2 à 3 (20:07:31) puis 4 (20:09:31).*

![Journal d'activité, scale in](captures/09-activite-scale-in.png)
*Capture 9 : page 1 du journal : `AlarmLow` fait redescendre le groupe de 4 à 3 (20:26:59) puis 2 (20:29:14).*

![Alarmes CloudWatch](captures/10-alarmes-cloudwatch.png)
*Capture 10 : les deux alarmes créées par `cpu-70`. `AlarmHigh` : CPU > 70 sur 3 points en 3 min (retour à OK à 20:10:31). `AlarmLow` : CPU < 49 sur 15 points en 15 min (passée en alarme à 20:26:59). Ses états concordent avec le journal ci-dessus.*

### Résilience

Le même journal contient **six remplacements** entre 19:37 et 20:19 UTC : une instance est retirée du service (« EC2 health check indicating it has been terminated or stopped »), et l'ASG lance un remplaçant (« unhealthy instance needing to be replaced ») dans les secondes qui suivent, sans que la capacité souhaitée change.

## 6. Analyse

- **Délai de réaction.** Le scale out n'est pas immédiat : il cumule la montée du CPU, la fenêtre d'alarme de 3 minutes et le démarrage d'une instance depuis l'AMI. Pendant cet intervalle, la latence est dégradée ; les 3 réponses non-2xx de `ab` sont cohérentes avec une saturation transitoire avant l'arrivée des renforts.
- **Asymétrie voulue.** 3 minutes pour monter, 15 pour descendre : la politique de suivi de cible réagit vite aux pics et retire prudemment, ce qui évite les cycles ajout/suppression. C'est ce que montre le retour à 2 une quinzaine de minutes après la baisse de charge.
- **Seuil bas calculé par AWS.** La cible est 70 % mais `AlarmLow` se déclenche sous 49 % : ce seuil est dérivé automatiquement de la cible, nous ne l'avons pas fixé.
- **Débit borné par le CPU.** 42 req/s pour 2 à 4 `t2.micro` s'explique par la nature CPU-bound de la page de test : le débit croît avec le nombre de vCPU, et c'est précisément ce que l'ajout d'instances compense.
- **Cohérence des preuves.** Les heures des alarmes (capture 10) et celles du journal de l'ASG (captures 8 et 9) se recoupent à la seconde près.

## 7. Coûts

Prix on-demand `us-east-1`, relevés sur les pages officielles AWS le 27/11/2026 : `t2.micro` Linux **0,0116 $/h** ; ALB **0,0225 $/h** + 0,008 $ par LCU-heure. Le Learner Lab ne facture pas ; ces coûts sont **théoriques** et hors LCU, IPv4 publiques, EBS et transfert de données. Un mois = 730 h.

| Scénario | Heures-instance | EC2 | ALB | Total |
|---|---|---|---|---|
| **A** : 4 instances fixes (dimensionné pour le pic) | 2 920 | 33,87 $ | 16,43 $ | **50,30 $** |
| **B** : ASG, 2 en continu + 2 renforts 2 h/jour (hypothèse) | 1 580 | 18,33 $ | 16,43 $ | **34,75 $** |
| **C** : 1 instance fixe, sans répartiteur | 730 | 8,47 $ | n/a | **8,47 $** |

- B coûte **46 % d'heures-instance en moins** qu'A (31 % en coût total) pour la même capacité de pic.
- C est le moins cher mais sans résilience ni marge de capacité.
- À cette échelle, **l'ALB pèse près de la moitié du coût de B** : l'élasticité réduit la facture de calcul, mais le coût fixe du répartiteur domine.
- Le pic observé (2 renforts pendant une vingtaine de minutes) représente moins de 0,01 $ : l'élasticité est quasi gratuite au regard d'une capacité permanente.
- Au cours du projet, le compteur du Learner Lab a atteint 36,4 $ sur 50 $ : les ressources persistantes (ALB, instances) consomment entre les tests, d'où l'étape de nettoyage dans notre procédure.

## 8. Limites et pistes d'amélioration

| Limite constatée | Amélioration envisagée |
|---|---|
| Un seul Security Group, SSH ouvert à tous | Séparer ALB et instances (instances n'acceptant que le trafic du SG de l'ALB), retirer le SSH |
| HTTP uniquement | HTTPS avec un certificat ACM sur l'ALB |
| Capacité 2–4 | **Augmenter** : min 4 pour plus de marge de base, ou max 6 pour absorber de plus gros pics sans coût hors pic |
| Instances `t2.micro` (crédits CPU) | `t3` ou taille supérieure ; surveiller les crédits, car un CPU bridé fausse la métrique de scaling |
| Pic subi (délai de réaction) | Scaling planifié ou prédictif pour les pics connus |
| Une seule région | Multi-région avec routage DNS |
| Test synthétique | Scénarios Locust plus réalistes ; sorties CloudWatch en dashboard |
| Construction à la main | Infrastructure as code (CloudFormation / Terraform) |

## 9. Correspondance avec la grille

| Critère | Pts | Où |
|---|---|---|
| ALB et Target Groups | 3 | §2, §4 (captures 3 et 4, 6) |
| Launch Templates / AMI sur-mesure | 3 | §2, §3, annexes A et B |
| ASG et politiques de scaling | 5 | §2, §3, §4 (captures 2, 3, 5), §5 (captures 8 à 10) |
| Tests de charge et scaling automatique | 4 | §5, §6 |
| Analyse coûts/performances et schéma | 3 | §2, §6, §7, §8 |
| Soutenance orale | 2 | Démonstration en direct |

---

## Annexes

### A. *User data* du serveur de référence (intégré à l'AMI)

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd

mkdir -p /var/www/cgi-bin
cat > /var/www/cgi-bin/charge.sh <<'EOF'
#!/bin/bash
echo "Content-type: text/plain"
echo ""
python3 -c "sum(i*i for i in range(300000))"
echo "calcul termine"
EOF
chmod +x /var/www/cgi-bin/charge.sh
```

### B. *User data* du Launch Template (exécuté sur chaque clone)

```bash
#!/bin/bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>Boutique ESSTHS</h1><p>Serveur : $ID</p>" > /var/www/html/index.html
```

### C. Commandes de la démonstration

```bash
# Répartition de charge : plusieurs identifiants différents doivent apparaître
for i in $(seq 1 10); do curl -s http://<DNS-ALB>/ | grep Serveur; done

# Charge utilisée en démonstration
ab -t 900 -c 100 http://<DNS-ALB>/cgi-bin/charge.sh
```
