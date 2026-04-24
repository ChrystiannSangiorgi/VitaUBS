# VitaUBS 💊
### Aplicativo mobile para consulta de medicamentos nas farmácias das UBS

> Projeto acadêmico de UX/IX — Ciências da Computação & Análise e Desenvolvimento de Sistemas  
> Universidade Cidade de São Paulo (UNICID) — 2026

---

## 📌 Visão Geral

O **VitaUBS** é um aplicativo mobile projetado para eliminar o deslocamento desnecessário de idosos até as Unidades Básicas de Saúde (UBS). Com o app, o usuário consegue verificar — antes de sair de casa — se o medicamento de uso contínuo está disponível na farmácia da UBS mais próxima.

| | |
|---|---|
| **Tipo** | Projeto acadêmico — UX/IX |
| **Plataforma** | Mobile (Android / iOS) |
| **Público-alvo** | Idosos usuários do SUS + familiares cuidadores |
| **Duração** | 1 semana (sprint intensivo) |
| **Ferramentas** | Miro · Balsamiq Cloud · Figma · Notion · Trello |
| **Protótipo** | [Acessar no Balsamiq](https://balsamiq.cloud/sqkd69x/pw6wnig) |

---

## 👥 Equipe

| Nome | Papel |
|---|---|
| Chrystiann Caesar Sangiorgi de Oliveira | PM / Scrum Master |
| Victoria Cerqueira Viana | UX Researcher |
| Matheus Cardoso | Analista de Requisitos |
| Nathan De Oliveira Soares | Designer Mid-fi (Balsamiq) |
| Gabriel Paiva da Silva Souza | Designer Hi-fi (Figma) |

---

## 🔍 O Problema

Milhões de idosos brasileiros dependem de medicamentos de uso contínuo distribuídos gratuitamente pelo SUS. O processo atual exige que o usuário se desloque fisicamente até a UBS — sem nenhuma informação prévia sobre o estoque — apenas para descobrir, na fila, que o remédio está em falta.

```
Idoso percebe que     →    Organiza     →    Desloca-se     →    Descobre que    →    Volta
o remédio está            documentos        ~30 min de           o estoque            sem
acabando                  e pede carona     ônibus               acabou               remédio
    😰                        😟                😓                   😠                  😞
```

**Impacto real:** Ônus físico, emocional e financeiro para um público com mobilidade frequentemente reduzida, que depende de terceiros para se locomover.

---

## 👤 Personas

### José Antônio da Silva — Paciente Idoso
> *"Eu só queria resolver isso sem precisar depender de alguém toda vez."*

- 72 anos · São Paulo · Aposentado · R$ 1.800/mês
- Mora sozinho, filhos trabalham o dia todo
- Usa apenas WhatsApp e chamadas no celular
- Evita instalar apps por medo de errar
- Prefere mensagens de áudio a digitação

### Mariana Souza — Familiar Cuidadora
> *"Eu preciso garantir que meu pai esteja bem, mesmo quando não posso estar com ele."*

- 38 anos · São Paulo · Ensino superior · R$ 5.000/mês
- Rotina intensa — não consegue acompanhar o pai sempre
- Alta familiaridade digital (banco, delivery, transporte)
- Valoriza notificações e visibilidade das informações

📄 [Ver personas completas](docs/personas.md)

---

## 🗺️ Jornada do Usuário

O mapeamento da jornada atual revelou **5 pontos críticos de fricção** e suas respectivas oportunidades de design:

| Fase | Emoção dominante | Oportunidade |
|---|---|---|
| Perceber que o remédio está acabando | 😰 Ansiedade | Alerta preventivo de estoque pessoal |
| Planejar a ida à UBS | 😟 Incerteza | Consulta prévia de disponibilidade |
| Deslocamento (~30 min) | 😓 Esforço físico | — |
| Descobrir que o estoque acabou | 😠 Frustração | Notificação de reposição |
| Retorno sem o remédio | 😞 Desmotivação | Agendamento de retirada |

**Jornada futura com VitaUBS:** abre o app → busca o remédio → vê disponibilidade → vai à UBS com segurança. Se indisponível: ativa notificação e aguarda em casa.

📄 [Ver jornada completa](docs/jornada-usuario.md)

---

## 🎯 Partido de Projeto — Principais Decisões de Design

| Decisão | Por quê |
|---|---|
| Cadastro progressivo em 4 etapas | Reduz carga cognitiva por tela (Sweller, 1988) |
| Consentimento LGPD com checkbox obrigatório | Conformidade com Lei nº 13.709/2018 |
| Máximo de 3 toques por tarefa principal | Princípio de redução de fricção |
| Fonte ≥ 16pt + contraste ≥ 4,5:1 | WCAG 2.1 nível AA — acessibilidade visual |
| Feedback duplo: ícone + texto + cor | Acessibilidade para daltônicos |
| Estoque pessoal por cartela com alertas | Funcionalidade proativa além da consulta |
| Lembretes de uso de medicamento | Necessidade comum do público idoso |
| Rotas via Waze / Google Maps | Aproveita apps já familiares ao usuário |
| Dados mockados (Wizard of Oz) | Ausência de API pública do sistema HÓRUS |
| Modo Cuidador removido do escopo | Limitação de prazo → previsto para v2.0 |

---

## 📱 Protótipo — 23 Telas em 6 Fluxos

| Fluxo | Telas | Descrição |
|---|---|---|
| 1 · Entrada | 01–03 | Splash Screen + Onboarding (2 telas) |
| 2 · Autenticação | 04–11 | Login · Cadastro (4 etapas) · LGPD · Recuperação de acesso |
| 3 · Home e Busca | 12–14 | Home com carrossel · Resultados com filtros · Histórico |
| 4 · UBS | 15–16 | Mapa com rotas · Detalhes + Avaliação |
| 5 · Meus Remédios | 17–18 | Estoque por cartela · Lembretes de uso |
| 6 · Perfil | 19–23 | Menu · Identificação · Endereços · Configurações · Ajuda |

🔗 [Acessar protótipo interativo no Balsamiq](https://balsamiq.cloud/sqkd69x/pw6wnig)

📁 [Ver wireframes em PDF](assets/wireframes/)

---

## 🧪 Testes de Usabilidade

Sessões realizadas com **5 participantes** representativos, seguindo Nielsen & Landauer (1993): 5 usuários identificam ~85% dos problemas de usabilidade.

### Técnicas utilizadas
- **Think-Aloud** — verbalização de pensamentos durante a interação
- **Teste de 5 Segundos** — compreensão do propósito na tela Home
- **Observação Contextual** — registro de comportamentos não verbalizados
- **Técnica do Eco** — aprofundamento de respostas
- **Técnica do Bumerangue** — revelação de expectativas implícitas
- **Paradoxo do Feedback Positivo** — investigação de elogios genéricos

### Participantes

| Participante | Idade | Perfil | Técnicas |
|---|---|---|---|
| Tereza | 71 | Idosa, usa só WhatsApp | Think-Aloud, 5s, Eco |
| Reinaldo | 65 | Idoso, smartphone regular | Think-Aloud, Observação |
| Denise | 38 | Filha cuidadora | Think-Aloud, Bumerangue |
| Ivone | 74 | Idosa, sem exp. digital | Think-Aloud, 5s, Eco |
| João | 67 | Idoso, usa apps bancários | Think-Aloud, Paradoxo |

### Principais achados

✅ **Validados positivamente:**
- Fonte ampliada e contraste elevado
- Feedback duplo (ícone + texto) nos resultados de disponibilidade
- Integração com Waze/Google Maps

⚠️ **Pontos de melhoria identificados:**
- Campo de busca pouco saliente na Home (Tereza e Ivone não o identificaram)
- Botão "Quero ser avisado" percebido como pequeno (João e Ivone)
- Pop-up de notificação com tempo de exibição insuficiente (Tereza e Ivone)
- Filtros de resultado não percebidos por 3 dos 5 participantes
- Ausência do Modo Cuidador — lacuna crítica (Denise)

📄 [Ver diário completo de interações](docs/testes-usabilidade.md)

---

## 📋 Requisitos

### Funcionais (28 RFs)
Cobrem autenticação, busca, consulta de disponibilidade, notificações, mapa, estoque pessoal, lembretes, perfil e ajuda.

📄 [Ver todos os requisitos funcionais](docs/requisitos.md#funcionais)

### Não Funcionais (21 RNFs)
Acessibilidade · Usabilidade · Desempenho · Segurança (LGPD) · Escalabilidade

📄 [Ver todos os requisitos não funcionais](docs/requisitos.md#nao-funcionais)

---

## ⚙️ Limitação Técnica Principal

Não existe atualmente uma **API pública** para consulta de estoque farmacêutico nas UBS brasileiras. O sistema **HÓRUS** (Ministério da Saúde) armazena esses dados internamente, sem exposição pública.

**Solução adotada:** dados simulados com a técnica **Wizard of Oz** (Kelley, 1984) — metodologicamente reconhecida em pesquisa de UX e adequada para validação de protótipos.

**Caminho futuro:** exposição dos dados via API aberta seria viável sob a Lei de Acesso à Informação (Lei nº 12.527/2011), o que tornaria o VitaUBS plenamente funcional sem mudanças arquiteturais na camada de interface.

---

## 🚀 Próximos Passos — v2.0

- [ ] **Modo Cuidador** — familiar gerencia remédios do idoso pelo próprio celular
- [ ] Integração real com API do sistema HÓRUS ou sistemas municipais
- [ ] Agendamento de retirada de medicamento pelo app
- [ ] Busca por voz para usuários com dificuldade de digitação
- [ ] Notificação via WhatsApp como canal alternativo
- [ ] Suporte a múltiplos perfis de familiares simultâneos

---

## 📁 Estrutura do Repositório

```
vitaubs/
├── README.md                  ← Este arquivo (case completo)
├── docs/
│   ├── personas.md            ← Personas detalhadas
│   ├── jornada-usuario.md     ← Jornada atual e futura
│   ├── requisitos.md          ← RF e RNF completos
│   └── testes-usabilidade.md  ← Diário de interações
├── assets/
│   ├── personas/
│   │   └── Persona.pdf
│   ├── research/
│   │   ├── Mapa_de_empatia.pdf
│   │   └── Jornada_do_usuario.pdf
│   └── wireframes/
│       ├── VitaUBS_Media_Fidelidade_Balsamiq.pdf
│       └── telas_mvp.png
└── report/
    └── VitaUBS_Relatorio_ABNT.docx
```

---

## 📚 Referências

- BRASIL. **Lei nº 12.527/2011** — Lei de Acesso à Informação.
- BRASIL. **Lei nº 13.709/2018** — LGPD.
- IBGE. **Projeções da população**, 2023.
- ISO **9241-210:2019** — Human-centred design for interactive systems.
- KELLEY, J. F. An iterative design methodology. *ACM Transactions*, 1984.
- NIELSEN, J.; LANDAUER, T. K. A mathematical model of the finding of usability problems. *ACM INTERCHI'93*, 1993.
- SWELLER, J. Cognitive load during problem solving. *Cognitive Science*, 1988.
- W3C. **WCAG 2.1**, 2018.

---

<div align="center">
  <sub>Projeto desenvolvido para a disciplina de Interface e Jornada do Usuário · UNICID · 2026</sub>
</div>
