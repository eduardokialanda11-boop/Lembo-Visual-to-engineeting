https://lembo-visual-to-engeeniring.lovable.app/projetos/0c0e18bf-8d0d-4536-8527-57ac93338ec0

# LEMBO — Da imagem ao desenho técnico profissional

[HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
[CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
[JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
[PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
[Lovable](https://img.shields.io/badge/Lovable-FF6B6B?style=for-the-badge&logo=heart&logoColor=white)

> **Status: MVP funcional em fase de validação - Hack Brasil 2026**

O LEMBO é um protótipo funcional que tem como objetivo transformar foto, esboço ou imagem de produto industrial em prancha técnica 2D.

**Proposta:** Receber a imagem de um móvel industrial ou tanque industrial, identificar seus componentes e ajudar a gerar um desenho técnico mecânico com guia visual de montagem.

🔗 **Site:** https://eduardokialanda11-boop.github.io/Lembo-Visual-to-engineering/
🔗 **App:** https://lembo-visual-to-engeeniring.lovable.app

---

## ✅ O que já funciona hoje (MVP)

- Interface completa para envio de imagem
- Fluxo de navegação entre envio, análise e visualização
- Autenticação e salvamento de projetos com Supabase
- Armazenamento de imagens no Supabase Storage
- Estrutura de lista de peças e medidas ainda não editáveis
- Landing page com apresentação do conceito

## ⚠️ Limitação atual - Transparência

No momento, o LEMBO **ainda não entrega a prancha técnica final com precisão de engenharia.**

A geração automática do desenho 2D com cotas exatas a partir da imagem ainda está em fase de validação. A precisão das medidas e a identificação automática de todos os componentes são os principais desafios técnicos que estamos resolvendo.

Por isso, o módulo **Assistido** é o foco atual: o usuário revisa, antes de salvar e corrige e valida as medidas antes de finalizar.

## 🎯 Visão do produto

O objetivo final é entregar:

- Desenho técnico 2D profissional
- Vistas frontal, lateral e superior
- Medidas e cotas por peça
- Lista de peças editável
- Guia visual de montagem passo a passo, sem instruções de fabricação, apenas indicando cada componente no lugar de encaixe.

## 🧩 2 Módulos previstos

- **Automático:** A IA interpreta a imagem e sugere a prancha completa.
- **Assistido:** Você revisa e valida. Todas as medidas e os nomes de cada peça são editáveis antes de finalizar.

## 🛠️ Tecnologias utilizadas

### Frontend
- **Lovable** - Criação e prototipação da interface
- **JavaScript** - Lógica e interatividade
- **HTML / CSS** - Estrutura e estilo da landing page

### Backend
- **Supabase** - Backend as a Service
- **PostgreSQL (via Supabase)** - Banco de dados
- **Supabase Auth** - Autenticação
- **Supabase Storage** - Armazenamento das imagens

### Ferramentas
- **GitHub Pages** - Hospedagem da landing page
- **GitHub** - Controle de versão

---

## 🚀 Próximos passos

1. Melhorar a precisão da extração de medidas a partir da imagem
2. Validar a geração de cotas com engenheiros e serralherias
3. Exportar prancha em PDF / DXF

## 👨‍💻 Autor
Kialanda $ Debora
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Futuramente o Lembo-Visual-to-engineeting
LEMBO — Da imagem ao desenho técnico profissional. 
# LEMBO — Da imagem ao desenho técnico profissional.

> LEMBO converte foto, esboço ou imagem de produto industrial em prancha técnica 2D editável, com vistas, medidas e guia visual de montagem passo a passo.

## O que é o LEMBO?

O LEMBO é uma plataforma que recebe a imagem de um móvel industrial, um esboço ou até mesmo uma imagem de um tanque industrial, desmonta a imagem recebida e a transforma em uma prancha profissional: desenho 2D e desenho técnico mecânico.

O LEMBO não gera instruções de fabricação. Ele gera um guia visual de passo a passo, identificando cada componente no lugar exato onde deve ser encaixado.

## Como funciona

1.  **Envie a imagem** — foto, esboço ou render do produto industrial.
2.  **A IA desmonta o objeto** — identifica cada componente, vista e proporção.
3.  **Gere a prancha** — desenho técnico 2D com vistas, medidas e lista de peças.
4.  **Valide e monte** — siga o guia visual passo a passo de encaixe.

## Módulos

### 1. Automático
A IA interpreta a imagem e gera a prancha completa de forma autônoma.

### 2. Assistido
O usuário revisa, corrige e valida o resultado antes de finalizar.
No modo Assistido, todas as medidas e os nomes de cada peça são editáveis.

## O que a prancha entrega

- Desenho técnico 2D profissional
- Vistas frontal, lateral e superior
- Medidas e cotas por peça
- Identificação de cada componente
- Guia visual de montagem passo a passo
- Lista de peças editável

## Para quem é

- Marcenarias e serralherias industriais
- Engenheiros e projetistas
- Fabricantes de móveis e tanques industriais
- Equipes de produção e montagem

## Projeto

Desenvolvido para o **Hack Brasil 2026**.

**Status:** Em desenvolvimento para apresentação / demo.
