# Sistema de Gerenciamento de Tarefas

Um sistema simples para cadastro, visualização e gerenciamento de tarefas, desenvolvido em **PHP** utilizando **PDO** para integração com **MySQL**.

---

## 📁 Estrutura do Projeto

```
Projeto/
├── app_lista_tarefas/
│   ├── conexao.php
│   ├── tarefa.model.php
│   ├── tarefa.service.php
│   └── tarefa_controller.php
└── app_lista_tarefas_public/
    ├── css/
    ├── img/
    ├── index.php
    ├── nova_tarefa.php
    ├── tarefa_controller.php
    └── todas_tarefas.php
```

- **Backend (`app_lista_tarefas/`)**
  - `conexao.php`: Configuração da conexão PDO com o banco de dados.
  - `tarefa.model.php`: Modelo de dados das tarefas.
  - `tarefa.service.php`: Lógica de manipulação das tarefas (CRUD).
  - `tarefa_controller.php`: Controlador das operações de tarefas.

- **Frontend (`app_lista_tarefas_public/`)**
  - `css/`: Estilos da interface.
  - `img/`: Imagens do sistema.
  - `index.php`: Página inicial com listagem de tarefas.
  - `nova_tarefa.php`: Cadastro de novas tarefas.
  - `tarefa_controller.php`: Controlador de ações do frontend.
  - `todas_tarefas.php`: Listagem completa das tarefas.

---

## 🚀 Tecnologias Utilizadas

- **PHP 7+**
- **PDO (PHP Data Objects)**
- **MySQL/MariaDB**
- **HTML5/CSS3**

---

## ⚙️ Como Executar

### Pré-requisitos

- PHP 7 ou superior
- Servidor web (Apache/Nginx)
- MySQL ou MariaDB

### Instalação

1. **Clone o repositório:**
   ```bash
   git clone erickkevenn/Lista_Tarefas
   ```

2. **Configure o banco de dados:**
   - Edite `app_lista_tarefas/conexao.php` com suas credenciais:
     - `hostname`: Endereço do servidor (ex: localhost)
     - `usuario`: Usuário do banco
     - `senha`: Senha do banco
     - `db_nome`: Nome do banco de dados

3. **Crie a tabela de tarefas:**
   ```sql
   CREATE TABLE tarefas (
       id INT AUTO_INCREMENT PRIMARY KEY,
       descricao VARCHAR(255) NOT NULL,
       data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

4. **Acesse a aplicação:**
   - No navegador, acesse:
     ```
     http://localhost/app_lista_tarefas_public/index.php
     ```

---

## 📝 Funcionalidades

- **Adicionar Tarefa:** Cadastro de novas tarefas.
- **Visualizar Tarefas:** Listagem de todas as tarefas.
- **Editar/Excluir Tarefas:** Gerenciamento completo das tarefas.

---
