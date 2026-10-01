# Restrições do Sistema

Estas restrições têm como base o pedido do cliente e a análise dos utilizadores e das funcionalidades, e servem de base à identificação dos Requisitos Não Funcionais (RNF).

---

# 1. Product Requirements (Requisitos de Produto)

Restrições relacionadas com o comportamento, desempenho, fiabilidade e segurança do software como um todo.

## 1.1. Usability Requirements (Usabilidade)

### 1.1.1. Facilidade de Utilização

**Restrição:** O sistema deve poder ser utilizado por qualquer pessoa, sem formação prévia.

- A interface deve ser consistente em todas as páginas (navegação, botões, cores e mensagens).
- Um novo utilizador deve conseguir realizar as tarefas mais comuns sem ajuda e sem formação prévia.
- As mensagens de erro devem ser claras e indicar ao utilizador como resolver o problema.
- O sistema deve estar disponível em português, podendo ter também uma versão em inglês.

### 1.1.2. Acessibilidade

**Restrição:** O sistema deve ser acessível a pessoas com necessidades especiais.

- Todo o sistema deve permitir a fácil navegação e intuição de como o usar, independente das necessidades especiais de cada utilizador.
- Os elementos visuais devem ter contraste suficiente e as imagens devem ter texto alternativo.

---

## 1.2. Efficiency Requirements (Eficiência)

### 1.2.1. Performance Requirements (Desempenho)

**Restrição:** O sistema deve responder rapidamente em todas as operações.

- As páginas devem carregar em menos de 3 segundos em condições normais de utilização.
- As operações de submissão de dados devem ser concluídas em menos de 2 segundos.
- As informações apresentadas em tempo real devem ser atualizadas em menos de 5 segundos, sem o utilizador ter de recarregar a página.

### 1.2.2. Capacidade e Escalabilidade

**Restrição:** O sistema deve suportar o volume de utilizadores previsto para o evento.

- O sistema deve suportar pelo menos um número acima de 5000 utilizadores registados, garantindo margem acima das 5000 inscrições previstas.
- O sistema deve suportar grandes fluxos utilizadores em simultâneo sem degradação significativa do desempenho.
- A infraestrutura deve permitir aumentar a capacidade nos períodos de maior utilização (abertura das inscrições e dias do evento).

### 1.2.3. Space Requirements (Armazenamento)

**Restrição:** O sistema deve ter capacidade de armazenamento suficiente para os dados do evento.

- A base de dados deve suportar os dados de todos os utilizadores, inscrições, torneios e resultados do evento.
- O sistema deve suportar o armazenamento dos ficheiros enviados pelos utilizadores (ex.: provas em denúncias), com um tamanho máximo definido por ficheiro.

---

## 1.3. Dependability Requirements (Fiabilidade)

### 1.3.1. Disponibilidade

**Restrição:** O sistema deve estar disponível sempre que for necessário.

- Durante os dias do evento, o sistema deve estar disponível sempre.
- Durante o período de inscrições, o sistema deve estar disponível 24 horas por dia.
- As manutenções planeadas só podem ser feitas fora do período do evento e com aviso prévio aos utilizadores.

### 1.3.2. Recuperação de Falhas

**Restrição:** O sistema não deve perder dados em caso de falha.

- Devem ser feitas cópias de segurança diárias e, durante o evento, de hora a hora.
- Em caso de falha, o sistema deve voltar a funcionar em menos de 1 hora.
- Nenhuma operação confirmada ao utilizador pode ser perdida em caso de falha.

### 1.3.3. Consistência dos Dados

**Restrição:** Os dados do sistema devem manter-se sempre consistentes.

- Operações realizadas em simultâneo por vários utilizadores não podem deixar os dados num estado inconsistente.
- Uma operação que falhe a meio não pode deixar dados parcialmente gravados.

---

## 1.4. Security Requirements (Segurança)

### 1.4.1. Autenticação

**Restrição:** Apenas utilizadores autenticados podem aceder às áreas não públicas do sistema.

- Todas as operações, exceto as de consulta pública, exigem autenticação.
- As palavras-passe devem ser guardadas de forma cifrada (hash) e nunca em texto simples.
- A sessão deve terminar automaticamente após 30 minutos de inatividade.
- O sistema deve bloquear temporariamente uma conta após várias tentativas de login falhadas.

### 1.4.2. Controlo de Acessos

**Restrição:** Cada utilizador apenas pode executar as operações correspondentes ao seu papel e permissões.

- As permissões devem ser atribuídas de acordo com o papel do utilizador, conforme a [[Lista de Utilizadores]].
- As permissões devem ser verificadas no servidor, e não apenas na interface.
- Um utilizador não pode consultar nem alterar os dados privados de outros utilizadores.
- A alteração de permissões deve ser realizada apenas por utilizadores autorizados.

### 1.4.3. Comunicação Segura

**Restrição:** Toda a informação trocada com o sistema deve estar protegida.

- Toda a comunicação entre os utilizadores e o sistema deve ser feita por ligação segura (HTTPS).
- O sistema deve estar protegido contra os ataques mais comuns a aplicações web (ex.: injeção de SQL, XSS), seguindo as recomendações do OWASP Top 10.

### 1.4.4. Auditoria

**Restrição:** As operações relevantes realizadas no sistema devem ser rastreáveis.

- Todas as operações de criação, alteração e eliminação de dados feitas por utilizadores da organização devem ficar registadas (quem, o quê, quando).
- Os registos de auditoria não podem ser alterados nem apagados.

---

# 2. Organizational Requirements (Requisitos Organizacionais)

Restrições resultantes das políticas, procedimentos e condições da organização responsável pela LAN Party.

## 2.1. Environmental Requirements (Ambiente)

**Restrição:** O sistema deve funcionar nas condições do local do evento.

- No local, a rede é partilhada por milhares de dispositivos, por isso o sistema deve funcionar com largura de banda reduzida (páginas leves e otimizadas).
- O sistema deve funcionar em diferentes dispositivos: computadores, tablets e telemóveis.

## 2.2. Operational Requirements (Operacionais)

**Restrição:** O sistema deve poder ser operado pelos membros do NEEI.

- A gestão do sistema deve ser feita através da interface, sem necessidade de acesso direto à base de dados ou ao servidor.
- O sistema deve ser operado por voluntários do NEEI sem formação técnica específica.
- Deve existir um manual de utilização para cada tipo de utilizador da organização.

## 2.3. Development Requirements (Desenvolvimento)

**Restrição:** O desenvolvimento do sistema deve respeitar as condições definidas pelo cliente.

- O sistema deve ser uma aplicação web, sem necessidade de instalação pelo utilizador.
- O sistema deve ser compatível com as versões recentes dos principais browsers (Chrome, Firefox, Safari e Edge).
- A interface deve adaptar-se a ecrãs de diferentes tamanhos (design responsivo).
- O sistema deve ser desenvolvido com tecnologias que permitam a sua manutenção futura pelo NEEI.
- O código-fonte e a documentação devem ser mantidos no repositório GitHub do projeto e entregues ao NEEI.
- O sistema deve estar em funcionamento antes da abertura das inscrições, numa data a acordar com o cliente.
- O desenvolvimento e o alojamento devem respeitar o orçamento acordado com o NEEI.

---

# 3. External Requirements (Requisitos Externos)

Restrições resultantes de fatores externos ao sistema, nomeadamente legais, regulamentares e éticos.

## 3.1. Regulatory Requirements (Regulamentares)

**Restrição:** O sistema deve respeitar as normas aplicáveis aos serviços externos que utiliza.

- Os pagamentos devem ser processados por um prestador de pagamentos externo e certificado.
- O sistema não pode processar nem guardar dados de cartões bancários (norma PCI DSS).

## 3.2. Ethical Requirements (Éticos)

**Restrição:** O sistema deve tratar todos os utilizadores de forma justa e transparente.

- A informação apresentada publicamente deve limitar-se ao necessário (ex.: nickname e resultados), sem expor dados pessoais.
- Todos os utilizadores do mesmo tipo devem ser tratados de forma igual pelo sistema.
- As regras do evento e a forma como os dados são utilizados devem estar acessíveis a todos os utilizadores.

## 3.3. Legislative Requirements (Legislativos)

### 3.3.1. Proteção de Dados (RGPD)

**Restrição:** O tratamento dos dados pessoais deve cumprir o Regulamento Geral sobre a Proteção de Dados.

- O utilizador deve dar consentimento explícito para o tratamento dos seus dados pessoais.
- Só devem ser recolhidos os dados pessoais estritamente necessários.
- O utilizador deve poder consultar, corrigir e pedir a eliminação dos seus dados.
- Os dados pessoais devem ser eliminados ou anonimizados após um prazo definido depois do fim do evento.
- Os dados devem ser alojados em servidores localizados na União Europeia.
- O registo de utilizadores menores de idade deve respeitar a legislação portuguesa sobre o consentimento dos encarregados de educação.

### 3.3.2. Legislação Fiscal

**Restrição:** Os pagamentos devem cumprir a legislação fiscal portuguesa.

- Os comprovativos de pagamento devem ser emitidos de acordo com a legislação fiscal portuguesa.