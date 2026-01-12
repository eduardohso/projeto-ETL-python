# Desafio do Bootcamp Santander 2025 - Ciência de Dados com Python


O desafio consiste em implementar pipeline de dados completo (ETL) que integra API local de usuários com inteligência artificial (Perplexity Sonar Large) para gerar mensagens de marketing personalizadas baseadas no perfil completo de cada usuário (trabalho, hobbies, localização, objetivos, interesses).

---

## Tecnologias e Ferramentas
```
- Manipulação dados: Pandas
- IA Generativa: Perplexity Sonar
- Requisições HTTP: Requests
- Jupyter Notebook
- Fonte Dados: API Santander (Fake Local)
```
---
## Como Executar o Projeto
### Pré-requisitos
  * Python instalado

  * Jupyter Lab: ```pip install jupyterlab```

* **API LOCAL OBRIGATÓRIA**:
  ```bash
  git clone https://github.com/eduardohso/projeto-ETL-python-API
  ```


### Executar Projeto
```bash
git clone https://github.com/eduardohso/projeto-ETL-python
cd projeto-ETL-python
python -m jupyter lab .\main.ipynb
```
---

## Arquitetura do Projeto

**Fluxo dos três passos principais**:

1. **Extract**  
   `users.csv` → GET `/api/users/{id}` → `data.json`

2. **Transform**  
   Perplexity AI → Mensagens personalizadas  
   `"João eng SP corrida → tênis Nike treinos!"`

3. **Load**  
   PUT `/api/users/{id}` → Usuário atualizado
---

## Proposta da Solução

**Gerar mensagens de marketing personalizadas** baseadas no perfil completo do usuário:

```
Input: Rafael, consultor financeiro POA, ciclismo
Output: "Rafael, ciclocomputador GPS pras pedaladas!"
```

**IA entende**: trabalho + hobbies + localização → produto relevante.

---

## Estrutura de Arquivos
```
projeto-etl-python/
├── main.ipynb           # Notebook com lógica ETL
├── users.csv            # IDs usuários (1,2,3,4,5)
└── README.md            # Documentação
```
