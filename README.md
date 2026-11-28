# ☕ CaféSerra — One-Page Institucional & Pipeline CI/CD na AWS

Projeto prático desenvolvido para o **LAB11 – Projeto Cloud (DevOps-LAB)** da UNISENAI (**Case 2 — Cafeicultura / Cooperativa**), focado na publicação automatizada, escalável e resiliente da página institucional da **Cooperativa CaféSerra** na nuvem AWS.

---

## 🏗️ Arquitetura da Solução

A infraestrutura foi projetada para garantir alta disponibilidade, baixo custo operacional em períodos ociosos e entrega contínua sem intervenção manual:

* **Repositório e Versionamento:** GitHub (`marianapa1va/case2_cafeserra`)
* **Integração e Entrega Contínua (CI/CD):** GitHub Actions (`.github/workflows/ci-cd.yml`)
* **Containerização (IaaS / PaaS):** Docker com imagem base `nginx:stable-alpine`
* **Registro de Imagens:** Docker Hub
* **Computação em Nuvem:** Amazon EC2 (`t3.micro`, região `us-east-1`) com Elastic IP associado (`184.197.243.188`)

### Fluxo Automatizado (CI/CD)
1. **Gatilho (`push` na branch `main`):** Inicia automaticamente o workflow no GitHub Actions.
2. **Job `ci` (Integração Contínua):** Constrói a imagem Docker de teste, sobe um container temporário na porta `8080` e valida via `curl` se a aplicação responde corretamente exibindo o identificador da instância (`web-srv-01`).
3. **Job `cd` (Entrega Contínua):** Após aprovação do `ci`, realiza login no Docker Hub, envia a imagem atualizada (`latest`), conecta via SSH na instância EC2, libera a porta `80` e inicia o novo container com reinicialização automática (`--restart always`).

---

## 📁 Estrutura do Repositório

```text
case2_cafeserra/
├── .github/
│   └── workflows/
│       └── ci-cd.yml     # Definição completa da esteira de CI/CD
├── Dockerfile            # Receita da imagem Nginx leve com a one-page
├── index.html            # Página institucional da Cooperativa CaféSerra
└── README.md             # Documentação do projeto
