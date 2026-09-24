# 1. Tipos de Utilizadores

## U1 — Visitante

### Descrição

O Visitante é um utilizador que acede ao sistema sem possuir uma sessão autenticada.

Este utilizador pode consultar a informação disponibilizada publicamente pelo sistema, mas não possui permissões para realizar operações que necessitem de autenticação.

### Destina-se a

- Pessoas interessadas na LAN Party;
- Pessoas que pretendam consultar informações sobre os torneios;
- Pessoas que ainda não tenham criado ou iniciado sessão numa conta.

### Principais acessos

- Consultar informação geral da LAN Party;
- Consultar os torneios disponíveis;
- Consultar regras dos torneios;
- Consultar horários;
- Consultar resultados e classificações que sejam disponibilizados publicamente.

### Restrições

O Visitante não pode:

- Inscrever-se na LAN Party;
- Inscrever-se num torneio;
- Gerir uma equipa;
- Gerir os seus dados pessoais;
- Aceder a funcionalidades reservadas a utilizadores autenticados.

> Ao iniciar sessão, o utilizador deixa de ser considerado Visitante e passa a utilizar o sistema de acordo com o papel associado à sua conta.

---

# 3. Participantes

Os participantes são os utilizadores que pretendem participar na LAN Party e nos torneios disponibilizados pelo evento.

Existem dois tipos de participantes:

- **Participante UÉ (Interno)**;
- **Participante Externo**.

Ambos possuem funcionalidades semelhantes, existindo diferenças relativamente à sua relação com a Universidade de Évora e aos requisitos de inscrição.

---

## U2 — Participante UÉ (Interno)

### Descrição

É o utilizador que pertence à Universidade de Évora e que pretende participar na LAN Party.

A identificação do participante UÉ é realizada através dos dados associados à sua conta, incluindo o email institucional.

### Destina-se a

- Estudantes da Universidade de Évora;
- Outros membros da Universidade de Évora elegíveis para participar no evento.

### Principais acessos

- Criar uma conta;
- Autenticar-se no sistema;
- Gerir o seu perfil;
- Inscrever-se na LAN Party;
- Consultar o estado da sua inscrição;
- Inscrever-se nos torneios;
- Criar e gerir equipas, quando aplicável;
- Consultar torneios;
- Consultar rankings e classificações;
- Consultar resultados;
- Contestar resultados;
- Receber notificações relacionadas com a sua participação.

### Restrições

O Participante UÉ não pode:

- Gerir outros utilizadores;
- Criar ou eliminar torneios;
- Alterar resultados de jogos;
- Gerir pagamentos de outros participantes;
- Alterar permissões de outros utilizadores.

---

## U3 — Participante Externo

### Descrição

É o utilizador que não pertence à Universidade de Évora e que pretende participar na LAN Party.

### Destina-se a

- Pessoas externas à Universidade de Évora que pretendam participar no evento.

### Principais acessos

- Criar uma conta;
- Autenticar-se no sistema;
- Gerir o seu perfil;
- Inscrever-se na LAN Party;
- Efetuar o pagamento da inscrição;
- Consultar o estado da sua inscrição;
- Inscrever-se nos torneios;
- Criar e gerir equipas, quando aplicável;
- Consultar torneios;
- Consultar rankings e classificações;
- Consultar resultados;
- Contestar resultados;
- Receber notificações relacionadas com a sua participação.

### Restrições

O Participante Externo não pode:

- Gerir outros utilizadores;
- Criar ou eliminar torneios;
- Alterar resultados;
- Gerir pagamentos de outros participantes;
- Alterar permissões de outros utilizadores.

---

# 4. Organização

A Organização é constituída pelos utilizadores responsáveis pela gestão e funcionamento da LAN Party.

Dentro da organização existem diferentes funções, cada uma com permissões específicas.

A estrutura definida é:

                                      ┌──────────────────────────────┐
                                      │      ADMINISTRADOR           │
                                      │                              │
                                      │ Utilizador com permissões    │
                                      │ administrativas globais     │
                                      │ do sistema.                  │
                                      └──────────────┬───────────────┘
                                                     │
                         ┌───────────────────────────┼───────────────────────────┐
                         │                           │                           │
                         ▼                           ▼                           ▼
              ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
              │ GESTÃO DE           │    │ GESTÃO DE           │    │ CONFIGURAÇÃO E      │
              │ UTILIZADORES        │    │ PERMISSÕES          │    │ SUPERVISÃO          │
              └──────────┬──────────┘    └──────────┬──────────┘    └──────────┬──────────┘
                         │                           │                           │
             ┌───────────┼───────────┐      ┌───────┼────────┐       ┌──────────┼──────────┐
             │           │           │      │       │        │       │          │          │
             ▼           ▼           ▼      ▼       ▼        ▼       ▼          ▼          ▼
          Criar       Editar      Bloquear  Atribuir  Alterar  Remover  Configurar  Supervisionar  Intervir
          contas      contas      contas    papéis    acessos  acessos  evento      sistema      em operações
                                                                                                  administrativas
                                                     │
                                                     ▼
                                    ┌────────────────────────────────┐
                                    │      PAPÉIS DISPONÍVEIS        │
                                    └───────────────┬────────────────┘
                                                    │
                 ┌──────────────────────────────────┼──────────────────────────────────┐
                 │                                  │                                  │
                 ▼                                  ▼                                  ▼
       ┌──────────────────┐               ┌──────────────────┐               ┌──────────────────┐
       │ RESPONSÁVEL      │               │ RESPONSÁVEL      │               │ RESPONSÁVEL      │
       │ DO TORNEIO       │               │ DE ARBITRAGEM    │               │ FINANCEIRO       │
       ├──────────────────┤               ├──────────────────┤               ├──────────────────┤
       │ • Criar torneios │               │ • Gerir jogos    │               │ • Gerir          │
       │ • Editar torneios│               │ • Registar       │               │   pagamentos     │
       │ • Gerir inscritos│               │   resultados     │               │ • Reembolsos     │
       │ • Gerir equipas  │               │ • Acompanhar     │               │ • Consultar      │
       │ • Gerir bracket  │               │   partidas       │               │   relatórios     │
       └──────────────────┘               └──────────────────┘               └──────────────────┘
                                                   
                                                   
                                      ┌──────────────────────────────┐
                                      │      PRINCÍPIO DE ACESSO     │
                                      ├──────────────────────────────┤
                                      │ Cada utilizador possui apenas│
                                      │ as permissões correspondentes│
                                      │ ao papel que lhe foi atribuído│
                                      │ pelo Administrador.           │
                                      └──────────────────────────────┘