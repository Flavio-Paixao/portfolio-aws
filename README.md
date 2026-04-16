# 🚀 AWS CI/CD Pipeline com GitHub Actions

Este projeto demonstra a implementação de uma pipeline de **Integração e Entrega Contínua (CI/CD)** para automação de deploy de aplicações na nuvem **AWS**.

O objetivo principal foi eliminar processos manuais de atualização, garantindo que cada melhoria no código seja refletida instantaneamente e com segurança no ambiente de produção.

## 🛠️ Tecnologias Utilizadas
*   **Cloud:** AWS (S3 para hospedagem e IAM para segurança).
*   **DevOps:** GitHub Actions (Workflow de automação).
*   **Segurança:** GitHub Secrets (Proteção de chaves de acesso).
*   **Versionamento:** Git & GitHub.

## ⚙️ Funcionalidades
- ✅ **Deploy Automático:** Ao realizar um `git push` na branch `main`, os arquivos são sincronizados com o Bucket S3.
- ✅ **Segurança de Credenciais:** Uso de variáveis de ambiente seguras, impedindo a exposição de `Access Keys` no código fonte.
- ✅ **Gestão de Infraestrutura:** Configuração de políticas de acesso e hospedagem estática na AWS.

## 🚀 Como funciona
1. O desenvolvedor realiza o commit e push do código.
2. O **GitHub Actions** detecta a alteração e inicia o Runner.
3. As credenciais da AWS são validadas via **Secrets**.
4. O comando `aws s3 sync` é executado, atualizando os arquivos no bucket em tempo real.

---
Projetado por [Flávio da Paixão Nunes](https://github.com)
