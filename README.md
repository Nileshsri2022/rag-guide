# RAG System - Complete Learning Guide

> **Learn to build production-ready Retrieval Augmented Generation systems from scratch**

A comprehensive course on building RAG (Retrieval Augmented Generation) systems, from fundamental concepts to real-world applications. Master embeddings, vector databases, similarity search, and advanced retrieval techniques.

---

## 🎯 What You'll Build

By the end of this course, you'll have:
- ✅ Deep understanding of RAG architecture and components
- ✅ Working knowledge of embeddings and vector databases
- ✅ Hands-on experience with OpenAI, Supabase, and Cohere APIs
- ✅ Production-ready RAG system with advanced techniques
- ✅ Real-world application integrating all concepts

---

## 📚 Course Structure

### **Section 1: Learning the Basics**
Conceptual foundation covering:
- What is RAG and why it matters
- How embeddings encode semantic information
- Vector databases and PG Vector
- Similarity search fundamentals
- Basic prompting techniques

### **Section 2: Build End-to-End RAG System**
Hands-on implementation:
- Database schema design with Drizzle ORM
- Embedding generation with OpenAI
- Data upload pipeline
- Basic retrieval with cosine similarity
- **Advanced Techniques:**
  - Query optimization
  - Document re-ranking
  - Metadata filtering
  - Text splitting strategies

### **Section 3: Real-World Project**
Full-stack application:
- Frontend UI design
- Backend RAG integration
- Production deployment
- Performance optimization

---

## 🚀 Quick Start

### Prerequisites

1. **API Keys** (sign up for free/low-cost tiers):
   - [OpenAI API](https://platform.openai.com/) - $1-2 credit sufficient
   - [Supabase](https://supabase.com/) - Free tier works
   - [Cohere](https://cohere.com/) - Free tier available

2. **Development Tools**:
   - Node.js (v18+)
   - Git
   - Code editor ([Cursor](https://cursor.sh/) recommended)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd rag-mckay

# Navigate to your working directory
cd sections/create-a-rag-system/your-code

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
```

### Environment Setup

Edit `.env.local` with your API keys:

```env
OPENAI_API_KEY=sk-...
DATABASE_URL=postgresql://user:password@host:port/database
COHERE_API_KEY=...
```

**Getting your Supabase DATABASE_URL:**
1. Create new project at [supabase.com](https://supabase.com)
2. Go to Project Settings → Database
3. Copy "Connection string" (URI format)
4. Replace `[YOUR-PASSWORD]` with your database password

### Run Your First RAG Query

```bash
# Generate embeddings
npx tsx 1-generate-embeddings.ts

# Upload sample data
npx tsx 2-upload-data.ts

# Test retrieval
npx tsx 3-retrieve-data.ts
```

---

## 🏗️ Technology Stack

### Core Components

| Component | Technology | Why? |
|-----------|-----------|------|
| **Embeddings** | OpenAI text-embedding-3-small | Industry standard, cost-effective |
| **Vector DB** | PostgreSQL + PG Vector | Familiar SQL + vector capabilities |
| **ORM** | Drizzle | Type-safe, excellent DX |
| **Query Optimization** | GPT-4o-mini | Fast, cheap keyword extraction |
| **Re-ranking** | Cohere rerank-v3 | Specialized relevance scoring |

### Why PostgreSQL + PG Vector?

**Advantages:**
- ✅ Leverage existing SQL knowledge
- ✅ Combine relational + vector data
- ✅ Cost-effective for most use cases
- ✅ Easy migration path to scale
- ✅ Strong open-source ecosystem

**Alternatives:**
- **Pinecone**: Dedicated vector DB, better for 10M+ vectors
- **Weaviate**: Open-source, good for complex schemas
- **Chroma**: Lightweight, great for prototyping

**Rule of thumb:** Start with PG Vector, migrate only if you hit scale limits.

---

## 💰 Cost Breakdown

### Per 1,000 Queries (Typical Usage)

| Operation | Cost | Notes |
|-----------|------|-------|
| Query embedding | $0.001 | OpenAI text-embedding-3-small |
| Query optimization | $0.01 | GPT-4o-mini |
| Document re-ranking | $0.10 | Cohere rerank API |
| Answer generation | $0.10-1.00 | Depends on model (GPT-4o vs GPT-4) |
| **Total** | **~$0.21-1.11** | **$0.0002-0.001 per query** |

### One-Time Setup Costs

- **Embedding 10,000 documents** (~500 tokens each): ~$0.05
- **Database**: Free (Supabase) to $25/month (dedicated)

**💡 Tip:** Use GPT-4o-mini for most tasks, upgrade to GPT-4 only when reasoning quality matters.

---

## 📖 Key Concepts Explained

### What are Embeddings?

Embeddings convert text into numerical vectors that capture semantic meaning:

```
"elephant" → [0.234, -0.891, 0.445, ..., 0.123]  (256 numbers)
"mammoth"  → [0.221, -0.876, 0.438, ..., 0.119]  (similar numbers!)
"car"      → [-0.543, 0.234, -0.891, ..., 0.876] (different numbers)
```

**Key insight:** Similar concepts have similar number patterns.

### How Similarity Search Works

1. **Embed your query**: "Tell me about elephants"
2. **Calculate distances**: Compare query embedding to all stored embeddings
3. **Rank by similarity**: Cosine similarity scores (0-1, higher = more similar)
4. **Return top matches**: Get most relevant documents

### RAG Pipeline Flow

```
User Query
    ↓
Query Optimization (GPT-4o-mini)
    ↓
Generate Embedding (OpenAI)
    ↓
Similarity Search (PostgreSQL)
    ↓
Re-rank Results (Cohere)
    ↓
Build Context
    ↓
Generate Answer (GPT-4o)
    ↓
Return Response + Sources
```

---

## 🛠️ Project Structure

```
your-code/
├── db/
│   ├── schema/
│   │   └── facts-schema.ts      # Table definitions with vector column
│   └── index.ts                  # Database connection
├── 0-api-clients.ts              # OpenAI & Cohere setup
├── 1-generate-embeddings.ts      # Embedding generation
├── 2-upload-data.ts              # Data ingestion pipeline
├── 3-retrieve-data.ts            # Basic similarity search
├── 4-optimize-query.ts           # Query keyword extraction
├── 5-rerank-documents.ts         # Cohere re-ranking
├── 6-metadata-filtering.ts       # Advanced filtering
├── drizzle.config.ts             # ORM configuration
├── .env.local                    # API keys (gitignored)
└── package.json                  # Dependencies
```

---

## 🎓 Learning Path

### Beginner Track (Section 1)
**Time:** 2-3 hours  
**Goal:** Understand concepts without coding

1. Watch conceptual videos
2. Review code examples in `reference-code/`
3. Experiment with embeddings playground
4. Read OpenAI/Supabase documentation

### Intermediate Track (Section 2)
**Time:** 6-8 hours  
**Goal:** Build working RAG system

1. Set up environment and APIs
2. Code along with tutorials in `your-code/`
3. Test each component individually
4. Combine into complete pipeline
5. Experiment with different parameters

### Advanced Track (Section 3)
**Time:** 10-15 hours  
**Goal:** Production-ready application

1. Design full-stack architecture
2. Build frontend interface
3. Optimize for performance
4. Add monitoring and logging
5. Deploy to production

---

## 🔧 Common Issues & Solutions

### "Dimension mismatch" error
**Problem:** Embedding dimensions don't match database schema  
**Solution:** Ensure both use 256 dimensions:
```typescript
// In generate-embeddings.ts
dimensions: 256

// In facts-schema.ts
embedding: vector('embedding', { dimensions: 256 })
```

### Slow similarity search
**Problem:** Missing or incorrect index  
**Solution:** Verify HNSW index exists:
```sql
CREATE INDEX embedding_idx ON facts 
USING hnsw (embedding vector_cosine_ops);
```

### Poor retrieval results
**Checklist:**
- [ ] Is minimum similarity too high? (try 0.2-0.3)
- [ ] Are you using query optimization?
- [ ] Is your data properly embedded?
- [ ] Try re-ranking with Cohere

### API rate limits
**Solution:** Implement exponential backoff:
```typescript
async function withRetry(fn, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await sleep(2 ** i * 1000); // 1s, 2s, 4s
    }
  }
}
```

---

## 📊 Performance Optimization

### Embedding Dimensions

| Dimensions | Storage | Speed | Accuracy | Cost |
|------------|---------|-------|----------|------|
| 256 | 1x | Fast | Good | Low |
| 512 | 2x | Medium | Better | Medium |
| 1536 | 6x | Slow | Best | High |

**Recommendation:** Start with 256, increase only if accuracy is critical.

### Retrieval Tuning

```typescript
// Fast but less accurate
{ limit: 5, minSimilarity: 0.4 }

// Balanced
{ limit: 10, minSimilarity: 0.3 }

// Comprehensive but slower
{ limit: 20, minSimilarity: 0.2 }
```

### Caching Strategy

```typescript
// Cache frequent queries
const cache = new Map();

async function cachedRetrieve(query) {
  if (cache.has(query)) return cache.get(query);
  const results = await retrieveData(query);
  cache.set(query, results);
  return results;
}
```

---

## 🚢 Production Checklist

### Before Deployment

- [ ] Environment variables secured (not in code)
- [ ] API keys have spending limits set
- [ ] Database has proper indexes
- [ ] Error handling and logging implemented
- [ ] Rate limiting on user-facing endpoints
- [ ] Input sanitization (prevent injection)
- [ ] Monitoring and alerts configured

### Scaling Considerations

**< 10K documents:** Current setup is perfect  
**10K-100K documents:** Optimize index, consider caching  
**100K-1M documents:** Dedicated PostgreSQL instance  
**1M+ documents:** Evaluate dedicated vector DB (Pinecone, Weaviate)

### Monitoring Metrics

- Query latency (p50, p95, p99)
- Similarity score distribution
- API error rates
- Database query performance
- Cost per query

---

## 🎯 Next Steps

### After Completing the Course

1. **Build Your Own RAG App**
   - Choose a domain (customer support, documentation, research)
   - Gather your own dataset
   - Implement custom chunking strategy
   - Deploy and iterate

2. **Explore Advanced Techniques**
   - Hybrid search (keyword + semantic)
   - Multi-query retrieval
   - Parent-child chunking
   - Hypothetical Document Embeddings (HyDE)

3. **Experiment with Models**
   - Try Cohere embeddings
   - Compare GPT-4 vs Claude for generation
   - Test open-source models (Llama, Mistral)

4. **Contribute to Community**
   - Share your learnings
   - Build example projects
   - Help others troubleshoot

---

## 📚 Additional Resources

### Official Documentation
- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [PG Vector GitHub](https://github.com/pgvector/pgvector)
- [Supabase Vector Guide](https://supabase.com/docs/guides/ai)
- [Cohere Rerank API](https://docs.cohere.com/reference/rerank)
- [Drizzle ORM](https://orm.drizzle.team/)

### Learning Materials
- [Pinecone Learning Center](https://www.pinecone.io/learn/)
- [LangChain RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/)
- [Weaviate RAG Guide](https://weaviate.io/developers/weaviate/tutorials/rag)

### Community
- [OpenAI Developer Forum](https://community.openai.com/)
- [r/MachineLearning](https://reddit.com/r/MachineLearning)
- [Supabase Discord](https://discord.supabase.com/)

---

## 🤝 Contributing

Found an issue or have an improvement? Contributions welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is for educational purposes. Check individual API providers for their terms of service.

---

## 💬 Support

**Questions?** 
- Check the troubleshooting section above
- Review reference code in `reference-code/` folder
- Consult the [implementation plan](./implementation_plan.md)

**Happy building! 🚀**

---

*Last updated: 2025-11-28*
