#  FuteNews - Sistema Híbrido de Cadastro e Gestão 

Este projeto demonstra uma arquitetura de aplicação **híbrida (Polyglot)**, combinando tecnologias modernas e tradicionais. O foco principal é um sistema de cadastro de usuários com dois módulos principais:
1.  **API de Cadastro** desenvolvida em **Node.js/Express** (moderna).
2.  **Módulo de Gestão (CRUD)** desenvolvido em **PHP/PDO** (tradicional/legado).

A interface de usuário é unificada com HTML, JavaScript e estilização moderna usando Bootstrap e CSS.

##  Tecnologias Utilizadas

| Categoria | Tecnologia | Uso Principal |
| :--- | :--- | :--- |
| **API/Cadastro** | **Node.js / Express** | Servidor de aplicação (API) para receber e processar novos cadastros. |
| **Gestão CRUD** | **PHP 8+ / PDO** | Módulo de listagem e exclusão de usuários (`usuarios.php`). |
| **Banco de Dados** | **MySQL** | Armazenamento centralizado dos dados de usuários. |
| **Front-end** | **HTML5, JavaScript** | Interface do formulário de cadastro e lógica client-side (coleta de dados). |
| **Estilização** | **Bootstrap 5.3 / CSS** | Design responsivo, aparência clean e animações no formulário. |
| **Drivers BD** | **MySQL2** (Node.js) / **PDO** (PHP) | Comunicação com o banco de dados. |

---

##  Arquivos Principais

* **`[nome_do_seu_arquivo_js].js`** (Node.js): Contém o servidor Express, a conexão com o MySQL e a rota `POST /cadastrar`.
* **`index.php`** (PHP/HTML/JS): Página que exibe o formulário de cadastro.
* **`usuarios.php`** (PHP/HTML): Módulo de **Gestão de Usuários** para listar e excluir registros.
* **`[nome_do_seu_arquivo].css`**: Estilos personalizados que complementam o Bootstrap.
* **`package-lock.json`**: Lista de dependências Node.js (express, body-parser, mysql2).

---

##  Configuração e Instalação

### Pré-requisitos
* Ambiente **Node.js** e **npm**.
* Ambiente **PHP** (com servidor web, ex: XAMPP, WAMP).
* Servidor **MySQL** ativo.

### 1. Configuração do Banco de Dados

1.  Crie um banco de dados chamado **`projeto_profissional`** (Nome utilizado no arquivo `usuarios.php`).
2.  Execute o seguinte SQL para criar a tabela de usuários:

    ```sql
    CREATE TABLE usuarios (
        id INT(11) AUTO_INCREMENT PRIMARY KEY,
        nome VARCHAR(100) NOT NULL,
        email VARCHAR(100) NOT NULL UNIQUE,
        senha VARCHAR(255) NOT NULL,
        data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );
    ```

3.  **Ajuste de Credenciais:** Certifique-se de que os arquivos PHP e Node.js estão configurados com o `host`, `user` e `password` corretos do seu MySQL.

### 2. Execução da API Node.js

1.  Navegue até a pasta do projeto e instale as dependências:
    ```bash
    npm install
    ```
2.  Inicie o servidor Express (porta padrão: `3000`):
    ```bash
    node [nome_do_seu_arquivo_js].js
    ```

### 3. Execução do Módulo PHP e Front-end

1.  Coloque todos os arquivos na pasta raiz do seu servidor web (ex: `htdocs/futnews`).
2.  Acesse as páginas pelo seu navegador:
    * **Cadastro:** `http://localhost/[pasta_do_projeto]/index.php`
    * **Gestão:** `http://localhost/[pasta_do_projeto]/usuarios.php`

---

##  Segurança (Aviso Crítico)

Seu código Node.js (no servidor Express) **não implementa hash de senha** antes de salvar no banco de dados, o que é uma vulnerabilidade grave.

**Ação Obrigatória para Produção:**
1.  Instale o pacote de criptografia `bcrypt`:
    ```bash
    npm install bcrypt
    ```
2.  Modifique a rota `/cadastrar` no Node.js para utilizar `bcrypt.hash()` na senha antes de executar a consulta `INSERT` no MySQL.

---

##  Funcionalidades

###  Módulo de Gestão (`usuarios.php`)
Este módulo em PHP é a interface administrativa para gerenciamento de dados:
* **Listagem (Read):** Exibe todos os usuários em uma tabela organizada e responsiva (Bootstrap).
* **Exclusão (Delete):** Permite a remoção de usuários de forma segura usando **PDO Prepared Statements** para evitar SQL Injection.

###  Formulário e API (`index.php` & Node.js)
* A página `index.php` exibe o formulário de cadastro.
* O JavaScript front-end coleta os dados para um futuro envio assíncrono à API Node.js.
* O servidor Node.js/Express recebe esses dados e os insere no banco de dados.

---

##  Autor

Desenvolvido por:

* **[SEU NOME]**
* **GitHub:** [Link para o seu perfil do GitHub]
* **LinkedIn:** [Link para o seu perfil do LinkedIn]
