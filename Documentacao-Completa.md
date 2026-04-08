# Documentação Completa — Projeto onBoard

## Sumário

1. [O que é o projeto](#1-o-que-é-o-projeto)
2. [Visão geral da arquitetura](#2-visão-geral-da-arquitetura)
3. [Como rodar o projeto](#3-como-rodar-o-projeto)
4. [Backend — Django](#4-backend--django)
   - 4.1 Estrutura de pastas
   - 4.2 Dependências Python
   - 4.3 Configurações (settings.py)
   - 4.4 Roteamento principal (core/urls.py)
   - 4.5 Modelos de dados (models.py)
   - 4.6 Serializers
   - 4.7 Views / Lógica de negócio
   - 4.8 URLs da API (api/urls.py)
5. [Frontend — React](#5-frontend--react)
   - 5.1 Estrutura de pastas
   - 5.2 Dependências JavaScript
   - 5.3 Ponto de entrada (main.jsx)
   - 5.4 Roteamento (App.jsx)
   - 5.5 Cliente HTTP (api.js)
   - 5.6 Gerenciamento de autenticação (utils/auth.js)
   - 5.7 PrivateRoute — proteção de rotas
   - 5.8 NavBar — barra de navegação
   - 5.9 Página de Login
   - 5.10 Página de Registro
   - 5.11 Página de Equipamentos
   - 5.12 Página Novo/Editar Equipamento
   - 5.13 Componente Switch3D
6. [Fluxos completos passo a passo](#6-fluxos-completos-passo-a-passo)
7. [Autenticação JWT — explicação profunda](#7-autenticação-jwt--explicação-profunda)
8. [Banco de dados](#8-banco-de-dados)
9. [Conceitos importantes explicados](#9-conceitos-importantes-explicados)

---

## 1. O que é o projeto

O **onBoard** é um sistema web de **inventário de equipamentos de rede**. Ele permite que uma empresa gerencie switches, roteadores, access points e transceivers (SFPs) com controle de quem cadastrou cada equipamento, onde ele está, e seu estado (em estoque ou em uso).

O sistema tem autenticação de usuários com login/logout, e registra automaticamente cada acesso com data, hora e IP do usuário.

---

## 2. Visão geral da arquitetura

```
┌─────────────────────────────────────┐
│         NAVEGADOR (usuário)         │
│   React + Vite  (porta 5173)        │
│                                     │
│  Axios faz chamadas HTTP para o     │
│  backend com token JWT no header    │
└────────────────┬────────────────────┘
                 │  HTTP (JSON)
                 │  Authorization: Bearer <token>
                 ▼
┌─────────────────────────────────────┐
│     BACKEND Django REST API         │
│     (porta 8000)                    │
│                                     │
│  Recebe requisições, valida JWT,    │
│  executa lógica e retorna JSON      │
└────────────────┬────────────────────┘
                 │  SQL
                 ▼
┌─────────────────────────────────────┐
│     BANCO DE DADOS MySQL            │
│     (porta 3306)                    │
│                                     │
│  Tabelas: equipamento, loginlog,    │
│  auth_user, token_blacklist, etc.   │
└─────────────────────────────────────┘
```

**Separação total de responsabilidades:**
- O **frontend** não acessa o banco de dados diretamente — ele só fala com o backend via HTTP.
- O **backend** não gera HTML — ele só retorna dados em formato JSON.
- Isso é chamado de arquitetura **SPA + REST API**.

---

## 3. Como rodar o projeto

### Backend
```bash
cd backend
pip install -r requirements.txt          # instala dependências
# cria um arquivo .env com as variáveis (veja seção 4.3)
python manage.py migrate                 # cria as tabelas no banco
python manage.py runserver               # inicia na porta 8000
```

### Frontend
```bash
cd frontend
npm install                              # instala dependências
npm run dev                              # inicia na porta 5173
```

Depois acesse `http://localhost:5173` no navegador.

---

## 4. Backend — Django

### 4.1 Estrutura de pastas

```
backend/
├── manage.py                   # Ferramenta de linha de comando do Django
├── requirements.txt            # Lista de pacotes Python necessários
├── .env                        # Variáveis de ambiente (nunca commitado)
├── db.sqlite3                  # Não usado em produção (MySQL é o banco real)
│
├── core/                       # "Projeto" Django — configurações centrais
│   ├── settings.py             # Configurações globais
│   ├── urls.py                 # Arquivo de rotas principal
│   ├── wsgi.py                 # Interface para servidores web (produção)
│   └── asgi.py                 # Interface assíncrona (produção)
│
└── produtos/                   # "App" Django — lógica do inventário
    ├── models.py               # Definição das tabelas do banco
    ├── migrations/             # Histórico de alterações no banco
    └── api/
        ├── views.py            # Lógica das requisições HTTP
        ├── serializers.py      # Converte objetos Python <-> JSON
        └── urls.py             # Rotas específicas da API
```

**Importante entender:** No Django, existe diferença entre "projeto" e "app":
- O **projeto** (`core/`) contém as configurações globais — é o container principal.
- O **app** (`produtos/`) contém a funcionalidade real — pode ser reutilizado em outros projetos.

---

### 4.2 Dependências Python

Arquivo: `backend/requirements.txt`

| Pacote | Versão | Para que serve |
|--------|--------|----------------|
| `Django` | 6.0.3 | Framework web principal |
| `djangorestframework` | 3.17.1 | Transforma Django em uma API REST |
| `djangorestframework_simplejwt` | 5.5.1 | Autenticação com tokens JWT |
| `django-cors-headers` | 4.9.0 | Permite que o frontend (porta 5173) acesse o backend (porta 8000) |
| `django-filter` | 25.2 | Filtros avançados em queries |
| `mysqlclient` | 2.2.8 | Driver de conexão com MySQL |
| `python-decouple` | 3.8 | Lê variáveis do arquivo `.env` |
| `PyJWT` | 2.12.1 | Biblioteca JWT (usada internamente pelo simplejwt) |
| `asgiref` | 3.11.1 | Suporte assíncrono para Django |
| `sqlparse` | 0.5.5 | Formatação de SQL nos logs |
| `tzdata` | 2026.1 | Dados de fuso horário |

---

### 4.3 Configurações (settings.py)

Arquivo: `backend/core/settings.py`

```python
from pathlib import Path
from decouple import config  # lê o arquivo .env

BASE_DIR = Path(__file__).resolve().parent.parent
# BASE_DIR aponta para a pasta 'backend/'
# Path(__file__) = caminho deste arquivo (settings.py)
# .parent = pasta 'core/'
# .parent.parent = pasta 'backend/'
```

#### Variáveis sensíveis (arquivo .env)

O projeto usa `python-decouple` para não deixar senhas e chaves no código. O arquivo `.env` fica em `backend/`:

```
SECRET_KEY=sua_chave_secreta_aqui
DEBUG=True
DB_NAME=onboard
DB_USER=root
DB_PASSWORD=sua_senha_mysql
DB_HOST=127.0.0.1
DB_PORT=3306
```

No `settings.py`, elas são lidas assim:
```python
SECRET_KEY = config('SECRET_KEY')         # obrigatório, sem padrão
DEBUG = config('DEBUG', cast=bool, default=True)  # converte para bool
```

#### Apps instalados

```python
INSTALLED_APPS = [
    # Apps nativos do Django
    'django.contrib.admin',        # painel admin em /admin/
    'django.contrib.auth',         # sistema de usuários (User, login, senha)
    'django.contrib.contenttypes', # tipo genérico para ForeignKeys
    'django.contrib.sessions',     # sessões de usuário
    'django.contrib.messages',     # sistema de flash messages
    'django.contrib.staticfiles',  # serve arquivos estáticos

    # Pacotes de terceiros instalados via pip
    'django_filters',              # filtros avançados
    'corsheaders',                 # libera CORS para o frontend
    'rest_framework',              # transforma em REST API
    'rest_framework_simplejwt',    # JWT tokens
    'rest_framework_simplejwt.token_blacklist',  # invalidar tokens no logout

    # Nosso app
    'produtos',
]
```

#### Middlewares

```python
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # DEVE ser o primeiro!
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

**O que é middleware?** São camadas de processamento que toda requisição HTTP passa ANTES de chegar na view e DEPOIS de sair dela. É como um funil:

```
Requisição entra
    → CorsMiddleware (verifica se o domínio pode acessar)
    → SecurityMiddleware (HTTPS, headers de segurança)
    → SessionMiddleware (gerencia sessões)
    → CommonMiddleware (normaliza URLs)
    → CsrfMiddleware (proteção contra ataques CSRF)
    → AuthenticationMiddleware (identifica o usuário da requisição)
    → MessagesMiddleware (flash messages)
    → XFrameOptionsMiddleware (protege contra clickjacking)
    → VIEW EXECUTA
    → (volta pelo mesmo caminho em ordem inversa)
Resposta sai
```

#### Banco de dados

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',  # usa MySQL
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST', default='127.0.0.1'),
        'PORT': config('DB_PORT', default='3306'),
    }
}
```

#### CORS

```python
CORS_ALLOW_ALL_ORIGINS = True
```

**O que é CORS?** É uma política de segurança do navegador. Por padrão, o navegador bloqueia requisições de um domínio para outro diferente. Como o frontend (`localhost:5173`) e o backend (`localhost:8000`) têm portas diferentes, sem CORS habilitado as requisições seriam bloqueadas.

`CORS_ALLOW_ALL_ORIGINS = True` libera qualquer origem — bom para desenvolvimento, mas em produção seria melhor especificar: `CORS_ALLOWED_ORIGINS = ['https://meusite.com']`.

#### Django REST Framework + JWT

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
}
```

Isso define que:
- **Por padrão**, toda rota da API exige autenticação JWT.
- **Por padrão**, usuários não autenticados recebem erro 401 ou 403.
- Rotas públicas (login, register) precisam declarar explicitamente `permission_classes = [AllowAny]`.

#### Internacionalização

```python
LANGUAGE_CODE = 'pt-br'
TIME_ZONE = 'America/Sao_Paulo'
USE_I18N = True
USE_TZ = True
```

`USE_TZ = True` faz o Django armazenar datas em UTC no banco, mas exibir no fuso configurado.

---

### 4.4 Roteamento principal (core/urls.py)

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('produtos.api.urls')),
]
```

Apenas dois caminhos:
- `/admin/` → painel de administração nativo do Django
- `/api/` → redireciona para o arquivo de URLs do app `produtos`

`include('produtos.api.urls')` significa: "tudo que começa com `/api/` passa para o arquivo `produtos/api/urls.py` processar".

---

### 4.5 Modelos de dados (models.py)

Arquivo: `backend/produtos/models.py`

Os modelos são a representação das **tabelas do banco de dados em Python**. Cada classe vira uma tabela, cada atributo vira uma coluna.

#### Modelo: Equipamento

```python
class Equipamento(models.Model):
```

**Listas de escolhas (choices):**
```python
CATEGORIAS = [
    ('SWITCH', 'Switch de Rede'),         # (valor no banco, texto legível)
    ('ROUTER', 'Roteador / Gateway'),
    ('AP', 'Access Point'),
    ('CONECTIVIDADE', 'Transceiver / SFP'),
]
```

O par `('SWITCH', 'Switch de Rede')` significa: no banco de dados fica salvo `SWITCH`, mas para exibição usa-se `Switch de Rede`.

**Campos:**

| Campo | Tipo Django | O que significa |
|-------|-------------|-----------------|
| `nome` | `CharField(max_length=100)` | Texto de até 100 caracteres, obrigatório |
| `categoria` | `CharField(choices=CATEGORIAS)` | Texto restrito às escolhas definidas |
| `quantidade` | `PositiveIntegerField(default=1)` | Inteiro >= 0, padrão 1 |
| `gerenciamento` | `CharField(choices=GERENCIAMENTO)` | L2, L3, UNMANAGED ou SMART |
| `velocidade_uplink` | `CharField(choices=VELOCIDADES)` | 1G, 10G, 40G ou 100G |
| `suporta_poe` | `BooleanField(default=False)` | True ou False |
| `potencia_poe` | `PositiveIntegerField(null=True, blank=True)` | Pode ser vazio (null no banco) |
| `quantidade_portas` | `PositiveIntegerField(default=24)` | Inteiro, padrão 24 |
| `serial_number` | `CharField(unique=True)` | `unique=True` = não podem existir dois iguais |
| `estado` | `CharField(choices=...)` | ESTOQUE ou USO |
| `local` | `CharField(default="Sede Piratininga")` | Tem valor padrão |
| `observacoes` | `TextField(blank=True, null=True)` | Texto longo, pode ficar em branco |
| `data_cadastro` | `DateTimeField(auto_now_add=True)` | Preenchido automaticamente na criação |
| `cadastrado_por` | `ForeignKey(User, ...)` | Chave estrangeira para o modelo User do Django |

**Sobre o ForeignKey:**
```python
cadastrado_por = models.ForeignKey(
    User,                         # aponta para a tabela de usuários do Django
    on_delete=models.SET_NULL,    # se o usuário for deletado, seta este campo como NULL
    null=True,                    # permite NULL no banco
    blank=True,                   # permite enviar vazio nos formulários
    related_name='equipamentos'   # permite acessar os equipamentos de um user via user.equipamentos.all()
)
```

**Meta class:**
```python
class Meta:
    verbose_name = "Equipamento"
    verbose_name_plural = "Equipamentos"
    ordering = ['-data_cadastro']   # ordena do mais recente para o mais antigo
```

O sinal `-` antes de `data_cadastro` significa ordem decrescente.

**`__str__`:**
```python
def __str__(self):
    return f"{self.nome} - {self.velocidade_uplink} ({self.serial_number})"
```

Define como o objeto aparece quando impresso: `"Cisco Catalyst - 1G (ABC123)"`.

---

#### Modelo: LoginLog

```python
class LoginLog(models.Model):
    ACAO_CHOICES = [
        ('LOGIN', 'Login'),
        ('LOGOUT', 'Logout'),
    ]
    usuario = models.ForeignKey(User, on_delete=models.CASCADE, related_name='logs')
    acao = models.CharField(max_length=10, choices=ACAO_CHOICES)
    timestamp = models.DateTimeField(auto_now_add=True)
    ip = models.GenericIPAddressField(null=True, blank=True)
```

- `on_delete=models.CASCADE` — se o usuário for deletado, seus logs também são deletados.
- `GenericIPAddressField` — campo especial que valida IPs (IPv4 e IPv6).
- `auto_now_add=True` — preenchido automaticamente com a data/hora atual na criação.

---

### 4.6 Serializers

Arquivo: `backend/produtos/api/serializers.py`

**O que é um serializer?** É o tradutor entre Python e JSON. Quando o backend recebe dados do frontend (JSON), o serializer valida e converte para objetos Python. Quando o backend envia dados, o serializer converte objetos Python para JSON.

```
Requisição JSON → Serializer → Objeto Python → Banco de dados
Banco de dados → Objeto Python → Serializer → Resposta JSON
```

#### EquipamentoSerializer

```python
class EquipamentoSerializer(serializers.ModelSerializer):
    cadastrado_por = serializers.StringRelatedField(read_only=True)

    class Meta:
        model = Equipamento
        fields = '__all__'    # inclui TODOS os campos do modelo
```

- `ModelSerializer` — gera automaticamente campos com base no modelo.
- `fields = '__all__'` — serializa todos os campos.
- `StringRelatedField(read_only=True)` — em vez de retornar o ID do usuário, retorna o `__str__()` dele (o username). `read_only=True` significa que este campo não pode ser enviado pelo cliente.

**Por que sobrescrever `cadastrado_por`?**
Por padrão, um `ForeignKey` seria serializado como o número do ID (ex: `5`). Com `StringRelatedField`, retorna o username (ex: `"joao"`), que é mais útil para o frontend exibir.

#### UserSerializer

```python
class UserSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True)

    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'password']

    def create(self, validated_data):
        user = User.objects.create_user(**validated_data)
        return user
```

- `write_only=True` — a senha pode ser **enviada** pelo cliente, mas nunca é **retornada** nas respostas. Segurança importante.
- `create_user(**validated_data)` — método especial do Django que faz hash da senha automaticamente. Se usasse `User.objects.create()`, a senha ficaria em texto puro no banco — péssima prática.

#### LoginLogSerializer

```python
class LoginLogSerializer(serializers.ModelSerializer):
    usuario = serializers.StringRelatedField()

    class Meta:
        model = LoginLog
        fields = '__all__'
```

Mesma lógica do `EquipamentoSerializer`: retorna o username em vez do ID.

---

### 4.7 Views / Lógica de negócio

Arquivo: `backend/produtos/api/views.py`

As views são onde a lógica de negócio acontece. Cada view trata um tipo de requisição HTTP.

#### Função auxiliar: get_client_ip

```python
def get_client_ip(request):
    x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
    if x_forwarded_for:
        return x_forwarded_for.split(',')[0]
    return request.META.get('REMOTE_ADDR')
```

Esta função extrai o IP real do cliente. Por que não usar `REMOTE_ADDR` direto?

Quando existe um **proxy reverso** ou **load balancer** na frente do Django (como Nginx, AWS ELB), o IP em `REMOTE_ADDR` é o IP do proxy, não do usuário. O IP real vem no header `X-Forwarded-For`. Esta função trata os dois casos.

`X-Forwarded-For` pode ter múltiplos IPs separados por vírgula (cadeia de proxies), por isso pega apenas o primeiro (`.split(',')[0]`).

---

#### EquipamentoViewSet

```python
class EquipamentoViewSet(viewsets.ModelViewSet):
    queryset = Equipamento.objects.all()
    serializer_class = EquipamentoSerializer
    permission_classes = [IsAuthenticated]

    def perform_create(self, serializer):
        serializer.save(cadastrado_por=self.request.user)
```

`ModelViewSet` é uma classe poderosa que gera automaticamente todas as operações CRUD:

| Método HTTP | URL | Ação | Método na view |
|-------------|-----|------|----------------|
| GET | `/equipamentos/` | Listar todos | `list` |
| POST | `/equipamentos/` | Criar novo | `create` |
| GET | `/equipamentos/{id}/` | Ver um | `retrieve` |
| PUT | `/equipamentos/{id}/` | Substituir | `update` |
| PATCH | `/equipamentos/{id}/` | Atualizar parcial | `partial_update` |
| DELETE | `/equipamentos/{id}/` | Deletar | `destroy` |

**`perform_create`** é sobrescrito para injetar automaticamente o usuário logado como `cadastrado_por`. Sem isso, o frontend teria que enviar o ID do usuário, o que seria um risco de segurança (qualquer um poderia colocar outro ID).

`self.request.user` é o usuário autenticado via JWT — o Django REST Framework resolve isso automaticamente com base no token.

---

#### RegisterView

```python
class RegisterView(generics.CreateAPIView):
    queryset = User.objects.all()
    serializer_class = UserSerializer
    permission_classes = [AllowAny]  # não precisa estar logado
```

`CreateAPIView` é uma view genérica que só aceita `POST`. Ela:
1. Recebe os dados JSON
2. Passa pelo `UserSerializer` (que valida e cria o usuário com senha hasheada)
3. Retorna o usuário criado (sem a senha, por ser write_only)

`AllowAny` é explícito aqui porque o padrão global (`settings.py`) exige autenticação — mas registro precisa ser público.

---

#### LoginView

```python
class LoginView(APIView):
    permission_classes = [AllowAny]

    def post(self, request):
        username = request.data.get('username')
        password = request.data.get('password')
        user = authenticate(username=username, password=password)

        if not user:
            return Response(
                {'detail': 'Credenciais inválidas.'},
                status=status.HTTP_401_UNAUTHORIZED
            )

        refresh = RefreshToken.for_user(user)

        LoginLog.objects.create(usuario=user, acao='LOGIN', ip=get_client_ip(request))

        return Response({
            'refresh': str(refresh),
            'access': str(refresh.access_token),
            'username': user.username,
        })
```

Passo a passo:
1. Extrai `username` e `password` do corpo da requisição.
2. `authenticate()` — função do Django que verifica username/senha contra o banco. Retorna `None` se inválido.
3. Se inválido, retorna 401.
4. Se válido, cria um `RefreshToken` para o usuário (simplejwt).
5. Registra o login nos logs.
6. Retorna os dois tokens + username.

**Por que dois tokens?**
- `access token` — token de curta duração (padrão: 5 minutos). Usado em toda requisição autenticada.
- `refresh token` — token de longa duração (padrão: 1 dia). Usado APENAS para obter um novo access token quando ele expira.

---

#### LogoutView

```python
class LogoutView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        try:
            refresh_token = request.data.get('refresh')
            token = RefreshToken(refresh_token)
            token.blacklist()  # invalida o token

            LoginLog.objects.create(
                usuario=request.user, acao='LOGOUT', ip=get_client_ip(request)
            )

            return Response({'detail': 'Logout realizado com sucesso.'})
        except Exception:
            return Response({'detail': 'Token inválido.'}, status=status.HTTP_400_BAD_REQUEST)
```

`token.blacklist()` adiciona o refresh token à tabela `token_blacklist` do banco. A partir desse momento, mesmo que alguém tenha o token, não consegue mais usá-lo para gerar novos access tokens.

**Por que blacklist apenas o refresh?** O access token expira sozinho em minutos. O refresh é o problemático — dura mais e permite gerar novos access tokens. Invalidando o refresh, o usuário efetivamente perde acesso quando o access token atual expirar.

---

#### LoginLogListView

```python
class LoginLogListView(generics.ListAPIView):
    queryset = LoginLog.objects.all()
    serializer_class = LoginLogSerializer
    permission_classes = [IsAuthenticated]
```

`ListAPIView` só aceita `GET` e retorna uma lista. Simples e direto.

---

### 4.8 URLs da API (api/urls.py)

```python
from rest_framework.routers import DefaultRouter
from rest_framework_simplejwt.views import TokenRefreshView

router = DefaultRouter()
router.register(r'equipamentos', EquipamentoViewSet)

urlpatterns = [
    path('', include(router.urls)),             # gera todas as rotas CRUD
    path('auth/register/', RegisterView.as_view()),
    path('auth/login/', LoginView.as_view()),
    path('auth/logout/', LogoutView.as_view()),
    path('auth/logs/', LoginLogListView.as_view()),
    path('auth/token/refresh/', TokenRefreshView.as_view()),  # view do simplejwt
]
```

`DefaultRouter` é um atalho do DRF que gera automaticamente todas as rotas do `ModelViewSet`:
- `GET /equipamentos/` → lista
- `POST /equipamentos/` → criar
- `GET /equipamentos/{id}/` → detalhe
- `PUT /equipamentos/{id}/` → atualizar
- `DELETE /equipamentos/{id}/` → deletar

`TokenRefreshView` é uma view pronta do `simplejwt` que recebe um refresh token e retorna um novo access token. Não precisamos implementar — só registramos a rota.

---

## 5. Frontend — React

### 5.1 Estrutura de pastas

```
frontend/
├── package.json                # Dependências e scripts npm
├── vite.config.js              # Configuração do bundler Vite
├── eslint.config.js            # Regras de linting
├── index.html                  # HTML base (a div #root fica aqui)
└── src/
    ├── main.jsx                # Ponto de entrada — monta o React no DOM
    ├── App.jsx                 # Roteamento principal
    ├── index.css               # Importa o Tailwind
    ├── api.js                  # Cliente HTTP configurado com interceptores
    ├── utils/
    │   └── auth.js             # Funções de leitura/escrita de tokens
    ├── components/
    │   ├── NavBar.jsx          # Barra superior com logout
    │   ├── PrivateRoute.jsx    # Wrapper para proteger rotas
    │   └── Switch3D.jsx        # Animação 3D do switch
    └── pages/
        ├── Login.jsx           # Página de login
        ├── Register.jsx        # Página de registro
        ├── Equipamentos.jsx    # Listagem com modal
        └── NovoEquipamento.jsx # Formulário criar/editar
```

---

### 5.2 Dependências JavaScript

Arquivo: `frontend/package.json`

**Dependências de produção:**

| Pacote | Versão | Para que serve |
|--------|--------|----------------|
| `react` | 19.2.4 | Biblioteca principal de UI |
| `react-dom` | 19.2.4 | Renderiza React no DOM do navegador |
| `react-router-dom` | 7.14.0 | Roteamento SPA (troca de páginas sem recarregar) |
| `axios` | 1.14.0 | Cliente HTTP com suporte a interceptores |
| `tailwindcss` | 4.2.2 | Framework CSS utility-first |
| `lucide-react` | 1.7.0 | Biblioteca de ícones SVG |
| `@tailwindcss/vite` | 4.2.2 | Integração do Tailwind com o Vite |

**Dependências de desenvolvimento (não vão para produção):**

| Pacote | Para que serve |
|--------|----------------|
| `vite` | Bundler/servidor de desenvolvimento ultrarrápido |
| `@vitejs/plugin-react` | Plugin para React no Vite (JSX transform) |
| `eslint` | Linter de código JavaScript |
| `eslint-plugin-react-hooks` | Regras de ESLint para React Hooks |

---

### 5.3 Ponto de entrada (main.jsx)

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';     // importa o Tailwind
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Este é o arquivo que o navegador executa primeiro.

- `document.getElementById('root')` — encontra a `<div id="root">` no `index.html`.
- `createRoot(...).render(...)` — monta toda a aplicação React dentro dessa div.
- `StrictMode` — modo de desenvolvimento que detecta problemas potenciais. Renderiza os componentes duas vezes em desenvolvimento para checar efeitos colaterais. Em produção não tem efeito.
- `import './index.css'` — carrega o Tailwind CSS para toda a aplicação.

---

### 5.4 Roteamento (App.jsx)

```jsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';

const App = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Navigate to="/login" />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />

        <Route path="/equipamentos" element={
          <PrivateRoute>
            <Equipamentos />
          </PrivateRoute>
        } />

        <Route path="/equipamentos/novo" element={
          <PrivateRoute>
            <NovoEquipamento />
          </PrivateRoute>
        } />

        <Route path="/equipamentos/editar/:id" element={
          <PrivateRoute>
            <NovoEquipamento />
          </PrivateRoute>
        } />
      </Routes>
    </BrowserRouter>
  );
};
```

**Como o React Router funciona:**
- `BrowserRouter` — usa a API de história do navegador (URL muda sem recarregar).
- `Routes` — renderiza apenas a primeira `Route` que corresponder à URL atual.
- `Route path="/" element={<Navigate to="/login" />}` — redireciona `/` para `/login`.
- `:id` em `/equipamentos/editar/:id` — parâmetro dinâmico. Se a URL for `/equipamentos/editar/42`, `id` = `"42"`.

**Rotas públicas vs privadas:**
- `/login` e `/register` — renderizam diretamente, sem verificação de autenticação.
- `/equipamentos/*` — envolvidas em `<PrivateRoute>`, que verifica o token antes de renderizar.

**Por que `/equipamentos/editar/:id` e `/equipamentos/novo` usam o mesmo componente `NovoEquipamento`?**
O componente detecta se está em modo de edição verificando se existe um `id` na URL:
```jsx
const { id } = useParams();
const isEdicao = Boolean(id);
```

---

### 5.5 Cliente HTTP (api.js)

Este é um dos arquivos mais importantes. Ele configura o Axios para comunicar com o backend.

```js
import axios from 'axios';
import { getAccessToken, getRefreshToken, saveAuthData, clearAuthData } from './utils/auth';

const api = axios.create({
  baseURL: 'http://127.0.0.1:8000/api/',
});
```

`axios.create()` cria uma instância isolada do Axios com configurações próprias. Isso permite configurar a URL base uma vez e usar `api.get('equipamentos/')` em vez de `axios.get('http://127.0.0.1:8000/api/equipamentos/')` em todo lugar.

#### Interceptor de requisição (request interceptor)

```js
api.interceptors.request.use((config) => {
  const isAuthRoute = config.url?.includes('auth/login') || config.url?.includes('auth/register');
  const token = getAccessToken();
  if (token && !isAuthRoute) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

**O que é um interceptor?** Uma função que intercepta toda requisição/resposta antes de ser enviada/processada. Funciona como um middleware, mas no lado do cliente.

Este interceptor de request:
1. Verifica se a URL é de autenticação (login/register não precisam de token).
2. Se não é rota de auth e há um token, adiciona `Authorization: Bearer {token}` no header.
3. Retorna o config modificado para o Axios continuar.

Resultado: todo `api.get(...)`, `api.post(...)`, etc. automaticamente inclui o token JWT sem precisar passar manualmente em cada chamada.

#### Interceptor de resposta (response interceptor) — Auto-refresh

```js
api.interceptors.response.use(
  (response) => response,  // resposta OK: passa direto
  async (error) => {       // resposta com erro: trata aqui
    const original = error.config;

    const isAuthRoute = original.url?.includes('auth/login') || original.url?.includes('auth/register');
    const isRetry = original._retry;

    if (error.response?.status === 401 && !isAuthRoute && !isRetry) {
      original._retry = true;  // marca para não tentar de novo (evita loop infinito)

      try {
        const refresh = getRefreshToken();
        const res = await axios.post('http://127.0.0.1:8000/api/auth/token/refresh/', { refresh });

        saveAuthData(res.data.access, refresh, getAccessToken());
        original.headers.Authorization = `Bearer ${res.data.access}`;
        return api(original);  // repete a requisição original com o novo token
      } catch {
        clearAuthData();               // limpa tokens
        window.location.href = '/login'; // força redirecionamento
      }
    }

    return Promise.reject(error);  // outros erros são propagados normalmente
  }
);
```

**Fluxo do auto-refresh:**
1. Requisição retorna 401 (Unauthorized).
2. Interceptor verifica: não é rota de auth, não é uma tentativa de retry.
3. Pega o refresh token do localStorage.
4. Faz uma nova requisição para `/auth/token/refresh/`.
5. Se sucesso: salva o novo access token, coloca no header e **repete a requisição original**.
6. Se falha (refresh também expirou ou foi blacklistado): limpa tudo e vai para o login.

`original._retry = true` é crucial — sem isso, se o novo access token também gerar 401, o interceptor tentaria de novo infinitamente.

---

### 5.6 Gerenciamento de autenticação (utils/auth.js)

```js
export const saveAuthData = (access, refresh, username) => {
  localStorage.setItem('access', access);
  localStorage.setItem('refresh', refresh);
  localStorage.setItem('username', username);
};

export const clearAuthData = () => {
  localStorage.removeItem('access');
  localStorage.removeItem('refresh');
  localStorage.removeItem('username');
};

export const getAccessToken = () => localStorage.getItem('access');
export const getRefreshToken = () => localStorage.getItem('refresh');
export const getUsername = () => localStorage.getItem('username');
export const isAuthenticated = () => Boolean(getAccessToken());
```

**O que é `localStorage`?** É um armazenamento no navegador que persiste mesmo ao fechar o browser (diferente do `sessionStorage` que é limpo ao fechar). Os dados ficam associados ao domínio.

**Por que centralizar em funções?** Para não ter a string `'access'` espalhada pelo código. Se a chave mudar, muda em um lugar só.

**`isAuthenticated`** simplesmente verifica se existe um token. **Não valida se o token é válido** — essa validação acontece no backend quando a requisição é feita. Se o token estiver expirado, o auto-refresh cuida do caso.

---

### 5.7 PrivateRoute — proteção de rotas

```jsx
import { Navigate } from 'react-router-dom';
import { isAuthenticated } from '../utils/auth';

const PrivateRoute = ({ children }) => {
  return isAuthenticated() ? children : <Navigate to="/login" />;
};
```

**Como funciona na prática:**
- O usuário tenta acessar `/equipamentos`.
- O React Router renderiza `<PrivateRoute><Equipamentos /></PrivateRoute>`.
- `PrivateRoute` verifica `isAuthenticated()`.
- Se tem token: renderiza `children` (a página `Equipamentos`).
- Se não tem token: renderiza `<Navigate to="/login" />`, que redireciona imediatamente.

O `children` é o conteúdo entre as tags do componente — é assim que componentes wrapper funcionam em React.

---

### 5.8 NavBar — barra de navegação

```jsx
const Navbar = () => {
  const navigate = useNavigate();
  const username = getUsername();  // lê do localStorage

  const handleLogout = async () => {
    try {
      const refresh = getRefreshToken();
      await api.post('auth/logout/', { refresh });  // invalida no backend
    } catch (e) {
      console.error('Erro ao fazer logout:', e);
    } finally {
      // Sempre executa, mesmo se o backend falhar
      clearAuthData();           // limpa localStorage
      navigate('/login');        // redireciona
    }
  };

  return (
    <nav className="bg-slate-800 text-white px-6 py-3 flex items-center justify-between shadow-md">
      <div className="flex items-center gap-2">
        <Package size={20} className="text-blue-400" />
        <span className="font-semibold text-base tracking-wide">Inventário de Rede</span>
      </div>
      <div className="flex items-center gap-4">
        <span className="text-sm text-slate-300">
          Olá, <span className="text-white font-medium">{username}</span>
        </span>
        <button onClick={handleLogout}>
          <LogOut size={14} /> Sair
        </button>
      </div>
    </nav>
  );
};
```

O `finally` no `handleLogout` é uma decisão de UX importante: mesmo que o backend esteja fora do ar e não consiga blacklistar o token, o usuário ainda é deslogado localmente. A alternativa seria deixar o usuário "preso" na aplicação sem conseguir sair.

---

### 5.9 Página de Login

**Estado local:**
```jsx
const [form, setForm] = useState({ username: '', password: '' });
const [erro, setErro] = useState('');
const [loading, setLoading] = useState(false);
const [showPassword, setShowPassword] = useState(false);
```

Cada `useState` cria uma variável reativa — quando muda, o componente re-renderiza.

**handleChange — função genérica para todos os inputs:**
```jsx
const handleChange = (e) => {
  setForm({ ...form, [e.target.name]: e.target.value });
};
```

`...form` — spread operator: copia todas as propriedades do objeto atual.
`[e.target.name]: e.target.value` — chave dinâmica: se o input tem `name="username"`, atualiza `form.username`.

Resultado: um único `handleChange` funciona para qualquer input que tenha `name` correspondendo a uma chave do objeto `form`.

**handleSubmit:**
```jsx
const handleSubmit = async (e) => {
  e.preventDefault();       // impede o comportamento padrão de recarregar a página
  setLoading(true);
  setErro('');
  try {
    const res = await api.post('auth/login/', form);
    saveAuthData(res.data.access, res.data.refresh, res.data.username);
    navigate('/equipamentos');
  } catch (err) {
    setErro('Usuário ou senha inválidos.');
  } finally {
    setLoading(false);
  }
};
```

**Toggle de senha:**
```jsx
<input
  type={showPassword ? 'text' : 'password'}  // muda tipo dinamicamente
/>
<button onClick={() => setShowPassword(!showPassword)}>
  {showPassword ? <EyeOff size={16} /> : <Eye size={16} />}
</button>
```

**Layout responsivo:**
```jsx
<div className="min-h-screen flex">
  {/* Painel esquerdo — só aparece em telas grandes (lg:) */}
  <div className="hidden lg:flex w-1/2 bg-slate-900 ...">
    <Switch3D />
  </div>

  {/* Painel direito — sempre visível */}
  <div className="flex-1 bg-slate-50 ...">
    <form>...</form>
  </div>
</div>
```

`hidden lg:flex` = esconde por padrão (mobile), exibe como flex em telas `lg` (≥1024px).
`w-1/2` = largura 50%.
`flex-1` = ocupa o espaço restante.

---

### 5.10 Página de Registro

```jsx
const campos = [
  { name: 'username', label: 'Usuário', type: 'text' },
  { name: 'email', label: 'E-mail', type: 'email' },
  { name: 'password', label: 'Senha', type: 'password' },
];

// Renderiza cada campo dinamicamente:
{campos.map(({ name, label, type }) => (
  <div key={name}>
    <label>{label}</label>
    <input name={name} type={type} value={form[name]} onChange={handleChange} />
  </div>
))}
```

Padrão interessante: em vez de repetir o JSX de cada campo manualmente, define um array de configurações e usa `.map()` para renderizar. Evita repetição de código.

---

### 5.11 Página de Equipamentos

Esta é a página principal e a mais complexa.

#### Estado local

```jsx
const [equipamentos, setEquipamentos] = useState([]);  // lista de equipamentos
const [loading, setLoading] = useState(true);           // carregando?
const [erro, setErro] = useState('');                   // mensagem de erro
const [selecionado, setSelecionado] = useState(null);   // equipamento no modal
```

#### useEffect — carregar ao montar

```jsx
useEffect(() => {
  carregarEquipamentos();
}, []);  // array vazio = executa só quando o componente monta
```

`useEffect` executa código com efeitos colaterais (como chamadas HTTP) depois que o componente renderiza. O array `[]` vazio como segundo argumento significa "execute apenas na montagem" (equivalente ao `componentDidMount` das classes).

#### Cálculos derivados

```jsx
const total = equipamentos.length;
const emEstoque = equipamentos.filter((e) => e.estado === 'ESTOQUE').length;
const emUso = equipamentos.filter((e) => e.estado === 'USO').length;
```

Estes valores são calculados em tempo real a partir do estado `equipamentos`. Quando a lista muda (ex: após deletar), estes valores são recalculados automaticamente.

#### Deletar

```jsx
const handleDeletar = async (id) => {
  if (!window.confirm('Tem certeza que deseja remover este equipamento?')) return;
  try {
    await api.delete(`equipamentos/${id}/`);
    setEquipamentos(equipamentos.filter((e) => e.id !== id));  // remove do estado local
  } catch {
    alert('Erro ao deletar equipamento.');
  }
};
```

Após deletar no backend, remove o item do estado local com `.filter()` — assim a tabela atualiza sem precisar recarregar todos os dados.

#### Tabela com linhas clicáveis

```jsx
<tr
  onClick={() => setSelecionado(item)}  // abre o modal
  className="... cursor-pointer"
>
  {/* células da tabela */}
  <td onClick={(e) => e.stopPropagation()}>  {/* impede o modal de abrir ao clicar nos botões */}
    <button onClick={() => navigate(`/equipamentos/editar/${item.id}`)}>Editar</button>
    <button onClick={() => handleDeletar(item.id)}>Remover</button>
  </td>
</tr>
```

`e.stopPropagation()` na célula de ações impede que o clique nos botões "borbulhe" até o `<tr>` e abra o modal por engano.

#### Componente Modal (interno)

```jsx
const Modal = ({ item, onClose }) => {
  if (!item) return null;  // não renderiza nada se não há item selecionado

  return (
    <div
      className="fixed inset-0 bg-black/40 ..."  // overlay escuro cobrindo a tela toda
      onClick={onClose}  // fechar ao clicar fora
    >
      <div onClick={(e) => e.stopPropagation()}>  {/* não fechar ao clicar dentro */}
        {/* conteúdo do modal */}
      </div>
    </div>
  );
};
```

`fixed inset-0` = posição fixa, cobre 100% da viewport (top/right/bottom/left = 0).
`bg-black/40` = fundo preto com 40% de opacidade (overlay).

---

### 5.12 Página Novo/Editar Equipamento

#### Estado inicial

```jsx
const initialForm = {
  nome: '', categoria: 'SWITCH', quantidade: 1, gerenciamento: 'L2',
  velocidade_uplink: '1G', suporta_poe: false, potencia_poe: 0,
  quantidade_portas: 24, serial_number: '', estado: 'ESTOQUE',
  local: 'Sede Piratininga', observacoes: '',
};
```

Todos os campos com valores padrão razoáveis — o formulário nunca começa vazio.

#### Detecção de modo (novo vs edição)

```jsx
const { id } = useParams();     // lê o parâmetro :id da URL
const isEdicao = Boolean(id);   // se tem id, é edição; se não tem, é criação

useEffect(() => {
  if (isEdicao) {
    api.get(`equipamentos/${id}/`).then((res) => setForm(res.data));
    // carrega os dados atuais para preencher o formulário
  }
}, [id]);
```

O mesmo componente serve para criar e editar. A distinção é:
- URL `/equipamentos/novo` → `id` = undefined → `isEdicao` = false
- URL `/equipamentos/editar/42` → `id` = "42" → `isEdicao` = true

#### handleChange com suporte a checkbox

```jsx
const handleChange = (e) => {
  const { name, value, type, checked } = e.target;
  setForm({ ...form, [name]: type === 'checkbox' ? checked : value });
};
```

Inputs normais retornam `e.target.value`. Checkboxes retornam `e.target.checked` (boolean). Esta função trata os dois casos.

#### Submit condicional

```jsx
if (isEdicao) {
  await api.put(`equipamentos/${id}/`, form);   // substitui completamente
} else {
  await api.post('equipamentos/', form);         // cria novo
}
```

`PUT` substitui o recurso inteiro. `PATCH` atualizaria apenas os campos enviados. O projeto usa `PUT`, então envia todos os campos mesmo que poucos tenham mudado.

#### Campo PoE condicional

```jsx
{form.suporta_poe && (
  <Campo label="Potência PoE (W)">
    <input name="potencia_poe" ... />
  </Campo>
)}
```

O campo de potência só aparece se o checkbox "Suporta PoE?" estiver marcado. Em React, `{condição && <elemento>}` renderiza o elemento apenas se a condição for verdadeira.

#### Componentes auxiliares internos

```jsx
const Secao = ({ titulo, children }) => (
  <div>
    <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-4">{titulo}</h3>
    <div className="space-y-4">{children}</div>
  </div>
);

const Campo = ({ label, children }) => (
  <div>
    <label className="block text-sm font-medium text-slate-700 mb-1.5">{label}</label>
    {children}
  </div>
);
```

Pequenos componentes criados dentro do arquivo para evitar repetição de Tailwind classes. `Secao` e `Campo` são wrappers que aplicam styling consistente.

---

### 5.13 Componente Switch3D

Este componente cria uma visualização 3D de um switch de rede usando apenas CSS 3D transforms — sem Canvas, sem WebGL.

#### Constantes de tamanho

```js
const W = 300;   // largura do corpo em px
const H = 44;    // altura 1U (unidade de rack padrão)
const D = 55;    // profundidade em px
const EAR = 24;  // largura das orelhas do rack
```

Um rack de servidor usa unidades "U" — 1U = 44.45mm. O switch simula exatamente isso.

#### Estado e refs

```jsx
const rotRef = useRef({ x: 18, y: 30 });  // ref para rotação atual
const [rot, setRot] = useState({ x: 18, y: 30 });  // estado para re-render
const [dragging, setDragging] = useState(false);
const [hovered, setHovered] = useState(false);
const dragStart = useRef(null);   // posição inicial do drag
const animRef = useRef(null);     // ID do requestAnimationFrame
```

`useRef` vs `useState`:
- `useState` — quando muda, re-renderiza o componente. Usado para o valor de rotação (precisa re-renderizar para mover o switch).
- `useRef` — armazena valor sem re-renderizar. Usado para o `rotRef` durante a animação (a animação usa `rotRef.current` para calcular a próxima posição e depois chama `setRot` para atualizar o DOM).

Por que manter dois? Durante a auto-rotação, atualizar via ref é mais performático. O `setRot` dispara o re-render do DOM.

#### LEDs

```jsx
const leds = Array.from({ length: 24 }, (_, i) => {
  if (i === 5 || i === 11) return '#f59e0b';  // amarelo (porta com problema)
  if (i === 3 || i === 17) return '#1e293b';  // apagado (porta desconectada)
  return '#22c55e';                            // verde (porta ativa)
});
```

24 portas com cores variadas para parecer realista.

#### Auto-rotação

```jsx
useEffect(() => {
  if (hovered || dragging) return;  // pausa se mouse sobre o switch ou arrastando

  let last = null;
  const tick = (t) => {             // t = timestamp em ms
    if (last !== null) {
      rotRef.current.y += (t - last) * 0.022;  // aumenta Y proporcionalmente ao tempo
      setRot({ x: rotRef.current.x, y: rotRef.current.y });
    }
    last = t;
    animRef.current = requestAnimationFrame(tick);  // agenda próximo frame
  };

  animRef.current = requestAnimationFrame(tick);
  return () => cancelAnimationFrame(animRef.current);  // cleanup ao desmontar
}, [hovered, dragging]);
```

`requestAnimationFrame` chama a função antes do próximo redesenho da tela (normalmente 60fps). Usar o delta de tempo `(t - last)` garante velocidade consistente independente do framerate.

#### Interação de arrastar

```jsx
const onMouseDown = (e) => {
  dragStart.current = {
    mx: e.clientX, my: e.clientY,     // posição inicial do mouse
    rx: rotRef.current.x, ry: rotRef.current.y  // rotação inicial
  };
  setDragging(true);
  e.preventDefault();
};

const onMouseMove = useCallback((e) => {
  if (!dragStart.current) return;
  const dx = e.clientX - dragStart.current.mx;  // quanto moveu horizontalmente
  const dy = e.clientY - dragStart.current.my;  // quanto moveu verticalmente
  const newX = Math.max(-30, Math.min(60, dragStart.current.rx - dy * 0.45));  // limita X entre -30 e 60
  const newY = dragStart.current.ry + dx * 0.45;
  rotRef.current = { x: newX, y: newY };
  setRot({ x: newX, y: newY });
}, []);
```

- Movimento horizontal do mouse → rotação no eixo Y (gira esquerda/direita).
- Movimento vertical do mouse → rotação no eixo X (inclina cima/baixo), com limite para não virar de cabeça para baixo.

Os eventos de `mousemove` e `mouseup` são registrados no `window` (não no elemento), para capturar o mouse mesmo que saia da área do componente durante o drag.

#### A geometria 3D (CSS Transforms)

```jsx
{/* A "cena" tem perspectiva */}
<div className="cena">  {/* perspective: 1100px */}

  {/* A "caixa" rotaciona */}
  <div
    className="caixa"   {/* transform-style: preserve-3d */}
    style={{ transform: `rotateX(${rot.x}deg) rotateY(${rot.y}deg)` }}
  >

    {/* Frente: translateZ(+D/2) — vai para frente */}
    <div style={{ transform: `translateZ(${D / 2}px)` }} />

    {/* Traseira: rotateY(180deg) translateZ(+D/2) — gira 180° e vai para frente (= para trás) */}
    <div style={{ transform: `rotateY(180deg) translateZ(${D / 2}px)` }} />

    {/* Lateral esq: rotateY(-90deg) translateZ(D/2) */}
    <div style={{ transform: `rotateY(-90deg) translateZ(${D / 2}px)` }} />

    {/* Lateral dir: rotateY(90deg) translateZ(W - D/2) */}
    <div style={{ transform: `rotateY(90deg) translateZ(${W - D / 2}px)` }} />

    {/* Topo: rotateX(90deg) translateZ(D/2) */}
    <div style={{ transform: `rotateX(90deg) translateZ(${D / 2}px)` }} />

    {/* Base: rotateX(-90deg) translateZ(H - D/2) */}
    <div style={{ transform: `rotateX(-90deg) translateZ(${H - D / 2}px)` }} />

  </div>
</div>
```

A técnica: 6 faces (`div`s absolutas) posicionadas em 3D usando rotações + translateZ para formar uma caixa. `transform-style: preserve-3d` é essencial para que as faces filhas mantenham suas posições 3D relativas ao container.

---

## 6. Fluxos completos passo a passo

### Fluxo 1: Usuário faz login

```
1. Usuário acessa http://localhost:5173
2. App.jsx → <Route path="/"> → <Navigate to="/login" />
3. Browser vai para /login → Login.jsx renderiza

4. Usuário digita credenciais → cada tecla dispara handleChange
5. handleChange → setForm → re-render com novo valor no input

6. Usuário clica "Entrar" → handleSubmit é chamado
7. setLoading(true) → botão mostra "Entrando..."
8. api.post('auth/login/', { username, password })

9. Interceptor de request: verifica que é rota auth → NÃO adiciona JWT
10. Requisição HTTP: POST http://127.0.0.1:8000/api/auth/login/
    Body: { "username": "joao", "password": "123456" }

11. Backend: LoginView.post() é chamado
12. authenticate(username, password) → Django verifica hash no banco
13. Se inválido: retorna 401 → frontend mostra erro
14. Se válido:
    - RefreshToken.for_user(user) → cria tokens JWT
    - LoginLog.objects.create(LOGIN, IP) → registra no banco
    - retorna { refresh: "...", access: "...", username: "joao" }

15. Frontend recebe resposta
16. saveAuthData(access, refresh, "joao") → salva em localStorage
17. navigate('/equipamentos') → troca de rota sem recarregar

18. PrivateRoute verifica isAuthenticated() → true (tem token)
19. Equipamentos.jsx renderiza
20. useEffect executa → api.get('equipamentos/')
21. Interceptor adiciona Authorization: Bearer {access_token}
22. Backend retorna lista de equipamentos
23. setEquipamentos(res.data) → tabela renderiza
```

---

### Fluxo 2: Token expirado durante uso

```
1. Usuário está na página de equipamentos
2. Token access expirou (padrão: 5 minutos de inatividade)
3. Usuário clica "Editar" → api.put('equipamentos/42/', form)

4. Requisição: PUT /api/equipamentos/42/ com token expirado
5. Backend valida JWT → token expirado → retorna 401

6. Response interceptor detecta: status 401, não é auth route, não é retry
7. original._retry = true (marca para não tentar de novo)
8. Faz: POST /api/auth/token/refresh/ com { refresh: refreshToken }

9. Backend valida refresh token → se válido, retorna novo { access: "novo_token" }

10. saveAuthData(novo_access, refresh, username)
11. Coloca novo token no header: Authorization: Bearer novo_access
12. Repete requisição original: PUT /api/equipamentos/42/
13. Backend processa normalmente → retorna 200
14. Usuário não percebeu nada — experiência contínua
```

---

### Fluxo 3: Usuário cria novo equipamento

```
1. Usuário clica "+ Novo Equipamento" em /equipamentos
2. navigate('/equipamentos/novo')
3. NovoEquipamento.jsx renderiza
4. const { id } = useParams() → id = undefined → isEdicao = false
5. form começa com initialForm (valores padrão)

6. Usuário preenche campos → handleChange atualiza form
7. Marcar "Suporta PoE?" → form.suporta_poe = true
8. Campo de potência aparece (renderização condicional)

9. Usuário clica "Cadastrar" → handleSubmit
10. isEdicao = false → api.post('equipamentos/', form)
11. Backend: EquipamentoViewSet.create() é chamado
12. perform_create: serializer.save(cadastrado_por=request.user)
    → o usuário logado é automaticamente associado
13. Django valida serial_number único → se duplicado, retorna 400
14. Se OK: cria no banco → retorna 201 com o objeto criado

15. navigate('/equipamentos') → volta para lista
16. Lista faz novo useEffect → carrega equipamentos incluindo o novo
```

---

### Fluxo 4: Logout

```
1. Usuário clica "Sair" na navbar
2. handleLogout é chamado
3. refresh = getRefreshToken() ← pega do localStorage
4. api.post('auth/logout/', { refresh })
5. Backend: LogoutView.post()
   - RefreshToken(refresh_token).blacklist()
     → insere na tabela OutstandingToken/BlacklistedToken
   - LoginLog.objects.create(LOGOUT, IP)
   - retorna 200

6. finally (sempre executa):
   - clearAuthData() → remove access, refresh, username do localStorage
   - navigate('/login')

7. Usuário tenta acessar /equipamentos → PrivateRoute
8. isAuthenticated() → false (não tem token)
9. <Navigate to="/login" /> → redireciona
```

---

## 7. Autenticação JWT — explicação profunda

### O que é JWT?

JWT (JSON Web Token) é um padrão para transmitir informações entre partes de forma segura como um objeto JSON assinado.

Um token JWT tem três partes separadas por pontos:
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJleHAiOjE3MDAwMDAwMDB9.abc123
      HEADER                                  PAYLOAD                              SIGNATURE
```

- **Header**: algoritmo usado (HS256) e tipo (JWT)
- **Payload**: dados (user_id, exp = data de expiração, etc.) — **não criptografado, apenas codificado em Base64**
- **Signature**: hash do header + payload com a SECRET_KEY — garante que não foi adulterado

**Importante**: qualquer um pode decodificar o payload (é apenas Base64), mas não pode **alterar** sem invalidar a assinatura. Nunca coloque senhas ou dados sensíveis no payload.

### Por que dois tokens?

```
ACCESS TOKEN (curto, ~5 min)
- Enviado em TODA requisição autenticada
- Se interceptado por alguém malicioso, expira em minutos
- Não é armazenável com segurança no servidor (stateless)

REFRESH TOKEN (longo, ~1 dia)
- Enviado APENAS para renovar o access token
- Menos exposto a interceptação
- Pode ser blacklistado no logout
- Armazenado na tabela token_blacklist do banco
```

### Ciclo de vida dos tokens

```
Login
  ├─ access token criado (válido por 5 min)
  └─ refresh token criado (válido por 1 dia)
              │
              ▼
         5 minutos passam
              │
              ▼
        access expirou
              │
              ▼
    frontend usa refresh
    para obter novo access
              │
         ┌────┴────┐
         │         │
    sucesso      falhou
         │         │
    novo access  logout forçado
    token gerado
              │
              ▼
         1 dia passa
              │
              ▼
     refresh expirou
     → usuário precisa logar novamente
```

### Onde os tokens ficam?

- **Frontend**: `localStorage` do navegador.
  - Vantagem: persiste entre abas e recarregamentos.
  - Desvantagem: vulnerável a XSS (JavaScript malicioso pode ler).
  - Alternativa mais segura: cookies `httpOnly` (não acessíveis via JavaScript).

- **Backend**: apenas o refresh token é armazenado (na tabela de blacklist). O access token é stateless — o backend apenas verifica a assinatura, não precisa consultar banco.

---

## 8. Banco de dados

### Tabelas criadas pelo projeto

O Django cria automaticamente as tabelas via `migrations`:

**Tabelas do projeto:**
- `produtos_equipamento` — todos os equipamentos
- `produtos_loginlog` — logs de acesso

**Tabelas do Django (nativas):**
- `auth_user` — usuários (username, email, senha hasheada)
- `auth_permission` — permissões
- `auth_group` — grupos de permissão
- `django_session` — sessões
- `django_content_type` — tipos de conteúdo (para ForeignKeys genéricas)
- `django_migrations` — histórico de migrations aplicadas

**Tabelas do simplejwt:**
- `token_blacklist_outstandingtoken` — todos os refresh tokens emitidos
- `token_blacklist_blacklistedtoken` — tokens invalidados (logout)

### Sobre migrations

Toda vez que um modelo é alterado, deve-se criar e aplicar uma migration:
```bash
python manage.py makemigrations   # cria o arquivo de migration
python manage.py migrate          # aplica ao banco de dados
```

Os arquivos de migration ficam em `produtos/migrations/` e devem ser commitados — eles são o histórico de como o schema do banco evoluiu.

---

## 9. Conceitos importantes explicados

### O que é uma API REST?

REST (Representational State Transfer) é um estilo de arquitetura para APIs web. Principais características:

1. **Recursos identificados por URLs**: `/equipamentos/` é a coleção, `/equipamentos/42/` é o item 42.
2. **Operações via métodos HTTP**: GET (ler), POST (criar), PUT (substituir), PATCH (atualizar), DELETE (deletar).
3. **Stateless**: cada requisição é independente — o servidor não guarda estado da sessão. O cliente envia o token em toda requisição.
4. **Respostas em JSON**: formato padrão de troca de dados.

### O que é um ViewSet vs View?

- **View** — trata um único endpoint. Precisa definir cada método (`get`, `post`, etc.) manualmente.
- **ViewSet** — agrupa lógica relacionada para um recurso. O `ModelViewSet` gera automaticamente todas as operações CRUD de uma vez.

### O que é Tailwind CSS?

Tailwind é um framework CSS "utility-first". Em vez de escrever CSS separado:
```css
/* Estilo tradicional */
.botao {
  background-color: blue;
  padding: 8px 16px;
  border-radius: 8px;
}
```

Você aplica classes utilitárias diretamente no HTML/JSX:
```jsx
<button className="bg-blue-600 px-4 py-2 rounded-lg">
```

Vantagens: sem conflitos de nomes, sem CSS morto, fácil de customizar.

### O que é o Vite?

Vite é o servidor de desenvolvimento e bundler do projeto. Em desenvolvimento, usa ES modules nativos do navegador para servir arquivos sem compilar tudo de uma vez — extremamente rápido. Em produção, compila e otimiza todos os arquivos em um bundle único.

### O que são React Hooks?

Hooks são funções especiais do React que permitem usar estado e ciclo de vida em componentes funcionais (antes só era possível em classes).

| Hook | O que faz |
|------|-----------|
| `useState(val)` | Cria variável reativa + função para atualizá-la |
| `useEffect(fn, deps)` | Executa efeitos colaterais (requisições, timers, eventos) |
| `useRef(val)` | Armazena valor mutável sem causar re-render |
| `useCallback(fn, deps)` | Memoriza função para não recriar a cada render |
| `useNavigate()` | (React Router) retorna função para navegar programaticamente |
| `useParams()` | (React Router) retorna parâmetros da URL atual |

### O que é o `...spread` em JavaScript?

```js
// Copiar objeto e modificar um campo:
setForm({ ...form, username: 'novo_valor' });
// É equivalente a:
setForm({ nome: form.nome, categoria: form.categoria, ..., username: 'novo_valor' });
```

Sem o spread, `{ username: 'novo_valor' }` criaria um objeto com APENAS o campo username — perderia todos os outros campos.

### O que é `async/await`?

É uma forma mais legível de trabalhar com Promises (operações assíncronas):

```js
// Com Promises (encadeamento):
api.post('auth/login/', form)
  .then(res => saveAuthData(res.data.access, ...))
  .then(() => navigate('/equipamentos'))
  .catch(err => setErro('Erro'));

// Com async/await (parece código síncrono):
try {
  const res = await api.post('auth/login/', form);
  saveAuthData(res.data.access, ...);
  navigate('/equipamentos');
} catch (err) {
  setErro('Erro');
}
```

`await` pausa a execução até a Promise resolver. `async` é obrigatório em funções que usam `await`.

---

*Documentação gerada em 2026-04-08. Versão do projeto: onBoard v0.1*
