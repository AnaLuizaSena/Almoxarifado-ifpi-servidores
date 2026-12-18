
<div align="center">

# 📦 SISTEMA DE ALMOXARIFADO

### IFPI — CAMPUS PEDRO II

**Sistema Web de Controle e Gerenciamento de Estoque**

<br>

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.x-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

# 📋 SOBRE O PROJETO

Sistema web desenvolvido utilizando **Python, Django e SQLite**, destinado ao controle de estoque e ao gerenciamento de materiais do almoxarifado do IFPI — Campus Pedro II.

A plataforma permite realizar o controle de produtos, solicitações de materiais, aprovação de pedidos e registro de entregas, oferecendo uma organização mais eficiente dos processos do almoxarifado.

## 👥 INTEGRANTES

- **Ana Luiza Sena Meneses**
- **Auriléia de Oliveira Pereira**
- **João Renato Melo Brito**
- **Pamela Mickaelle de Sousa Costa**
- **Sarah Fernandes Queiróz**

---

# 🛠️ TECNOLOGIAS UTILIZADAS

| Tecnologia | Descrição |
|:---:|:---|
| **Python 3.10+** | Linguagem de programação |
| **Django 5.x** | Framework para desenvolvimento web |
| **SQLite** | Banco de dados padrão |
| **Django ORM** | Mapeamento objeto-relacional para manipulação do banco de dados |

---

# 🚀 INSTALAÇÃO E EXECUÇÃO

Siga os passos abaixo para configurar o ambiente e executar o sistema localmente.

## 1. Criar o ambiente virtual

```bash
python -m venv .venv
```

## 2. Ativar o ambiente virtual

**Windows (PowerShell/CMD):**

```powershell
.venv\Scripts\activate
```

**Linux/Mac:**

```bash
source .venv/bin/activate
```

## 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

## 4. Aplicar as migrações do banco de dados

```bash
python manage.py migrate
```

## 5. Carregar os dados fictícios (Seed)

```bash
python manage.py seed
```

## 6. Executar o servidor local

```bash
python manage.py runserver
```

Após iniciar o servidor, acesse:

**http://127.0.0.1:8000/**

---

# 🔐 CONTAS FICTÍCIAS PARA DEMONSTRAÇÃO

Ao executar o comando `python manage.py seed`, os seguintes usuários são criados automaticamente para testar os diferentes perfis de acesso do sistema.

| Perfil / Papel | Usuário (Login) | Senha |
|:---|:---:|:---:|
| Gerente / Administrador | `gerente` | `gerente123` |
| Servidor / Solicitante | `maria` | `senha123` |
| Servidor / Solicitante | `lucas` | `senha123` |

**Criação de um novo superusuário:**

Caso seja necessário criar um novo superusuário manualmente, execute:

```bash
python manage.py createsuperuser
```

---

# 🧪 COMO REPRODUZIR OS TESTES

Para executar a suíte de testes automatizados do Django e validar as regras de negócio do sistema, utilize o comando abaixo no terminal, com o ambiente virtual ativado:

```bash
python manage.py test
```

---

# 📝 ROTEIRO DE TESTES MANUAIS

## Fluxo de demonstração do sistema

### 1. ACESSO COMO SOLICITANTE

**Usuários:** `maria` ou `lucas`

- Realizar login no sistema.
- Visualizar o catálogo de itens disponíveis em estoque.
- Verificar a disponibilidade dos materiais.
- Realizar uma nova solicitação de material.

### 2. ACESSO COMO GERENTE

**Usuário:** `gerente`

- Realizar login no sistema.
- Acessar o painel de gerenciamento.
- Analisar os pedidos pendentes.
- Aprovar ou recusar as solicitações.
- Confirmar a baixa automática no saldo do estoque após a aprovação.

### 3. GESTÃO DE ESTOQUE

**Perfil:** Gerente

- Cadastrar novos itens.
- Registrar entradas de materiais.
- Consultar a listagem geral de produtos.
- Verificar a atualização dos saldos disponíveis no estoque.

---

# 📌 OBSERVAÇÕES IMPORTANTES PARA A ENTREGA

## 1. MIGRAÇÕES NO REPOSITÓRIO

É importante verificar se as migrações foram incluídas corretamente no GitHub, conforme solicitado pelo professor.

Confira se as pastas `migrations/`, localizadas dentro dos aplicativos do projeto, foram enviadas junto com seus respectivos arquivos, como:

```text
migrations/
    __init__.py
    0001_initial.py
```

**ATENÇÃO:** O arquivo `.gitignore` não deve bloquear as pastas `migrations/` nem os arquivos de migração necessários para a execução do projeto.

## 2. ATUALIZAÇÃO DO REPOSITÓRIO NO GITHUB

Após colar este conteúdo no arquivo `README.md` pelo VS Code e salvar utilizando `Ctrl + S`, execute os seguintes comandos no terminal:

**Adicionar o README:**

```powershell
git add README.md
```

**Criar o commit:**

```powershell
git commit -m "Atualizando README completo com testes e contas ficticias"
```

**Enviar as alterações para o GitHub:**

```powershell
git push
```

---

<div align="center">

# 💻 IFPI — CAMPUS PEDRO II

**Projeto acadêmico | Técnico em Informática**

Desenvolvido como parte das atividades práticas de desenvolvimento de sistemas web.

<br>

*Python • Django • SQLite*

</div>

````

