# Lista de Funcionalidades

Esta página descreve as funcionalidades que o sistema de gestão da **LAN Party NEEI 2026** deve oferecer, agrupadas por área. Cada funcionalidade tem uma identificação única, uma breve descrição e a lista de utilizadores que lhe podem aceder.

> **Legenda:**
> - **Participantes** = Participante UÉ e Participante Externo
> - **Todos** = todos os utilizadores, incluindo o Visitante

Ver também: [[Lista de Utilizadores]]

---

## Contas e Utilizadores

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 1 | Registar conta | Criar uma conta no sistema com email e dados pessoais. Os participantes UÉ são identificados pelo email institucional. | Participante UÉ, Participante Externo |
| Func. 2 | Autenticar | Iniciar e terminar sessão no sistema. | Administrador, Participante UÉ, Participante Externo, Organizador de Torneios, Árbitro, Staff de Check-in, Responsável Financeiro, Consultor de Fair Play |
| Func. 3 | Recuperar palavra-passe | Redefinir a palavra-passe através do email associado à conta. | Administrador, Participante UÉ, Participante Externo, Organizador de Torneios, Árbitro, Staff de Check-in, Responsável Financeiro, Consultor de Fair Play |
| Func. 4 | Gerir perfil | Consultar e alterar os dados pessoais da conta. | Participante UÉ, Participante Externo, Organizador de Torneios, Árbitro, Staff de Check-in, Responsável Financeiro, Consultor de Fair Play |
| Func. 5 | Gerir utilizadores e permissões | Criar, editar, bloquear e remover contas, e atribuir papéis (Organizador, Árbitro, Staff, Consultor, etc.). | Administrador |

---

## Inscrição no Evento e Pagamentos

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 6 | Configurar evento | Definir datas, local, número máximo de inscrições e preço da inscrição para externos. | Administrador |
| Func. 7 | Inscrever-se no evento | Submeter a inscrição na LAN Party, sujeita ao limite de vagas. | Participante UÉ, Participante Externo |
| Func. 8 | Pagar inscrição | Efetuar o pagamento da inscrição através do sistema de pagamentos externo. A inscrição só fica confirmada após o pagamento. | Participante Externo |
| Func. 9 | Cancelar inscrição no evento | Anular a inscrição no evento (e, consequentemente, nos torneios). | Participante UÉ, Participante Externo |
| Func. 10 | Gerir pagamentos e reembolsos | Consultar o estado dos pagamentos e efetuar reembolsos quando aplicável. | Responsável Financeiro, Administrador |
| Func. 11 | Consultar relatórios de inscrições | Ver estatísticas de inscrições e pagamentos (totais, pendentes, cancelados). | Responsável Financeiro, Administrador |
| Func. 12 | Validar entrada (check-in) | Confirmar a presença do participante no local do evento (ex.: leitura de QR code). | Staff de Check-in |

---

## Torneios

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 13 | Criar torneio | Criar um torneio definindo jogo, formato, regras, número de vagas e horário. | Organizador de Torneios, Administrador |
| Func. 14 | Editar ou cancelar torneio | Alterar os dados de um torneio ou cancelá-lo. | Organizador de Torneios, Administrador |
| Func. 15 | Consultar torneios | Ver a lista de torneios, respetivas regras, horários e vagas disponíveis. | Todos |
| Func. 16 | Criar e gerir equipa | Criar uma equipa, convidar ou remover membros, para torneios de equipas. | Participante UÉ, Participante Externo |
| Func. 17 | Inscrever-se em torneio | Inscrever-se (ou inscrever a equipa) num torneio. Requer inscrição confirmada no evento. A inscrição fica pendente até à verificação de elegibilidade (Func. 31). | Participante UÉ, Participante Externo |
| Func. 18 | Gerir inscrições no torneio | Aceitar, rejeitar ou remover inscrições de um torneio. | Organizador de Torneios |
| Func. 19 | Gerar bracket e calendário | Gerar a estrutura do torneio (bracket/grupos) e o calendário dos jogos. | Organizador de Torneios |

---

## Resultados

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 20 | Registar resultado | Inserir o resultado de um jogo quando este termina. | Árbitro, Organizador de Torneios |
| Func. 21 | Consultar resultados em tempo real | Ver os resultados e o bracket atualizados durante o torneio. | Todos |
| Func. 22 | Consultar resultados finais | Ver a classificação final e os resultados de torneios já terminados. | Todos |
| Func. 23 | Editar/corrigir resultado | Alterar um resultado já registado, com justificação obrigatória (erro de registo, contestação aceite, desclassificação). Só é permitido enquanto o jogo seguinte não tiver começado; depois disso, apenas o Administrador pode alterar. | Organizador de Torneios, Administrador |
| Func. 24 | Atualizar bracket automaticamente | Após uma correção, o sistema recalcula quem avança e atualiza as fases seguintes do torneio. | Organizador de Torneios, Administrador |
| Func. 25 | Consultar histórico de alterações | Ver todas as alterações feitas a um resultado: valor anterior, valor novo, quem alterou, quando e porquê. | Organizador de Torneios, Administrador |
| Func. 26 | Contestar resultado | Submeter um pedido de revisão de um resultado, com justificação, dentro de um prazo definido após o fim do jogo. | Participante UÉ, Participante Externo |
| Func. 27 | Analisar contestação | Aceitar ou rejeitar um pedido de revisão. Se aceite, leva à correção do resultado (Func. 23). | Organizador de Torneios, Administrador |

---

## Notificações

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 28 | Receber notificações | Receber avisos sobre a inscrição, o início dos jogos, alterações a resultados e decisões de elegibilidade ou sanções que afetem o participante ou a sua equipa. | Participante UÉ, Participante Externo |

---

## Integridade e Fair Play

| ID | Funcionalidade | Descrição | Utilizadores |
|----|----------------|-----------|--------------|
| Func. 29 | Definir requisitos mínimos | Definir os requisitos para participar num torneio (ex.: conta de jogo válida, idade mínima, software anti-cheat obrigatório, aceitação do regulamento). | Organizador de Torneios, Administrador, Consultor de Fair Play |
| Func. 30 | Aceitar regulamento de fair play | Ao inscrever-se num torneio, o participante aceita o regulamento e declara que não utiliza batota. | Participante UÉ, Participante Externo |
| Func. 31 | Verificar elegibilidade | Confirmar se o participante cumpre os requisitos mínimos antes de a inscrição no torneio ser aprovada (ex.: verificar historial de banimentos por batota). | Consultor de Fair Play |
| Func. 32 | Reportar suspeita de batota | Denunciar um jogador ou equipa suspeita de usar hacks ou outro tipo de batota, com descrição e provas (ex.: capturas de ecrã, vídeo). | Participante UÉ, Participante Externo, Árbitro |
| Func. 33 | Investigar denúncia | Analisar uma denúncia de batota e as provas associadas, e registar a conclusão. | Consultor de Fair Play |
| Func. 34 | Aplicar sanção | Aplicar uma sanção a um participante ou equipa (advertência, desclassificação do torneio ou banimento do evento). Uma desclassificação leva à correção dos resultados (Func. 23). | Consultor de Fair Play, Organizador de Torneios, Administrador |
| Func. 35 | Consultar histórico de sanções | Ver as sanções aplicadas, a quem, por quem, quando e porquê. | Consultor de Fair Play, Organizador de Torneios, Administrador |
| Func. 36 | Consultar estado de elegibilidade | Ver se a inscrição no torneio está pendente de verificação, aprovada ou recusada, e o respetivo motivo. | Participante UÉ, Participante Externo |