# 🍽️ Projeto Full-Stack Delivery App

> Aplicação web completa de delivery desenvolvida como projeto prático para a disciplina de **Laboratório de Desenvolvimento de Software**.

---

## 📌 Sobre o Projeto

O **Projeto Full-Stack Delivery App** é uma plataforma voltada para o gerenciamento e exibição de cardápios de restaurantes/delivery, permitindo a categorização de pratos, visualização detalhada de itens com fotos e ingredientes, além de autenticação e controle de usuários.

O projeto foi construído utilizando **Python** com o framework **Django**, aproveitando seu ORM, painel administrativo integrado e arquitetura MVC/MVT robusta.

---

## ✨ Funcionalidades

- 📋 **Gestão de Cardápio (Menu)**:
  - Organização dos pratos por categorias (ex.: Almoço, Pizzas, Massas).
  - Cadastro detalhado de pratos contendo título, descrição, preço, ingredientes, status de disponibilidade e foto de capa.
- 👤 **Módulo de Usuários**:
  - Cadastro, login e autenticação de usuários da plataforma.
- 🛡️ **Painel Administrativo (Django Admin)**:
  - Controle e curadoria completa do catálogo de itens, categorias e permissões do sistema.
- 🖼️ **Gerenciamento de Imagens**:
  - Upload e exibição de fotos para os produtos cadastrados.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** [Python 3](https://www.python.org/)
- **Framework Web:** [Django](https://www.djangoproject.com/)
- **Banco de Dados:** SQLite (nativo e configurado para desenvolvimento local)
- **Manipulação de Imagens:** Pillow
- **Front-end:** HTML5, CSS3 e Django Templates
- **Versionamento:** Git & GitHub

---

## 📁 Estrutura do Projeto

```text
Projeto-FullStack-App-Delivery-Oficial/
│
├── delivery/               # Configurações globais do Django (settings, urls, wsgi)
├── menu/                   # App responsável pelos pratos, categorias e exibição do cardápio
│   ├── migrations/
│   ├── models.py           # Modelos de Categoria e ItemMenu
│   ├── views.py
│   └── ...
├── usuarios/               # App responsável pela autenticação e controle de usuários
│   ├── migrations/
│   ├── models.py           # Modelos de Usuario
│   ├── views.py
│   └── ...
├── media/ / post_img/      # Uploads de imagens dos produtos
├── db.sqlite3              # Banco de dados local SQLite
├── manage.py               # Utilitário CLI do Django
└── README.md               # Documentação do projeto

Como Executar o Projeto Localmente
Pré-requisitos
Python 3.10+ instalado no seu sistema.

Git instalado.

Passo a passo
Clone o repositório:

Bash


git clone [https://github.com/SEU-USUARIO/Projeto-FullStack-App-Delivery-Oficial.git](https://github.com/SEU-USUARIO/Projeto-FullStack-App-Delivery-Oficial.git)
cd Projeto-FullStack-App-Delivery-Oficial
Crie e ative um ambiente virtual:

Bash


# Linux/macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
Instale as dependências:

Bash


pip install django pillow
# Caso possua um requirements.txt:
# pip install -r requirements.txt
Aplique as migrações do banco de dados:

Bash


python manage.py migrate
Crie um superusuário para acessar o painel administrativo:

Bash


python manage.py createsuperuser
Inicie o servidor de desenvolvimento:

Bash


python manage.py runserver
Acesse no navegador:

Interface Principal: http://127.0.0.1:8000/

Painel de Administração: http://127.0.0.1:8000/admin/
