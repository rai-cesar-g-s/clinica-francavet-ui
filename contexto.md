## 📌 Contexto do Projeto

Este projeto tem como objetivo o desenvolvimento de um **sistema desktop** voltado exclusivamente para **clínicas veterinárias** que atendem animais domésticos, como **cães, gatos, pássaros e roedores**.

O sistema foi idealizado com base em **requisitos funcionais e não funcionais**, buscando oferecer uma solução **prática, segura e intuitiva** para o gerenciamento de consultas, cadastros e histórico clínico dos pets.

O protótipo foi desenvolvido utilizando **técnicas modernas de usabilidade e prototipação navegável**, respeitando padrões de design inspirados na **psicologia das cores**, com ênfase no **verde**, simbolizando saúde, confiança e tranquilidade.

---

### 👥 Perfis de Usuários

A interface do sistema foi projetada para atender **três perfis distintos**:

- **Secretária**  
  Responsável pelo cadastro de clientes e pets, marcação de consultas, registro de sintomas e se necessário atualizar informações do pet e do seu histórico clínico.

- **Veterinário**  
  Responsável por realizar os atendimentos, solicitar exames, prescrever medicamentos, atualizar informações do pet e definir retornos.

- **Gerente**  
  Responsável por cadastrar e gerenciar os funcionários da clínica (secretárias e veterinários), além de acompanhar o funcionamento do sistema.

O sistema opera **exclusivamente na clínica**, durante o horário de expediente, e **não realiza transações financeiras**. O controle de pagamento é manual e registrado pela secretária.

---

### :hospital: Cenário Proposto

O sistema realiza o **agendamento de consultas veterinárias** para uma clínica que atende apenas animais domésticos.

- Os clientes realizam o agendamento com a secretária, informando seus dados e os dados dos pets.
- Caso o cliente ou o pet não esteja cadastrado, a secretária realiza o cadastro ou atualização.
- Em cada consulta, os **sintomas aparentes do animal** devem ser informados e registrados.
- Um único cliente pode levar **até 3 pets por vez**, porém pagando o valor referente a uma consulta por pet.
- Um tratamento pode ser encerrado em uma única consulta ou se estender por várias sessões.
- O veterinário pode solicitar exames, que devem ser registrados no histórico do pet.
- Após cada sessão, o histórico clínico deve ser atualizado.
- O gerente controla o cadastro e exclusão dos funcionários do sistema.

---

### ⚙️ Requisitos Funcionais (RF)

#### RF001 – Cadastrar clientes
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Cadastro de clientes (tutor ou sub-tutor) com nome, endereço, telefone, CPF, data de nascimento e status (ativo por padrão).

#### RF002 – Cadastrar pets do cliente
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Cadastro de pets com nome, foto, espécie, idade, porte, raça, sexo, cor, microchip (opcional) e histórico de saúde. O pet deve ser vinculado a um tutor ou sub-tutor.

#### RF004 – Buscar pets, clientes e veterinários
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  O sistema deve permitir buscas no banco de dados para exibir os dados de clientes, pets e veterinários.

#### RF005 – Atualizar informações
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Atualização das informações de clientes, pets e veterinários.

#### RF006 – Marcar consulta
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Agendamento de consultas informando cliente, pet, sintomas, data, tempo necessário, horário, status de pagamento e veterinário disponível.

#### RF007 – Registrar sintomas
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Registro dos sintomas aparentes informados pelo cliente.

#### RF009 – Registrar pedidos de exames
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Registro dos pedidos de exames no histórico do pet.

#### RF010 – Atualizar histórico clínico
- **Categoria:** Oculto  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Atualização automática do histórico clínico após cada sessão.

#### RF011 – Agendar retorno
- **Categoria:** Evidente  
- **Prioridade:** Alta  
- **Descrição:**  
  Agendamento de retornos feito pela secretária ou veterinário.

#### RF012 – Cadastrar funcionários
- **Categoria:** Evidente  
- **Prioridade:** Altíssima  
- **Descrição:**  
  Cadastro e autenticação de gerente, secretária e veterinários com controle de acesso.

---

### 🗒️ Requisitos Não Funcionais (RNF)

- **RNF001 – Tipo de sistema:** Desktop, uso exclusivo na clínica  
- **RNF002 – Controle de cadastro:** Apenas o gerente pode cadastrar ou excluir funcionários  
- **RNF003 – Atribuição de consulta:** Veterinário atribuído automaticamente ou conforme preferência  
- **RNF004 – Disponibilidade:** Segunda a sexta, das 08:00 às 18:00  
- **RNF005 – Login:** Todos os usuários devem autenticar-se  
- **RNF007 – Pagamento:** Registro manual, sem transações financeiras no sistema  
- **RNF008 – Usabilidade:** Interface simples, clara e intuitiva  
- **RNF009 – Segurança:** Proteção de dados sensíveis conforme LGPD  

---

### 💼 Regras de Negócio (RN)

- **RN001:** Cadastro presencial obrigatório  
- **RN002:** Máximo de 3 pets por cliente  
- **RN003:** Atendimento apenas a animais domésticos  
- **RN004:** Sub-tutor deve ser vinculado a um pet existente  
- **RN005:** Máximo de 1 tutor e 2 sub-tutores por pet  
- **RN006:** Sessões normais de 25 minutos com intervalo de 10 minutos  
- **RN007:** Agendamento com mínimo de 24 horas de antecedência  
- **RN008:** Um profissional por horário e sala atendendo apenas um pet por vez  
- **RN009:** Cancelamento até 6 horas antes  
- **RN010:** Apenas uma conta manager no sistema  

---

### 📋 Casos de Uso

**UC001 – Cadastrar Cliente**

| Campo | Descrição |
|------|----------|
| **ID** | UC001 |
| **Nome** | Cadastrar Cliente |
| **Ator Primário** | Secretária |
| **Descrição** | Permite o cadastro de um cliente (tutor ou sub-tutor) no sistema da clínica. |
| **Pré-condições** | Secretária autenticada no sistema. |
| **Fluxo Principal** | 1. Seleciona "Cadastrar Cliente".<br>2. Sistema exibe formulário.<br>3. Informa nome, endereço, telefone, CPF e data de nascimento.<br>4. Define se é tutor ou sub-tutor.<br>5. Sistema valida CPF.<br>6. Confirma cadastro.<br>7. Sistema gera ID único e salva os dados.<br>8. Sistema exibe mensagem de sucesso. |
| **Fluxos Alternativos** | A1. CPF inválido → sistema exibe erro.<br>A2. Campos obrigatórios não preenchidos → sistema solicita correção. |
| **Pós-condição** | Cliente cadastrado como ativo e disponível para vínculo com pets. |

---
**UC002 – Agendar Consulta**

| Campo | Descrição |
|------|----------|
| **ID** | UC002 |
| **Nome** | Agendar Consulta |
| **Ator Primário** | Secretária |
| **Descrição** | Permite o agendamento de uma consulta veterinária para um pet cadastrado. |
| **Pré-condições** | Cliente e pet cadastrados. Secretária autenticada. |
| **Fluxo Principal** | 1. Seleciona "Consultas".<br>2. Sistema exibe lista de clientes ou pets.<br>3. Seleciona cliente ou pet.<br>4. Clica em "Agendar Consulta".<br>5. Informa os detalhes.<br>6. Sistema verifica disponibilidade.<br>7. Sistema atribui veterinário disponível.<br>8. Sistema valida antecedência mínima de 24h.<br>9. Confirma agendamento.<br>10. Sistema registra consulta com status de pagamento "Pago" ou "Não Pago". |
| **Fluxos Alternativos** | A1. Menos de 24h → sistema bloqueia.<br>A2. Veterinário indisponível → sistema sugere novo horário.<br>A3. Mais de 3 pets → sistema impede agendamento. |
| **Pós-condição** | Consulta registrada e vinculada ao cliente, pet e veterinário. |

---

**UC003 – Realizar Atendimento Clínico**

| Campo | Descrição |
|------|----------|
| **ID** | UC003 |
| **Nome** | Realizar Atendimento Clínico |
| **Ator Primário** | Veterinário |
| **Descrição** | Registra o atendimento clínico realizado durante a consulta veterinária. |
| **Pré-condições** | Consulta agendada. Veterinário autenticado. |
| **Fluxo Principal** | 1. Acessa consultas do dia.<br>2. Sistema exibe dados do cliente, pet e histórico.<br>3. Registra sintomas relatados.<br>4. Realiza avaliação clínica.<br>5. Solicita exames, se necessário.<br>6. Sistema registra exames.<br>7. Prescreve medicamentos, se aplicável.<br>8. Sistema atualiza histórico clínico.<br>9. Define retorno, se necessário.<br>10. Encerra consulta. |
| **Fluxos Alternativos** | A1. Tutor não informa sintomas → veterinário registra observações.<br>A2. Exames não necessários → fluxo segue normalmente. |
| **Pós-condição** | Histórico clínico do pet atualizado. |


---

**UC004 – Registrar Pagamento da Consulta**

| Campo | Descrição |
|------|----------|
| **ID** | UC004 |
| **Nome** | Registrar Pagamento da Consulta |
| **Ator Primário** | Secretária |
| **Descrição** | Registra o status de pagamento de uma consulta. |
| **Pré-condições** | Consulta realizada ou em encerramento. Secretária autenticada. |
| **Fluxo Principal** | 1. Acessa "Consultas".<br>2. Sistema exibe opções de filtros.<br>3. Seleciona o filtro e a consulta.<br>4. Sistema exibe detalhes.<br>5. Informa status (Pago / Não Pago).<br>6. Sistema registra informação.<br>7. Sistema exibe confirmação. |
| **Fluxos Alternativos** | A1. Status não selecionado → sistema informa que há campos não preenchidos.<br>A2. Não pago → sistema gera alerta administrativo. |
| **Pós-condição** | Consulta com status de pagamento atualizado. |
