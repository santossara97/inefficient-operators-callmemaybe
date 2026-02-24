# 📞 Identificação de Operadores Ineficientes — CallMeMaybe

## **📌 Visão Geral do Projeto**

Este projeto foi desenvolvido como parte do **Projeto Final (Sprint 14)** do **Bootcamp de Análise de Dados da TripleTen**.

O objetivo deste projeto é identificar **operadores ineficientes** no serviço de telefonia virtual CallMeMaybe. A análise avalia o desempenho dos operadores utilizando dados operacionais de chamadas, indicadores-chave de desempenho (KPIs) e testes estatísticos.

Este projeto aplica **Análise Exploratória de Dados (EDA), análise de KPIs e testes estatísticos de hipóteses** para identificar padrões de desempenho e apoiar a tomada de decisões baseada em dados.

---

## **🎯 Objetivos do Projeto**

Os principais objetivos deste projeto são:

- Identificar **operadores ineficientes** com base em métricas de desempenho  
- Analisar o comportamento de chamadas **recebidas (inbound)** e **realizadas (outbound)**  
- Calcular **Indicadores-Chave de Desempenho (KPIs)**  
- Aplicar **testes estatísticos** para validar diferenças de desempenho  
- Fornecer **insights e recomendações baseados em dados**  

---

## **📂 Descrição dos Dados**

O projeto utiliza dois conjuntos de dados:

### **telecom_dataset_new.csv**

Contém informações detalhadas sobre as chamadas:

- **user_id** — identificador do cliente  
- **operator_id** — identificador do operador  
- **call_type** — tipo de chamada (inbound ou outbound)  
- **duration** — duração da chamada em segundos  
- **missed_call** — indicador de chamada perdida  
- **date** — data da chamada  

---

### **telecom_clients.csv**

Contém informações sobre os clientes:

- **user_id** — identificador do cliente  
- Outros atributos relacionados ao cliente  

---

## **🧪 Etapas do Projeto**

### **1. Carregamento e Inspeção dos Dados**

- Carregamento dos datasets utilizando **Pandas**
- Verificação da estrutura e tipos de dados
- Identificação de valores ausentes
- Conversão de colunas de data

---

### **2. Limpeza e Preparação dos Dados**

- Tratamento de valores ausentes
- Filtragem de registros relevantes
- Preparação dos dados para análise

---

### **3. Análise Exploratória de Dados (EDA)**

Foram analisados:

- Distribuição de chamadas por operador
- Padrões de chamadas perdidas
- Distribuição da duração das chamadas
- Nível de atividade dos operadores

---

### **4. Cálculo de KPIs**

Foram calculados indicadores de desempenho como:

- **Taxa de chamadas perdidas**
- **Volume de chamadas por operador**
- **Duração média das chamadas**

Esses indicadores permitem comparar o desempenho entre operadores.

---

### **5. Análise Estatística**

Foram aplicados testes estatísticos para validar diferenças de desempenho:

- **Teste Mann-Whitney U**
- Testes de hipóteses
- Avaliação de significância estatística

---

### **6. Resultados e Insights**

Foram identificados operadores ineficientes com base em:

- Alta taxa de chamadas perdidas
- Baixo nível de atividade
- Desempenho inferior nos KPIs

Foram fornecidas conclusões e recomendações baseadas em dados.

---

## **🛠️ Tecnologias Utilizadas**

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **SciPy**
- **VSCode**

---

## **📁 Estrutura do Repositório**

inefficient-operators-callmemaybe/
│
├── notebooks/
│ ├── main_case.ipynb
│
├── datasets/
│ ├── telecom_dataset_new.csv
│ ├── operator_stats_dashboard.csv
│ └── telecom_clients.csv
│
├── README.md
├── requirements.txt
├── link-para-acessar-dashboard.txt
├── CAR.pdf
└── .gitignore

---

## ▶️ Como Executar o Projeto

### 1. Clonar o repositório
git clone https://github.com/santossara97/main_case.git
### 2. Entrar na pasta do projeto
cd inefficient-operators-callmemaybe
### 3. Criar ambiente virtual
python -m venv .venv
### 4. Ativar o ambiente
Windows:.venv\Scripts\activate
### 5. Instalar dependências
pip install -r requirements.txt
### 6. Executar o notebook
jupyter notebook
Abrir o arquivo:main_case.ipynb

---

## 👩‍💻 Autora

Sara Santos  
Analista de Dados Jr

GitHub: https://github.com/santossara97
LinkedIn:  https://www.linkedin.com/in/sara-santos-dataanalyst/