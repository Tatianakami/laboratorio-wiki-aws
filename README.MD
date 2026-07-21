# 📚 Criando um Agente de Gestão de Base de Conhecimentos de uma Empresa
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-Storage-green?style=for-the-badge&logo=amazons3)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-Generative%20AI-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Educational-lightgrey?style=for-the-badge)

## 📖 Sobre o projeto

Este projeto foi desenvolvido como parte de um laboratório da Digital Innovation One (DIO) com o objetivo de propor uma arquitetura utilizando serviços da AWS para transformar documentos corporativos em uma base de conhecimento inteligente.

A solução permite que usuários realizem perguntas em linguagem natural e recebam respostas baseadas nos documentos armazenados pela empresa.





## 🏗️ Arquitetura da Solução

## 🏗️ Arquitetura da Solução

<p align="center">
    <img src="assets/arquitetura-solucao.png" width="75%">
</p>

---

# 🎯 Problema

Empresas costumam armazenar documentos em diversos formatos, como PDF, DOCX, TXT e Markdown. Com o crescimento da quantidade de arquivos, localizar informações torna-se um processo lento e pouco eficiente.

Este projeto propõe uma arquitetura baseada em serviços da AWS para organizar esses documentos e permitir consultas inteligentes utilizando Inteligência Artificial.

---

# 💼 Caso de uso

Imagine uma empresa que possui milhares de documentos internos.

Em vez de procurar manualmente uma informação, um colaborador poderá perguntar:

> "Qual foi a decisão tomada na reunião do projeto Alpha?"

O agente consultará automaticamente a base de conhecimento e retornará uma resposta baseada apenas nos documentos autorizados.

---

# ☁️ Serviços AWS utilizados

- Amazon S3
- Amazon Bedrock
- Amazon Bedrock Knowledge Bases
- AWS IAM

---

# 🏗️ Arquitetura da solução

```text
                    👤 Usuário
                         │
                         ▼
        🤖 Amazon Bedrock Agent
                         │
                         ▼
      📚 Amazon Bedrock Knowledge Base
                         │
                         ▼
              ☁️ Amazon S3
                         │
        ┌────────────────┼────────────────┐
        │                │                │
       📄 PDF          📝 DOCX         📋 TXT / MD
```

---

# 🚀 Fluxo da solução

1. Os documentos são armazenados no Amazon S3.
2. A Knowledge Base indexa automaticamente os arquivos.
3. O usuário realiza uma pergunta ao agente.
4. O agente consulta a base de conhecimento.
5. A resposta é gerada com base nos documentos armazenados.

---

# 📂 Estrutura do projeto

```
laboratorio-wiki-aws/
│
├── README.md
├── resposta.md
├── assets/
└── raw/
```

---

# 📚 Aprendizados

Durante este laboratório foram estudados os seguintes conceitos:

- Arquitetura de soluções em nuvem
- Amazon S3
- Amazon Bedrock
- Knowledge Bases
- Agentes de IA
- Segurança utilizando AWS IAM
- Organização de projetos técnicos

---

## 👩‍💻 Autora

**Tatiana Lima**

Projeto desenvolvido durante o Bootcamp da Digital Innovation One.
---

## 📌 Considerações Finais

Este projeto demonstra como serviços da AWS podem ser utilizados para transformar documentos corporativos em uma base de conhecimento inteligente, permitindo consultas em linguagem natural de forma segura, organizada e escalável.

Embora seja uma proposta arquitetural, a solução segue boas práticas de Cloud Computing e Inteligência Artificial Generativa utilizando o ecossistema AWS.