# Inteligência de Mercado

Estudos de mercado sobre **Educação Superior no Brasil** e **Fintechs / Meios de Pagamento (Pix)**.

Este repositório é **público**. Ele guarda apenas scripts, premissas e documentação. Microdados, planilhas e qualquer material sensível ficam fora dele.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| [`educacao/`](educacao/) | Premissas e scripts do Censo da Educação Superior (INEP/MEC) |
| [`fintech/`](fintech/) | Premissas e scripts das Estatísticas de Pagamentos de Varejo (BCB) |
| [`governanca/`](governanca/) | Formato do material executivo e log dos estudos gerados |

## Regras de governança de dados

- **Zero alucinação:** só entram números que constam na base do projeto.
- **Rastreabilidade:** todo número cita fonte e período de referência.
- **Recálculo ativo:** variações são sempre recalculadas a partir dos valores-base.
- **Dados fora do Git:** o `.gitignore` bloqueia planilhas (`.xlsx`, `.csv`), arquivos compactados e as pastas `dados/` e `microdados/`. Rode os scripts localmente e mantenha as saídas na sua máquina.
