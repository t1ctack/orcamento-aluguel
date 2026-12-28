# Orçamento de Aluguel

Calcula o aluguel mensal de um imóvel e gera uma planilha CSV com as 12 parcelas do ano. Feito em **Python e Flask**, com orientação a objetos. Projeto acadêmico da UniFECAF.

## Regras do cálculo

| Imóvel | Valor base | Quarto extra | Garagem |
|---|---|---|---|
| Apartamento | R$ 700 | R$ 150 cada | R$ 300 |
| Casa | R$ 900 | R$ 180 cada | R$ 300 |
| Estúdio | R$ 1.200 | não se aplica | R$ 250 por 2 vagas, mais R$ 60 por vaga adicional |

Apartamento para quem não tem crianças recebe 5% de desconto. O contrato custa R$ 2.000, em 5 vezes de R$ 400.

## Como executar

```bash
git clone https://github.com/t1ctack/orcamento-aluguel.git
cd orcamento-aluguel/orcamento-aluguel
pip install flask
python app.py
```

Abra `http://localhost:5000`.
