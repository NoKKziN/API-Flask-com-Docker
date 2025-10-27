# 🧠 Infraestrutura como Código - Atividade Prática

Este projeto foi desenvolvido como parte da **Atividade Avaliativa Prática 01**, com o objetivo de aplicar conceitos de **Infraestrutura como Código (IaC)**, **Docker**, **Terraform** e **LocalStack**, além de construir e testar uma API em **Flask**.

---

## 📁 Estrutura do Projeto

"""
│
├── api/
│ ├── app.py # API Flask simples
│ ├── Dockerfile # Configuração da imagem Docker
│ └── requirements.txt # Dependências do Python
│
└── README.md 
"""


---

## 🚀 Tecnologias Utilizadas

- **Python 3.11**
- **Flask** (para a API)
- **Docker** (containerização da aplicação)
- **Terraform** (infraestrutura como código)
- **LocalStack** (simulação da AWS localmente)
- **AWS CLI / AWS Local**
- **Ubuntu + WSL**
- **Postman ou Insomnia** (para testes da API)

---

## ⚙️ Execução do Projeto

- 1️⃣ Build da imagem Docker concluído com sucesso
  
<img width="943" height="362" alt="image" src="https://github.com/user-attachments/assets/8a88a37f-babe-480f-9e86-c1ee263d1eeb" />

- 2️⃣ Rebuild da imagem Docker (camadas em cache)

<img width="934" height="357" alt="image" src="https://github.com/user-attachments/assets/4d580de7-0f05-4ec8-8045-eacf535d9744" />

- 3️⃣ API Flask em execução e acessível via navegador (porta 5000)

<img width="1020" height="643" alt="image" src="https://github.com/user-attachments/assets/27fd9779-ec1c-4bf8-984d-82ee1ea74ca3" />


### 1️⃣ Subir a API localmente com Docker

## ⚠️ Dificuldades Encontradas

- Durante o desenvolvimento, enfrentei desafios especialmente nestas etapas:

- Configuração do Terraform com LocalStack, para simular a criação de recursos AWS como buckets S3 e usuários IAM.

- Execução de testes de integração com Postman/Insomnia, por causa da necessidade de manter o container e o serviço ativos simultaneamente.

- Integração e provisionamento via IaC (Infrastructure as Code), demonstrando a criação automatizada de recursos.

- Ajustes no ambiente WSL e Docker durante o processo de execução e build.
