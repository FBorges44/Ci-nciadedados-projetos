# 📊 Análise de Churn de Clientes - Telecom

Um projeto de **Ciência de Dados** que identifica padrões de cancelamento de clientes e propõe estratégias de retenção para empresas de telecomunicações.

## 🎯 Objetivo

Utilizar **Machine Learning** para:
- ✅ Prever quais clientes têm maior risco de cancelamento (churn)
- ✅ Identificar os principais fatores que influenciam o churn
- ✅ Fornecer recomendações acionáveis para reduzir cancelamentos

## 📈 Dataset

- **Fonte:** `dados.csv`
- **Tamanho:** ~7,000 registros de clientes
- **Variáveis:** 21 atributos (dados demográficos, serviços, faturamento, etc.)
- **Target:** `Churn` (Sim/Não)

### Principais Variáveis
| Variável | Descrição |
|----------|-----------|
| `tenure` | Meses como cliente |
| `Contract` | Tipo de contrato (Mês-a-mês, 1 ano, 2 anos) |
| `MonthlyCharges` | Cobrança mensal |
| `InternetService` | Tipo de internet (DSL, Fibra, Nenhuma) |
| `OnlineSecurity` | Serviço de segurança online |
| `Churn` | Cancelou? (Yes/No) |

## 🔍 Análise Realizada

### 1. **Exploração de Dados (EDA)**
- Taxa de churn geral e por segmento
- Distribuição de variáveis numéricas
- Correlações com cancelamento

### 2. **Preparação de Dados**
- Remoção de duplicatas e valores faltantes
- Encoding de variáveis categóricas
- Normalização de features

### 3. **Modelagem Preditiva**
- Algoritmo: **Random Forest Classifier**
- Split: 80% treino / 20% teste
- Métricas: Acurácia, ROC-AUC, Matriz de Confusão

### 4. **Importância das Variáveis**
Identificação dos **Top 10 fatores** que mais influenciam o churn:
```
1. Contract Type
2. Tenure
3. Monthly Charges
4. Internet Service Type
5. Payment Method
```

## 💡 Principais Insights

### 🔴 Alto Risco de Churn
- **Contratos mês-a-mês:** 42% de taxa de churn
- **Fibra óptica:** Maior churn que DSL
- **Pagamento por cheque eletrônico:** Método com maior abandono
- **Novos clientes (< 6 meses):** Período crítico

### 🟢 Baixo Risco de Churn
- **Contratos de 2 anos:** Apenas 3% de churn
- **Serviços adicionais:** Clientes com Internet + Segurança tendem a ficar
- **Débito automático:** Melhor taxa de retenção
- **Clientes antigos (> 48 meses):** Lealdade estabelecida

## 📋 Recomendações Estratégicas

### 1️⃣ **Retenção via Contratos**
- Incentivar upgrade para contratos anuais/bianuais
- Oferecer desconto de 10-15% em compromissos maiores
- **ROI Esperado:** Redução de 15% no churn

### 2️⃣ **Upsell de Serviços**
- Clientes com múltiplos serviços churnam 60% menos
- Criar bundles: Internet + Segurança + Backup
- **Alvo:** Novos clientes nos primeiros 3 meses

### 3️⃣ **Melhoria de Internet Fiber**
- Investigar problemas de qualidade de fibra
- Suporte técnico prioritário para estes clientes
- **Impacto:** Redução de 20% no churn de fibra

### 4️⃣ **Otimizar Métodos de Pagamento**
- Desincentivar pagamento por cheque eletrônico
- Oferecer desconto para débito automático
- **Conversão esperada:** 30% dos clientes

### 5️⃣ **Programa de Retenção para Novos Clientes**
- Foco especial nos primeiros 6 meses (período crítico)
- Onboarding melhorado e suporte dedicado
- **Target:** Reduzir churn inicial de 30% para 15%

## 💰 Impacto Financeiro

| Métrica | Valor |
|---------|-------|
| Taxa de churn atual | ~26% |
| Meta de redução | 10-15% |
| Aumento de receita esperado | **2-3%** |
| ROI em programas de retenção | **5-10x** vs. aquisição |
| Payback period | 2-3 meses |

## 🚀 Como Usar

### Pré-requisitos
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Executar análise
```bash
jupyter notebook projeto1.ipynb
```

### Estrutura do Notebook
1. **Carregamento e Exploração** - Estatísticas iniciais
2. **Limpeza de Dados** - Tratamento de anomalias
3. **Análise Exploratória** - Visualizações e insights
4. **Preparação para Modelagem** - Feature engineering
5. **Treinamento do Modelo** - Random Forest
6. **Avaliação** - Performance e importância de variáveis
7. **Recomendações** - Estratégias de negócio

## 📁 Arquivos

```
.
├── README.md                 # Este arquivo
├── projeto1.ipynb           # Notebook com análise completa
├── dados.csv                # Dataset com 7.000+ registros
└── requirements.txt         # Dependências Python
```

## 📊 Resultados Esperados

Após implementar as recomendações:
- ✅ **Redução de 10-15%** na taxa de churn
- ✅ **Aumento de 2-3%** na receita anual
- ✅ **Melhor segmentação** de clientes de risco
- ✅ **Decisões data-driven** em estratégia de retenção

## 🔧 Próximas Ações

- [ ] Implementar modelo em produção (API)
- [ ] Criar dashboard de monitoramento de churn em tempo real
- [ ] A/B Testing das estratégias de retenção
- [ ] Integração com CRM para identificar clientes em risco
- [ ] Automação de campanhas de retenção

## 👨‍💻 Autor

**Francisco Souza**  
Data Science & Analytics

## 📞 Contato

Para dúvidas ou sugestões sobre a análise, abra uma issue neste repositório.

---

**Última atualização:** 28 de maio de 2026
