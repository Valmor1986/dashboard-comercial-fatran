Dashboard Comercial Fatran

## Estrutura atual (25/11/2026)
- `index.html`: página única com as abas Comercial, Retenção e Aquisição e Expansão. Lê `data.b64.txt`.
- `painel.html`: painel Comercial (era o antigo index.html). A rotina de atualização do faturamento grava aqui e em `data.b64.txt`.
- `expansao.html`: Mapa de Expansão (dados de frete até jun/2026).
- `unificado/`: versão de teste anterior, com dados embutidos. Pode ser ignorada.

## Estado em 11/12/2026
- Abas: PAINEL COMERCIAL, RETENÇÃO E AQUISIÇÃO, EXPANSÃO. Atualização das 3 abas por um único script (pasta _pipeline_atualizacao, fora deste repositório).
- Retenção: terceiros por contrato (CTRB) e por tonelada, Ano inteiro, Remover filtros, Resumo para diretoria com comparativo com o ano anterior.
- Expansão: Prospect / Ativo / Inativo, busca por região, flag de grupo, clientes faturados fora do CNAE-alvo incluídos.
- Implantados 2025 guardado em Painel comercial/_dados_historicos (regra de 2025: não iniciada = cancelada).
