# Projeto de Dados e IA

Este projeto reúne diferentes etapas de exploração, tratamento e análise de dados relacionados a clientes, produtos, vendas, custos de importação e câmbio. Além disso, inclui modelos básicos de previsão de demanda e um sistema de recomendação de produtos.

---

## Objetivos
- Explorar e entender a qualidade dos dados disponíveis.
- Tratar e padronizar informações para garantir consistência.
- Validar integridade dos dados (IDs, valores, duplicatas).
- Criar previsões simples de demanda para produtos específicos.
- Implementar um sistema de recomendação baseado em padrões de compra.

---

## Estrutura
- **Dados brutos**: armazenados em `/data/raw/`
- **Dados tratados**: armazenados em `/data/processed/`
- **Notebooks**: análises e modelos em `/notebooks/`

---

## Principais etapas
1. **Clientes**: limpeza de nomes, e-mails e cidades; validação via API IBGE.
2. **Produtos**: padronização de categorias, conversão de preços para numérico, remoção de duplicatas.
3. **Vendas**: padronização de datas, validação de IDs e totais, identificação de descontos.
4. **Custos de importação**: transformação de histórico de preços em estrutura tabular.
5. **Câmbio**: coleta de dados da API PTAX (Banco Central) e criação de série temporal contínua.
6. **Previsão de demanda**: modelo baseline de média móvel para produtos selecionados.
7. **Sistema de recomendação**: similaridade de cosseno para sugerir produtos relacionados.

---

## Tecnologias
- **Python 3.x**
- **Bibliotecas**: pandas, numpy, scikit-learn, seaborn, matplotlib, requests
- **APIs**: IBGE (localidades), Banco Central (PTAX)

---

## Conclusão
O projeto fornece um pipeline de dados simples, desde a coleta e limpeza até análises de previsão e recomendação. Ele serve como base para evoluir em direção a modelos mais sofisticados e aplicações práticas em tomada de decisão.
