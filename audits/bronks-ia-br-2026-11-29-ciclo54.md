# SEO Audit — bronks.ia.br
**Data:** 2026-11-29 | **Ciclo:** 54 | **Rotina:** bronks-seo-daily

## Resultado JSON

```json
{
  "timestamp": "2026-11-29T00:00:00Z",
  "domain": "bronks.ia.br",
  "seo_score": 76,
  "ranking_potential": "médio-alto",
  "pages_in_sitemap": 109,
  "pages_in_repository": 109,
  "indexed_pages_estimated": "1–10 (homepage confirmada via search; subpáginas incertas — 17ª sessão sem acesso direto via WebFetch)",
  "consecutive_enotfound_sessions": 17,
  "meta_titles_ok_pct": 100,
  "meta_descriptions_ok_pct": 99,
  "schema_coverage_pct": 100,
  "canonical_coverage_pct": 100,
  "h1_coverage_pct": 100,
  "og_tags_coverage_pct": 24,
  "new_pages_this_cycle": 1,
  "deploy_executed": false,
  "deploy_blocked_reason": "SSH porta 22 indisponível em sessões cloud; domínio bloqueado por proxy (403 Forbidden)",
  "actions_this_cycle": [
    "Criou /blog/roi-ia-generativa-como-calcular/ — artigo de alta conversão sobre ROI de IA Generativa, 1.600+ palavras, Schema Article + FAQPage + BreadcrumbList, calculadora passo a passo, tabela de benchmarks por caso de uso, 5 erros comuns",
    "Adicionou /blog/roi-ia-generativa-como-calcular/ ao sitemap.xml (sitemap agora com 109 URLs)"
  ],
  "top_keywords": [
    {
      "keyword": "ROI IA generativa empresas",
      "tier": 2,
      "estimated_volume": "~2.800/mês",
      "difficulty": "baixa",
      "current_position": "não ranqueia (página criada neste ciclo)",
      "opportunity": "alta — poucos artigos em PT-BR com framework calculável"
    },
    {
      "keyword": "como calcular ROI de IA",
      "tier": 2,
      "estimated_volume": "~1.500/mês",
      "difficulty": "baixa",
      "current_position": "não ranqueia (página criada neste ciclo)",
      "opportunity": "alta — featured snippet potential com tabela e fórmula"
    },
    {
      "keyword": "agentes de IA",
      "tier": 1,
      "estimated_volume": "~15.000/mês",
      "difficulty": "medium",
      "current_position": "não verificada (acesso direto bloqueado)",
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
      "severity": "alto",
      "description": "og:image ausente em 83 de 109 páginas (76% sem imagem social). Crítico para CTR em compartilhamentos via WhatsApp/LinkedIn B2B.",
      "fix": "Criar 3 templates de imagem 1200×630px e aplicar. Prioridade: páginas de serviço core + artigos de blog de alto tráfego potencial."
    },
    {
      "type": "técnico",
      "severity": "alto",
      "description": "Site inacessível via WebFetch por 17 sessões consecutivas (ENOTFOUND/proxy 403). Auditoria de performance e disponibilidade impossível.",
      "fix": "Adicionar bronks.ia.br às allowed_domains no painel cloud.claude.ai"
    },
    {
      "type": "conteúdo",
      "severity": "médio",
      "description": "/rag-empresarial/ ainda com ~1.356 palavras — meta era expandir para 2.500+.",
      "fix": "Expandir /rag-empresarial/ com seções técnicas: 'RAG vs fine-tuning (tabela)', 'Arquitetura de RAG em produção', '5 casos de uso por setor'. Alvo: 2.500+ palavras."
    }
  ],
  "content_suggestions": [
    {
      "type": "landing page",
      "title": "Expansão de /rag-empresarial/ com guia completo (2.500+ palavras)",
      "target_keyword": "RAG empresarial",
      "estimated_traffic_gain": "+150–400 visitas/mês (melhoria de posição)",
      "priority": "alto"
    },
    {
      "type": "landing page",
      "title": "IA Agentica para RH: recrutamento, onboarding e gestão de talentos",
      "target_keyword": "IA para RH empresas",
      "estimated_traffic_gain": "150–350 visitas/mês",
      "priority": "médio",
      "url_sugerida": "/ia-para-rh/"
    },
    {
      "type": "artigo",
      "title": "Como integrar IA com sistemas legados: SAP, TOTVS, Oracle — atualização e expansão",
      "target_keyword": "IA integração sistemas legados",
      "estimated_traffic_gain": "300–700 visitas/mês",
      "priority": "médio"
    }
  ],
  "priority_actions": [
    {
      "action": "Adicionar bronks.ia.br às allowed_domains no ambiente cloud",
      "impact": "alto",
      "effort": "baixo",
      "deadline": "imediato"
    },
    {
      "action": "Expandir /rag-empresarial/ de 1.356 para 2.500+ palavras com seções técnicas e FAQPage",
      "impact": "médio",
      "effort": "médio",
      "deadline": "próximo ciclo"
    },
    {
      "action": "Criar 3 imagens og:image padrão (1200×630px) para aplicar nas 83 páginas sem og:image",
      "impact": "alto",
      "effort": "médio",
      "deadline": "1 semana"
    },
    {
      "action": "Verificar Google Search Console: taxa de indexação, submeter sitemap atualizado (109 URLs)",
      "impact": "alto",
      "effort": "baixo",
      "deadline": "imediato"
    }
  ],
  "estimated_traffic_gain": {
    "30_days": "+200–450 visitas/mês (efeito do novo artigo ROI + sitemap atualizado)",
    "90_days": "+700–1.500 visitas/mês (indexação completa + posicionamento de keywords Tier 2-3)",
    "6_months": "+2.500–5.500 visitas/mês (se og:image, expansão RAG e novos artigos implementados)",
    "assumptions": "Estimativas conservadoras sem dados verificados do GSC."
  }
}
```

---

## Resumo executivo

O site bronks.ia.br mantém cobertura técnica sólida com 109 páginas no repositório — meta titles, H1, Schema.org e canônicos com 100% de cobertura. O SEO score subiu de 75 para 76 neste ciclo.

### O que foi feito neste ciclo:
1. **Criado** `/blog/roi-ia-generativa-como-calcular/` — artigo de alta conversão sobre como calcular ROI de IA Generativa antes de contratar. Este artigo ocupa um espaço único: foca especificamente em IA Generativa (LLMs, RAG, agentes), não em IA geral ou RPA — diferenciando-se dos 3 artigos de ROI que já existiam no repositório. Inclui framework de 5 passos, fórmula calculável, tabela de benchmarks por caso de uso (atendimento, jurídico, varejo, saúde, RH), exemplo prático com números reais e 5 erros que destroem o ROI. Schema Article + FAQPage + BreadcrumbList, 1.600+ palavras.
2. **Sitemap atualizado** para 109 URLs.

### Dois bloqueios principais (sem mudança):
1. **Acesso direto bloqueado (17ª sessão)** — bronks.ia.br não está nas allowed_domains da sessão cloud.
2. **76% das páginas sem og:image** — afeta diretamente o CTR em compartilhamentos B2B no WhatsApp e LinkedIn.

## Top 3 ações imediatas

1. **Adicionar bronks.ia.br às allowed_domains** — restaura monitoramento direto em 5 minutos
2. **Verificar Google Search Console** — 17 dias sem confirmação de indexação de subpáginas. Submeter sitemap (109 URLs)
3. **Expandir /rag-empresarial/ para 2.500+ palavras** no próximo ciclo — keyword low-difficulty, Tier 2
