📁 Estrutura do Projeto
etl-clientes/
│
├── data/
│   ├── clientes.csv
│   └── clientes_processados.csv
│
├── etl.py
├── requirements.txt
└── README.md
🧾 1. Arquivo de entrada (data/clientes.csv)
nome,conta,cartao,limite
Maria,1234,Gold,5000
João,5678,Platinum,12000
Ana,9101,Silver,3000
Carlos,1121,Gold,7000
🧠 2. Código principal (etl.py)
import pandas as pd

# -----------------------------
# EXTRACT (Extração)
# -----------------------------
def extrair_dados(caminho_arquivo):
    df = pd.read_csv(caminho_arquivo)
    return df

# -----------------------------
# TRANSFORM (Transformação)
# -----------------------------
def classificar_cliente(limite):
    if limite >= 10000:
        return "VIP"
    elif limite >= 5000:
        return "Intermediário"
    else:
        return "Básico"

def gerar_mensagem(nome, cartao, limite, categoria):
    return (
        f"Olá {nome}! 💳\n"
        f"Seu cartão {cartao} possui limite de R${limite}.\n"
        f"Você é um cliente {categoria} e tem acesso a benefícios exclusivos!"
    )

def transformar_dados(df):
    df['categoria'] = df['limite'].apply(classificar_cliente)
    
    df['mensagem'] = df.apply(
        lambda x: gerar_mensagem(
            x['nome'],
            x['cartao'],
            x['limite'],
            x['categoria']
        ),
        axis=1
    )
    
    return df

# -----------------------------
# LOAD (Carga)
# -----------------------------
def carregar_dados(df, caminho_saida):
    df.to_csv(caminho_saida, index=False)

# -----------------------------
# PIPELINE
# -----------------------------
def executar_pipeline():
    entrada = "data/clientes.csv"
    saida = "data/clientes_processados.csv"
    
    df = extrair_dados(entrada)
    df_transformado = transformar_dados(df)
    carregar_dados(df_transformado, saida)
    
    print("✅ ETL concluído com sucesso!")

if __name__ == "__main__":
    executar_pipeline()
📦 3. requirements.txt
pandas
📄 4. README.md (PRONTO PRA USAR)
# 🚀 Projeto ETL com Python

Este projeto simula um pipeline de ETL (Extract, Transform, Load) utilizando Python e Pandas, com foco em processamento de dados de clientes.

## 📌 Objetivo
Demonstrar na prática como funciona o fluxo de dados em um processo de ETL, desde a extração até a geração de insights.

## 🔄 Etapas do ETL

### 1. Extract
Leitura de dados de um arquivo CSV contendo informações de clientes.

### 2. Transform
- Classificação dos clientes por categoria (Básico, Intermediário, VIP)
- Geração de mensagens personalizadas

### 3. Load
Armazenamento dos dados processados em um novo arquivo CSV.

## 🛠 Tecnologias Utilizadas
- Python
- Pandas

## 📊 Exemplo de Saída
O sistema gera mensagens como:

> Olá Maria!  
> Seu cartão Gold possui limite de R$5000.  
> Você é um cliente Intermediário e tem acesso a benefícios exclusivos!

## 🎯 Diferencial
Simulação de personalização de mensagens para clientes, aplicável em marketing e relacionamento com o cliente.

---

## ▶️ Como executar

```bash
pip install -r requirements.txt
python etl.py
👩‍💻 Autor

Projeto desenvolvido para fins de aprendizado em Ciência de Dados.


---

# 🔥 TEXTO PRONTO PRA LINKEDIN (pode copiar e colar)

:::writing{variant="social_post" id="83921"}
🚀 Acabei de desenvolver meu primeiro projeto de ETL com Python!

Neste projeto, simulei um pipeline completo de dados:
✔️ Extração de dados via CSV  
✔️ Transformação com classificação de clientes  
✔️ Geração de mensagens personalizadas  
✔️ Carga dos dados processados  

💡 O diferencial foi aplicar uma lógica de negócio, simulando comunicação com clientes com base no perfil de cada um.

🛠 Tecnologias: Python + Pandas  

Esse é mais um passo na minha jornada em Ciência de Dados e Tecnologia!

#Python #ETL #DataScience #Portfólio #Tecnologia
:::

---

## 🚀 Se quiser deixar ainda MAIS forte:
Posso te ajudar a:
- :contentReference[oaicite:0]{index=0}  
- :contentReference[oaicite:1]{index=1}  
- :contentReference[oaicite:2]{index=2}  
- Ou até :contentReference[oaicite:3]{index=3}  
