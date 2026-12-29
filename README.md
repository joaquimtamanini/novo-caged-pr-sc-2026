# Novo CAGED — Paraná vs. Santa Catarina (2026)

Comparativo exploratório de emprego formal (Novo CAGED, Tabela 2, bloco *sem ajuste*) para **Paraná (PR)** e **Santa Catarina (SC)** nos marcos mensais **2026-01**, **2026-06** e **2026-10**.

![Saldo de Empregos Novo CAGED — PR vs. SC (2026)](saldo_caged_pr_sc_2026.png)

## Metodologia e auditoria
- Os saldos analisados e plotados seguem o cálculo direto `Admissões - Desligamentos` do bloco sem ajuste.
- Revisões ou ajustes posteriores reportados pelo MTE ficam separados para auditoria, evitando misturar séries brutas e consolidadas.
- **Limitação:** recorte amostral de três meses; não equivale ao acumulado anual.

## Estrutura do projeto
- `caged_sc_pr_2026.csv` — base tratada (6 linhas)
- `saldo_caged_pr_sc_2026.png` — visualização comparativa final
- `saldo_caged_pr_sc_2026.ipynb` — caderno do Google Colab
- `data/raw/` — arquivos `.xlsx` originais do MTE (não incluídos no repositório por excederem o limite de 25 MB do upload web; disponíveis no portal oficial do Novo CAGED/MTE)
