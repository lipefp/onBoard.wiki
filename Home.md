# Inventário de Equipamentos de Rede — Documentação

Sistema web para cadastro e controle de equipamentos de rede com autenticação de usuários, desenvolvido com Django REST Framework no back-end e React no front-end.

---

## Arquitetura Geral

O projeto segue uma arquitetura cliente-servidor desacoplada:

```
React (porta 5173)
      |
      | HTTP + JWT
      ↓
Django REST API (porta 8000)
      |
      ↓
MySQL / MariaDB
```

O front-end nunca acessa o banco diretamente — toda comunicação passa pela API REST. Isso permite que futuramente o front-end seja substituído ou que a API seja consumida por outros clientes (mobile, por exemplo) sem mudanças no back-end.

---

## Banco de Dados

### Tabela `produtos_equipamento`

Armazena os equipamentos de rede cadastrados no sistema.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Chave primária |
| `nome` | VARCHAR | Nome do equipamento |
| `categoria` | VARCHAR | SWITCH, ROUTER, AP ou CONECTIVIDADE |
| `gerenciamento` | VARCHAR | L2, L3, UNMANAGED ou SMART |
| `velocidade_uplink` | VARCHAR | 1G, 10G, 40G ou 100G |
| `suporta_poe` | BOOLEAN | Se possui suporte a PoE |
| `potencia_poe` | INT | Potência total em Watts |
| `quantidade_portas` | INT | Número de portas |
| `serial_number` | VARCHAR | Número de série (único) |
| `estado` | VARCHAR | ESTOQUE ou USO |
| `local` | VARCHAR | Localização física |
| `quantidade` | INT | Quantidade em estoque |
| `observacoes` | TEXT | Notas livres |
| `data_cadastro` | DATETIME | Preenchido automaticamente |

### Tabela `auth_user` (Django)

Tabela nativa do Django que armazena os usuários do sistema. Utilizada diretamente na autenticação.

### Tabela `produtos_loginlog`

Registra cada evento de login e logout.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | INT | Chave primária |
| `usuario_id` | FK | Referência ao usuário |
| `acao` | VARCHAR | LOGIN ou LOGOUT |
| `timestamp` | DATETIME | Data e hora do evento |
| `ip` | VARCHAR | IP de origem da requisição |

---

## Autenticação JWT

A autenticação é feita via **JWT (JSON Web Token)**, um padrão stateless — o servidor não precisa manter sessões, pois todas as informações necessárias estão dentro do próprio token.

### Fluxo de login

1. Usuário envia `username` e `password` para `POST /api/auth/login/`
2. O back-end valida as credenciais com o sistema de autenticação do Django
3. Se válido, gera dois tokens:
   - **access token** — curta duração, enviado em toda requisição autenticada
   - **refresh token** — longa duração, usado para renovar o access token sem pedir a senha novamente
4. O evento de LOGIN é registrado na tabela `LoginLog` com o IP do usuário
5. Os tokens são armazenados no `localStorage` do navegador

### Fluxo de logout

1. Front-end envia o refresh token para `POST /api/auth/logout/`
2. O token é adicionado à **blacklist** no banco de dados — isso garante que ele não possa mais ser usado, mesmo que ainda não tenha expirado
3. O evento de LOGOUT é registrado
4. Os tokens são removidos do `localStorage`

### Proteção de rotas

No front-end, o componente `PrivateRoute` verifica se existe um access token no `localStorage` antes de renderizar qualquer página privada. Se não houver, redireciona automaticamente para `/login`.

No back-end, todas as rotas exigem autenticação por padrão (configurado globalmente no `settings.py`). As rotas de login e cadastro declaram explicitamente `AllowAny` para permitir acesso sem token.

---

## API REST — Endpoints

### Autenticação

| Método | Endpoint | Descrição | Token necessário |
|---|---|---|---|
| POST | `/api/auth/register/` | Cadastro de novo usuário | Não |
| POST | `/api/auth/login/` | Login, retorna tokens JWT | Não |
| POST | `/api/auth/logout/` | Logout, invalida o refresh token | Sim |
| GET | `/api/auth/logs/` | Lista logs de acesso | Sim |

### Equipamentos

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/equipamentos/` | Lista todos os equipamentos |
| POST | `/api/equipamentos/` | Cadastra novo equipamento |
| GET | `/api/equipamentos/{id}/` | Retorna um equipamento |
| PUT | `/api/equipamentos/{id}/` | Atualiza um equipamento |
| DELETE | `/api/equipamentos/{id}/` | Remove um equipamento |

Todos os endpoints de equipamentos exigem o header `Authorization: Bearer <access_token>`.

---

## Estrutura do Front-end

```
src/
├── components/
│   ├── NavBar.jsx        # Barra de navegação com botão de logout
│   └── PrivateRoute.jsx  # Guarda de rotas autenticadas
├── pages/
│   ├── Login.jsx         # Tela de login
│   ├── Register.jsx      # Tela de cadastro
│   ├── Equipamentos.jsx  # Listagem com editar e remover
│   └── NovoEquipamento.jsx # Formulário de cadastro e edição
├── utils/
│   └── auth.js           # Funções para gerenciar tokens no localStorage
├── api.js                # Instância do axios com interceptor JWT
└── App.jsx               # Definição das rotas
```

### Decisões de implementação

**Interceptor no axios (`api.js`):** em vez de adicionar o token manualmente em cada chamada, um interceptor injeta automaticamente o header `Authorization` em toda requisição. Isso evita repetição e elimina o risco de esquecer o token em alguma chamada.

**`utils/auth.js`:** centraliza todo o acesso ao `localStorage` para tokens e dados do usuário. Facilita manutenção e evita strings hardcoded espalhadas pelo código.

**Formulário único para criar e editar (`NovoEquipamento.jsx`):** o mesmo componente detecta pela URL se está criando (`/equipamentos/novo`) ou editando (`/equipamentos/editar/:id`). Se for edição, busca os dados e pré-preenche o formulário automaticamente.

---

## Decisões Técnicas

| Decisão | Motivo |
|---|---|
| Django REST Framework | Produtividade: o `ModelViewSet` gera todo o CRUD automaticamente |
| JWT com dois tokens | Segurança: o access token tem curta duração; o refresh evita logins frequentes |
| Token blacklist | Sem ela, o JWT seria válido até expirar mesmo após o logout |
| `python-decouple` | Mantém credenciais fora do código, lidas de variáveis de ambiente |
| CORS liberado em dev | Front-end e back-end rodam em portas diferentes; necessário para o browser aceitar as requisições |
