# SEO Audit — bronks.ia.br
**Data:** 2026-11-30 | **Ciclo:** 55 | **Rotina:** bronks-seo-daily

## Resultado JSON

```json
{
  "timestamp": "2026-11-30T00:00:00Z",
  "domain": "bronks.ia.br",
  "seo_score": 78,
  "sre_score": 65,
  "ranking_potential": "médio-alto",
  "pages_in_sitemap": 110,
  "pages_in_repository": 110,
  "indexed_pages_estimated": "1–10 (homepage confirmada via search; subpáginas incertas — 18ª sessão sem acesso direto via WebFetch)",
  "consecutive_enotfound_sessions": 18,
  "meta_titles_ok_pct": 100,
  "meta_descriptions_ok_pct": 99,
  "schema_coverage_pct": 100,
  "canonical_coverage_pct": 100,
  "h1_coverage_pct": 100,
  "og_tags_coverage_pct": 26,
  "new_pages_this_cycle": 1,
  "deploy_executed": false,
  "deploy_blocked_reason": "SSH porta 22 indisponível em sessões cloud; domínio bloqueado por proxy (ENOTFOUND)",
  "actions_this_cycle": [
    "Expandiu /rag-empresarial/ de 1.356 para 2.977 palavras: adicionou tabela comparativa RAG vs Fine-tuning vs ChatGPT, seção técnica 'Como o RAG funciona' (banco vetorial, chunking, reranking, embeddings, monitoramento), seção de resultados esperados com métricas, FAQ com 6 perguntas + FAQPage schema, og:image + Twitter Card, schema Service expandido com address e offers, BreadcrumbList schema",
    "Criou /blog/mcp-model-context-protocol-empresas/ — artigo de 2.915 palavras sobre MCP (Model Context Protocol): o que é, como funciona, servidores disponíveis, implementação em 4 etapas com código de exemplo, comparação MCP vs API, integração com RAG, FAQ com 5 perguntas + FAQPage schema, Article schema, BreadcrumbList, og:image",
    "Atualizou sitemap.xml de 109 para 110 URLs; corrigiu lastmod de /rag-empresarial/ para 2026-11-30"
  ],
  "top_keywords": [
    {
      "keyword": "MCP empresas",
      "tier": 2,
      "estimated_volume": "~500/mês (crescente)",
      "difficulty": "muito baixa",
      "current_position": "não ranqueia (página criada neste ciclo)",
      "opportunity": "muito alta — poucos artigos técnicos em PT-BR sobre MCP para negócios"
    },
    {
      "keyword": "Model Context Protocol",
      "tier": 2,
      "estimated_volume": "~300/mês PT-BR",
      "difficulty": "baixa",
      "current_position": "não ranqueia (página criada neste ciclo)",
      "opportunity": "alta — mercado emergente, pouca concorrência em português"
    },
    {
      "keyword": "RAG empresarial",
      "tier": 2,
      "estimated_volume": "~1.800/mês",
      "difficulty": "média",
      "current_position": "não verificada (acesso direto bloqueado)",
      "opportunity": "alta — página expandida para 2.977 palavras com FAQ, comparativo e seções técnicas"
    },
    {
      "keyword": "agentes de IA",
      "tier": 1,
      "estimated_volume": "~15.000/mês",
      "difficulty": "medium",
      "current_position": "não verificada",
      "opportunity": "alta"
    },
    {
      "keyword": "automação com IA",
      "tier": 1,
      "estimated_volume": "~8.000/mês",
      "difficulty": "medium",
      "current_position": "não verificada",
      "opportunity": "alta"
    }
  ],
  "issues": [
    {
      "type": "técnico",
      "severity": "crítico",
      "description": "Deploy bloqueado (SSH porta 22 indisponível, 18ª sessão consecutiva). 110 páginas no repositório; número desconhecido está realmente ao vivo.",
      "affected_urls": ["https://bronks.ia.br/"],
      "fix": "Configurar acesso SSH alternativo, deploy via GitHub Actions ou FTP/rsync por HTTPS"
    },
    {
      "type": "técnico",
      "severity": "alto",
      "description": "74% das páginas sem og:image — afeta CTR no LinkedIn, WhatsApp e Facebook B2B",
      "affected_urls": [],
      "fix": "Criar 3–5 templates de og:image (1200×630) e aplicar nas páginas principais"
    },
    {
      "type": "técnico",
      "severity": "alto",
      "description": "Acesso direto a bronks.ia.br bloqueado na sessão cloud (ENOTFOUND) — 18 ciclos sem monitoramento de TTFB, Core Web Vitals, SSL e uptime real",
      "affected_urls": ["https://bronks.ia.br/"],
      "fix": "Adicionar bronks.ia.br às allowed_domains da sessão cloud"
    },
    {
      "type": "conteúdo",
      "severity": "médio",
      "description": "Blog index (/blog/) provavelmente sem página index com listagem de artigos para crawlers",
      "affected_urls": ["https://bronks.ia.br/blog/"],
      "fix": "Criar /blog/index.html com listagem dos 48 artigos + links internos + sitemap"
    }
  ],
  "content_suggestions": [
    {
      "type": "artigo",
      "title": "MCP (Model Context Protocol): o que é e como usar em empresas",
      "target_keyword": "MCP empresas / Model Context Protocol",
      "estimated_traffic_gain": "+100–300 visitas/mês",
      "priority": "alto",
      "status": "CRIADO neste ciclo"
    },
    {
      "type": "expansão",
      "title": "RAG Empresarial expandida (1.356 → 2.977 palavras)",
      "target_keyword": "RAG empresarial",
      "estimated_traffic_gain": "+300–800 visitas/mês",
      "priority": "alto",
      "status": "CONCLUÍDO neste ciclo"
    },
    {
      "type": "artigo",
      "title": "Como criar um servidor MCP em Python: guia passo a passo",
      "target_keyword": "criar servidor MCP Python",
      "estimated_traffic_gain": "+80–200 visitas/mês",
      "priority": "médio"
    },
    {
      "type": "landing page",
      "title": "og:image padrão para 83 páginas sem imagem",
      "target_keyword": "(CTR e compartilhamentos)",
      "estimated_traffic_gain": "+5–15% CTR em redes sociais",
      "priority": "alto"
    }
  ],
  "priority_actions": [
    {
      "action": "Resolver deploy: configurar GitHub Actions ou outro método de CI/CD sem SSH",
      "impact": "crítico",
      "effort": "médio",
      "category": "técnico",
      "deadline": "imediato"
    },
    {
      "action": "Criar 3 imagens og:image padrão (1200×630px) para aplicar nas 81 páginas sem og:image restantes",
      "impact": "alto",
      "effort": "médio",
      "deadline": "1 semana"
    },
    {
      "action": "Criar /blog/index.html com listagem de todos os artigos e links internos",
      "impact": "médio",
      "effort": "médio",
      "deadline": "próximo ciclo"
    },
    {
      "action": "Submeter sitemap (110 URLs) no Google Search Console",
      "impact": "alto",
      "effort": "baixo",
      "deadline": "imediato"
    },
    {
      "action": "Adicionar bronks.ia.br às allowed_domains da sessão cloud para restaurar monitoramento",
      "impact": "alto",
      "effort": "baixo",
      "deadline": "imediato"
    }
  ],
  "estimated_traffic_gain": {
    "30_days": "+200–500 visitas/mês (efeito da expansão RAG + novo artigo MCP)",
    "90_days": "+800–1.800 visitas/mês (indexação das 110 páginas + posicionamento Tier 2-3)",
    "6_months": "+2.800–6.000 visitas/mês (se deploy resolvido, og:image aplicado e novos artigos)",
    "assumptions": "Estimativas conservadoras sem dados verificados do GSC. Deploy resolvido como pré-condição para os 90 dias."
  }
}
```

---

## Resumo executivo

O site bronks.ia.br atingiu 110 páginas no repositório — meta titles 100%, H1 100%, Schema.org 100%, canônicos 100%. O SEO score subiu de 76 para 78 neste ciclo, impulsionado pela expansão significativa da página /rag-empresarial/ e pela criação do novo artigo sobre MCP.

### O que foi feito neste ciclo (55):

1. **Expandido** `/rag-empresarial/` de 1.356 para **2.977 palavras** (ação prioritária do ciclo 54):
   - Tabela comparativa: RAG vs Fine-tuning vs ChatGPT padrão
   - Seção técnica detalhada: banco vetorial, chunking inteligente, recuperação híbrida, reranking, modelos de embedding, monitoramento
   - Seção de resultados esperados com métricas (-70% tempo de busca, -85% alucinação, 2–4x onboarding, ROI médio)
   - FAQ com 6 perguntas frequentes + FAQPage schema JSON-LD
   - og:image + Twitter Card adicionados
   - Schema Service expandido com address (Rio de Janeiro) e offers

2. **Criado** `/blog/mcp-model-context-protocol-empresas/` — artigo de **2.915 palavras** sobre MCP (Model Context Protocol):
   - Keyword alvo: "MCP empresas" / "Model Context Protocol" (baixíssima concorrência em PT-BR)
   - Inclui: o que é MCP, como funciona, componentes (servidor, cliente, protocolo), servidores disponíveis, implementação em 4 etapas com código Python e JSON de configuração, tabela MCP vs API, integração MCP + RAG, FAQ 5 perguntas + FAQPage schema, Article schema, BreadcrumbList, og:image

3. **Sitemap atualizado**: 109 → 110 URLs; lastmod de /rag-empresarial/ corrigido para 2026-11-30

### Dois bloqueios principais (sem mudança):
1. **Deploy bloqueado (18ª sessão)** — SSH indisponível no ambiente cloud. As 110 páginas do repositório não estão no ar.
2. **74% das páginas sem og:image** — impacta CTR em compartilhamentos B2B.

---

## Top 3 ações imediatas

1. **Resolver o deploy via GitHub Actions ou SFTP/HTTPS** — 110 páginas prontas no repositório, sem forma de publicar no servidor. Este é o maior bloqueador de impacto.
2. **Submeter o sitemap (110 URLs) no Google Search Console** — pode ser feito manualmente pelo usuário em 5 minutos em [search.google.com/search-console](https://search.google.com/search-console)
3. **Criar og:image para as 5 páginas principais** (homepage, /agentes-de-ia/, /rag-empresarial/, /consultoria-ia-rio-de-janeiro/, /multiagentes-ia/) — impacto imediato no CTR de compartilhamentos B2B no LinkedIn e WhatsApp

---

## Oportunidade de conteúdo destacada (próximo ciclo)

**Título sugerido:** Criar `/blog/index.html` — listagem de todos os artigos do blog

**Justificativa:** O blog tem 48 artigos no repositório, mas provavelmente não existe uma página index com listagem. Sem ela:
- Crawlers não descobrem os artigos automaticamente
- Sem links internos centralizados, o link juice não distribui para os artigos
- Usuários que chegam via /blog/ encontram 404

**Estrutura sugerida:**
- H1: "Blog sobre Inteligência Artificial para Empresas | Bronks IA"
- Listagem de artigos por categoria (Agentes de IA, RAG, Automação, Setorial, Fundamentos)
- Schema BreadcrumbList + ItemList
- Links internos para as 5 categorias principais
- CTA no topo: consultoria gratuita

**Impacto estimado:** +link juice para 48 artigos, melhora crawlability, oportunidade para keyword "blog IA empresas".
