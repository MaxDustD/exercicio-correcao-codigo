# Cadastro de Pessoas

Projeto evolutivo de cadastro de pessoas em Python, desenvolvido por **Nilseo Cassol** (turma CC4, usuário GitHub `MaxDustD`) para a disciplina **Gestão da Qualidade de Software** (UTFPR, Campus Medianeira, 2026/2).

O programa oferece um menu de terminal para **cadastrar, consultar, alterar e listar** pessoas (nome, idade e e-mail), além de **analisar** a faixa etária, o e-mail e a condição de contato de uma pessoa cadastrada. Os dados podem ficar em memória ou em um banco **MySQL** executado com Docker Compose.

## Objetivo e organização dos arquivos

O projeto serve de base para praticar modularização, orientação a objetos, qualidade de código, testes automatizados, persistência e versionamento com Git. A separação de responsabilidades é a seguinte:

```text
.
├── src/
│   ├── main.py                          # menu e interação com a pessoa usuária
│   ├── pessoa.py                        # modelo de pessoa (nome, idade e e-mail)
│   ├── cadastro.py                      # regras de negócio (CadastroPessoas)
│   ├── repositorio_pessoas.py           # contrato do repositório
│   ├── repositorio_pessoas_memoria.py   # implementação em memória
│   └── repositorio_pessoas_mysql.py     # implementação em MySQL
├── tests/
│   ├── test_cadastro.py                 # testes das regras de negócio
│   └── test_repositorio_mysql.py        # testes de integração com MySQL
├── infra/
│   └── compose.yaml                     # serviços MySQL (principal e réplica)
├── docs/
│   ├── CONTRIBUTING.md                  # como contribuir
│   └── checklist-inspecao.md            # checklist de inspeção
├── .pylintrc                            # configuração do Pylint
├── .pre-commit-config.yaml              # hooks executados antes de cada commit
├── .gitignore                           # arquivos e diretórios ignorados pelo Git
├── pytest.ini                           # configuração do PyTest
├── requirements.txt                     # dependências Python
├── selenium_login_invalido.py           # exemplo Selenium com login inválido
├── selenium_login_valido.py             # exemplo Selenium com login válido
└── README.md
```

O `CadastroPessoas` depende apenas do contrato `RepositorioPessoas`. Por isso, a troca entre memória e MySQL não exige alterar as regras de negócio.

## Tecnologias, ferramentas e requisitos

| Item | Finalidade |
| --- | --- |
| Python 3.14 ou superior | Linguagem do projeto |
| Git e GitHub | Controle de versão, branches e Pull Requests |
| Pylint | Análise estática e padronização do código |
| Radon | Métricas de complexidade ciclomática |
| PyTest | Testes automatizados |
| pre-commit | Executa Pylint e PyTest antes de cada commit |
| Docker e Docker Compose (v2) | Execução do MySQL em contêineres |
| MySQL 8.4 e `mysql-connector-python` | Persistência dos dados |

## Instalar e preparar o ambiente

Na raiz do projeto, crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

No macOS/Linux:

```bash
source .venv/bin/activate
```

Instale as dependências e o hook do Git:

```bash
python -m pip install -r requirements.txt
pre-commit install
```

## Executar o Cadastro de Pessoas

Com o ambiente virtual ativo, na raiz do projeto:

```bash
python src/main.py
```

O menu apresenta as opções cadastrar, consultar, alterar, listar, analisar cadastro e sair.

### Escolher a persistência

A escolha do repositório é feita em `src/main.py`, na constante `USAR_MYSQL`:

- `USAR_MYSQL = True`: usa o MySQL. Exige os serviços Docker em execução e a tabela `pessoa` criada (veja a próxima seção).
- `USAR_MYSQL = False`: usa o repositório em memória. Os dados são perdidos ao encerrar o programa.

## Docker e MySQL

O arquivo `infra/compose.yaml` define dois serviços MySQL: `principal` (porta `3307` na máquina local) e `replica` (porta `3308`), com volumes separados para preservar os dados. O valor de `MYSQL_ROOT_PASSWORD` no arquivo é didático e destinado ao ambiente de estudo; altere-o antes de usar em outro contexto. Não registre senhas reais no repositório.

### 1. Iniciar e verificar os serviços

```bash
docker compose -f infra/compose.yaml config
docker compose -f infra/compose.yaml up -d
docker compose -f infra/compose.yaml ps
```

Aguarde `principal` e `replica` aparecerem como `healthy`. Se a porta já estiver em uso, altere somente o lado esquerdo do mapeamento (`3307` ou `3308`) no `compose.yaml`.

### 2. Criar o banco e a tabela `pessoa`

Entre no console SQL do serviço principal (informe a senha definida no `compose.yaml`):

```bash
docker compose -f infra/compose.yaml exec principal mysql -uroot -p
```

Execute uma única vez:

```sql
CREATE DATABASE IF NOT EXISTS cadastro CHARACTER SET utf8mb4;
USE cadastro;
CREATE TABLE IF NOT EXISTS pessoa (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  idade INT NOT NULL,
  email VARCHAR(200) NOT NULL UNIQUE
);
```

### 3. Conexão do Python com o MySQL

O `RepositorioPessoasMySQL` monta a conexão a partir de variáveis de ambiente, lidas pelo método `aPartirDoAmbiente` em `src/repositorio_pessoas_mysql.py`:

```bash
$env:DB_HOST = "localhost"
$env:DB_PORT = "3307"
$env:DB_USER = "root"
$env:DB_PASSWORD = "root_lab_2026"
$env:DB_NAME = "cadastro"
```

. Defina-as antes de executar o programa, no mesmo terminal. No PowerShell, por exemplo, `$env:NOME_DA_VARIAVEL = "valor"`. Não grave senhas em arquivos versionados; arquivos `.env` devem ficar no `.gitignore`.

### 4. Replicação (opcional)

A réplica não é configurada automaticamente pelo `up -d`. Para ativá-la, crie o usuário de replicação no `principal` e, no console da `replica`, execute:

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='principal', SOURCE_PORT=3306,
  SOURCE_USER='repl', SOURCE_PASSWORD='root_lab_2026',
  SOURCE_AUTO_POSITION=1, GET_SOURCE_PUBLIC_KEY=1;
START REPLICA;
SHOW REPLICA STATUS\G
```

Os dois processos (`Replica_IO_Running` e `Replica_SQL_Running`) devem aparecer como `Yes`, sem erros. A replicação não substitui backup.

### 5. Encerrar

```bash
docker compose -f infra/compose.yaml stop     # para os contêineres e preserva os dados
docker compose -f infra/compose.yaml down     # remove os contêineres e preserva os volumes
```

Não use `down --volumes`, pois isso apaga os dados.

## Executar os testes automatizados

Na raiz do projeto, com o ambiente virtual ativo:

```bash
python -m pytest -q
```

O `pytest.ini` define `pythonpath = src` e `testpaths = tests`. O teste de integração do repositório MySQL exige os serviços Docker em execução e a tabela `pessoa` criada.

## Práticas de qualidade incorporadas

- **Modularização e orientação a objetos:** classes `Pessoa` e `CadastroPessoas`, interface separada em `main.py` e armazenamento isolado por contrato (`RepositorioPessoas`).
- **Complexidade:** a função de análise foi refatorada e medida com Radon (de complexidade 18, classe C, para 4, classe A; média do módulo de 4,125 para 3,25).
- **Análise estática:** Pylint configurado em `.pylintrc`, com nota 10,00/10 na última medição registrada. O arquivo inclui `init-hook='import sys; sys.path.append("src")'`, necessário para o Pylint encontrar os módulos de `src/`.
- **Testes automatizados:** PyTest, em `tests/`.
- **Prevenção de defeitos:** o hook do pre-commit executa Pylint e PyTest antes de cada commit; commits reprovados devem ser corrigidos e refeitos.
- **Controle de versão e colaboração:** Git e GitHub, commits no padrão convencional (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`), branches e Pull Requests com revisão. Os detalhes estão em [CONTRIBUTING.md](CONTRIBUTING.md).
- **Infraestrutura:** MySQL em contêineres com Docker Compose.
