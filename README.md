<h1 align="center">💼 Portfólio de Daniel Garcia Costa</h1>

<p align="center"><b>Analista de Business Intelligence</b> · Power BI · DAX · SQL (BigQuery)<br>📍 Rio de Janeiro, RJ</p>

<p align="center">
  <a href="https://daniel-garcia-costa.github.io/"><img src="https://img.shields.io/badge/Ver%20o%20portf%C3%B3lio-E0B52A?style=for-the-badge&logo=githubpages&logoColor=0C3A42" alt="Ver o portfólio"></a>
  <a href="https://www.linkedin.com/in/daniel-garcia-costa-471580202/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

Este repositório é o código do meu **portfólio profissional**, em três idiomas. Aqui eu mostro **como eu trabalho com dashboards**: do requisito levantado com a área usuária até o painel em uso, passando pelas regras de negócio, pelo modelo de dados e pela validação.

Os dashboards dos meus clientes são privados, então vou descrever cada projeto pelo **contexto, pelo que eu fiz e pelas ferramentas**, e mostrar **exemplos de layout com dados fictícios**.

**Neste README:** [Projetos de clientes](#-projetos-de-clientes) · [Exemplos de dashboards](#️-exemplos-de-dashboards) · [Como eu construo um dashboard](#-como-eu-construo-um-dashboard) · [Ferramentas](#️-ferramentas) · [Projeto pessoal](#-projeto-pessoal) · [Sobre o site](#-sobre-este-repositório)

---

## 🏢 Projetos de clientes

Atuo como **Analista de Business Intelligence Pleno** na Accenture desde jun/2024, em projetos *end-to-end*. São quatro frentes, em quatro setores diferentes:

### 🛍️ Bens de consumo: dashboards por torre de processo

Criação, melhoria e manutenção de dashboards em Power BI para as torres de **PTP (Procure to Pay), OTC (Order to Cash), RTR (Record to Report) e HTR (Hire to Retire)**.

* 🧮 Criação de **medidas DAX** e ajustes de **modelagem**;
* 🎤 **Apresentações executivas** das melhorias entregues;
* 🗂️ Gestão das **atualizações no portal de visualização**.

`Power BI` `DAX` `Modelagem de dados`

---

### 📡 Telecomunicações: prevenção a fraudes

Desenvolvimento de um **dashboard estratégico** de bloqueios, ajustes e ativação de planos, para apoiar a equipe de prevenção a fraudes.

* 📊 Visuais e melhorias analíticas para apoiar a equipe de prevenção a fraudes;
* 📈 Acompanhamento de indicadores de bloqueio e de ativação.

`Power BI` `DAX` `Dashboards estratégicos`

---

### 🏗️ Construção: projeto *greenfield*, do zero

Projeto construído desde o início, **sem nenhum dashboard anterior**: eu participei da definição de como o dado seria organizado e apresentado.

* 📋 Definição de **regras de negócio** e **mockups** com as áreas usuárias;
* 🗄️ **SQL no Google BigQuery** para criar e manter *views*, validar dados e organizar as **camadas analíticas**;
* 🚀 Desenvolvimento dos dashboards **desde o início do projeto**.

`Power BI` `SQL` `Google BigQuery` `Mockups`

---

### 🥤 Bebidas: Source to Contract e Procure to Pay

Atuação **desde a fase inicial**, da análise e definição funcional até os mockups e os dashboards de **Source to Contract** e **Procure to Pay**.

* 🤝 **Validações funcionais** com equipes de dois países (Colômbia e México);
* 📐 Mockups discutidos com as áreas antes do desenvolvimento.

`Power BI` `DAX` `Análise funcional` `Mockups`

> 🔒 **Por que não há capturas dos dashboards dos clientes?** Eles são privados. Posso explicar cada projeto em conversa.

---

## 🖼️ Exemplos de dashboards

Quatro layouts de exemplo, inspirados no **tipo de painel** que desenvolvo nos projetos acima. Mostram como eu organizo filtros, indicadores e gráficos.

> ⚠️ **São apenas exemplos.** Todos os valores, nomes, datas e categorias são **fictícios** e não representam dados de nenhum cliente ou empresa.

### 1️⃣ Volume de compras (Source to Contract)

<img src="img/exemplo-1-full.webp" alt="Painel em tons de vermelho com filtros laterais, cartões de indicadores e cinco gráficos" width="760">

* **Para que serve:** acompanhar o volume de solicitações de compra ao longo do processo.
* **O que tem:** filtros laterais, cartões de indicadores, evolução semanal e volume por **região** e por **subprocesso**.
* **Em evidência:** as perguntas "quanto entrou, quanto foi concluído e onde está parado" respondidas na primeira tela.

---

### 2️⃣ Painel executivo de chamados

<img src="img/exemplo-2-full.webp" alt="Painel em azul e laranja com sete indicadores e sete gráficos" width="760">

* **Para que serve:** dar à gestão uma visão única do atendimento.
* **O que tem:** sete indicadores e sete gráficos com **status e prazo (SLA)**, esteira diária, volume por unidade e por origem dos dados.
* **Em evidência:** o prazo (SLA) aparece junto do volume, para ligar o ritmo do atendimento ao compromisso assumido.

---

### 3️⃣ Gestão de filas e SLA

<img src="img/exemplo-3-full.webp" alt="Painel em preto e cinza com gráficos, tabela de histórico e filtros laterais" width="760">

* **Para que serve:** operar as filas no dia a dia.
* **O que tem:** evolução de chamados, ***aging*** de atendimento, tipo de fatura, desempenho por **filial** e por **equipe**, e uma tabela de histórico para chegar ao detalhe.
* **Em evidência:** do gráfico à linha: quem olha o resumo consegue descer até o registro.

---

### 4️⃣ Detecção e bloqueio

<img src="img/exemplo-4-full.webp" alt="Painel em azul-marinho com abas laterais, cartões e gráficos de colunas" width="760">

* **Para que serve:** acompanhar eventos detectados e bloqueados ao longo do tempo.
* **O que tem:** indicadores do período, comparação por **segmento** e visão histórica com **média móvel**, em abas laterais.
* **Em evidência:** a média móvel suaviza o ruído do dia a dia e deixa a tendência visível.

---

## 🧭 Como eu construo um dashboard

O caminho que sigo nos projetos, do pedido à sustentação:

```mermaid
flowchart LR
    A[📋 Requisitos<br>com a área usuária] --> B[📐 Regras de negócio<br>e mockups]
    B --> C[🗄️ Camadas analíticas<br>SQL / BigQuery]
    C --> D[📊 Modelo e medidas<br>Power BI + DAX]
    D --> E[✅ Validação de dados<br>e validação funcional]
    E --> F[🎤 Apresentação<br>executiva]
    F --> G[🔧 Sustentação<br>e melhorias]
```

* **Antes de desenhar, perguntar:** o que a área precisa decidir com esse painel?
* **Mockup antes do código:** a área aprova o desenho antes de eu construir.
* **Validar duas vezes:** o dado (bate com a fonte?) e a função (faz sentido para quem usa?).
* **Documentar o que o dado permite afirmar, e o que não permite.**

---

## 🛠️ Ferramentas

### 📊 BI e dados

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0C3A42?style=for-the-badge&logoColor=white)
![Power Query M](https://img.shields.io/badge/Power%20Query%20M-217346?style=for-the-badge&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logoColor=white)
![BigQuery](https://img.shields.io/badge/Google%20BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![APIs REST](https://img.shields.io/badge/APIs%20REST-E0B52A?style=for-the-badge&logoColor=0C3A42)

### 🧩 Análise de negócio

![Requisitos](https://img.shields.io/badge/Levantamento%20de%20requisitos-57696C?style=for-the-badge&logoColor=white)
![Mockups](https://img.shields.io/badge/Mockups-57696C?style=for-the-badge&logoColor=white)
![KPIs](https://img.shields.io/badge/KPIs-57696C?style=for-the-badge&logoColor=white)

### 🤖 IA no trabalho

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logo=openai&logoColor=white)

Uso IA para **escrever e depurar medidas DAX**, **montar e revisar consultas SQL** no BigQuery e **documentar regras de negócio**. Também crio **Claude Skills** para estruturar fluxos de trabalho especializados. Eu sempre reviso o resultado.

---

## ⚽ Projeto pessoal

### Brasileirão Série A

Meu projeto pessoal em Power BI: três temporadas do Campeonato Brasileiro, com extração via API e um modelo que se atualiza sozinho. Ele tem **página própria**, com o dashboard, o app interativo e a documentação completa.

[🌐 Ver o projeto](https://daniel-garcia-costa.github.io/brasileirao/) · [📱 Abrir o app](https://daniel-garcia-costa.github.io/brasileirao/app.html) · [💻 Ver o código](https://github.com/Daniel-Garcia-Costa/brasileirao)

---

## 🌐 Sobre este repositório

O código do próprio portfólio, em **três idiomas** na mesma página. O site abre no idioma do navegador de quem visita, e o seletor **PT / EN / ES** no menu troca na hora. Para abrir direto em um idioma, use o endereço:

| Idioma | Endereço |
|---|---|
| Português | [daniel-garcia-costa.github.io](https://daniel-garcia-costa.github.io/) |
| English | [daniel-garcia-costa.github.io/?lang=en](https://daniel-garcia-costa.github.io/?lang=en) |
| Español | [daniel-garcia-costa.github.io/?lang=es](https://daniel-garcia-costa.github.io/?lang=es) |

* 📄 **HTML, CSS e JavaScript puros**, sem frameworks: o site inteiro, nos três idiomas, é **um único arquivo**;
* 🌗 **Modo claro e modo escuro**, com botão no menu (sol e lua). Começa pelo tema do aparelho e lembra a escolha;
* 📱 Responsivo, do celular ao computador;
* ♿ Acessível: navegação por teclado, foco visível e textos alternativos nas imagens;
* 🔍 Galeria com zoom, usando o elemento nativo `<dialog>`.

**Estrutura**

```text
.
├── index.html                          # o portfólio inteiro, nos três idiomas
├── Curriculo_Daniel_Garcia_Costa.pdf       # currículo em português
├── Curriculo_Daniel_Garcia_Costa_EN.pdf    # currículo em inglês
├── Curriculo_Daniel_Garcia_Costa_ES.pdf    # currículo em espanhol
├── en/index.html                       # redireciona para /?lang=en (links antigos)
├── es/index.html                       # redireciona para /?lang=es (links antigos)
└── img/                                # foto e exemplos de dashboards (WebP)
```

---

## 📫 Contato

<p>
  <a href="https://wa.me/5521999283169?text=Ol%C3%A1%2C%20Daniel%21%20Vi%20o%20seu%20portf%C3%B3lio%20e%20gostaria%20de%20conversar."><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="https://www.linkedin.com/in/daniel-garcia-costa-471580202/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/Daniel-Garcia-Costa"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

<p align="center">🌟 Obrigado pela visita! Fique à vontade para explorar e trocar uma ideia! 🚀</p>
