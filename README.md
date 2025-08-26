# Django – Aula 1: Fundamentos (settings, urls, models, admin)

Bem‑vindo(a)! Nesta primeira aula você vai **subir um projeto Django do zero**, entender **onde mexer** em `settings.py`, `urls.py`, **criar seu primeiro `Model`**, **rodar migrações** e **usar o Django Admin**.

> **Objetivo**: ao final, você terá um projeto funcional com um app chamado `core`, um modelo `Post`, registrado no admin, e conseguirá criar/editar dados pela interface administrativa.

---

## 📁 Estrutura sugerida do repositório

```
django-aula-1/
├─ .gitignore
├─ README.md  ← (este arquivo)
├─ requirements.txt
└─ src/
   └─ blog/
      ├─ blog/               ← pacote do projeto
      │  ├─ __init__.py
      │  ├─ asgi.py
      │  ├─ settings.py
      │  ├─ urls.py
      │  └─ wsgi.py
      └─ core/               ← app da aula
         ├─ __init__.py
         ├─ admin.py
         ├─ apps.py
         ├─ migrations/
         │  └─ __init__.py
         ├─ models.py
         ├─ tests.py
         └─ views.py
```

---

## ✅ Pré‑requisitos

- Python 3.10+ instalado (`python --version`).
- Git instalado.
- Editor de sua preferência (VS Code recomendado).

---

## 🚀 Passo a passo (modo “copiar e colar”)

> Vamos trabalhar dentro de uma pasta `django-aula-1` e usar ambiente virtual.

### 1) Criar pasta do projeto e o ambiente virtual

```bash
# 1. crie a pasta raiz e entre nela
mkdir django-aula-1 && cd django-aula-1

# 2. crie e ative o ambiente virtual
python -m venv .venv

# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# macOS/Linux (bash/zsh):
source .venv/bin/activate
```

> Sempre que for trabalhar no projeto, **ative o venv** antes.

### 2) Arquivo `requirements.txt` e instalação

Crie um arquivo `requirements.txt` com o conteúdo:

```
Django>=5.0,<6.0
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### 3) Criar o projeto Django dentro de `src/`

```bash
mkdir src && cd src
django-admin startproject blog
cd blog
```

> Agora você está em `django-aula-1/src/blog` e já deve ver a pasta `blog/` com `settings.py` e `urls.py`.

### 4) Criar o app `core`

```bash
python manage.py startapp core
```

Isso cria a pasta `core/` com `models.py`, `admin.py`, etc.

---

## ⚙️ `settings.py`: o que mudar nesta aula

Abra `src/blog/blog/settings.py` e ajuste os pontos abaixo.

### 4.1 Adicionar o app `core` em `INSTALLED_APPS`

Procure por `INSTALLED_APPS` e **adicione `'core'`**:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # apps do projeto
    'core',   # ← adicionamos nosso app aqui
]
```

### 4.2 Idioma e fuso horário

Ajuste para PT‑BR e São Paulo (opcional mas recomendado no Brasil):

```python
LANGUAGE_CODE = 'pt-br'
TIME_ZONE = 'America/Sao_Paulo'
USE_I18N = True
USE_TZ = True
```

> **Observação**: `USE_TZ=True` guarda datetimes em UTC no banco e converte para o fuso no Python.

### 4.3 Banco de dados (SQLite por padrão)

Para a aula 1, vamos usar o **SQLite** (já vem configurado). Confirme algo como:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

Pronto! `settings.py` para a aula 1 está configurado.

---

## 🌐 `urls.py`: rotas do projeto

Abra `src/blog/blog/urls.py`. Você verá algo semelhante a isto (mantemos a rota do admin e já preparamos espaço para rotas do app `core`):

```python
from django.contrib import admin
from django.urls import path, include  # include para apps

urlpatterns = [
    path('admin/', admin.site.urls),

    # rota raiz aponta para as URLs do app core (vamos criar já já)
    path('', include('core.urls')),
]
```

Agora crie o arquivo `src/blog/core/urls.py`:

```python
# src/blog/core/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

E crie a view `home` em `src/blog/core/views.py`:

```python
# src/blog/core/views.py
from django.http import HttpResponse

def home(request):
    return HttpResponse("<h1>Blog – Aula 1</h1><p>Olá, Django!</p>")
```

> Isso garante que a página inicial mostre algo simples, enquanto focamos em `models` e `admin`.

---

## 🧱 `models.py`: seu primeiro modelo

Abra `src/blog/core/models.py` e crie o modelo `Post`:

```python
# src/blog/core/models.py
from django.db import models

class Post(models.Model):
    title = models.CharField("Título", max_length=150)
    slug = models.SlugField("Slug", max_length=160, unique=True)
    content = models.TextField("Conteúdo", blank=True)
    is_published = models.BooleanField("Publicado?", default=False)
    created_at = models.DateTimeField("Criado em", auto_now_add=True)
    updated_at = models.DateTimeField("Atualizado em", auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        verbose_name = "Post"
        verbose_name_plural = "Posts"

    def __str__(self):
        return self.title
```

### ⚡ Rodar migrações

Sempre que mexer nos `models`, gere e aplique migrações:

```bash
# a partir de src/blog
python manage.py makemigrations
python manage.py migrate
```

Se tudo estiver ok, o banco (SQLite) terá a tabela de `core_post` criada.

---

## 🛠️ `admin.py`: registrando seu modelo no Django Admin

Abra `src/blog/core/admin.py` e registre o `Post` com uma configuração útil:

```python
# src/blog/core/admin.py
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ("id", "title", "is_published", "created_at")
    list_display_links = ("id", "title")
    list_filter = ("is_published", "created_at")
    search_fields = ("title", "slug", "content")
    prepopulated_fields = {"slug": ("title",)}  # slug automático a partir do título
    ordering = ("-created_at",)
```

Agora crie um superusuário para acessar o admin:

```bash
python manage.py createsuperuser
# responda às perguntas (email opcional)
```

Suba o servidor e acesse o admin:

```bash
python manage.py runserver
```

- Admin: http://127.0.0.1:8000/admin/
- Página inicial: http://127.0.0.1:8000/

Faça login no admin, entre em **Posts** e crie alguns itens para testar.

---

## 🧪 Teste rápido no shell

Use o shell para criar/ver dados rapidamente:

```bash
python manage.py shell
```

```python
from core.models import Post
p = Post.objects.create(title="Meu primeiro post", slug="meu-primeiro-post", is_published=True)
print(p.id, p.title, p.created_at)
Post.objects.filter(is_published=True).count()
exit()
```

---

## 🔎 O que você aprendeu na Aula 1

- **`settings.py`**: ativar seu app, definir idioma/fuso e checar o DB.
- **`urls.py`**: adicionar rotas do app com `include`.
- **`models.py`**: criar um modelo com campos comuns e `__str__`.
- **Migrações**: `makemigrations` e `migrate`.
- **`admin.py`**: registrar o modelo e customizar a listagem/pesquisa.
- **Superusuário**: `createsuperuser`.
- **Rodar o server**: `runserver`.

---

## 🧭 Próximos passos (Aula 2 – teaser)

- Views baseadas em classe (ListView/DetailView).
- Templates e herança de layout.
- Formulários e criação/edição via site público.
- Arquivos estáticos e páginas bonitas.

---

## 🧰 Dicas e solução de problemas

- **Ativar venv**: se `django-admin` ou `python manage.py` não funcionam, verifique se o ambiente virtual está ativo.
- **Porta ocupada**: rode `python manage.py runserver 0.0.0.0:8001` para usar outra porta.
- **Erro de migração**: se bagunçar muito, você pode apagar o banco `db.sqlite3` e a pasta de migrações do app (exceto `__init__.py`) e refazer `makemigrations`/`migrate` (em ambiente de estudo).

---

## 🧾 .gitignore recomendado

Crie um `.gitignore` na raiz do repo para evitar subir arquivos desnecessários:

```
# venv
.venv/
venv/

# Python cache
__pycache__/
*.py[cod]
*.egg-info/

# Django / SQLite
db.sqlite3

# VSCode
.vscode/

# Sistema
.DS_Store
Thumbs.db
```

---

## 🧪 Checklist final da aula

- [ ] Ambiente virtual criado e ativo
- [ ] Projeto `blog` criado e app `core` adicionado em `INSTALLED_APPS`
- [ ] `LANGUAGE_CODE` e `TIME_ZONE` ajustados
- [ ] `urls.py` inclui `core.urls`
- [ ] `Post` criado em `models.py`
- [ ] Migrações rodadas com sucesso
- [ ] `Post` registrado no `admin`
- [ ] `createsuperuser` feito e login no admin ok
- [ ] Servidor rodando e homepage respondendo

---

## 📚 Referências rápidas

- Documentação oficial: https://docs.djangoproject.com/pt-br/5.0/
- Tutorial oficial: https://docs.djangoproject.com/pt-br/5.0/intro/tutorial01/

Bom estudo! ✨
