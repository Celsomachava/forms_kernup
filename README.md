# Briefing Inteligente (Kernup)

Este é um sistema de Landing Page de formulário desenvolvido para a Kernup. Permite a recolha de requisitos de websites e projetos de clientes num formato profissional, inspirado no Microsoft/Google Forms. Esta arquitetura utiliza agora um backend robusto em Node.js (Express) com suporte a bases de dados MySQL.

## Estrutura do Projeto
- **Frontend (`/src`)**: Aplicação React com Vite.
- **Backend (`/backend`)**: API RESTful usando Node.js, Express, e ligação via biblioteca `mysql2`.
  - Rotas públicas (POST) para submeter formulários.
  - Rotas e middlewares privados (GET) com validação de cabeçalho `Bearer` restritos para uso administrativo.

## Configuração da Base de Dados MySQL

Para que o Backend funcione, precisa de ter um servidor MySQL (ex: **XAMPP**, **WAMP**, **MySQL Server**) a correr nesta máquina.

1. Inicie o Apache e o MySQL no seu XAMPP.
2. Abra o seu gestor de base de dados (Ex: PHPMyAdmin).
3. Vá à pasta `/backend/schema.sql` deste projeto, copie o código SQL lá dentro e execute-o. Este código criará a base de dados `kernup_forms` e a tabela `submissions` automaticamente.

*(Se utilizar outra senha no seu MySQL que não o vazio, lembre-se de configurar o ficheiro `/backend/.env` com as devidas credenciais.)*

## Instruções de Instalação e Uso

**Passo 1: Instalar as Dependências Globais e do Backend:**
```bash
npm install
cd backend
npm install
cd ..
```

**Passo 2: Iniciar a API Backend (Node + MySQL)**
Abra um novo terminal na pasta root (`Neuer Ordner (2)`) e corra:
```bash
npm run server
```
*Isto vai iniciar o backend na porta `:3001`.*

**Passo 3: Iniciar a Interface Frontend**
Abra um terminal paralelo na mesma pasta e corra:
```bash
npm run dev
```

## Acesso Administrador
Para visualizar formulários guardados:
1. Navegue para `http://localhost:5173/?admin=true`
2. Digite a password predefinida: `admin123` e extraia em PDF ou Excel a vontade.
