🍝 Amore Italiano – Full Stack App Delivery

📌 Sobre o projeto

O Amore Italiano é um projeto acadêmico de desenvolvimento Full Stack voltado à criação de uma aplicação web de delivery para um restaurante especializado em culinária italiana.

O projeto foi desenvolvido para a disciplina de Laboratório de Desenvolvimento de Software do curso de Engenharia da Computação, com o objetivo de aplicar conhecimentos de desenvolvimento web, programação, banco de dados, modelagem de sistemas e integração entre frontend e backend.

A aplicação contempla funcionalidades relacionadas ao cadastro e à autenticação de usuários, à visualização de cardápios, ao gerenciamento de produtos e à composição de pedidos.

🎯 Objetivos do projeto

- Desenvolver uma aplicação web Full Stack.
- Integrar frontend, backend e banco de dados.
- Aplicar conceitos de engenharia de software.
- Desenvolver interfaces para um sistema de delivery.
- Implementar funcionalidades de cadastro e autenticação.
- Trabalhar com persistência e gerenciamento de dados.
- Aplicar conceitos de organização e reutilização de código.
- Utilizar Git e GitHub para versionamento de software.

🚀 Tecnologias utilizadas

Tecnologia| Finalidade
Python| Desenvolvimento do backend
Django| Framework de desenvolvimento web
HTML5| Estruturação das páginas
CSS3| Estilização das interfaces
JavaScript| Interatividade das páginas
SQLite| Banco de dados relacional
Django ORM| Manipulação e persistência de dados
Pillow| Processamento de imagens
Git| Controle de versionamento
GitHub| Armazenamento do código-fonte

⚙️ Funcionalidades

Gerenciamento de usuários

- Cadastro de usuários.
- Login e logout.
- Validação de campos obrigatórios.
- Confirmação de e-mail e senha.
- Verificação de e-mails já cadastrados.
- Validação de requisitos de senha.
- Gerenciamento de sessões.

Cardápio digital

- Visualização dos produtos cadastrados.
- Organização dos produtos por categorias.
- Exibição de preços.
- Exibição de imagens.
- Descrição dos produtos.
- Informações sobre ingredientes.
- Controle de disponibilidade dos itens.

Carrinho de compras

- Adição de produtos ao carrinho por meio de sessões.
- Seleção da quantidade de produtos.
- Inclusão de observações.
- Cálculo do preço de acordo com a quantidade selecionada.

O fluxo completo do carrinho e da finalização de pedidos ainda necessita de integração e aprimoramento.

Interfaces de delivery

O projeto também apresenta interfaces frontend para:

- Cadastro de endereço.
- Confirmação de endereço.
- Recuperação de senha.
- Preenchimento de dados pessoais.
- Cancelamento de pedidos.
- Seleção do motivo de cancelamento.

Essas interfaces fazem parte do protótipo da aplicação e não representam necessariamente funcionalidades totalmente integradas ao backend.

Painel administrativo

- Cadastro e gerenciamento de produtos.
- Gerenciamento de categorias.
- Controle de preços.
- Controle de disponibilidade de produtos.
- Consulta de usuários cadastrados.
- Administração dos registros do banco de dados.

📂 Estrutura do projeto

Projeto-FullStack-App-Delivery-Oficial/
│
├── delivery/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── front_end_amore_italiano/
│   ├── delivery/
│   └── usuario/
│
├── media/
│
├── menu/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── templates/
│
├── usuarios/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── .gitignore
├── .gitattributes
├── manage.py
├── requirements.txt
├── LICENSE
└── README.md

🏗️ Arquitetura do sistema

O projeto utiliza o padrão de arquitetura MVT (Model-View-Template), adotado pelo framework Django.

- Model: responsável pela estruturação e persistência dos dados.
- View: responsável pelo processamento das requisições e pela lógica da aplicação.
- Template: responsável pela apresentação das informações ao usuário.

Essa arquitetura permite separar as responsabilidades do sistema, facilitando sua organização, manutenção e evolução.

🗄️ Banco de dados

O sistema utiliza SQLite como banco de dados relacional, integrado ao Django por meio do ORM.

As principais entidades modeladas são:

Usuário

- Identificador.
- Nome.
- E-mail.
- Hash da senha.

Categoria

- Identificador.
- Nome da categoria.

Item do cardápio

- Identificador.
- Nome do produto.
- Descrição.
- Preço.
- Categoria.
- Ingredientes.
- Imagem.
- Disponibilidade.
- Data de cadastro.
- Data da última atualização.

💻 Como executar o projeto

Pré-requisitos

- Python 3.10 ou superior.
- Git.
- Pip.
- Sistema operacional compatível com as dependências.

1. Clone o repositório

git clone git@github.com:Bruno-mu21/Projeto-FullStack-App-Delivery-Oficial.git

2. Acesse a pasta do projeto

cd Projeto-FullStack-App-Delivery-Oficial

3. Crie um ambiente virtual

python -m venv venv

4. Ative o ambiente virtual

No Windows, utilizando Git Bash:

source venv/Scripts/activate

No Linux:

source venv/bin/activate

5. Instale as dependências

pip install -r requirements.txt

6. Configure a chave secreta

Configure uma chave secreta exclusiva para o ambiente de desenvolvimento por meio da variável "DJANGO_SECRET_KEY", caso esteja utilizando a configuração externalizada do projeto.

7. Execute as migrações

python manage.py migrate

8. Crie um usuário administrador

python manage.py createsuperuser

9. Inicie o servidor

python manage.py runserver

🌐 Páginas da aplicação

Página| Endereço
Página inicial do cardápio| http://127.0.0.1:8000/menu/home/
Login| http://127.0.0.1:8000/auth/login/
Cadastro| http://127.0.0.1:8000/auth/cadastro/
Painel administrativo| http://127.0.0.1:8000/admin/

Os produtos e categorias podem ser cadastrados pelo painel administrativo.

🔐 Segurança da aplicação

O projeto apresenta mecanismos iniciais de validação de dados, controle de sessões e armazenamento de senhas utilizando hash SHA-256.

Por se tratar de um projeto acadêmico, existem oportunidades de aprimoramento relacionadas à segurança, incluindo:

- Adoção do sistema de autenticação nativo do Django.
- Utilização de algoritmos apropriados para armazenamento de senhas.
- Gerenciamento de credenciais por variáveis de ambiente.
- Atualização das dependências.
- Implementação de testes de segurança.
- Proteção de dados pessoais.
- Configuração adequada para ambientes de produção.

📚 Conhecimentos aplicados

Durante o desenvolvimento do projeto, foram trabalhados conceitos relacionados a:

- Engenharia de Software.
- Desenvolvimento Full Stack.
- Programação Orientada a Objetos.
- Desenvolvimento Web.
- Modelagem de Banco de Dados.
- Banco de Dados Relacional.
- Arquitetura MVT.
- Integração entre frontend e backend.
- Autenticação de usuários.
- Gerenciamento de sessões.
- Controle de versionamento.
- Organização de projetos de software.

🔮 Melhorias futuras

- [ ] Concluir o fluxo de compras e pedidos.
- [ ] Implementar recuperação de senha integrada ao backend.
- [ ] Implementar histórico de pedidos.
- [ ] Desenvolver acompanhamento de entregas.
- [ ] Integrar meios de pagamento.
- [ ] Aprimorar a segurança da autenticação.
- [ ] Implementar testes automatizados.
- [ ] Melhorar a responsividade das interfaces.
- [ ] Implementar notificações.
- [ ] Disponibilizar a aplicação em um ambiente de nuvem.
- [ ] Criar documentação técnica complementar.

📊 Status do projeto

Projeto acadêmico desenvolvido para fins educacionais, demonstração de conhecimentos técnicos e composição de portfólio profissional.

A aplicação possui funcionalidades implementadas e interfaces em estágio de prototipagem, podendo receber melhorias e novas funcionalidades futuramente.

🎓 Contexto acadêmico

Curso: Engenharia da Computação

Instituição: Universidade Veiga de Almeida (UVA)

Disciplina: Laboratório de Desenvolvimento de Software

👨‍💻 Portfólio

Bruno Musser

Estudante de Engenharia da Computação com interesse em tecnologia, desenvolvimento de sistemas, banco de dados e inteligência artificial.

GitHub: https://github.com/Bruno-mu21

📄 Licença

Este projeto está sob a licença MIT, conforme o arquivo LICENSE disponibilizado no repositório.

---

Projeto desenvolvido para fins acadêmicos, aprendizado e demonstração de conhecimentos em desenvolvimento de software.