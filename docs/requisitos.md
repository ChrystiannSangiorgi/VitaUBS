# 📋 Requisitos — VitaUBS

> Documentação completa dos requisitos funcionais e não funcionais, alinhados ao protótipo de média fidelidade (23 telas, Balsamiq Cloud).

---

## Requisitos Funcionais {#funcionais}

| ID | Requisito | Descrição | Prioridade | Tela(s) |
|---|---|---|---|---|
| RF01 | Onboarding | Duas telas de introdução com opção de pular | Alta | 02, 03 |
| RF02 | Login com credenciais | Login com CPF, e-mail ou telefone e senha | Alta | 04 |
| RF03 | Login com Google | Autenticação via Google como alternativa | Média | 04 |
| RF04 | Recuperação de acesso | Código enviado a celular ou e-mail (2 etapas) | Alta | 10, 11 |
| RF05 | Cadastro em 4 etapas | celular → CPF → e-mail → dados finais | Alta | 05–08 |
| RF06 | Consentimento LGPD | Checkbox obrigatório antes de concluir cadastro | Alta | 09 |
| RF07 | Busca de medicamento | Busca por nome + histórico ao clicar no campo | Alta | 12, 13 |
| RF08 | Filtro de resultados | Abas "perto de mim" e "disponíveis" | Média | 13 |
| RF09 | Resultado de disponibilidade | Status disponível/indisponível com feedback visual e textual | Alta | 13 |
| RF10 | Notificação de reposição | Pop-up nativo ao encontrar remédio indisponível | Alta | 13 |
| RF11 | Link para UBS com estoque | Link direto para a UBS mais próxima com o medicamento | Alta | 13 |
| RF12 | Adicionar ao histórico | Adicionar medicamento à lista "Meus remédios" | Média | 13 |
| RF13 | Histórico de buscas | Lista de medicamentos pesquisados com último status | Média | 14 |
| RF14 | Carrossel de campanhas | Campanhas de saúde pública na Home | Baixa | 12 |
| RF15 | Mapa de UBS próximas | Mapa com localização das UBS próximas | Alta | 15 |
| RF16 | Rotas para a UBS | Integração com Waze ou Google Maps | Alta | 15 |
| RF17 | Favoritar UBS | Salvar UBS para acesso rápido | Média | 15 |
| RF18 | Detalhes da UBS | Endereço e horário de funcionamento | Alta | 16 |
| RF19 | Avaliação da UBS | Campo textual opcional de avaliação | Baixa | 16 |
| RF20 | Estoque pessoal | Registro de cartelas com alertas de estoque baixo | Média | 17 |
| RF21 | Ordenação do estoque | Filtro por quantidade ou ordem alfabética | Baixa | 17 |
| RF22 | Lembretes de uso | Configurar horários de lembrete para medicamentos | Média | 18 |
| RF23 | Menu de perfil | Acesso a identificação, endereço, configurações, ajuda | Alta | 19 |
| RF24 | Editar identificação | Nome, CPF, celular e e-mail editáveis | Alta | 20 |
| RF25 | Gerenciar endereços | Até dois endereços com cidade, CEP e estado | Alta | 21 |
| RF26 | Configurações do app | Toggles para notificações, localização e biometria | Média | 22 |
| RF27 | Central de ajuda | Campo de pesquisa e perguntas frequentes (FAQ) | Baixa | 23 |
| RF28 | Excluir conta | Exclusão permanente da conta pelo menu de perfil | Baixa | 19 |

---

## Requisitos Não Funcionais {#nao-funcionais}

### Acessibilidade

| ID | Requisito | Critério |
|---|---|---|
| RNF01 | Fonte mínima de 16pt | Títulos ≥ 20pt · Corpo ≥ 16pt |
| RNF02 | Contraste ≥ 4,5:1 | WCAG 2.1 nível AA — validado com A11y no Figma |
| RNF03 | Área de toque ≥ 44×44px | Nenhum elemento interativo abaixo do mínimo |
| RNF04 | Ícone + texto sempre juntos | 100% dos ícones de navegação com rótulo textual |
| RNF05 | Feedback duplo de status | ícone + texto + cor simultaneamente |
| RNF06 | Linguagem simples | Nome técnico acompanhado do nome popular |
| RNF07 | Botões de largura total | Todos os botões primários em largura total da tela |

### Usabilidade

| ID | Requisito | Critério |
|---|---|---|
| RNF08 | Máximo 3 toques por tarefa | Validado em testes Think-Aloud |
| RNF09 | Mensagens de erro claras | Sem código técnico visível ao usuário |
| RNF10 | Feedback de carregamento | Nenhuma tela em branco durante carregamento |
| RNF11 | Consistência visual | Design System em 100% das 23 telas |
| RNF12 | Confirmação de ações destrutivas | Modal de confirmação para excluir conta |
| RNF13 | Checkbox LGPD obrigatório | Botão desabilitado até aceite |
| RNF14 | Progresso no cadastro | Indicador de etapa visível nas 4 telas |

### Desempenho, Segurança e Escalabilidade

| ID | Requisito | Critério |
|---|---|---|
| RNF15 | Resposta em ≤ 3 segundos | Medido em Android 8.0 · 2GB RAM |
| RNF16 | Compatibilidade | Android 8.0+ e iOS 13+ |
| RNF17 | Funcionamento offline parcial | Histórico, estoque e perfil acessíveis sem conexão |
| RNF18 | Conformidade LGPD | Consentimento obrigatório · dados não compartilhados |
| RNF19 | Autenticação biométrica | Toggle configurável pelo usuário |
| RNF20 | Recuperação segura | Fluxo de 2 etapas via código |
| RNF21 | Arquitetura preparada para API | Camada de dados isolada para substituição futura do mock |

---

## Fora do Escopo — v1.0

- **Modo Cuidador** — previsto para v2.0
- Integração real com API do sistema HÓRUS
- Agendamento de retirada de medicamento
- Busca por voz
- Notificação via WhatsApp
- Múltiplos perfis de familiares simultâneos
- Chat com atendente da UBS

---

*[← Voltar ao README](../README.md)*
