# Sistema de Almoxarifado — IFPI Campus Pedro II

Sistema web desenvolvido em **Python + Django + SQLite** para controle de estoque, solicitação de materiais, aprovação de pedidos e registro de entregas do almoxarifado.

## Integrantes
- Ana Luiza Sena Meneses
- Auriléia de Oliveira Pereira
- João Renato Melo Brito
- Pamela Mickaelle de Sousa Costa
- Sarah Fernandes Queiróz

## Tecnologias Utilizadas
- Python 3.10+
- Django 5.x
- SQLite (Banco de dados padrão)
- Django ORM


##1 Como criar e ativar o ambiente virtual:
python -m venv .venv

# No Windows (PowerShell/CMD):
.venv\Scripts\activate

# No Linux/Mac:
source .venv/bin/activate

##2 Instalar as dependências:
pip install -r requirements.txt


---

##3 Como Instalar e Executar o Sistema:
pip install -r requirements.txt

##4 Aplicar as migrações do banco de dados:
python manage.py migrate

##5  Carregar os dados fictícios (Seed):
python manage.py seed

##6 Executar o servidor local:
python manage.py runserver

---

##Contas Fictícias para Demonstração

Ao executar o comando python manage.py seed, os seguintes usuários são criados automaticamente para testar os diferentes perfis de acesso do sistema:

Perfil / Papel	Usuário (Login)	Senha
Gerente / Administrador
	gerente	gerente123
Servidor / Solicitante
	maria	senha123
Servidor / Solicitante
	lucas	senha123

(Caso precise criar um novo superusuário manualmente, execute python manage.py createsuperuser).

##Como Reproduzir os Testes
Para executar a suíte de testes automatizados do Django e validar as regras de negócio do sistema, rode no terminal (com o ambiente virtual ativado):
python manage.py test


##Roteiro de Testes Manuais (Fluxo de Demonstração)

1. Acesso como Solicitante (maria ou lucas): Faça login, visualize o catálogo de itens disponíveis em estoque e realize uma nova solicitação de material.
2. Acesso como Gerente (gerente): Faça login, acesse o painel de gerenciamento, analise os pedidos pendentes, aprove ou recuse a solicitação e confirme a baixa automática no saldo do estoque.
3. Gestão de Estoque: Com o perfil gerente, cadastre novos itens ou registre entradas de materiais e verifique a atualização na listagem geral.

---

### O que você precisa conferir antes de enviar para o GitHub:
1. **Migrações no repositório:** Lembre-se de que o professor pediu para entregar **"as migrações"** (`migrations/`). Confira no seu GitHub se as pastas `migrations` dentro dos seus apps subiram junto com os arquivos `0001_initial.py` (o seu `.gitignore` não deve bloquear pastas `migrations`).
2. **Como atualizar no GitHub:** Depois de colar esse texto no `README.md` pelo VS Code e salvar (`Ctrl + S`), rode no terminal:
   ```powershell
   git add README.md
   git commit -m "Atualizando README completo com testes e contas ficticias"
   git push


