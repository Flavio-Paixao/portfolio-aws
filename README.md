# ☁️ Portfólio Cloud — AWS Static Hosting

> Site de portfólio pessoal hospedado inteiramente na AWS, com entrega global via CDN.

🔗 **[Ver projeto ao vivo](https://projeto-aws-681892816208-sa-east-1-an.s3.sa-east-1.amazonaws.com/index.html)**

---

## 🏗️ Arquitetura

```
Usuário → CloudFront (CDN Global) → S3 Bucket (sa-east-1)
```

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│   Usuário   │────▶│   CloudFront     │────▶│    Amazon S3        │
│  (Browser)  │     │  CDN Global      │     │  Bucket sa-east-1   │
└─────────────┘     └──────────────────┘     └─────────────────────┘
```

---

## ☁️ Serviços AWS Utilizados

| Serviço | Função |
|---|---|
| **Amazon S3** | Armazenamento dos arquivos estáticos (HTML, CSS, JS, PDF) |
| **CloudFront** | CDN com cache distribuído globalmente para baixa latência |
| **IAM** | Políticas de acesso e permissões do bucket |

- **Região:** `sa-east-1` (São Paulo)
- **Tipo de hospedagem:** Static Website Hosting via S3

---

## 🛠️ Como foi feito

1. Criação do bucket S3 com hospedagem estática habilitada
2. Configuração de política de bucket para acesso público de leitura via IAM
3. Upload dos arquivos `index.html`, CSS e PDF do currículo
4. Configuração do CloudFront apontando para o bucket S3 como origin
5. Deploy da distribuição CloudFront para entrega global

---

## 📁 Estrutura do projeto

```
/
├── index.html          # Página principal do portfólio
├── Curriculo_Flavio_Paixao.pdf   # Currículo em PDF
└── assets/             # Imagens e recursos estáticos
```

---

## 👨‍💻 Sobre

**Flávio Paixão** — Desenvolvedor Python | AWS Cloud  
Estudante de Engenharia de Software (Ampli) — 2º ano  
Santos, São Paulo - SP

[![LinkedIn](https://img.shields.io/badge/LinkedIn-flaviopx-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/flaviopx)
[![GitHub](https://img.shields.io/badge/GitHub-Flavio--Paixao-black?style=flat&logo=github)](https://github.com/Flavio-Paixao)

---

## 🚀 Stack

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFront%20%7C%20IAM-orange?style=flat&logo=amazonaws)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=flat&logo=postgresql)
![Django](https://img.shields.io/badge/Django-Framework-green?style=flat&logo=django)
