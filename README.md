# 📊 Análise Estatística de Dados com NumPy para Marketing

> Projeto didático de análise estatística aplicada ao contexto de e-commerce, utilizando Python e NumPy para explorar padrões de comportamento de usuários e gerar insights de marketing.

---

## 📋 Índice

- [Contexto](#contexto)
- [Problema de Negócio](#problema-de-negócio)
- [Objetivo](#objetivo)
- [Perguntas-Chave](#perguntas-chave)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Dataset](#dataset)
- [Metodologia](#metodologia)
- [Resultados Esperados](#resultados-esperados)
- [Como Executar](#como-executar)

---

## 🏢 Contexto

Uma plataforma de **e-commerce** coleta um volume significativo de dados sobre a interação dos usuários com o site, incluindo:

- Número de **visitas** ao site
- **Duração das sessões** de navegação
- Atividade de **adição de produtos ao carrinho**
- **Valores de compra** finalizados

No entanto, esses dados estavam sendo **subutilizados**. As decisões sobre campanhas de marketing, promoções e melhorias na experiência do usuário (UX) eram tomadas com base em intuição e métricas de alto nível, sem uma compreensão aprofundada dos padrões de comportamento.

---

## ❗ Problema de Negócio

A empresa enfrenta o desafio de compreender profundamente os padrões que **diferenciam clientes de alto valor** dos visitantes que abandonam o site sem comprar. Essa falta de clareza resulta em:

| Problema | Impacto |
|----------|---------|
| **Marketing Genérico** | Campanhas de "tamanho único" com baixo engajamento e desperdício de orçamento |
| **Perda de Oportunidades** | Incapacidade de identificar e engajar proativamente clientes com maior potencial |
| **Decisões Não Embasadas** | Estratégias de produto e UX sem base quantitativa sólida |

---

## Objetivo

Utilizar **análise estatística** dos dados de navegação e compra para:

- **Segmentar clientes** com base em padrões de comportamento
- **Identificar indicadores** que levam à conversão
- **Fornecer insights acionáveis** para as equipes de marketing e produto
- Aumentar o **ticket médio** e a **taxa de conversão** geral da plataforma

---

## Perguntas-Chave

A análise foi estruturada para responder às seguintes perguntas críticas de negócio:

1. Qual é o **perfil médio** do usuário em termos de visitas, tempo de navegação e ticket médio?
2. Quais são as **características dos clientes de "Alto Valor"**? Eles visitam mais? Navegam por mais tempo?
3. Qual é o **comportamento dos usuários que não compram**? Onde está a oportunidade de conversão?
4. Existe **correlação estatística** entre tempo no site, itens no carrinho e valor final da compra?

---

## Tecnologias Utilizadas

| Biblioteca | Versão | Uso |
|------------|--------|-----|
| `numpy` | 2.3.2 | Operações matemáticas e estatísticas |
| `pandas` | - | Manipulação e estruturação de dados |
| `matplotlib` | - | Geração de gráficos e visualizações |
| `seaborn` | - | Visualizações estatísticas avançadas |
| `watermark` | - | Registro de versões do ambiente |

**Linguagem:** Python 3.13  
**Ambiente:** Jupyter Notebook

---

## 📁 Estrutura do Projeto

```
📦 analise-estatistica-marketing/
├── 📓 def_problema.ipynb     # Definição do problema de negócio
├── 📓 inicio.ipynb           # Análise estatística e geração de insights
└── 📄 README.md              # Documentação do projeto
```

### Descrição dos Notebooks

#### `def_problema.ipynb`
Contém a definição completa do problema de negócio, incluindo contexto, objetivos, perguntas-chave e resultados esperados. Serve como ponto de partida para orientar toda a análise.

#### `inicio.ipynb`
Notebook principal com a implementação técnica, dividida nas seguintes seções:
- Importação e configuração das bibliotecas
- Geração do dataset sintético
- Análise Estatística Descritiva
- Visualizações e interpretação dos resultados

---

## Dataset

Os dados são **gerados sinteticamente** para fins didáticos, simulando o comportamento de **500 usuários** de um e-commerce durante um mês.

### Variáveis

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `visitas` | Inteiro | Número de visitas ao site no mês (entre 1 e 50) |
| `tempo_no_site` | Float | Tempo total em minutos no site (distribuição normal + bônus por visita) |
| `itens_no_carrinho` | Inteiro | Número de itens adicionados ao carrinho (correlacionado com visitas e tempo) |
| `valor_compra` | Float | Valor total da compra em R$ (correlacionado com itens no carrinho) |

### Geração dos Dados

As variáveis são propositalmente correlacionadas para simular comportamentos reais:

```python
np.random.seed(42)  # Reprodutibilidade

# Visitas: uniforme entre 1 e 50
visitas = np.random.randint(1, 51, size=500)

# Tempo: normal (μ=20, σ=5) + bônus por visita
tempo_no_site = np.random.normal(loc=20, scale=5, size=500) + (visitas * 0.5)

# Itens: dependente de visitas e tempo
itens_no_carrinho = np.random.randint(0, 8, size=500) + (visitas // 10) + (tempo_no_site // 15)

# Valor: R$ 35 por item + variação aleatória
valor_compra = (itens_no_carrinho * 35) + np.random.normal(loc=0, scale=10, size=500)
```

---

## Metodologia

### Conceitos Estatísticos Aplicados

**Média (Mean)**
> Soma de todos os valores dividida pela quantidade de elementos. Indica o valor "central" típico do conjunto de dados.

**Mediana (Median)**
> Valor que fica exatamente no meio quando os dados estão ordenados. Menos sensível a valores extremos (outliers) do que a média.

**Desvio Padrão (Standard Deviation)**
> Mede o quanto os valores se afastam, em média, da média do conjunto. Um desvio padrão alto indica dados mais dispersos; um baixo indica maior concentração em torno da média.

**Distribuição Normal**
> Tipo de distribuição de probabilidade contínua, simétrica em torno da média, com formato característico de sino. Amplamente utilizada em Estatística e Ciência de Dados por descrever muitos fenômenos naturais e sociais.

### Resultados da Análise Descritiva (Pergunta 1)

A partir dos dados gerados, o perfil médio do usuário é:

| Métrica | Valor |
|---------|-------|
| Média de Visitas | ~25,86 por mês |
| Média de Tempo no Site | ~33,56 minutos |
| Média de Itens no Carrinho | ~7,45 itens |
| Ticket Médio (Média) | R$ 261,16 |
| Mediana do Valor de Compra | R$ 271,24 |
| Desvio Padrão do Valor | R$ 104,45 |
| Maior Valor de Compra | R$ 509,01 |
| Menor Valor de Compra | R$ 21,80 |

---

## Resultados Esperados

Ao final do projeto, espera-se obter um relatório de análise estatística que permita:

### Segmentação Aprimorada
Criação de pelo menos dois segmentos de clientes:
- **Clientes de Alto Valor** — para campanhas de fidelização e upsell
- **Visitantes Engajados sem Compra** — para estratégias de conversão

### Otimização de Marketing
- Direcionar orçamento para ações focadas nos **comportamentos mais correlacionados com compras de alto valor**
- Aumentar o **ROI (Retorno sobre Investimento)** das campanhas
---


### Pré-requisitos
- Python 3.8+
- Jupyter Notebook ou JupyterLab

## Observações

- Este é um **projeto didático** com dados sintéticos gerados via `numpy.random`
- A semente `np.random.seed(42)` garante a **reprodutibilidade** dos resultados
- O projeto pode ser estendido com dados reais de qualquer plataforma de e-commerce
