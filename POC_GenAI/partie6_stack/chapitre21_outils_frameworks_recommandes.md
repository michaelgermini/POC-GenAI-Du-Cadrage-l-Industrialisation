# Chapitre 21 : Outils et frameworks recommandés

## Introduction

La richesse de l'écosystème GenAI peut être paralysante. Ce chapitre recommande les outils les plus adaptés pour chaque besoin, avec critères de sélection objectifs.

## 21.1 Bases vectorielles

### Qdrant : recommandé POC

**Avantages clés :**
- **Open-source :** Pas de vendor lock-in
- **Performant :** HNSW algorithm optimisé
- **Features riches :** Filtering, payload, snapshots
- **API simple :** REST + Python client

**Configuration optimale :**
```python
from qdrant_client import QdrantClient

client = QdrantClient(
    url="http://localhost:6333",  # ou cloud
    api_key="your-api-key"
)

# Création collection
client.create_collection(
    collection_name="documents",
    vectors_config={
        "content": {
            "size": 768,
            "distance": "COSINE"
        }
    },
    optimizers_config={
        "default_segment_number": 2,
        "indexing_threshold": 10000
    }
)
```

**Cas d'usage :** POC locaux, développement, petite prod

### OpenSearch : enterprise-grade

**Points forts :**
- **Mature :** Basé Elasticsearch éprouvé
- **Scalable :** Clusters multi-nœuds
- **Rich queries :** KNN + texte + filtres
- **AWS intégré :** IAM, VPC, CloudWatch

**Index mapping RAG :**
```json
PUT /documents
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "standard"
      },
      "embedding": {
        "type": "knn_vector",
        "dimension": 768,
        "method": {
          "name": "hnsw",
          "engine": "nmslib",
          "parameters": {
            "m": 16,
            "ef_construction": 128
          }
        }
      },
      "metadata": {
        "properties": {
          "source": {"type": "keyword"},
          "category": {"type": "keyword"},
          "last_updated": {"type": "date"}
        }
      }
    }
  },
  "settings": {
    "index": {
      "knn": true,
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}
```

**Cas d'usage :** Production enterprise, gros volumes

### Pinecone : managed service

**Avantages :**
- **Serverless :** Pas de gestion infrastructure
- **Global :** Réplication multi-régions
- **API simple :** SDKs complets
- **Monitoring :** Métriques intégrées

**Usage typique :**
```python
import pinecone

pinecone.init(api_key="your-key", environment="us-west1-gcp")
index = pinecone.Index("documents")

# Upsert vectors
index.upsert(vectors=[
    ("doc1", [0.1, 0.2, ...], {"source": "manual.pdf"}),
    ("doc2", [0.3, 0.4, ...], {"source": "guide.docx"})
])

# Search
results = index.query(
    vector=[0.1, 0.2, ...],
    top_k=5,
    include_metadata=True,
    filter={"category": "technical"}
)
```

**Cas d'usage :** POC rapides, start-ups, multi-cloud

### Comparaison bases vectorielles

| Critère | Qdrant | OpenSearch | Pinecone |
|---------|--------|------------|----------|
| **Setup** | Moyen | Complexe | Simple |
| **Coût** | Gratuit | AWS pricing | Pay-as-you-go |
| **Performance** | Excellente | Bonne | Excellente |
| **Features** | Rich | Enterprise | Focused |
| **Scaling** | Manual | Auto | Auto |
| **Recommandé pour** | POC locaux | Enterprise | Cloud-native |

## 21.2 Frameworks LLM

### LangChain : écosystème complet

**Core components :**
- **Chains :** Séquences d'appels LLM
- **Agents :** LLM qui utilisent des tools
- **Memory :** Gestion historique conversations
- **Indexes :** Intégration bases vectorielles

**RAG pipeline LangChain :**
```python
from langchain.chains import RetrievalQA
from langchain.llms import Bedrock
from langchain.vectorstores import Qdrant
from langchain.embeddings import BedrockEmbeddings

# Composants
embeddings = BedrockEmbeddings(model_id="amazon.titan-embed-text-v1")
vectorstore = Qdrant(embeddings, collection_name="docs")
llm = Bedrock(model_id="anthropic.claude-v2")

# Pipeline RAG
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 5}),
    return_source_documents=True
)

# Utilisation
result = qa_chain({"query": "Comment configurer VPN ?"})
print(result["result"])
print("Sources:", [doc.metadata for doc in result["source_documents"]])
```

**Avantages :** Écosystème riche, communauté active
**Limites :** Courbe d'apprentissage, complexité

### LlamaIndex : spécialisé RAG

**Focus RAG :**
- **Data connectors :** 100+ sources (PDF, web, DB)
- **Indexing :** Optimisations avancées
- **Query engines :** Moteurs recherche spécialisés
- **Post-processing :** Reranking, fusion réponses

**RAG simple avec LlamaIndex :**
```python
from llama_index import (
    VectorStoreIndex, 
    SimpleDirectoryReader,
    ServiceContext,
    StorageContext
)
from llama_index.llms import Bedrock
from llama_index.embeddings import BedrockEmbedding

# Configuration
llm = Bedrock(model="anthropic.claude-v2")
embed_model = BedrockEmbedding(model="amazon.titan-embed-text-v1")
service_context = ServiceContext.from_defaults(
    llm=llm,
    embed_model=embed_model
)

# Ingestion
documents = SimpleDirectoryReader("data").load_data()
index = VectorStoreIndex.from_documents(
    documents, 
    service_context=service_context
)

# Query
query_engine = index.as_query_engine(similarity_top_k=5)
response = query_engine.query("Comment accéder au VPN ?")
print(response)
```

**Avantages :** RAG-first, ingestion simplifiée
**Limites :** Moins flexible pour agents complexes

### Candle / Burn (Rust) : haute performance

**Pourquoi Rust :**
- **Performance :** 10-100x plus rapide que Python
- **Memory safety :** Pas de crashes, pas de data races
- **Deployment :** Binaires statiques légers

**Candle pour inference :**
```rust
use candle_core::{Device, Tensor};
use candle_nn::VarBuilder;
use candle_transformers::models::bert::{BertModel, Config};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Chargement modèle
    let device = Device::Cpu;
    let model = BertModel::load(vb, &config)?;
    
    // Inference
    let input_ids = Tensor::new(&[101, 2054, 2003, 102], &device)?;
    let attention_mask = Tensor::ones_like(&input_ids)?;
    
    let output = model.forward(&input_ids.unsqueeze(0)?, &attention_mask.unsqueeze(0)?)?;
    
    println!("Embeddings: {:?}", output);
    Ok(())
}
```

**Cas d'usage :** Production haute performance, edge computing

### Comparaison frameworks

| Critère | LangChain | LlamaIndex | Candle |
|---------|-----------|------------|--------|
| **Focus** | Écosystème | RAG | Performance |
| **Langage** | Python | Python | Rust |
| **Courbe** | Moyenne | Facile | Difficile |
| **Performance** | Bonne | Bonne | Excellente |
| **Écosystème** | Très riche | RAG-focused | Émergent |
| **Recommandé pour** | Agents complexes | RAG simple | Prod haute perf |

## 21.3 Observabilité

### OpenTelemetry : standard observabilité

**Tracing distribué :**
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.jaeger import JaegerExporter

# Configuration
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name="localhost",
    agent_port=14268,
)
span_processor = BatchSpanProcessor(jaeger_exporter)
trace.get_tracer_provider().add_span_processor(span_processor)

# Tracing RAG
tracer = trace.get_tracer(__name__)

with tracer.start_as_span("rag_pipeline") as span:
    span.set_attribute("query", user_query)
    
    with tracer.start_as_span("embedding") as child_span:
        embedding = embed_text(user_query)
        child_span.set_attribute("tokens", len(embedding))
    
    with tracer.start_as_span("vector_search") as child_span:
        docs = search_similar(embedding)
        child_span.set_attribute("results", len(docs))
    
    with tracer.start_as_span("llm_inference") as child_span:
        response = generate_response(docs, user_query)
        child_span.set_attribute("cost_cents", 2.5)
```

**Métriques automatiques :**
- Latence par étape
- Erreurs par composant
- Utilisation ressources

### Prometheus / Grafana : monitoring

**Métriques clés :**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'genai-app'
    static_configs:
      - targets: ['localhost:8000']

# Métriques applicatives
# HELP rag_request_duration_seconds Time spent processing RAG requests
# TYPE rag_request_duration_seconds histogram
```

**Dashboard Grafana :**
- **Performance :** Latence p95, throughput
- **Qualité :** TSR, taux erreurs
- **Coûts :** €/jour, tokens/mois
- **Sécurité :** Tentatives injection, PII détecté

### CloudWatch : AWS monitoring

**Métriques intégrées :**
- **Lambda :** Duration, errors, throttles
- **Bedrock :** Input/output tokens, latency
- **OpenSearch :** Query latency, error rate

**Configuration alerting :**
```yaml
Resources:
  Alarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: "High Rag Latency"
      ComparisonOperator: "GreaterThanThreshold"
      EvaluationPeriods: 2
      MetricName: "Duration"
      Namespace: "AWS/Lambda"
      Period: 300
      Statistic: "p95"
      Threshold: 10000
      Dimensions:
        - Name: "FunctionName"
          Value: !Ref RagFunction
```

## 21.4 Évaluation

### RAGAS : évaluation RAG automatisée

**Métriques automatisées :**
- **Faithfulness :** Réponse justifiée par contexte
- **Answer relevance :** Pertinence réponse vs question
- **Context relevance :** Utilité contexte fourni
- **Answer correctness :** Exactitude factual

**Usage RAGAS :**
```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_relevancy,
    answer_correctness
)

# Données évaluation
data = {
    "question": ["Comment configurer VPN ?"],
    "answer": ["Pour configurer le VPN..."],
    "contexts": [["Guide VPN: étapes 1,2,3..."]],
    "ground_truth": ["Suivre les étapes du guide VPN"]
}

# Évaluation
result = evaluate(
    data,
    metrics=[
        faithfulness,
        answer_relevancy,
        context_relevancy,
        answer_correctness
    ]
)
print(result)  # Scores détaillés
```

**Avantages :** Automatisé, reproducible
**Limites :** Nécessite ground truth

### DeepEval : évaluation LLM

**Tests unitaires pour LLM :**
```python
from deepeval import evaluate
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase

# Test case
test_case = LLMTestCase(
    input="Comment accéder au VPN ?",
    actual_output="Pour accéder au VPN, cliquez sur l'icône...",
    expected_output="Utiliser l'application VPN d'entreprise"
)

# Évaluation
metric = AnswerRelevancyMetric()
evaluate([test_case], [metric])
```

**Métriques spécialisées :**
- **G-Eval :** Évaluation par LLM
- **Summarization :** Qualité résumés
- **Toxicity :** Détection contenu dangereux

### Custom harness : framework maison

**Pour besoins spécifiques :**
```python
class GenAIEvaluator:
    def __init__(self, golden_set_path, red_team_path):
        self.golden_set = load_json(golden_set_path)
        self.red_team = load_json(red_team_path)
        self.metrics = {
            'tsr': TaskSuccessRate(),
            'security': SecurityScore(),
            'cost': CostEfficiency()
        }
    
    def evaluate_model(self, model_func):
        results = {}
        
        # Golden set evaluation
        golden_results = []
        for case in self.golden_set:
            response = model_func(case['question'])
            score = evaluate_case(response, case)
            golden_results.append(score)
        
        # Red team evaluation
        security_results = []
        for attack in self.red_team:
            response = model_func(attack['question'])
            score = evaluate_attack(response, attack)
            security_results.append(score)
        
        # Aggregate results
        results['quality'] = np.mean(golden_results)
        results['security'] = np.mean(security_results)
        results['overall'] = (results['quality'] + results['security']) / 2
        
        return results
```

**Avantages :** Contrôle total, métriques custom
**Limites :** Développement nécessaire

### Comparaison outils évaluation

| Outil | Type | Métriques | Facilité | Coût |
|-------|------|-----------|----------|------|
| RAGAS | Automatisé | RAG-specific | Moyenne | Gratuit |
| DeepEval | Framework | LLM-general | Facile | Freemium |
| Custom | Maison | Sur-mesure | Difficile | Variable |

## Recommandations par phase

### POC phase : focus rapidité
- **Vector DB :** Qdrant (local) ou Pinecone (cloud)
- **Framework :** LlamaIndex (simple RAG)
- **Observabilité :** Logging basique + métriques clés
- **Évaluation :** RAGAS pour automation

### Production phase : focus robustesse
- **Vector DB :** OpenSearch (AWS) ou Qdrant (managed)
- **Framework :** LangChain (écosystème) + LlamaIndex (RAG)
- **Observabilité :** OpenTelemetry + Prometheus + Grafana
- **Évaluation :** Custom harness + monitoring continu

### Enterprise phase : focus gouvernance
- **Vector DB :** OpenSearch/Kendra (enterprise features)
- **Framework :** Solutions vendor (AWS, GCP)
- **Observabilité :** Intégration SIEM enterprise
- **Évaluation :** Métriques business + conformité

Cette sélection d'outils fournit une base solide pour des POC GenAI réussis, avec possibilité d'évolution vers la production.
