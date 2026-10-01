# Restrições do Sistema

## 1. Capacidade e Desempenho

**1.** "O sistema deve suportar o volume de inscrições previsto para o evento, cerca de 5000 participantes."

- **1.1.** O sistema deve suportar pelo menos um número de contas superior a 5000 contas e inscrições, garantindo uma margem acima das 5000 previstas.
- **1.2.** O sistema deve suportar picos de utilizadores em simultâneo, nomeadamente na abertura das inscrições, sem falhas nem perda de dados.
- **1.3.** Quando as vagas do evento ou de um torneio esgotarem, o sistema não deve aceitar mais inscrições, mesmo que vários pedidos cheguem ao mesmo tempo.

---

## 2. Resultados em Tempo Real

**2.** "Os resultados de cada torneio devem poder ser consultados em tempo real e após o fim de cada torneio."

- **2.1.** Um resultado registado deve ficar visível para todos os utilizadores em menos de 5 segundos.
- **2.2.** O bracket e a classificação devem ser atualizados automaticamente, sem o utilizador ter de recarregar a página.
- **2.3.** Os resultados de torneios terminados devem continuar disponíveis para consulta após o termino do torneio.

---

## 3. Disponibilidade e Fiabilidade

**3.** "O sistema deve estar sempre disponível durante o período de inscrições e durante o evento."

- **3.1.** Manutenções planeadas só podem ser feitas fora do período do evento e com aviso prévio aos utilizadores.
- **3.2.** Devem ser feitas cópias de segurança dos dados diariamente e, durante o evento, de hora a hora.
- **3.3.** O check-in deve continuar a funcionar mesmo com falhas temporárias de ligação à internet no local, sincronizando os dados quando a ligação for restabelecida.

---

## 4. Pagamentos

**4.** "Os participantes externos à Universidade devem pagar a inscrição de forma segura."

- **4.1.** Os pagamentos devem ser feitos através de uma plataforma de pagamentos externa e certificada (ex.: MB Way, Multibanco, cartão bancário).
- **4.2.** O sistema não deve guardar dados de cartões bancários.
- **4.3.** A inscrição de um participante externo só fica confirmada após a confirmação do pagamento pela plataforma de pagamentos.
- **4.4.** Deve ser emitido um comprovativo de pagamento, em conformidade com a legislação fiscal portuguesa.
- **4.5.** Todos os pagamentos e reembolsos devem ficar registados e poder ser consultados pelo Responsável Financeiro.

---

## 5. Segurança e Controlo de Acessos

**5.** "Cada utilizador só deve poder aceder às funcionalidades que lhe dizem respeito."

- **5.1.** O acesso a cada funcionalidade deve ser restringido de acordo com o tipo de utilizador definido na [[Lista de Funcionalidades]].
- **5.2.** As palavras-passe devem ser guardadas de forma cifrada (hash) e nunca em texto simples.
- **5.3.** Toda a comunicação entre o utilizador e o sistema deve ser feita por ligação segura (HTTPS).
- **5.4.** Os participantes UÉ devem ser validados através do email institucional da Universidade de Évora.
- **5.5.** Todas as alterações a resultados e todas as sanções aplicadas devem ficar registadas num histórico que não pode ser editado nem apagado.

---

## 6. Proteção de Dados Pessoais

**6.** "O sistema deve proteger os dados pessoais dos participantes, de acordo com a lei."

- **6.1.** O sistema deve cumprir o Regulamento Geral sobre a Proteção de Dados (RGPD).
- **6.2.** Na inscrição, o utilizador deve dar consentimento explícito para o tratamento dos seus dados pessoais.
- **6.3.** Só devem ser recolhidos os dados pessoais estritamente necessários ao funcionamento do evento.
- **6.4.** O utilizador deve poder consultar, corrigir e pedir a eliminação dos seus dados pessoais.
- **6.5.** Os dados pessoais devem ser eliminados ou anonimizados após um prazo definido depois do fim do evento.
- **6.6.** Participantes menores de idade devem apresentar autorização do encarregado de educação para se inscreverem.

---

## 7. Plataforma e Compatibilidade

**7.** "O sistema deve poder ser usado a partir de computadores e telemóveis."

- **7.1.** O sistema deve ser uma aplicação web compatível com as versões recentes dos principais browsers (Chrome, Firefox, Safari e Edge).
- **7.2.** A interface deve adaptar-se a ecrãs de telemóvel, permitindo consultar resultados no local do evento.
- **7.3.** O sistema deve estar disponível em português, podendo ter também uma versão em inglês para participantes estrangeiros.

---

## 8. Usabilidade e Acessibilidade

**8.** "O sistema deve ser fácil de utilizar por qualquer participante."

- **8.1.** Um novo utilizador deve conseguir concluir a inscrição no evento em menos de 5 minutos.
- **8.2.** A interface deve seguir as diretrizes de acessibilidade WCAG 2.1, nível AA.
- **8.3.** As mensagens de erro devem ser claras e indicar ao utilizador como resolver o problema.

---

## 9. Integridade e Fair Play

**9.** "Apenas participantes que cumpram as regras devem poder competir nos torneios."

- **9.1.** A inscrição num torneio só pode ser aprovada depois da verificação de elegibilidade pelo Consultor de Fair Play.
- **9.2.** Um participante com uma sanção ativa (ex.: banimento) não se pode inscrever em novos torneios enquanto a sanção estiver em vigor.
- **9.3.** Uma desclassificação deve levar obrigatoriamente à correção dos resultados e à atualização do bracket.

---

## 10. Restrições Organizacionais

**10.** "O sistema deve estar pronto a tempo do evento e dentro dos recursos do NEEI."

- **10.1.** O sistema deve estar em funcionamento antes da abertura das inscrições, numa data a acordar com o cliente.
- **10.2.** O desenvolvimento deve respeitar o orçamento acordado com o NEEI.
- **10.3.** O alojamento e a manutenção do sistema devem ser compatíveis com os recursos disponíveis do NEEI.
- **10.4.** O código-fonte e a documentação devem ser entregues ao NEEI, para permitir a manutenção futura do sistema.