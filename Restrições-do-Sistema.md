# Restrições do Sistema

Esta página documenta as restrições tecnológicas, operacionais e de negócio identificadas para o sistema de gestão da LAN Party NEEI 2026.

As restrições têm como base o pedido do cliente, a análise dos utilizadores e das funcionalidades do sistema e servem de base à identificação dos Requisitos Não Funcionais (RNF).

As restrições são organizadas de acordo com a seguinte taxonomia de Requisitos Não Funcionais:
- **Product Requirements (Requisitos de Produto)**
- **Organizational Requirements (Requisitos Organizacionais)**
- **External Requirements (Requisitos Externos)**


<img width="938" height="595" alt="Classificação dos Requisitos Não Funcionais" src="https://github.com/user-attachments/assets/47435948-9546-4eb7-a1ab-4091ee55906d" />

# 1. Product Requirements (Requisitos de Produto)

Restrições relacionadas com o comportamento, desempenho, fiabilidade, segurança e características intrínsecas do software.

## 1.1. Efficiency Requirements (Eficiência)

### 1.1.1. Volume de Utilizadores

**Restrição:** O sistema deve suportar o volume de inscrições previsto para a LAN Party.

- O sistema deve suportar cerca de **5000 inscrições** no evento.
- A arquitetura do sistema e a base de dados devem permitir a gestão simultânea das inscrições e dos acessos dos diferentes tipos de utilizadores.
- O sistema deve impedir que sejam aceites inscrições para além das vagas disponíveis.
- Quando várias inscrições forem submetidas simultaneamente, o sistema deve garantir a consistência dos dados e evitar inscrições duplicadas ou acima do limite definido.

### 1.1.2. Sincronização em Tempo Real

**Restrição:** Os resultados dos torneios devem estar disponíveis em tempo real.

- Os resultados dos jogos devem poder ser consultados pelos utilizadores autorizados.
- A atualização dos resultados deve ser refletida no sistema sem atrasos que impeçam a consulta em tempo real.
- As classificações e fases dos torneios devem ser atualizadas de acordo com os resultados registados.
- O sistema deve permitir a consulta dos resultados após o término de cada torneio.
- A implementação pode recorrer a mecanismos de atualização automática ou comunicação em tempo real, quando necessário.

---

## 1.2. Dependability Requirements (Fiabilidade)

### 1.2.1. Integridade dos Dados

**Restrição:** Os dados das inscrições, torneios, pagamentos e resultados devem manter-se consistentes.

- O sistema não deve perder dados durante as operações normais.
- As alterações aos dados devem respeitar as permissões atribuídas ao utilizador.
- Os resultados dos jogos devem manter a sua integridade durante o decorrer dos torneios.
- As alterações que possam afetar classificações ou fases seguintes devem ser refletidas nas informações dependentes.

### 1.2.2. Rastreabilidade e Registo de Auditoria

**Restrição:** As alterações relevantes aos resultados devem ser rastreáveis.

- As alterações aos resultados devem ficar registadas.
- O registo deve identificar, quando aplicável, o valor anterior, o novo valor, o autor da alteração, a data/hora e a respetiva justificação.
- O histórico de alterações não deve poder ser alterado pelos participantes.
- O acesso ao histórico deve estar limitado aos utilizadores da organização com permissões adequadas.

### 1.2.3. Alteração de Resultados

**Restrição:** A alteração de resultados deve estar condicionada às regras de gestão dos torneios.

- Os participantes não podem registar ou alterar resultados.
- O registo e alteração de resultados deve estar limitado aos responsáveis autorizados.
- Quando uma alteração de resultado afetar fases ou classificações posteriores, o sistema deve atualizar as informações afetadas.

---

## 1.3. Security Requirements (Segurança)

### 1.3.1. Controlo de Acessos Baseado em Papéis

**Restrição:** Cada utilizador apenas pode aceder às funcionalidades correspondentes ao seu papel e permissões.

- O sistema deve distinguir entre Visitante, Participante UE, Participante Externo e utilizadores da organização.
- Cada utilizador apenas pode executar operações para as quais possui autorização.
- As funcionalidades administrativas devem estar reservadas aos utilizadores da organização com as permissões adequadas.
- A alteração de permissões deve estar limitada aos utilizadores autorizados.
- O sistema deve impedir o acesso a funcionalidades que não estejam incluídas nas permissões do utilizador.

### 1.3.2. Privacidade dos Dados

**Restrição:** Os participantes não podem aceder aos dados privados de outros utilizadores.

- Um participante pode consultar os seus próprios dados.
- Um participante não pode consultar ou alterar os dados privados de outros participantes.
- Os utilizadores da organização apenas devem aceder aos dados necessários às funções que lhes foram atribuídas.
- O acesso à informação deve respeitar o papel e as permissões atribuídas ao utilizador.

---

# 2. Organizational Requirements (Requisitos Organizacionais)

Restrições resultantes das políticas, procedimentos, funções e condições operacionais da organização responsável pela LAN Party.

## 2.1. Operational Requirements (Operacionais)

### 2.1.1. Gestão de Pagamentos

**Restrição:** Os pagamentos associados às inscrições de participantes externos devem ser tratados de acordo com o mecanismo de pagamento definido para o sistema.

- O sistema deve permitir o tratamento dos pagamentos associados às inscrições de Participantes Externos.
- A inscrição de um Participante Externo deve ficar associada ao respetivo estado de pagamento.
- A confirmação do pagamento deve ser considerada no processo de confirmação da inscrição.
- Os participantes não podem gerir pagamentos ou reembolsos de outros participantes.
- A gestão de pagamentos deve estar limitada aos responsáveis autorizados.

### 2.1.2. Validação de Participantes UE

**Restrição:** Os Participantes UE devem ser identificados de acordo com as regras definidas para este tipo de utilizador.

- O sistema deve distinguir Participantes UE de Participantes Externos.
- A identificação do Participante UE deve utilizar os dados associados à sua conta.
- Quando aplicável, a identificação deve considerar o email institucional da Universidade de Évora.

### 2.1.3. Operações de Check-in

**Restrição:** As operações de receção e check-in devem ser suportadas pelo sistema de forma adequada ao contexto do evento.

- O sistema deve permitir a realização das operações necessárias ao check-in.
- A interface utilizada no check-in deve ser adequada aos dispositivos disponibilizados pela organização.
- Quando definido nas funcionalidades do projeto, o sistema deve permitir a utilização de mecanismos como códigos QR para facilitar o processo de check-in.

### 2.1.4. Verificações Externas

**Restrição:** Algumas operações do evento podem depender de verificações realizadas fora do sistema.

- O sistema deve permitir registar o resultado de verificações externas quando estas forem necessárias.
- O estado de um participante ou de uma inscrição pode depender de uma validação realizada pela organização.
- Quando existirem mecanismos externos de verificação, o sistema deve permitir refletir o respetivo resultado.

### 2.1.5. Atualização de Resultados

**Restrição:** As alterações aos resultados devem refletir-se nas informações dependentes do torneio.

- Uma alteração de resultado deve atualizar as classificações afetadas.
- Quando aplicável, as fases seguintes do torneio devem ser atualizadas.
- O sistema deve manter a consistência entre resultados, classificações e fases dos torneios.

---

## 2.2. Organizational Roles and Permissions

**Restrição:** As operações administrativas devem ser distribuídas de acordo com as funções definidas pela organização.

- A organização deve possuir diferentes funções e níveis de permissões.
- A gestão de utilizadores deve estar limitada aos responsáveis autorizados.
- A gestão de permissões deve estar limitada aos responsáveis autorizados.
- A gestão de torneios deve estar limitada aos responsáveis autorizados.
- A gestão de pagamentos deve estar limitada aos responsáveis autorizados.
- A gestão de resultados deve estar limitada aos responsáveis autorizados.
- A configuração e supervisão do evento deve estar limitada aos responsáveis autorizados.

---

# 3. External Requirements (Requisitos Externos)

Restrições resultantes de fatores externos ao sistema, nomeadamente requisitos legais, regulamentares e éticos.

## 3.1. Regulatory Requirements (Requisitos Regulamentares)

### 3.1.1. Pagamentos

**Restrição:** Os pagamentos devem respeitar as regras e condições aplicáveis ao mecanismo de pagamento utilizado.

- O sistema deve utilizar o mecanismo de pagamento definido para o projeto.
- O sistema não deve expor desnecessariamente informação financeira dos participantes.
- Os dados relativos aos pagamentos devem apenas estar acessíveis aos utilizadores autorizados.

### 3.1.2. Proteção de Dados

**Restrição:** O tratamento dos dados dos utilizadores deve respeitar a legislação aplicável.

- Os dados pessoais devem ser tratados de acordo com a legislação aplicável.
- O acesso aos dados deve ser limitado às funções que necessitam dessa informação.
- Os participantes não devem ter acesso aos dados privados de outros utilizadores.

---

## 3.2. Ethical Requirements (Requisitos Éticos)

### 3.2.1. Fair Play e Integridade

**Restrição:** O sistema deve apoiar o cumprimento das regras e garantir a integridade da participação nos torneios.

- Apenas participantes elegíveis podem participar nos torneios.
- Um participante sujeito a uma restrição ou sanção definida pela organização não deve poder realizar operações que estejam impedidas durante o período dessa restrição.
- As decisões relacionadas com resultados e sanções devem ficar devidamente registadas quando previsto pelas funcionalidades do sistema.
- Uma desclassificação ou alteração de resultado deve refletir-se nas classificações e fases do torneio afetadas.

---

# 4. Princípio Geral de Permissões

**Restrição:** Cada utilizador apenas pode executar as operações correspondentes ao papel e às permissões que lhe foram atribuídas.

- As permissões devem ser atribuídas de acordo com o papel do utilizador.
- Um utilizador não pode executar operações que não estejam incluídas nas suas permissões.
- A alteração das permissões deve ser realizada apenas por utilizadores autorizados.
- As funcionalidades administrativas não devem estar disponíveis aos participantes.
- As operações sobre utilizadores, pagamentos, torneios e resultados devem respeitar as permissões definidas para cada função.