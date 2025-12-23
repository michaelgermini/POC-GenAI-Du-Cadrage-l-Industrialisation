# Chapitre 20 : Stack AWS pour POC GenAI

## Introduction

AWS offre l'écosystème le plus complet pour les POC GenAI. Ce chapitre détaille la stack optimale pour chaque composant technique.

## 20.1 GenAI : Bedrock (modèles + guardrails)

### Bedrock : foundation des POC

**Avantages stratégiques :**
- **Multi-modèles :** Claude, Titan, Llama, Cohere en un clic
- **Serverless :** Pas de gestion infrastructure
- **Sécurité enterprise :** Conformité SOC2, HIPAA
- **Pay-as-you-go :** Coût proportionnel à l'usage

### Modèles recommandés par cas d'usage

**RAG conversationnel :**
- **Claude 3 Sonnet :** Qualité supérieure, coût raisonnable
- **Titan Text Lite :** Optimisé coût, performance solide
- **Cohere Command :** Excellent reranking

**Génération structurée :**
- **Claude 3 Haiku :** Rapide et économique
- **Titan Text Express :** Bon compromis perf/coût

**Analyse complexe :**
- **Claude 3 Opus :** Meilleure qualité, coût plus élevé
- **Llama 3 70B :** Open-source, customizable

### Guardrails intégrés

**Content filtering :**
- **Input guards :** Bloque prompts dangereux
- **Output guards :** Filtre réponses inappropriées
- **PII protection :** Détection automatique données sensibles

**Configuration par domaine :**
```json
{
  "filters": [
    {
      "type": "PROMPT_ATTACK",
      "strength": "HIGH"
    },
    {
      "type": "HATE_SPEECH",
      "strength": "HIGH"
    },
    {
      "type": "PERSONAL_INFORMATION",
      "strength": "MEDIUM"
    }
  ]
}
```

### Pricing optimisé POC

**On-demand :** Idéal POC, pas de commitment
**Provisioned :** Pour volume prévisible, -50% coût
**Batch :** Pour évaluation offline, -50% vs on-demand

**Exemple coût RAG :**
- 1000 requêtes/jour = ~3€/jour
- Claude 3 Sonnet + embeddings + guardrails

## 20.2 Fine-tuning / Hosting : SageMaker

### SageMaker pour modèles custom

**JumpStart :** Modèles pré-entraînés prêts à fine-tuner
- **Domaines :** Finance, santé, juridique
- **Tâches :** Classification, génération, NER

**Training jobs :**
- **Distributed training :** Parallélisation automatique
- **Spot instances :** -70% coût vs on-demand
- **Auto-scaling :** Ressources adaptées

### Hosting optimisé

**Real-time endpoints :**
- **Serverless :** Auto-scaling à zéro
- **Async inference :** Pour requêtes longues
- **Multi-model :** Plusieurs modèles par endpoint

**Configuration production :**
```yaml
EndpointConfig:
  ProductionVariants:
    - VariantName: "primary"
      ModelName: "my-custom-model"
      InitialInstanceCount: 1
      InstanceType: "ml.g5.2xlarge"
      InitialVariantWeight: 1.0
```

### MLOps intégré

**Pipelines :**
- **SageMaker Pipelines :** Workflows ML automatisés
- **Model Registry :** Versioning et gouvernance
- **Model Monitor :** Drift detection automatique

**Integration CI/CD :**
- **CodePipeline :** Déploiement automatisé
- **CodeCommit :** Versioning code et modèles

## 20.3 RAG : S3 + OpenSearch / Kendra

### S3 : stockage données source

**Architecture optimisée :**
```
s3://poc-genai/
├── documents/
│   ├── raw/           # PDFs, DOCs originaux
│   ├── processed/     # Texte extrait
│   └── chunks/        # Segments vectorisés
├── embeddings/
│   └── vectors/       # Index vectoriel
└── metadata/
    └── docs.json      # Métadonnées enrichies
```

**Features clés :**
- **Versioning :** Historique documents
- **Lifecycle :** Archivage automatique
- **Encryption :** SSE-KMS
- **Access logging :** Audit trails

### OpenSearch : recherche vectorielle

**Configuration RAG :**
```json
{
  "mappings": {
    "properties": {
      "content": {"type": "text"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 768,
        "method": {
          "name": "hnsw",
          "engine": "nmslib"
        }
      },
      "metadata": {
        "properties": {
          "source": {"type": "keyword"},
          "category": {"type": "keyword"},
          "sensitivity": {"type": "keyword"}
        }
      }
    }
  }
}
```

**Optimisations performance :**
- **Index refresh :** Configuration temps réel vs batch
- **Sharding :** Distribution charge
- **Caching :** Requêtes fréquentes

### Kendra : recherche enterprise

**Avantages Kendra :**
- **Connecteurs natifs :** SharePoint, Confluence, S3
- **NLP avancé :** Compréhension sémantique
- **Security trimming :** Accès basé rôles
- **Managed service :** Pas de gestion infrastructure

**Intégration RAG :**
- **Retriever :** API simple pour chunks pertinents
- **Metadata filtering :** Filtrage par département/source
- **Relevance tuning :** Boost documents récents

## 20.4 App : Lambda / ECS / EKS + API Gateway

### Architecture serverless (recommandé POC)

**API Gateway + Lambda :**
```
API Gateway → Lambda (RAG) → Bedrock/OpenSearch → Response
```

**Configuration Lambda :**
```yaml
MyFunction:
  Type: AWS::Lambda::Function
  Properties:
    Runtime: python3.11
    Handler: lambda_function.lambda_handler
    MemorySize: 2048
    Timeout: 30
    Environment:
      Variables:
        BEDROCK_MODEL: "anthropic.claude-3-sonnet-20240229-v1:0"
        OPENSEARCH_ENDPOINT: "vpc-opensearch-domain"
    VpcConfig:
      SecurityGroupIds:
        - !Ref LambdaSecurityGroup
      SubnetIds: !Ref PrivateSubnets
```

### Containers avec ECS/Fargate

**Avantages containers :**
- **Flexibilité :** Runtime custom
- **Performance :** Ressources dédiées
- **Scaling :** Auto-scaling horizontal

**Task definition :**
```json
{
  "family": "rag-service",
  "taskRoleArn": "arn:aws:iam::account:role/ECSTaskRole",
  "executionRoleArn": "arn:aws:iam::account:role/ECSExecutionRole",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "2048",
  "containerDefinitions": [
    {
      "name": "rag-app",
      "image": "account.dkr.ecr.region.amazonaws.com/rag-app:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 8000,
          "protocol": "tcp"
        }
      ]
    }
  ]
}
```

### Kubernetes avec EKS (scale avancé)

**Quand utiliser EKS :**
- **Multi-services :** API + workers + monitoring
- **Advanced networking :** Service mesh
- **GitOps :** ArgoCD, Flux
- **Enterprise features :** RBAC, policies

## 20.5 Sécurité : IAM, VPC, KMS, CloudTrail, Macie

### IAM : identity & access management

**Principe least privilege :**
```yaml
Policies:
  - PolicyName: "BedrockReadOnly"
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: "Allow"
          Action:
            - "bedrock:InvokeModel"
            - "bedrock:InvokeModelWithResponseStream"
          Resource: "*"
  
  - PolicyName: "OpenSearchReadWrite"
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: "Allow"
          Action:
            - "es:ESHttpGet"
            - "es:ESHttpPost"
            - "es:ESHttpPut"
          Resource: "arn:aws:es:region:account:domain/my-domain/*"
```

### VPC : réseau sécurisé

**Architecture réseau :**
- **Public subnets :** API Gateway, CloudFront
- **Private subnets :** Lambda, ECS, OpenSearch
- **Security groups :** Règles granulares
- **NAT Gateway :** Accès internet contrôlé

### KMS : encryption management

**Clés par usage :**
- **Data encryption :** S3, EBS, RDS
- **Envelope encryption :** Clés data chiffrées
- **Cross-account :** Partage sécurisé

**Configuration :**
```yaml
MyKey:
  Type: AWS::KMS::Key
  Properties:
    Description: "Key for GenAI POC data"
    KeyPolicy:
      Version: "2012-10-17"
      Statement:
        - Sid: "Enable IAM User Permissions"
          Effect: "Allow"
          Principal:
            AWS: !Sub "arn:aws:iam::${AWS::AccountId}:root"
          Action: "kms:*"
          Resource: "*"
```

### CloudTrail : audit trails

**Configuration complète :**
- **All regions :** Couverture mondiale
- **All services :** Audit exhaustif
- **CloudWatch integration :** Alertes en temps réel

### Macie : data discovery & protection

**Classification automatique :**
- **Sensitive data :** PII, PHI, credentials
- **Risk assessment :** Exposition données
- **Policy violations :** Configurations non-conformes

## 20.6 Infra as Code : CloudFormation / Terraform

### CloudFormation (recommandé AWS)

**Template structure :**
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'POC GenAI Infrastructure'

Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]

Resources:
  # VPC and networking
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
  
  # Security groups
  LambdaSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Security group for Lambda functions"
      VpcId: !Ref VPC
  
  # OpenSearch domain
  OpenSearchDomain:
    Type: AWS::OpenSearchService::Domain
    Properties:
      DomainName: !Sub "genai-poc-${Environment}"
      EngineVersion: "OpenSearch_2.5"
      ClusterConfig:
        InstanceType: "t3.small.search"
        InstanceCount: 1
  
  # API Gateway
  ApiGateway:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: !Sub "genai-api-${Environment}"
      Description: "API for GenAI POC"
  
  # Lambda functions
  RagFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub "rag-function-${Environment}"
      Runtime: python3.11
      Code:
        S3Bucket: !Ref CodeBucket
        S3Key: !Sub "functions/rag-${Environment}.zip"
      Handler: lambda_function.lambda_handler
      MemorySize: 2048
      Timeout: 30
      Environment:
        Variables:
          ENVIRONMENT: !Ref Environment
          OPENSEARCH_ENDPOINT: !GetAtt OpenSearchDomain.DomainEndpoint
      VpcConfig:
        SecurityGroupIds:
          - !Ref LambdaSecurityGroup
        SubnetIds: !Ref PrivateSubnets

Outputs:
  ApiEndpoint:
    Description: "API Gateway endpoint URL"
    Value: !Sub "https://${ApiGateway}.execute-api.${AWS::Region}.amazonaws.com/${Environment}"
    Export:
      Name: !Sub "${Environment}-api-endpoint"
```

### Terraform (multi-cloud)

**Avantages Terraform :**
- **Multi-cloud :** AWS + GCP + Azure
- **Community :** Modules réutilisables
- **State management :** Tracking infrastructure

**Structure recommandée :**
```
terraform/
├── modules/
│   ├── vpc/
│   ├── bedrock/
│   ├── opensearch/
│   └── lambda/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── main.tf
```

## Architecture de référence POC

### Stack minimal viable

**Composants :**
- **Bedrock :** Modèles Claude 3
- **API Gateway + Lambda :** Application serverless
- **OpenSearch :** Vector search
- **S3 :** Stockage documents
- **CloudWatch :** Monitoring

**Coût estimé :** 50-200€/mois selon usage

### Déploiement one-click

**Script automation :**
```bash
#!/bin/bash
# Deploy POC infrastructure

# Create CloudFormation stack
aws cloudformation create-stack \
  --stack-name genai-poc \
  --template-body file://infrastructure.yaml \
  --parameters ParameterKey=Environment,ParameterValue=dev

# Wait for completion
aws cloudformation wait stack-create-complete --stack-name genai-poc

# Deploy application code
cd app && sam build && sam deploy --stack-name genai-poc-app
```

Cette stack AWS fournit une base solide pour des POC GenAI scalables, sécurisés et économiques.
