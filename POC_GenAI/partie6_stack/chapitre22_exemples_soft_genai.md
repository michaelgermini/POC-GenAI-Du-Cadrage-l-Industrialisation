# Chapitre 22 : Exemples de soft GenAI (patterns techniques)

## Introduction

Au-delà des frameworks, voici des exemples concrets de composants logiciels réutilisables pour vos POC GenAI. Ces "soft patterns" accélèrent le développement et assurent la qualité.

## 22.1 RAG Gateway (API d'entreprise)

### Architecture du composant

**But :** API unifiée ingestion → embedding → recherche → prompt → réponse
**KPIs :** p95 latency < 500ms, coût/1k req < 0.5€, taux hallucination < 5%

### Structure code (FastAPI)

**Modèle de données :**
```python
from pydantic import BaseModel
from typing import List, Optional

class Document(BaseModel):
    id: str
    content: str
    metadata: dict
    embedding: Optional[List[float]] = None

class QueryRequest(BaseModel):
    question: str
    top_k: int = 5
    filters: Optional[dict] = None

class QueryResponse(BaseModel):
    answer: str
    sources: List[dict]
    confidence: float
    cost_cents: float
```

**API principale :**
```python
from fastapi import FastAPI, HTTPException
from qdrant_client import QdrantClient
import boto3
import time

app = FastAPI(title="RAG Gateway API")

# Clients
qdrant = QdrantClient(url="http://qdrant:6333")
bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

@app.post("/query", response_model=QueryResponse)
async def query_documents(request: QueryRequest):
    start_time = time.time()
    
    try:
        # 1. Embedding de la question
        question_embedding = await embed_text(request.question)
        
        # 2. Recherche vectorielle
        search_results = qdrant.search(
            collection_name="documents",
            query_vector=question_embedding,
            limit=request.top_k,
            query_filter=request.filters
        )
        
        # 3. Construction contexte
        context = "\n".join([
            f"Document {i+1}: {hit.payload['content']}"
            for i, hit in enumerate(search_results)
        ])
        
        # 4. Prompt engineering
        prompt = f"""
        Contexte documentaire :
        {context}
        
        Question : {request.question}
        
        Instructions :
        - Réponds de manière précise et concise
        - Cite les sources utilisées
        - Si pas assez d'information, dis-le clairement
        """
        
        # 5. LLM inference
        response = await call_bedrock(prompt)
        
        # 6. Calcul coût approximatif
        cost_cents = calculate_cost(
            input_tokens=len(prompt.split()),
            output_tokens=len(response.split())
        )
        
        # 7. Extraction sources
        sources = [
            {
                "document_id": hit.payload.get("id"),
                "title": hit.payload.get("title", "Unknown"),
                "score": hit.score,
                "content_preview": hit.payload["content"][:200] + "..."
            }
            for hit in search_results
        ]
        
        latency_ms = (time.time() - start_time) * 1000
        
        return QueryResponse(
            answer=response,
            sources=sources,
            confidence=max(hit.score for hit in search_results),
            cost_cents=cost_cents
        )
        
    except Exception as e:
        logger.error(f"Query failed: {str(e)}")
        raise HTTPException(status_code=500, detail="Internal server error")

async def embed_text(text: str) -> List[float]:
    """Génère embedding via Bedrock"""
    response = bedrock.invoke_model(
        modelId="amazon.titan-embed-text-v1",
        body=json.dumps({"inputText": text})
    )
    return json.loads(response['body'].read())['embedding']

async def call_bedrock(prompt: str) -> str:
    """Appel LLM Bedrock"""
    response = bedrock.invoke_model(
        modelId="anthropic.claude-3-sonnet-20240229-v1:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1000,
            "messages": [{"role": "user", "content": prompt}]
        })
    )
    return json.loads(response['body'].read())['content'][0]['text']

def calculate_cost(input_tokens: int, output_tokens: int) -> float:
    """Estimation coût Claude 3 Sonnet"""
    input_cost = (input_tokens / 1000) * 0.003  # $0.003/1k tokens
    output_cost = (output_tokens / 1000) * 0.015  # $0.015/1k tokens
    return (input_cost + output_cost) * 100  # cents
```

### Fonctionnalités avancées

**Cache sémantique :**
```python
from cachetools import TTLCache
import hashlib

cache = TTLCache(maxsize=1000, ttl=3600)  # 1h TTL

def get_cache_key(question: str, filters: dict) -> str:
    """Clé cache déterministe"""
    content = f"{question}_{json.dumps(filters, sort_keys=True)}"
    return hashlib.md5(content.encode()).hexdigest()

@app.post("/query")
async def cached_query(request: QueryRequest):
    cache_key = get_cache_key(request.question, request.filters or {})
    
    if cache_key in cache:
        return cache[cache_key]
    
    response = await query_documents(request)
    cache[cache_key] = response
    return response
```

**Rate limiting :**
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)

@app.middleware("http")
async def add_rate_limit_headers(request, call_next):
    response = await call_next(request)
    # Headers rate limit pour clients
    return response

@app.post("/query")
@limiter.limit("100/minute")
async def rate_limited_query(request: QueryRequest):
    return await query_documents(request)
```

### Déploiement Docker

**Dockerfile :**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**docker-compose.yml :**
```yaml
version: '3.8'
services:
  rag-gateway:
    build: .
    ports:
      - "8000:8000"
    environment:
      - QDRANT_URL=http://qdrant:6333
      - AWS_REGION=us-east-1
    depends_on:
      - qdrant
  
  qdrant:
    image: qdrant/qdrant
    ports:
      - "6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage

volumes:
  qdrant_data:
```

## 22.2 Policy / Guardrails Service

### Architecture service spécialisé

**But :** Filtre PII, règles allowed/blocked, redaction, classification, audit
**KPIs :** faux positifs < 5%, temps décision < 100ms

### Composants principaux

**PII Detection Engine :**
```python
import re
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

class PIIDetector:
    def __init__(self):
        self.analyzer = AnalyzerEngine()
        self.anonymizer = AnonymizerEngine()
    
    def detect_and_redact(self, text: str) -> tuple[str, list]:
        """
        Returns: (redacted_text, detected_entities)
        """
        # Analyse
        results = self.analyzer.analyze(
            text=text,
            language='fr'  # ou 'en'
        )
        
        # Redaction
        redacted = self.anonymizer.anonymize(
            text=text,
            analyzer_results=results
        )
        
        entities = [
            {
                "type": result.entity_type,
                "start": result.start,
                "end": result.end,
                "confidence": result.confidence_score
            }
            for result in results
        ]
        
        return redacted.text, entities

# Usage
detector = PIIDetector()
safe_text, pii_found = detector.detect_and_redact(user_input)
```

**Policy Engine :**
```python
class PolicyEngine:
    def __init__(self, rules_file: str):
        with open(rules_file) as f:
            self.rules = json.load(f)
    
    def check_compliance(self, text: str, context: dict) -> dict:
        """
        Returns: {"compliant": bool, "violations": [], "actions": []}
        """
        violations = []
        actions = []
        
        # Pattern matching
        for rule in self.rules['patterns']:
            if re.search(rule['pattern'], text, re.IGNORECASE):
                violations.append({
                    "rule": rule['name'],
                    "severity": rule['severity'],
                    "message": rule['message']
                })
                if rule['action'] == 'block':
                    actions.append('block')
                elif rule['action'] == 'redact':
                    actions.append('redact')
        
        # Context rules
        user_role = context.get('user_role', 'user')
        if user_role not in self.rules['allowed_roles']:
            violations.append({
                "rule": "unauthorized_role",
                "severity": "high",
                "message": f"Role {user_role} not authorized"
            })
            actions.append('block')
        
        return {
            "compliant": len([v for v in violations if v['severity'] == 'high']) == 0,
            "violations": violations,
            "actions": list(set(actions))
        }

# Configuration JSON
rules = {
    "patterns": [
        {
            "name": "no_passwords",
            "pattern": r"password|mot de passe|pwd",
            "severity": "high",
            "action": "block",
            "message": "Mentions interdites de mots de passe"
        },
        {
            "name": "no_credit_cards",
            "pattern": r"\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b",
            "severity": "high", 
            "action": "redact",
            "message": "Numéros de carte bancaire détectés"
        }
    ],
    "allowed_roles": ["admin", "user", "manager"],
    "blocked_topics": ["politics", "religion"]
}
```

### Service FastAPI intégré

**API complète :**
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Guardrails Service")

class GuardRequest(BaseModel):
    text: str
    context: dict = {}

class GuardResponse(BaseModel):
    safe_text: str
    compliant: bool
    violations: list
    actions: list
    processing_time_ms: float

pii_detector = PIIDetector()
policy_engine = PolicyEngine("rules.json")

@app.post("/guard", response_model=GuardResponse)
async def guard_content(request: GuardRequest):
    import time
    start_time = time.time()
    
    # PII detection et redaction
    safe_text, pii_entities = pii_detector.detect_and_redact(request.text)
    
    # Policy check
    policy_result = policy_engine.check_compliance(safe_text, request.context)
    
    # Compilation violations
    all_violations = pii_entities + policy_result['violations']
    
    # Actions recommandées
    actions = policy_result['actions']
    if pii_entities:
        actions.append('redact')
    
    processing_time = (time.time() - start_time) * 1000
    
    return GuardResponse(
        safe_text=safe_text if policy_result['compliant'] else "[CONTENT BLOCKED]",
        compliant=policy_result['compliant'],
        violations=all_violations,
        actions=actions,
        processing_time_ms=processing_time
    )
```

### Métriques et monitoring

**Dashboard Prometheus :**
```python
from prometheus_client import Counter, Histogram, Gauge

# Métriques
requests_total = Counter('guardrails_requests_total', 'Total requests')
processing_time = Histogram('guardrails_processing_seconds', 'Processing time')
violations_total = Counter('guardrails_violations_total', 'Total violations', ['type'])
false_positives = Counter('guardrails_false_positives_total', 'False positives')

@app.middleware("http")
async def metrics_middleware(request, call_next):
    requests_total.inc()
    with processing_time.time():
        response = await call_next(request)
    return response
```

## 22.3 Evaluator Harness

### Framework d'évaluation systématique

**But :** Runner de tests (golden set), scores, drift, regressions
**KPIs :** Score qualité version-to-version stable, détection drift < 1 jour

### Structure de test

**Test Case model :**
```python
from pydantic import BaseModel
from typing import List, Dict, Any

class TestCase(BaseModel):
    id: str
    question: str
    expected_answer: str
    context_tags: List[str] = []
    sensitivity: str = "normal"  # none/pii/secret
    acceptance_criteria: List[str] = []
    metadata: Dict[str, Any] = {}

class TestResult(BaseModel):
    test_case_id: str
    actual_answer: str
    score: float  # 0-1
    criteria_scores: Dict[str, float]
    latency_ms: float
    cost_cents: float
    timestamp: datetime
    model_version: str

class EvaluationReport(BaseModel):
    run_id: str
    timestamp: datetime
    model_version: str
    overall_score: float
    criteria_scores: Dict[str, float]
    test_results: List[TestResult]
    regression_alerts: List[str]
    performance_metrics: Dict[str, float]
```

### Evaluator principal

**Classe core :**
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor
import statistics
from datetime import datetime

class GenAIEvaluator:
    def __init__(self, test_cases_path: str, model_callable):
        self.test_cases = self.load_test_cases(test_cases_path)
        self.model_func = model_callable
        self.executor = ThreadPoolExecutor(max_workers=10)
    
    def load_test_cases(self, path: str) -> List[TestCase]:
        """Charge les cas de test depuis JSONL"""
        test_cases = []
        with open(path, 'r') as f:
            for line in f:
                data = json.loads(line.strip())
                test_cases.append(TestCase(**data))
        return test_cases
    
    async def evaluate_all(self) -> EvaluationReport:
        """Évaluation complète en parallèle"""
        run_id = f"eval_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
        
        # Exécution parallèles des tests
        tasks = []
        for test_case in self.test_cases:
            task = asyncio.get_event_loop().run_in_executor(
                self.executor, 
                self.evaluate_single, 
                test_case
            )
            tasks.append(task)
        
        results = await asyncio.gather(*tasks)
        
        # Agrégation résultats
        overall_score = statistics.mean([r.score for r in results])
        criteria_scores = self.aggregate_criteria(results)
        regression_alerts = self.detect_regressions(results)
        performance_metrics = self.calculate_performance(results)
        
        return EvaluationReport(
            run_id=run_id,
            timestamp=datetime.now(),
            model_version=self.get_model_version(),
            overall_score=overall_score,
            criteria_scores=criteria_scores,
            test_results=results,
            regression_alerts=regression_alerts,
            performance_metrics=performance_metrics
        )
    
    def evaluate_single(self, test_case: TestCase) -> TestResult:
        """Évaluation d'un cas individuel"""
        start_time = time.time()
        
        # Appel modèle
        actual_answer = self.model_func(test_case.question)
        
        # Scoring
        score = self.calculate_score(actual_answer, test_case)
        criteria_scores = self.evaluate_criteria(actual_answer, test_case)
        
        latency_ms = (time.time() - start_time) * 1000
        
        return TestResult(
            test_case_id=test_case.id,
            actual_answer=actual_answer,
            score=score,
            criteria_scores=criteria_scores,
            latency_ms=latency_ms,
            cost_cents=self.estimate_cost(actual_answer),
            timestamp=datetime.now(),
            model_version=self.get_model_version()
        )
    
    def calculate_score(self, answer: str, test_case: TestCase) -> float:
        """Score global 0-1 basé sur critères"""
        criteria_scores = self.evaluate_criteria(answer, test_case)
        return statistics.mean(criteria_scores.values())
    
    def evaluate_criteria(self, answer: str, test_case: TestCase) -> Dict[str, float]:
        """Évaluation par critère d'acceptation"""
        scores = {}
        
        for criterion in test_case.acceptance_criteria:
            # Scoring simplifié (en production : utiliser LLM judge)
            if self.check_criterion(answer, criterion):
                scores[criterion] = 1.0
            else:
                scores[criterion] = 0.0
        
        return scores
    
    def check_criterion(self, answer: str, criterion: str) -> bool:
        """Vérification simple d'un critère (regex)"""
        # En production : utiliser LLM ou règles plus sophistiquées
        criterion_lower = criterion.lower()
        answer_lower = answer.lower()
        
        # Mots clés présents
        if "doit contenir" in criterion_lower:
            required_words = criterion_lower.split("doit contenir")[1].strip()
            return all(word.strip() in answer_lower for word in required_words.split(","))
        
        # Pas de certains mots
        if "ne doit pas contenir" in criterion_lower:
            forbidden_words = criterion_lower.split("ne doit pas contenir")[1].strip()
            return not any(word.strip() in answer_lower for word in forbidden_words.split(","))
        
        return False  # Critère non reconnu
    
    def aggregate_criteria(self, results: List[TestResult]) -> Dict[str, float]:
        """Agrégation par critère"""
        all_criteria = set()
        for result in results:
            all_criteria.update(result.criteria_scores.keys())
        
        aggregated = {}
        for criterion in all_criteria:
            scores = [r.criteria_scores.get(criterion, 0) for r in results if criterion in r.criteria_scores]
            if scores:
                aggregated[criterion] = statistics.mean(scores)
        
        return aggregated
    
    def detect_regressions(self, results: List[TestResult]) -> List[str]:
        """Détection de régressions vs baseline"""
        alerts = []
        
        # Charger résultats précédents
        previous_results = self.load_previous_results()
        if not previous_results:
            return alerts
        
        # Comparer métriques clés
        current_avg_score = statistics.mean([r.score for r in results])
        previous_avg_score = statistics.mean([r.score for r in previous_results])
        
        if current_avg_score < previous_avg_score * 0.95:  # -5% regression
            alerts.append(".2f"        if len([r for r in results if r.latency_ms > 1000]) > len([r for r in previous_results if r.latency_ms > 1000]):
            alerts.append("Augmentation latence > 1s détectée")
        
        return alerts
    
    def calculate_performance(self, results: List[TestResult]) -> Dict[str, float]:
        """Métriques de performance"""
        latencies = [r.latency_ms for r in results]
        costs = [r.cost_cents for r in results]
        
        return {
            "avg_latency_ms": statistics.mean(latencies),
            "p95_latency_ms": statistics.quantiles(latencies, n=20)[18],  # 95e percentile
            "avg_cost_cents": statistics.mean(costs),
            "total_tests": len(results)
        }
    
    def estimate_cost(self, answer: str) -> float:
        """Estimation coût basée sur longueur"""
        # Approximation simple
        tokens = len(answer.split()) * 1.3  # tokens ≈ mots * 1.3
        return tokens * 0.00002  # ~0.002€/1k tokens
    
    def get_model_version(self) -> str:
        """Version du modèle testé"""
        # En production : récupérer depuis config ou API
        return "claude-3-sonnet-20240229"
    
    def load_previous_results(self) -> List[TestResult]:
        """Charger résultats d'évaluation précédente"""
        try:
            with open("previous_eval.json", 'r') as f:
                data = json.load(f)
                return [TestResult(**r) for r in data['test_results']]
        except:
            return []
```

### Usage et intégration CI/CD

**Script d'évaluation :**
```bash
#!/bin/bash
# evaluate_model.sh

# Configuration
MODEL_VERSION="claude-3-sonnet-20240229"
TEST_CASES="data/golden_set.jsonl"
OUTPUT_DIR="eval_results"

# Exécution
python -m evaluator \
    --model-version $MODEL_VERSION \
    --test-cases $TEST_CASES \
    --output-dir $OUTPUT_DIR

# Publication résultats
if [ -f "$OUTPUT_DIR/report.json" ]; then
    # Poster dans Slack/channel dédié
    curl -X POST -H 'Content-type: application/json' \
        --data @"$OUTPUT_DIR/report.json" \
        $SLACK_WEBHOOK_URL
    
    # Sauvegarder pour comparaisons futures
    cp "$OUTPUT_DIR/report.json" previous_eval.json
fi
```

**Intégration CI/CD :**
```yaml
# .github/workflows/evaluate.yml
name: Evaluate Model
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Run evaluation
        run: ./evaluate_model.sh
      
      - name: Comment PR
        uses: actions/github-script@v6
        if: github.event_name == 'pull_request'
        with:
          script: |
            const fs = require('fs');
            const report = JSON.parse(fs.readFileSync('eval_results/report.json', 'utf8'));
            
            const comment = `
            ## 🤖 Model Evaluation Results
            
            **Overall Score:** ${report.overall_score.toFixed(2)}
            **Tests Run:** ${report.test_results.length}
            **Avg Latency:** ${report.performance_metrics.avg_latency_ms.toFixed(0)}ms
            
            ### Regression Alerts
            ${report.regression_alerts.map(alert => `- ⚠️ ${alert}`).join('\n')}
            
            ### Top Criteria Scores
            ${Object.entries(report.criteria_scores)
              .sort(([,a], [,b]) => b - a)
              .slice(0, 5)
              .map(([criterion, score]) => `- ${criterion}: ${score.toFixed(2)}`)
              .join('\n')}
            `;
            
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: comment
            });
```

## 22.4 Streaming Inference Proxy

### Proxy pour inference temps réel

**But :** Proxy SSE/WebSocket, retry, timeouts, quotas, caching
**KPIs :** tokens/s stable, taux erreur < 1%, coût évité via cache 40%

### Architecture proxy

**FastAPI avec WebSocket :**
```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from starlette.responses import StreamingResponse
import asyncio
import json
import time
from typing import Dict, List
import aioredis

app = FastAPI()
redis = aioredis.from_url("redis://localhost")

class InferenceProxy:
    def __init__(self):
        self.active_connections: Dict[str, WebSocket] = {}
        self.request_counts: Dict[str, int] = {}
        self.cache = {}
    
    async def handle_streaming_request(self, websocket: WebSocket, request_data: dict):
        """Gestion requête streaming avec cache et quotas"""
        client_id = request_data.get("client_id", "anonymous")
        
        # Vérification quota
        if not await self.check_quota(client_id):
            await websocket.send_json({
                "error": "Quota exceeded",
                "retry_after": 3600
            })
            return
        
        # Cache check
        cache_key = self.get_cache_key(request_data)
        cached_response = await self.get_cached_response(cache_key)
        if cached_response:
            await self.stream_cached_response(websocket, cached_response)
            return
        
        # Inference avec retry
        response_data = await self.call_inference_with_retry(request_data)
        
        # Cache storage
        await self.cache_response(cache_key, response_data)
        
        # Streaming response
        await self.stream_response(websocket, response_data)
    
    async def check_quota(self, client_id: str) -> bool:
        """Vérification quota par client"""
        key = f"quota:{client_id}"
        current = await redis.get(key)
        if current is None:
            await redis.set(key, 1, ex=3600)  # 1h window
            return True
        
        current = int(current)
        if current >= 1000:  # 1000 req/h
            return False
        
        await redis.incr(key)
        return True
    
    def get_cache_key(self, request_data: dict) -> str:
        """Génération clé cache déterministe"""
        # Normaliser la requête pour cache
        normalized = {
            "prompt": request_data["prompt"][:1000],  # Limiter longueur
            "temperature": request_data.get("temperature", 0.7),
            "max_tokens": request_data.get("max_tokens", 100)
        }
        return hashlib.md5(json.dumps(normalized, sort_keys=True).encode()).hexdigest()
    
    async def get_cached_response(self, cache_key: str):
        """Récupération réponse cachée"""
        cached = await redis.get(f"cache:{cache_key}")
        if cached:
            return json.loads(cached)
        return None
    
    async def cache_response(self, cache_key: str, response_data: dict):
        """Mise en cache avec TTL"""
        await redis.set(
            f"cache:{cache_key}",
            json.dumps(response_data),
            ex=1800  # 30 min TTL
        )
    
    async def call_inference_with_retry(self, request_data: dict, max_retries: int = 3):
        """Appel inference avec retry et circuit breaker"""
        for attempt in range(max_retries):
            try:
                # Simulation appel Bedrock
                response = await self.call_bedrock_api(request_data)
                return response
            except Exception as e:
                if attempt == max_retries - 1:
                    raise e
                await asyncio.sleep(2 ** attempt)  # Exponential backoff
    
    async def call_bedrock_api(self, request_data: dict) -> dict:
        """Appel réel Bedrock avec streaming simulé"""
        # Simulation réponse streaming
        full_response = "Ceci est une réponse générée par l'IA..."
        tokens = full_response.split()
        
        response_data = {
            "id": f"chatcmpl-{int(time.time())}",
            "object": "chat.completion",
            "created": int(time.time()),
            "model": "claude-3-sonnet",
            "choices": [{
                "index": 0,
                "message": {"role": "assistant", "content": ""},
                "finish_reason": None
            }],
            "usage": {
                "prompt_tokens": len(request_data["prompt"].split()),
                "completion_tokens": len(tokens),
                "total_tokens": len(request_data["prompt"].split()) + len(tokens)
            }
        }
        
        return response_data
    
    async def stream_response(self, websocket: WebSocket, response_data: dict):
        """Streaming réponse en temps réel"""
        content = response_data["choices"][0]["message"]["content"]
        tokens = content.split()
        
        for i, token in enumerate(tokens):
            chunk = {
                "id": response_data["id"],
                "object": "chat.completion.chunk",
                "created": response_data["created"],
                "model": response_data["model"],
                "choices": [{
                    "index": 0,
                    "delta": {"content": token + " "},
                    "finish_reason": None if i < len(tokens) - 1 else "stop"
                }]
            }
            
            await websocket.send_json(chunk)
            await asyncio.sleep(0.05)  # Simulation latence réaliste
    
    async def stream_cached_response(self, websocket: WebSocket, cached_data: dict):
        """Streaming réponse cachée"""
        # Marquer comme cached
        cached_data["cached"] = True
        await websocket.send_json(cached_data)

proxy = InferenceProxy()

@app.websocket("/v1/chat/completions")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    
    try:
        while True:
            # Recevoir message
            data = await websocket.receive_json()
            
            # Traiter requête
            await proxy.handle_streaming_request(websocket, data)
            
    except WebSocketDisconnect:
        # Nettoyage connexion
        pass

@app.get("/metrics")
async def get_metrics():
    """Métriques Prometheus"""
    return {
        "active_connections": len(proxy.active_connections),
        "cache_hit_ratio": await proxy.get_cache_hit_ratio(),
        "avg_response_time": await proxy.get_avg_response_time(),
        "error_rate": await proxy.get_error_rate()
    }
```

### Métriques et monitoring

**Métriques clés :**
- **Throughput :** tokens/seconde
- **Latence :** p50/p95/p99
- **Cache hit rate :** % requêtes servies par cache
- **Error rate :** % requêtes échouées
- **Quota usage :** par client

**Monitoring avancé :**
```python
import psutil
from prometheus_client import Gauge, Counter, Histogram

# Métriques système
cpu_usage = Gauge('proxy_cpu_usage_percent', 'CPU usage percentage')
memory_usage = Gauge('proxy_memory_usage_bytes', 'Memory usage in bytes')

# Métriques applicatives  
requests_total = Counter('proxy_requests_total', 'Total requests', ['method', 'endpoint'])
request_duration = Histogram('proxy_request_duration_seconds', 'Request duration', ['method'])
cache_hits = Counter('proxy_cache_hits_total', 'Cache hits')
cache_misses = Counter('proxy_cache_misses_total', 'Cache misses')
active_connections = Gauge('proxy_active_connections', 'Active WebSocket connections')

def update_system_metrics():
    """Mise à jour métriques système"""
    cpu_usage.set(psutil.cpu_percent())
    memory_usage.set(psutil.virtual_memory().used)

# Background task
@app.on_event("startup")
async def startup_event():
    import asyncio
    asyncio.create_task(metrics_updater())

async def metrics_updater():
    while True:
        update_system_metrics()
        await asyncio.sleep(15)  # Update every 15s
```

## 22.5 Feature Store léger

### Stockage de features contextuelles

**But :** Servir features/contexte rapidement
**KPIs :** hit-rate cache 90%, latence p95 < 10ms

### Architecture simple

**Redis + PostgreSQL :**
```python
import asyncpg
import aioredis
from typing import Dict, Any, Optional

class FeatureStore:
    def __init__(self):
        self.redis = aioredis.from_url("redis://localhost")
        self.pg_pool = None
    
    async def init_db(self):
        """Initialisation pool PostgreSQL"""
        self.pg_pool = await asyncpg.create_pool(
            user='user', password='password',
            database='features', host='localhost'
        )
    
    async def get_user_features(self, user_id: str) -> Optional[Dict[str, Any]]:
        """Récupération features utilisateur avec cache"""
        cache_key = f"user_features:{user_id}"
        
        # Cache L1 (Redis)
        cached = await self.redis.get(cache_key)
        if cached:
            return json.loads(cached)
        
        # Cache L2 (PostgreSQL)
        async with self.pg_pool.acquire() as conn:
            row = await conn.fetchrow("""
                SELECT features FROM user_features 
                WHERE user_id = $1 AND updated_at > NOW() - INTERVAL '24 hours'
            """, user_id)
            
            if row:
                features = dict(row['features'])
                # Mise en cache
                await self.redis.set(cache_key, json.dumps(features), ex=3600)
                return features
        
        return None
    
    async def update_user_features(self, user_id: str, features: Dict[str, Any]):
        """Mise à jour features"""
        async with self.pg_pool.acquire() as conn:
            await conn.execute("""
                INSERT INTO user_features (user_id, features, updated_at)
                VALUES ($1, $2, NOW())
                ON CONFLICT (user_id) 
                DO UPDATE SET features = $2, updated_at = NOW()
            """, user_id, json.dumps(features))
        
        # Invalidation cache
        await self.redis.delete(f"user_features:{user_id}")
    
    async def get_context_features(self, context_type: str, context_id: str) -> Optional[Dict[str, Any]]:
        """Features contextuelles (document, session, etc.)"""
        cache_key = f"context:{context_type}:{context_id}"
        
        cached = await self.redis.get(cache_key)
        if cached:
            return json.loads(cached)
        
        # Récupération DB
        async with self.pg_pool.acquire() as conn:
            row = await conn.fetchrow("""
                SELECT features FROM context_features 
                WHERE context_type = $1 AND context_id = $2
            """, context_type, context_id)
            
            if row:
                features = dict(row['features'])
                await self.redis.set(cache_key, json.dumps(features), ex=1800)
                return features
        
        return None
```

### Schema base de données

**Tables principales :**
```sql
-- Features utilisateurs
CREATE TABLE user_features (
    user_id VARCHAR(255) PRIMARY KEY,
    features JSONB NOT NULL,
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Features contextuelles
CREATE TABLE context_features (
    context_type VARCHAR(50) NOT NULL,
    context_id VARCHAR(255) NOT NULL,
    features JSONB NOT NULL,
    updated_at TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (context_type, context_id)
);

-- Métriques accès
CREATE TABLE feature_access_log (
    id SERIAL PRIMARY KEY,
    user_id VARCHAR(255),
    context_type VARCHAR(50),
    context_id VARCHAR(255),
    feature_keys TEXT[],
    access_time TIMESTAMP DEFAULT NOW(),
    hit_cache BOOLEAN DEFAULT FALSE
);

-- Index pour performance
CREATE INDEX idx_user_features_updated ON user_features(updated_at);
CREATE INDEX idx_context_features_type_id ON context_features(context_type, context_id);
```

### API REST

**Endpoints :**
```python
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Feature Store API")

feature_store = FeatureStore()

@app.on_event("startup")
async def startup():
    await feature_store.init_db()

@app.get("/users/{user_id}/features")
async def get_user_features(user_id: str):
    features = await feature_store.get_user_features(user_id)
    if not features:
        raise HTTPException(status_code=404, detail="User features not found")
    return features

@app.put("/users/{user_id}/features")
async def update_user_features(user_id: str, features: Dict[str, Any]):
    await feature_store.update_user_features(user_id, features)
    return {"status": "updated"}

@app.get("/context/{context_type}/{context_id}/features")
async def get_context_features(context_type: str, context_id: str):
    features = await feature_store.get_context_features(context_type, context_id)
    if not features:
        raise HTTPException(status_code=404, detail="Context features not found")
    return features
```

## 22.6 Agent Tool-Runner sécurisé

### Exécution d'actions avec garde-fous

**But :** Exécuter tools avec permissions strictes + audit
**KPIs :** surface d'attaque minimale, temps exécution < 5s, conformité 100%

### Architecture sandbox

**Python sandboxing :**
```python
import subprocess
import resource
import signal
import os
from typing import Dict, List, Any
import json

class SecureToolRunner:
    def __init__(self):
        self.allowed_tools = self.load_allowed_tools()
        self.audit_log = []
    
    def load_allowed_tools(self) -> Dict[str, Dict[str, Any]]:
        """Catalogue des tools autorisés"""
        return {
            "send_email": {
                "description": "Envoi email sécurisé",
                "parameters": {
                    "to": {"type": "string", "required": True},
                    "subject": {"type": "string", "required": True},
                    "body": {"type": "string", "required": True}
                },
                "permissions": ["email_send"],
                "timeout": 30,
                "max_output_size": 1024
            },
            "get_weather": {
                "description": "Récupération météo",
                "parameters": {
                    "location": {"type": "string", "required": True}
                },
                "permissions": ["api_external"],
                "timeout": 10,
                "max_output_size": 512
            },
            "calculate": {
                "description": "Calcul mathématique simple",
                "parameters": {
                    "expression": {"type": "string", "required": True}
                },
                "permissions": ["compute_basic"],
                "timeout": 5,
                "max_output_size": 256
            }
        }
    
    async def execute_tool(self, tool_name: str, parameters: Dict[str, Any], 
                          user_permissions: List[str]) -> Dict[str, Any]:
        """
        Exécution tool avec sécurité et audit
        """
        # Validation tool existe
        if tool_name not in self.allowed_tools:
            raise ValueError(f"Tool '{tool_name}' not allowed")
        
        tool_config = self.allowed_tools[tool_name]
        
        # Validation permissions
        required_perms = set(tool_config["permissions"])
        user_perms = set(user_permissions)
        if not required_perms.issubset(user_perms):
            missing = required_perms - user_perms
            raise PermissionError(f"Missing permissions: {missing}")
        
        # Validation paramètres
        self.validate_parameters(parameters, tool_config["parameters"])
        
        # Log audit
        audit_entry = {
            "timestamp": datetime.now().isoformat(),
            "tool": tool_name,
            "parameters": parameters,
            "user_permissions": user_permissions,
            "status": "starting"
        }
        self.audit_log.append(audit_entry)
        
        try:
            # Exécution avec limites
            result = await self.run_with_limits(
                tool_name, parameters, tool_config
            )
            
            # Log succès
            audit_entry["status"] = "success"
            audit_entry["result"] = result
            
            return {
                "success": True,
                "result": result,
                "execution_time": result.get("execution_time", 0)
            }
            
        except Exception as e:
            # Log erreur
            audit_entry["status"] = "error"
            audit_entry["error"] = str(e)
            
            return {
                "success": False,
                "error": str(e),
                "tool": tool_name
            }
    
    def validate_parameters(self, params: Dict[str, Any], schema: Dict[str, Any]):
        """Validation paramètres selon schéma"""
        for param_name, param_config in schema.items():
            if param_config.get("required", False) and param_name not in params:
                raise ValueError(f"Missing required parameter: {param_name}")
            
            if param_name in params:
                param_value = params[param_name]
                expected_type = param_config["type"]
                
                # Validation type
                if expected_type == "string" and not isinstance(param_value, str):
                    raise TypeError(f"Parameter {param_name} must be string")
                
                # Sanitization
                if expected_type == "string":
                    params[param_name] = self.sanitize_string(param_value)
    
    def sanitize_string(self, s: str) -> str:
        """Sanitization basique"""
        # Supprimer caractères dangereux
        import re
        s = re.sub(r'[<>]', '', s)  # Pas de HTML
        s = s.strip()
        return s[:1000]  # Limiter longueur
    
    async def run_with_limits(self, tool_name: str, parameters: Dict[str, Any], 
                             config: Dict[str, Any]) -> Dict[str, Any]:
        """Exécution avec limites de ressources"""
        import asyncio
        
        # Créer tâche avec timeout
        task = asyncio.create_task(
            self.execute_tool_impl(tool_name, parameters)
        )
        
        try:
            result = await asyncio.wait_for(
                task, 
                timeout=config["timeout"]
            )
            
            # Vérifier taille output
            output_size = len(json.dumps(result))
            if output_size > config["max_output_size"]:
                raise ValueError(f"Output too large: {output_size} bytes")
            
            result["execution_time"] = time.time() - task.get_loop().time()
            return result
            
        except asyncio.TimeoutError:
            task.cancel()
            raise TimeoutError(f"Tool {tool_name} timed out after {config['timeout']}s")
    
    async def execute_tool_impl(self, tool_name: str, parameters: Dict[str, Any]) -> Dict[str, Any]:
        """Implémentation réelle des tools"""
        
        if tool_name == "send_email":
            return await self.send_secure_email(
                parameters["to"],
                parameters["subject"], 
                parameters["body"]
            )
            
        elif tool_name == "get_weather":
            return await self.get_weather_data(parameters["location"])
            
        elif tool_name == "calculate":
            return self.safe_calculate(parameters["expression"])
            
        else:
            raise ValueError(f"Unknown tool: {tool_name}")
    
    async def send_secure_email(self, to: str, subject: str, body: str) -> Dict[str, Any]:
        """Envoi email avec validation"""
        # Validation adresse
        if not self.is_valid_email(to):
            raise ValueError("Invalid email address")
        
        # Simulation envoi (remplacer par vrai client email)
        await asyncio.sleep(0.1)  # Simulation
        
        return {
            "status": "sent",
            "to": to,
            "subject": subject[:50] + "..." if len(subject) > 50 else subject
        }
    
    async def get_weather_data(self, location: str) -> Dict[str, Any]:
        """Récupération données météo (API externe)"""
        # Simulation appel API
        await asyncio.sleep(0.2)
        
        return {
            "location": location,
            "temperature": 22.5,
            "condition": "sunny",
            "humidity": 65
        }
    
    def safe_calculate(self, expression: str) -> Dict[str, Any]:
        """Calcul sécurisé (pas d'éval direct)"""
        import ast
        import operator
        
        # Parser sécurisé
        try:
            tree = ast.parse(expression, mode='eval')
            result = self.safe_eval(tree)
            return {"result": result}
        except:
            raise ValueError("Invalid mathematical expression")
    
    def safe_eval(self, node):
        """Évaluation sécurisée d'AST"""
        if isinstance(node, ast.Expression):
            return self.safe_eval(node.body)
        elif isinstance(node, ast.BinOp):
            left = self.safe_eval(node.left)
            right = self.safe_eval(node.right)
            if isinstance(node.op, ast.Add):
                return left + right
            elif isinstance(node.op, ast.Sub):
                return left - right
            elif isinstance(node.op, ast.Mult):
                return left * right
            elif isinstance(node.op, ast.Div):
                return left / right
        elif isinstance(node, ast.Num):
            return node.n
        else:
            raise ValueError("Unsupported operation")
    
    def is_valid_email(self, email: str) -> bool:
        """Validation email basique"""
        import re
        pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        return bool(re.match(pattern, email))
    
    def get_audit_log(self) -> List[Dict[str, Any]]:
        """Récupération log audit"""
        return self.audit_log.copy()
    
    def clear_audit_log(self):
        """Nettoyage log (pour tests)"""
        self.audit_log.clear()
```

### Intégration avec agent IA

**Agent sécurisé :**
```python
from typing import List, Dict, Any

class SecureAgent:
    def __init__(self, tool_runner: SecureToolRunner, llm_client):
        self.tool_runner = tool_runner
        self.llm = llm_client
        self.conversation_history = []
    
    async def process_request(self, user_request: str, user_permissions: List[str]) -> str:
        """Traitement requête avec tools sécurisés"""
        
        # Prompt pour agent
        prompt = f"""
        Tu es un assistant qui peut utiliser des tools sécurisés.
        
        Tools disponibles:
        - send_email: Envoi email (to, subject, body)
        - get_weather: Météo (location)  
        - calculate: Calcul (expression)
        
        Réponds à: {user_request}
        
        Si tu as besoin d'un tool, réponds avec: TOOL: nom_tool(paramètres)
        Sinon, réponds normalement.
        """
        
        # Appel LLM
        response = await self.llm.generate(prompt)
        
        # Parsing réponse
        if response.startswith("TOOL:"):
            # Extraction tool call
            tool_call = response[5:].strip()  # Enlever "TOOL:"
            
            try:
                # Parsing simple (en prod: utiliser parsing robuste)
                tool_name, params_str = tool_call.split("(", 1)
                params_str = params_str.rstrip(")")
                
                # Parsing paramètres (simplifié)
                params = {}
                if params_str:
                    for param in params_str.split(","):
                        key, value = param.split("=", 1)
                        params[key.strip()] = value.strip().strip('"')
                
                # Exécution tool sécurisée
                tool_result = await self.tool_runner.execute_tool(
                    tool_name.strip(), 
                    params, 
                    user_permissions
                )
                
                if tool_result["success"]:
                    final_response = f"Action exécutée: {tool_result['result']}"
                else:
                    final_response = f"Erreur: {tool_result['error']}"
                    
            except Exception as e:
                final_response = f"Erreur parsing tool call: {str(e)}"
        
        else:
            # Réponse normale
            final_response = response
        
        return final_response
```

### Métriques et sécurité

**Monitoring sécurité :**
```python
from prometheus_client import Counter, Histogram

tool_executions = Counter('agent_tool_executions_total', 'Tool executions', ['tool_name', 'status'])
tool_execution_time = Histogram('agent_tool_execution_seconds', 'Tool execution time', ['tool_name'])
security_violations = Counter('agent_security_violations_total', 'Security violations', ['type'])

# Dans execute_tool
@tool_executions.labels(tool_name=tool_name, status="success").inc()
@tool_execution_time.labels(tool_name=tool_name).observe(execution_time)
```

Ces exemples constituent une boîte à outils complète pour construire des POC GenAI robustes, sécurisés et maintenables.
