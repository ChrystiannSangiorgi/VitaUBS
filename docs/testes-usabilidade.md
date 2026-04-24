# 🧪 Testes de Usabilidade — Diário de Interações | VitaUBS

> **Data das sessões:** 21/04/2026  
> **Protótipo testado:** Balsamiq Cloud — média fidelidade  
> **Duração média por sessão:** 20 minutos  
> **Fundamento:** Nielsen & Landauer (1993) — 5 participantes identificam ~85% dos problemas de usabilidade

---

## Protocolo de Teste

Cada sessão seguiu o roteiro abaixo:

1. **Abertura (2 min)** — apresentação e assinatura do TCLE. Instrução: *"Não estamos testando você, estamos testando o app. Não existe resposta certa ou errada."*
2. **Teste de 5 Segundos** — tela Home exibida por 5 segundos. Pergunta: *"O que você entendeu que esse app faz?"*
3. **Tarefa 1 — Think-Aloud + Observação Contextual** — *"Imagine que você precisa da Metformina. Tente descobrir se ela está disponível na UBS mais perto de você usando o VitaUBS."*
4. **Tarefa 2 — Think-Aloud** — *"O remédio está indisponível. Como você faria para ser avisado quando chegar?"*
5. **Encerramento** — perguntas abertas com Eco, Bumerangue e Paradoxo do Feedback Positivo.

---

## Perfil dos Participantes

| Participante | Idade | Perfil | Familiaridade Digital | Técnicas Aplicadas |
|---|---|---|---|---|
| Tereza | 71 | Idosa, usuária SUS | Usa só WhatsApp | Think-Aloud, 5s, Eco |
| Reinaldo | 65 | Idoso, usuário SUS | Usa smartphone regularmente | Think-Aloud, Observação |
| Denise | 38 | Filha cuidadora | Alta familiaridade | Think-Aloud, Bumerangue |
| Ivone | 74 | Idosa, usuária SUS | Nunca usou app de saúde | Think-Aloud, 5s, Eco |
| João | 67 | Idoso, usuário SUS | Usa aplicativos bancários | Think-Aloud, Paradoxo |

---

## Sessão P1 — Tereza, 71 anos

**Técnicas:** Think-Aloud · Teste de 5 Segundos · Técnica do Eco

### Teste de 5 Segundos
> *"Tem um botão e uma foto... não entendi muito bem o que era."*

Não identificou o propósito do app na primeira exposição.

### Tarefa 1 — Buscar Metformina
Tereza ficou alguns segundos olhando para a tela Home sem interagir. Perguntou em voz alta: *"Onde eu escrevo?"*. Tentou tocar no logo do app antes de localizar o campo de busca. Após encontrá-lo, digitou o nome corretamente, mas demorou a identificar o resultado — olhou para o ícone ✅ sem ler o texto ao lado.

- ✅ Concluiu a tarefa
- 🔢 Toques: **8** (meta: 3)
- 💬 Verbalizou: *"Acho que tem, mas não tenho certeza"*

### Tarefa 2 — Ativar notificação
Não percebeu o pop-up de notificação imediatamente e tentou fechar a tela. Pesquisador aplicou **Técnica do Eco** — repetindo *"Aviso?"* após ela mencionar a palavra. Tereza respondeu: *"Ah, é pra me avisar quando tiver o remédio?"* — compreendeu a função, mas apenas após estímulo verbal.

### Problemas Identificados
1. Campo de busca pouco saliente na Home — não percebido como ponto de entrada principal
2. Ícone ✅ sem texto grande o suficiente para usuária com baixa familiaridade digital
3. Pop-up de notificação com linguagem técnica e tempo de exibição insuficiente
4. Número de toques muito acima da meta (8 vs. 3)

---

## Sessão P2 — Reinaldo, 65 anos

**Técnicas:** Think-Aloud · Observação Contextual

### Tarefa 1 — Buscar Metformina
Reinaldo completou a tarefa em 3 toques, dentro da meta. Verbalizou: *"É parecido com o iFood, muito fácil"*. Identificou a Metformina e localizou a UBS mais próxima sem dúvidas. Observação contextual revelou que ele não leu os filtros de resultado e não percebeu a aba "Disponíveis". Sugeriu espontaneamente adicionar foto da UBS na listagem.

- ✅ Concluiu a tarefa
- 🔢 Toques: **3** (dentro da meta)
- 💬 Verbalizou: *"É parecido com o iFood, muito fácil"*

### Tarefa 2 — Ativar notificação
Ativou a notificação sem dificuldades. Comentou que o app deveria enviar o aviso também por WhatsApp, pois *"minhas notificações do celular eu acabo esquecendo de ver"*. Classificou o carrossel de campanhas de saúde na Home como *"poluição visual"*.

### Problemas Identificados
1. Filtros de resultado não percebidos durante navegação natural
2. Carrossel de campanhas percebido como ruído visual
3. Ausência de notificação via WhatsApp como canal alternativo

---

## Sessão P3 — Denise, 38 anos

**Técnicas:** Think-Aloud · Técnica do Bumerangue

### Tarefa 1 — Buscar Metformina
Denise completou a tarefa em 2 toques, abaixo da meta. Verbalizou que a interface é intuitiva, mas sentiu falta de filtrar por remédio e UBS favorita ao mesmo tempo. Comentou: *"Minha mãe usa três remédios diferentes, eu queria ver os três de uma vez"*.

- ✅ Concluiu a tarefa
- 🔢 Toques: **2** (abaixo da meta — usuária avançada)
- 💬 Verbalizou: *"Intuitivo, mas falta busca de múltiplos remédios"*

### Tarefa 2 — Ativar notificação
Ao tentar ativar a notificação, perguntou ao pesquisador: *"Mas esse aviso vai pro celular de quem?"*. Pesquisador aplicou **Técnica do Bumerangue**: *"O que você esperaria que acontecesse?"*. Denise: *"Que viesse pro meu celular, já que eu cuido da minha mãe — ela não veria a notificação."* — revelou a ausência do Modo Cuidador como a principal lacuna funcional do app.

### Problemas Identificados
1. **Ausência do Modo Cuidador** — lacuna crítica para o perfil cuidador
2. Destino da notificação de reposição não está claro na interface
3. Busca simultânea de múltiplos medicamentos não suportada

---

## Sessão P4 — Ivone, 74 anos

**Técnicas:** Think-Aloud · Teste de 5 Segundos · Técnica do Eco

### Teste de 5 Segundos
> *"Não entendi muito bem... tem um botão e uma foto."*

Não identificou o propósito do app — pior resultado entre todos os participantes.

### Tarefa 1 — Buscar Metformina
Ivone tentou tocar no logo acreditando ser um botão. Verbalizou: *"Esse negocinho não tá funcionando"*. Após localizar o campo de busca com dificuldade, digitou "METFORMINA" com erros de toque por tremor leve nas mãos. Não concluiu a tarefa sem auxílio verbal.

- ❌ Não concluiu sem auxílio
- 🔢 Toques: **14**
- 💬 Verbalizou: *"Esse negocinho não tá funcionando"*

### Tarefa 2 — Ativar notificação
Não encontrou o pop-up de notificação — fechou a tela antes de vê-lo. Disse: *"Acho que não tem jeito de avisar não"*. Pesquisador aplicou **Técnica do Eco** — *"Não tem jeito?"* — Ivone: *"Não vi nada escrito assim não"*.

### Problemas Identificados
1. Propósito do app não compreendido em 5 segundos
2. Campo de busca não intuitivo como ponto de entrada para usuária sem experiência digital
3. Área de toque insuficiente para usuário com tremor nas mãos
4. Pop-up de notificação com tempo de exibição muito curto
5. Ausência de busca por voz como alternativa à digitação

---

## Sessão P5 — João, 67 anos

**Técnicas:** Think-Aloud · Paradoxo do Feedback Positivo

### Tarefa 1 — Buscar Metformina
João completou a tarefa em 3 toques, dentro da meta. Verbalizou: *"É parecido com o app do banco, fácil de usar"*. Identificou a Metformina e a UBS rapidamente. Não utilizou os filtros de resultado — observação indicou que ele não os percebeu visualmente.

- ✅ Concluiu a tarefa
- 🔢 Toques: **3** (dentro da meta)
- 💬 Verbalizou: *"É parecido com o app do banco, fácil de usar"*

### Tarefa 2 — Ativar notificação
Concluiu sem dificuldades e elogiou o app genericamente: *"Adorei, ficou ótimo"*. Pesquisador aplicou **Paradoxo do Feedback Positivo**: *"O que especificamente você achou ótimo?"*. João: *"Bem... a letra é grande, dá pra ler... mas esse botão aqui ficou pequeno"* — apontando para o botão "Quero ser avisado". O elogio genérico mascarava uma crítica real.

### Problemas Identificados
1. Botão "Quero ser avisado" percebido como pequeno para o perfil de usuário idoso
2. Filtros de resultado não percebidos visualmente
3. Elogio inicial não refletia satisfação real — confirmando a importância do Paradoxo do Feedback Positivo

---

## Síntese Geral dos Resultados

### Problemas Identificados por Frequência

| Problema | Participantes afetados | Severidade |
|---|---|---|
| Campo de busca pouco saliente na Home | Tereza, Ivone | 🔴 Alta |
| Botão "Quero ser avisado" pequeno | João, Ivone | 🔴 Alta |
| Pop-up de notificação com tempo curto | Tereza, Ivone | 🔴 Alta |
| Filtros de resultado não percebidos | Reinaldo, Denise, João | 🟡 Média |
| Ausência do Modo Cuidador | Denise | 🔴 Alta (perfil cuidador) |
| Carrossel percebido como ruído visual | Reinaldo | 🟢 Baixa |
| Ausência de notificação via WhatsApp | Reinaldo | 🟡 Média |
| Busca por voz ausente | Ivone | 🟡 Média |

### Decisões Validadas Positivamente ✅
- Fonte ampliada e contraste elevado — percebidos por João como diferencial positivo
- Feedback duplo (ícone + texto) nos resultados — ajudou Reinaldo e João a identificar status
- Integração com Waze/Google Maps — aprovada por todos os participantes que chegaram até essa tela

### Aplicação das Técnicas — Eficácia

| Técnica | Insight obtido |
|---|---|
| **Teste de 5 Segundos** | Revelou que o propósito não é imediatamente compreensível para usuários sem experiência digital |
| **Think-Aloud** | Expôs o raciocínio por trás de cada toque — identificou pontos de dúvida não observáveis externamente |
| **Observação Contextual** | Revelou que filtros e carrossel passam despercebidos sem atenção direcionada |
| **Técnica do Eco** | Aprofundou a compreensão de Tereza e Ivone sobre a função de notificação |
| **Técnica do Bumerangue** | Revelou, com Denise, a lacuna crítica do Modo Cuidador |
| **Paradoxo do Feedback Positivo** | Converteu elogio genérico de João em crítica específica ao botão de notificação |

---

## Recomendações para v2.0

Com base nos achados dos testes:

1. **Ampliar o campo de busca na Home** — torná-lo o elemento mais saliente da tela, com texto de instrução visível
2. **Aumentar o botão "Quero ser avisado"** — largura total, altura mínima de 56px
3. **Substituir pop-up por banner persistente** — notificação de indisponibilidade que não desaparece sozinha
4. **Destacar visualmente os filtros** — usar chips ou tabs com mais contraste
5. **Implementar Modo Cuidador** — prioridade máxima para v2.0
6. **Adicionar notificação via WhatsApp** — canal alternativo ao push notification
7. **Implementar busca por voz** — acessibilidade para usuários com dificuldade de digitação
8. **Remover ou reduzir o carrossel** — ou torná-lo opt-in na configuração

---

*[← Voltar ao README](../README.md)*
