# Chapitre 9 : Architecture POC "prod-ready"

## 9.1 UI légère (web ou CLI)

### Interface minimaliste efficace

**Champ question central :**
- Texte area avec placeholder explicite
- Auto-resize selon contenu
- Support markdown pour formatage

**Mode brouillon :**
- Sauvegarde automatique locale
- Récupération en cas de refresh
- Historique des questions

**Bouton copier :**
- One-click copy réponse
- Format texte propre
- Toast de confirmation

### Exemples d'implémentation

**Streamlit (recommandé POC) :**
```python
import streamlit as st

question = st.text_area("Votre question :", height=100)
if st.button("Demander"):
    response = ask_ai(question)
    st.markdown(response)
    if st.button("📋 Copier"):
        st.write("Copié !")
```

**Gradio (alternative) :**
- Interface drag-and-drop
- Thèmes personnalisables
- Intégration facile

## 9.2 API (endpoints essentiels)

### Endpoints REST standard

**`/health` :**
- GET simple pour monitoring
- Retourne `{"status": "healthy", "version": "1.0.0"}`
- Uptime et métriques de base

**`/ask` ou `/chat` :**
- POST `{"question": "text", "context": {...}}`
- Retourne réponse structurée
- Streaming optionnel (SSE/WebSocket)

**`/embed` :**
- POST `{"text": "content"}`
- Retourne vector embedding
- Cache automatique

**`/search` :**
- POST `{"query": "text", "top_k": 5}`
- Retourne chunks pertinents
- Scores de similarité

**`/sources` :**
- GET `/{question_id}`
- Retourne sources utilisées
- Métadonnées complètes

**`/metrics` :**
- GET pour KPIs temps réel
- Latence, coût, taux succès
- Historique 24h

### Sécurité API

**Authentification :**
- API keys ou JWT
- Rate limiting (100 req/min/user)
- CORS configuré

**Validation :**
- Input sanitization
- Longueur max (1000 chars)
- Types de contenu autorisés

## 9.3 Pipeline RAG complet

### Architecture standard

```
Query → Preprocessing → Retrieval → Reranking → Generation → Post-checks → Response
```

**Preprocessing :**
- PII detection et masking
- Query expansion (synonymes)
- Intent classification

**Retrieval (top-k) :**
- Embedding query (384-768 dim)
- Recherche vectorielle (cosine similarity)
- Filtrage metadata (date, type, sensibilité)

**Reranking :**
- Réordonnancement sémantique
- Boost documents récents/fiables
- Top 3-5 chunks finaux

**Prompt engineering :**
- Contexte structuré
- Instructions sécurité
- Format réponse attendu

**LLM inference :**
- Température 0.1 (consistance)
- Max tokens 1000
- Stop sequences

**Post-checks :**
- Validation citations
- PII leak detection
- Policy compliance

## 9.4 Composants techniques

### Base vectorielle

**Qdrant :**
- Open-source, performant
- Filtering avancé
- Persistence disque
- API REST/GRPC

**OpenSearch :**
- Elasticsearch-compatible
- KNN search
- Scalabilité entreprise
- Intégration AWS

**Pinecone :**
- Managed service
- Multi-régions
- Backup automatique
- SDKs complets

### Provider LLM

**AWS Bedrock :**
- Modèles variés (Claude, Titan)
- Sécurité enterprise
- Pay-as-you-go
- Conformité RGPD

**OpenAI :**
- GPT-4 performance
- API stable
- Fine-tuning possible
- Global availability

**SageMaker :**
- Modèles custom
- Contrôle total
- Intégration AWS
- Coût optimisé

### Cache et stockage

**Redis :**
- Cache réponses (TTL 24h)
- Session utilisateur
- Métriques temps réel
- Persistance optionnelle

**S3/PostgreSQL :**
- Documents source
- Métadonnées
- Historique conversations
- Logs structurés

## 9.5 Versioning (prompts, données, modèles)

### Version prompt

**Format :** `v1.2.3_20231201`
- Majeur: changements breaking
- Mineur: améliorations
- Patch: corrections

**Stockage :** Git + artifacts
**Tracking :** Hash dans logs

### Version index

**Rebuild périodique :**
- Quotidien pour contenu dynamique
- Hebdomadaire pour docs stables
- Version tag dans metadata

**Migration :** Tests régression avant déploiement

### Version modèle

**Bedrock :** Version explicite (claude-3-sonnet-20240229)
**OpenAI :** gpt-4-1106-preview
**Custom :** Hash du modèle entraîné

## 9.6 Dépendances, secrets, environnements

### Gestion dépendances

**Python :**
```txt
# requirements.txt
langchain==0.1.0
qdrant-client==1.6.0
streamlit==1.28.0
boto3==1.34.0
```

**Node.js (si frontend) :**
```json
{
  "dependencies": {
    "express": "^4.18.0",
    "openai": "^4.0.0"
  }
}
```

### Secrets management

**AWS :** Systems Manager Parameter Store / Secrets Manager
**Local :** .env files (gitignore)
**Code :** Jamais en dur, toujours variables d'environnement

### Environnements

**DEV :** Modèles petits, données test
**STAGING :** Prod-like, monitoring complet
**PROD :** Haute disponibilité, sécurité max

**Configuration :**
```python
config = {
    'dev': {'model': 'claude-instant', 'top_k': 3},
    'prod': {'model': 'claude-3-sonnet', 'top_k': 8}
}
```

Cette architecture "prod-ready" facilite la transition POC → production sans refonte complète.
