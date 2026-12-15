# Anúncios e Conteúdo do Escritório

Projeto de agentes de IA para:

1. **Monitorar e otimizar as campanhas do Meta Ads** (campanha de negativação indevida).
2. **Produzir e agendar as postagens** das redes sociais do escritório (Instagram, TikTok etc.).

## Contexto

| Item | Valor |
|---|---|
| Plataforma atual | Meta Ads (antes: Google Ads) |
| Orçamento | R$ 1.000,00/mês (cerca de R$ 33/dia) |
| Tema da campanha | Negativação indevida |
| Abrangência geográfica | Todo o Estado do Rio de Janeiro |
| Gestão | Gestor de tráfego terceirizado |
| Problema | Nenhum contato novo gerado |

## Estrutura

```
docs/                Diagnóstico, plano e decisões
config/              Metas e regras de decisão dos agentes
agentes/meta-ads/    Agente de monitoramento das campanhas
agentes/conteudo/    Agente de produção de postagens
```

## Plano

| Etapa | Entrega | Status |
|---|---|---|
| 1 | Auditoria da campanha atual (ver `docs/02-auditoria-2026-12-15.md`) | Concluída |
| 2 | Agente de monitoramento em modo leitura (relatório diário) | Não iniciado |
| 3 | Regras automáticas seguras, demais ações com aprovação | Não iniciado |
| 4 | Agente de conteúdo (calendário, posts, agendamento) | Não iniciado |

## Princípios

- Nenhum anúncio ou post é publicado sem revisão de advogado (Provimento 205/2021 do CFOAB).
- Ações automáticas apenas dentro das regras de `config/metas.yaml`.
- Credenciais nunca são gravadas neste repositório.
