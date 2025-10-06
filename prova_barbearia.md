
# Sistema de Avaliação da Educação Profissional  
## Avaliação Prática de Desempenho dos Estudantes  

---

## Orientações Gerais  
- Desligue e guarde o seu telefone celular.  
- Leia atentamente as instruções e esclareça dúvidas nos 30 minutos iniciais de ambientação.  
- Você terá 3 horas para realizar a prova após sinalizar o início.  
- Utilize corretamente os equipamentos e siga as normas de segurança.  
- Ao final, devolva este caderno e assine o canhoto de finalização.  

---

## Contextualização  
Uma barbearia chamada **BarberTech** deseja informatizar o processo de agendamento de cortes e serviços. Atualmente, os registros são feitos de forma manual, ocasionando falhas no controle de horários e na comunicação entre barbeiros e clientes.  

O novo sistema deverá permitir o **cadastro de clientes, barbeiros e agendamentos**, garantindo que os horários não se sobreponham e que cada barbeiro saiba sua agenda diária.  
Os agendamentos deverão ter status: **Agendado**, **Em atendimento** e **Concluído**.

---

## Desafio  
Crie uma aplicação de **gerenciamento de barbearia**, permitindo:  
- Cadastro de clientes e barbeiros.  
- Registro de agendamentos com data, hora, serviço e status.  
- Alteração de status do atendimento.  
- Visualização organizada dos agendamentos por barbeiro e status.  

---

## Entregas  

| Nº | Nome da entrega | Descrição da entrega |
|----|-----------------|-----------------------|
| 1  | Diagrama Entidade-Relacionamento | Criação do DER do banco de dados representando clientes, barbeiros e agendamentos. |
| 2  | Criação do Banco de Dados | Criação do banco de dados físico com tabelas e relacionamentos. |
| 3  | Caso de uso do agendamento | Diagrama de caso de uso ilustrando o fluxo de agendamento e atualização de status. |
| 4  | Tela de cadastro de clientes/barbeiros | Interface para cadastrar novos usuários do sistema (clientes e barbeiros). |
| 5  | Tela de agendamento de serviços | Interface para cadastrar novos agendamentos, vinculando cliente, barbeiro e horário. |
| 6  | Tela de gerenciamento de agendamentos | Tela para visualizar, editar, excluir e atualizar os agendamentos conforme o status. |

---

## Regras de Negócio  
- Um cliente pode ter vários agendamentos, mas cada agendamento pertence a apenas um barbeiro.  
- Não é permitido dois agendamentos no mesmo horário para o mesmo barbeiro.  
- O sistema deve registrar a **data de criação** do agendamento e o **status inicial** como “Agendado”.  
- A atualização do status para **Em atendimento** ou **Concluído** deve refletir imediatamente na visualização do barbeiro.  

---

## Resumo das Entregas  
- Arquivo **.jpg/.png** com o DER.  
- Arquivo **.sql** com a criação do banco.  
- Arquivo **.jpg/.png** com o diagrama de caso de uso.  
- Código-fonte do sistema desenvolvido (em pasta compactada).  

---

## Observações  
Mesmo que alguma tela ou funcionalidade não seja concluída, inclua links ou botões que permitam navegar entre as partes implementadas.  
A interface deve ser simples e intuitiva, podendo usar qualquer tecnologia aprendida no curso.  

---

## Sugestão de Layouts (Wireframes)

### 1. Tela de Cadastro de Clientes/Barbeiros
```
-----------------------------------------------
| Nome: [__________________________]           |
| Telefone: [_____________________]            |
| Função: ( ) Cliente  ( ) Barbeiro            |
| [Cadastrar]   [Limpar]                       |
-----------------------------------------------
```

### 2. Tela de Agendamento
```
---------------------------------------------------------
| Cliente: [Selecionar ▼]                              |
| Barbeiro: [Selecionar ▼]                             |
| Serviço: [Corte, Barba, Pacote]                       |
| Data: [__/__/____]   Hora: [__:__]                    |
| Status: [Agendado ▼]                                 |
| [Salvar]   [Cancelar]                                 |
---------------------------------------------------------
```

### 3. Tela de Gerenciamento de Agendamentos
```
---------------------------------------------------------------------------
| BARBEIRO | CLIENTE | SERVIÇO | DATA/HORA | STATUS     | AÇÕES           |
|-----------|----------|---------|-----------|------------|-----------------|
| João      | Marcos   | Corte   | 10/10 10h | Agendado   | [Editar][Excluir] |
| Carlos    | Pedro    | Barba   | 10/10 11h | Em Atend.  | [Editar][Excluir] |
---------------------------------------------------------------------------
```

---

## Padrões Visuais  
- **Fonte:** Segoe UI  
- **Cores recomendadas:**  
  - Azul principal: `#0056b3`  
  - Preto: `#000000`  
  - Branco: `#FFFFFF`  
