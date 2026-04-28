# CLAUDE.md

Este projeto desenvolve o software `atp-vcb-optimizer`.

O objetivo é criar uma ferramenta Python para automatizar o ajuste de parâmetros de modelos ATP/ATPDraw de disjuntores a vácuo, VCB, em simulações de TRV, RRRV e re-ignição.

O projeto deve ser implementado com foco em robustez, rastreabilidade e uso científico.

---

## Objetivo principal

Criar um pipeline automático:

```text
arquivo ATP base
      ↓
parser identifica blocos USE/DATA
      ↓
parâmetros candidatos são aplicados ao ATP
      ↓
ATP ou executor mock executa a simulação
      ↓
resultados simulados são lidos
      ↓
curvas simuladas são comparadas com dados experimentais
      ↓
TRV, RRRV e métricas de erro são calculadas
      ↓
otimizador evolucionário propõe novos parâmetros
      ↓
melhor solução é salva em results/
