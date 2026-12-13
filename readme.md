# ✈️ Torre de Controle Digital VCP — Inteligência de Roteamento Preditivo






> **Expandir a capacidade operacional sem adicionar cimento.**  
> Projeto desenvolvido para o **Challenge Azul Logística (1º Ano — Análise e Desenvolvimento de Sistemas | FIAP)** pela equipe **AzulTech**.

---

## 📌 Contexto e O Paradoxo de Viracopos (VCP)

O Terminal de Cargas da **Azul Logística em Viracopos (VCP)** é o maior hub de cargas da companhia no Brasil, operando sob o modelo de **cross docking** (sem armazenagem fixa: a carga chega, passa por triagem/consolidação e segue direto para a aeronave).

- **A Pressão:** mais de **40.000 volumes processados diariamente**, com crescimento contínuo impulsionado pelo e-commerce.
- **A Restrição:** **100% de teto físico atingido**, sem área disponível para expansão horizontal.
- **O Gargalo:** durante janelas de pico, baias de consolidação atingem 100% de ocupação rapidamente, gerando retenção nos *sorters*, mistura de cargas *Premium* (prazo curto) com *Standard*, decisões manuais e risco de **quebra de SLA** (*"o avião não espera"*).

A **Torre de Controle Digital VCP** resolve esse gargalo otimizando a única variável elástica disponível: a **velocidade e a inteligência do fluxo operacional**.

---

## 🗺️ Roadmap do Projeto (2 Sprints)

| Etapa | Foco | Status | Entregáveis Principais |
| :--- | :--- | :--- | :--- |
| **Sprint 1** | Negócio & Protótipo Web | ✅ Concluída | Diagnóstico *As-Is / To-Be*, regras de negócio, KPIs, arquitetura sistêmica e protótipo navegável de 5 telas com cenários de exceção. |
| **Sprint 2** | Implementação Front-End | 🚧 Em Andamento | Plataforma 100% web em **HTML, CSS, JavaScript e Tailwind CSS**, com simulação de leitura AWB, regras de bloqueio dinâmico e *Gate Check* interativo. |

---

## 🚀 Funcionalidades Essenciais e Escopo

### Dentro do Escopo (In)
1. **Triagem e Priorização Automática (*Flight Funnel*):** roteamento guiado pela janela crítica de embarque do voo.
2. **Monitoramento Volumétrico de Baias:** acompanhamento em tempo real da ocupação ($m^3$ e %) com bloqueio sistêmico e desvio automático para **baias pulmão**.
3. **Gate Check Digital Tríplice:** conferência obrigatória de 3 etapas antes de liberar a gaiola (ULD) para o pátio da aeronave.

### Fora do Escopo (Out)
- Automação de robótica física ou alteração de hardware das esteiras (*sorters*).
- Gestão de abastecimento ou balanceamento de peso do porão da aeronave.
- Processos de *Last-Mile* fora do terminal de Viracopos.

---

## ⚙️ Regras de Negócio e Tratamento de Exceções

### 1. Motor de Decisão (*Flight Funnel*)
- 🟢 **Verde (Standard):** voo em `> 120 min` — alocação normal.
- 🟡 **Amarelo (Atenção):** voo entre `60 e 120 min` — alocação acelerada.
- 🔴 **Vermelho (Crítico / Premium):** voo em `< 60 min` — prioridade máxima (*bypass*).

### 2. Bloqueio Físico e Desvio para Baia Pulmão
Quando uma baia atinge 100% da capacidade volumétrica (ex.: `8,0 m³`), o sistema aplica **bloqueio sistêmico instantâneo** e redireciona novas leituras AWB para uma **Baia Pulmão** (ex.: `Baia Pulmão 04-B`), evitando o travamento da esteira.

### 3. Validação Tríplice no Gate Check
A liberação da gaiola para o pátio só é habilitada após 3 confirmações:
1. **Check 1 — Leitura de AWB:** conferência sistêmica de todos os volumes do manifesto.
2. **Check 2 — Voo Ativo e Capacidade:** validação de que o voo não sofreu corte ou cancelamento.
3. **Check 3 — Lacre Físico:** preenchimento obrigatório do número do lacre de segurança do palete/gaiola.

### Cenários de Exceção Mapeados
- **Etiqueta Inválida / Voo Não Localizado:** interrupção do fluxo automatizado com alerta visual e encaminhamento imediato para a **Baia de Análise / Retenção (`Posição R-01`)**.
- **Capacidade Excedida na Baia:** bloqueio de alocação na baia original com opção de aceite na baia pulmão ou solicitação de troca de gaiola.

---

## 🖥️ Protótipo da Plataforma (Sprint 1)

O protótipo foi desenhado para uso em computadores pelos operadores e conferentes de terminal, com foco em clareza sob pressão de tempo:

1. **Visão Geral do Turno (Terminal VCP):** painel radar com volumes pendentes, ocupação das 12 baias (`Normal`, `Atenção ≥ 85%`, `Saturada`) e voos na janela crítica (`< 60 min`).
2. **Bipagem e Roteamento Guiado:** leitura de código de barras/AWB com indicação direta da baia destino, contagem regressiva do voo e histórico das últimas alocações.
3. **Exceção — Etiqueta Inválida:** alerta de bloqueio com redirecionamento para retenção (`R-01`).
4. **Exceção — Capacidade Excedida:** alerta de saturação da baia com reserva automática em baia pulmão (`04-B`).
5. **Fechamento de Lote e Liberação (*Gate Check*):** consolidação dos grupos de volumes na gaiola ULD, checklist de 3 etapas e bloqueio de botão até a inserção do lacre.

*(As telas detalhadas e a apresentação completa da Sprint 1 estão disponíveis em `Challenge Azul.pdf`, `Desafio Azul Slides.pdf` e `Desafio Azul Telas.pdf`.)*

---

## 🏗️ Arquitetura Sistêmica e Fronteiras da Sprint 2

### Fluxo da Informação
1. **Captura (Borda):** coletores móveis ou scanners de esteira bipam as etiquetas AWB.
2. **Processamento (Core):** a Torre de Controle Digital consulta as regras lógicas de capacidade da baia.
3. **Integração (Contexto):** cruzamento com a malha aérea (*Smart Cargo*) para validar voo, horário de corte e restrições.
4. **Resposta (Ação):** atualização instantânea da interface exibindo a cor de prioridade e a baia exata para o conferente.

### O Real vs. O Simulado na Sprint 2
- **Implementação Real (Front-End):** interface responsiva e interativa construída exclusivamente com **HTML, CSS, Tailwind CSS e JavaScript puro**, aplicando todas as regras de negócio, validações e pop-ups de erro.
- **Camada Simulada (Mock):** leituras de código de barras (hardware/*sorters*) simuladas via botões/scripts de teste e integração com malha aérea representada por objetos **JSON** estruturados no próprio JavaScript.

---

## 📊 Indicadores de Impacto (KPIs)

| Indicador | Fórmula / Foco | Impacto na Operação |
| :--- | :--- | :--- |
| **Taxa de Despacho no Prazo (OTD SLA)** | `(Cargas liberadas na janela correta / Total de cargas do voo) × 100` | Garante decolagem com máxima capacidade vendida, protegendo receita e confiabilidade. |
| **Índice de Ocupação Eficiente de Baias** | Redução do tempo de retenção (*Turnover* de *Cross Docking*) | Cria "espaço físico virtual", absorvendo maior volumetria sem expansão de área. |

---

## 📂 Estrutura Sugerida do Repositório

```text
challenge-azul-torre-vcp/
├── README.md
├── sprint-1/
│   ├── Challenge Azul.pdf
│   ├── Desafio Azul Slides.pdf
│   ├── Desafio Azul Telas.pdf
│   └── Desafio Azul.pptx
└── sprint-2/                  # Em desenvolvimento (HTML, CSS, Tailwind, JS)
    ├── index.html
    ├── css/
    └── js/
```

---

## 👨‍💻 Autor

**Mauricio Paiva Barbosa**  
Estudante de Análise e Desenvolvimento de Sistemas — **FIAP** (RM: 575638)  
[LinkedIn](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fmauricio-paiva-%2F)
