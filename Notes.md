# Cours - Normes et Standards de la Cybersécurité

## 1. Rappel sur les Normes ISO

### Définition d'une norme ISO
Une norme ISO (Organisation internationale de normalisation) est un document établi par consensus et approuvé par un organisme reconnu, qui fournit des règles, des lignes directrices ou des caractéristiques pour des activités ou leurs résultats, visant à atteindre un niveau optimal d'ordre dans un contexte donné.

### Informations clés sur l'ISO
- **Signification** : ISO = International Organization for Standardization
- **Historique** : 25 765 normes ISO publiées depuis 1946
- **Gouvernance** : Équilibre et égalité en termes de décision entre les pays membres
- **Domaines** : L'ISO répond à des besoins de normalisation dans tous les domaines, sauf :
  - L'électrotechnique (IEC)
  - Les télécommunications (ITU)
- **Consensus** : Résultat d'un consensus entre les parties prenantes (experts, gouvernements, entreprises, consommateurs, etc.)

### Exigences et recommandations des normes ISO

| Norme | Type | Description |
|-------|------|-------------|
| ISO 27001 | **Certifiable** | Norme de référence pour la mise en place d'un SMSI. Définit les exigences pour établir, mettre en œuvre, maintenir et améliorer continuellement un SMSI |
| ISO 27002 | Non certifiable | Guide de bonnes pratiques complémentaire à ISO 27001 |
| ISO 27006 | Non certifiable | Guide de bonnes pratiques pour la mise en place d'un SMSI |

---

## 2. La Famille ISO 27000

### Normes principales
- **ISO 27032** : Non certifiable
- **ISO 22301** : Norme essentielle pour la gestion de la continuité d'activité
- **ISO 27701** : Gestion des incidents de sécurité de l'information

### Certification ISO 27001
- **Durée de validité** : 3 ans
- **Surveillance** : Audits de surveillance annuels
- **Objectif** : Faciliter la conformité réglementaire

## 3. Module 1 - Management de la Sécurité de l'Information (ISO 27001)

### SMSI - Système de Management de la Sécurité de l'Information

**Objectifs du SMSI :**
- Réduire les risques
- Protection des actifs informationnels
- Avantage concurrentiel
- Amélioration de la réputation
- Garantir la sécurité

### Étapes clés pour la mise en place d'un SMSI

#### 1. Définir le contexte et le périmètre (Article 4)

**Article 4.1** : Compréhension de l'organisation et de son contexte

**Article 4.2** : Compréhension des besoins et attentes des parties intéressées

**Article 4.3** : Détermination du périmètre du SMSI

**Article 4.4** : Système de management de la sécurité de l'information

#### 2. Leadership et engagement (Article 5)

**Article 5.1** : Leadership et engagement
> ⚠️ **Point critique** : Si la direction ne s'implique pas et ne signe pas la politique de sécurité, le SMSI ne pourra pas fonctionner efficacement.

**Article 5.2** : Politique
La politique de sécurité de l'information doit être établie, approuvée et communiquée au sein de l'organisation.

**Article 5.3** : Rôles, responsabilités et autorités organisationnelles
> ⚠️ **Point critique** : Si les collaborateurs ne connaissent pas leur rôle dans le SMSI, tout le monde se rejettera la faute. Il faut définir clairement les rôles et responsabilités de chacun.

#### 3. Planification (Article 6)

**Article 6.1** : Actions liées aux risques et opportunités

**Article 6.2** : Objectifs de la sécurité de l'information et planification pour les atteindre
- Les objectifs doivent être mesurables
- Cohérents avec la politique de sécurité
- Prendre en compte les exigences légales et réglementaires

*Exemple d'objectif* : Réduire le nombre d'incidents de sécurité de 20% d'ici la fin de l'année.

**Article 6.3** : Planification des changements
Si on change un processus, on doit évaluer l'impact sur le SMSI et planifier les actions nécessaires pour gérer ce changement.

#### 4. Support et ressources (Article 7)

**Article 7.1** : Ressources
L'organisation doit déterminer et fournir les ressources nécessaires à l'établissement, à la mise en œuvre, à la maintenance et à l'amélioration continue du SMSI.

**Article 7.2** : Compétences
L'organisation doit s'assurer que les personnes effectuant des travaux sous son contrôle sont compétentes sur la base de la formation, de l'éducation ou de l'expérience appropriée.

**Article 7.3** : Sensibilisation
L'organisation doit s'assurer que les personnes effectuant des travaux sous son contrôle sont conscientes de la politique de sécurité de l'information, de leurs contributions au SMSI et des conséquences potentielles d'une non-conformité.

## 4. Triade CID/CIA

### Les trois piliers de la sécurité de l'information

| Pilier | Définition |
|--------|------------|
| **Confidentialité** | Assurer que l'information est accessible uniquement aux personnes autorisées |
| **Intégrité** | Assurer l'exactitude et la complétude de l'information et des méthodes de traitement |
| **Disponibilité** | Assurer que les utilisateurs autorisés ont accès à l'information et aux actifs associés lorsqu'ils en ont besoin |

---

## 5. ISO 27002

ISO 27002 fournit des lignes directrices pour les contrôles de sécurité de l'information basés sur les meilleures pratiques internationales.

**Caractéristiques :**
- Non certifiable
- Complémentaire à ISO 27001


## 6. Définitions Importantes

### Concepts fondamentaux

**Vulnérabilité** : Faiblesse d'un actif ou d'un groupe d'actifs qui peut être exploitée par une ou plusieurs menaces.

**Menace** : Cause potentielle d'un incident indésirable, qui peut entraîner un préjudice pour un système ou une organisation.

**Risque** : Effet de l'incertitude sur les objectifs. Le risque est souvent exprimé en termes de combinaison de la probabilité d'un événement et de ses conséquences.

### 📝 Exemple pratique
**Contexte** : Connexion à l'EFREI sans double authentification

- **Vulnérabilité** : Absence de double authentification
- **Menace** : Un attaquant pourrait tenter de se connecter en utilisant des identifiants volés (phishing, keylogger, etc.)
- **Risque** : Compromission des comptes utilisateurs et accès non autorisé aux ressources de l'EFREI

---

## 7. Autres Normes de la Famille

### ISO 27005 - Gestion des risques liés à la sécurité de l'information
*[Pas complété]*

### ISO 27701 - Gestion des incidents de sécurité de l'information
> ⚠️ **Important** : Cette certification seule ne suffit pas, il faut aussi la ISO 27001.
