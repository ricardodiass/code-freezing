# Code Freezing Checker

Script em Python para impedir a execução de etapas de CI/CD durante períodos de **congelamento de código** (*code freeze*), com uma lista de usuários autorizados a ignorar o bloqueio.

A ferramenta foi pensada para ser executada em um job do GitLab CI. Ela lê as datas e a lista de exceções de `config.yml`, verifica o usuário informado pela variável `GITLAB_USER_LOGIN` e encerra com um código de saída que pode controlar a continuidade do pipeline.

> **Estado do projeto:** ferramenta experimental. O repositório contém o script de validação e uma configuração Docker Compose para laboratório GitLab, mas ainda não inclui um arquivo `.gitlab-ci.yml`, testes automatizados ou registro automático do GitLab Runner.

## Como funciona

1. O script carrega o arquivo `config.yml`.
2. Verifica se `GITLAB_USER_LOGIN` está na lista `bypass_group`.
3. Se o usuário estiver autorizado, encerra com código `0`, sem aplicar o bloqueio de datas.
4. Caso contrário, percorre os períodos definidos em `freezing_dates`.
5. Se a data atual do sistema estiver dentro de algum período (incluindo as datas inicial e final), registra um aviso e encerra com código `1`.
6. Se nenhum período estiver ativo, encerra normalmente com código `0`.

```mermaid
flowchart TD
    START["Início do script"] --> LOAD["Carregar config.yml"]
    LOAD --> USER{"Usuário está em bypass_group?"}
    USER -->|Sim| ALLOW["Encerrar com código 0"]
    USER -->|Não| DATES["Verificar períodos de congelamento"]
    DATES --> FROZEN{"Hoje está dentro de algum período?"}
    FROZEN -->|Sim| BLOCK["Registrar aviso e encerrar com código 1"]
    FROZEN -->|Não| ALLOW2["Encerrar com código 0"]
```

## Tecnologias

| Tecnologia | Utilização |
|---|---|
| Python | Lógica de validação dos períodos |
| PyYAML | Leitura do arquivo de configuração YAML |
| GitLab CI/CD | Variável de identificação do usuário e possível execução no pipeline |
| Docker Compose | Ambiente local de laboratório GitLab |
| GitLab Runner | Executor de jobs no ambiente de laboratório |
| Docker-in-Docker | Serviço Docker utilizado pelo Runner no laboratório |

## Estrutura do repositório

```text
.
├── code-freezing.py
├── config.yml
├── requirements.txt
└── docker-compose.yml
```

- `code-freezing.py`: valida exceções e períodos de congelamento.
- `config.yml`: lista de usuários autorizados e intervalos de congelamento.
- `requirements.txt`: dependência PyYAML.
- `docker-compose.yml`: ambiente de laboratório com GitLab CE, Docker-in-Docker e GitLab Runner.

## Requisitos

Para executar somente o script:

- Python 3.10 ou superior.
- pip.

Para utilizar o ambiente de laboratório:

- Docker.
- Docker Compose v2.
- Recursos de CPU, memória e armazenamento suficientes para executar o GitLab CE e seus serviços auxiliares.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/ricardodiass/code-freezing.git
cd code-freezing
```

Crie e ative um ambiente virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Configuração dos períodos

Edite o arquivo `config.yml`:

```yaml
bypass_group:
  - ricardodias
  - root

freezing_dates:
  Fim de ano:
    from: 2026-12-24
    to: 2027-01-02
  Carnaval:
    from: 2026-03-01
    to: 2026-03-05
```

### Campos

| Campo | Descrição |
|---|---|
| `bypass_group` | Lista de logins que ignoram os períodos de congelamento |
| `freezing_dates` | Mapeamento dos nomes dos períodos para suas datas |
| `from` | Primeiro dia do bloqueio, inclusive |
| `to` | Último dia do bloqueio, inclusive |

As datas devem estar no formato `YYYY-MM-DD`. O PyYAML interpreta esses valores como datas, que são comparadas com a data local do sistema onde o script está sendo executado.

Atualize os períodos de exemplo antes de utilizar a ferramenta em um pipeline real. Os intervalos existentes no repositório são dados de demonstração e podem estar desatualizados para o calendário da sua organização.

## Executar localmente

O script lê `config.yml` a partir do diretório de trabalho atual.

Execute a validação:

```bash
python code-freezing.py
```

Para simular a execução com um login específico:

```bash
GITLAB_USER_LOGIN=usuario-exemplo python code-freezing.py
```

Para testar o bypass configurado:

```bash
GITLAB_USER_LOGIN=ricardodias python code-freezing.py
```

### Códigos de saída

| Código | Significado |
|---:|---|
| `0` | Execução permitida: usuário está na lista de bypass ou não há período ativo |
| `1` | Execução bloqueada: a data atual está dentro de um período de congelamento, ou a configuração não contém os campos obrigatórios |

O login é comparado exatamente com os valores de `bypass_group`, incluindo maiúsculas e minúsculas. Se `GITLAB_USER_LOGIN` não estiver definido, o usuário não será considerado parte da lista de exceções.

## Integração com GitLab CI/CD

O GitLab disponibiliza a variável predefinida `GITLAB_USER_LOGIN` nos jobs de CI/CD. O script pode ser incluído em um job para interromper o pipeline durante um período de congelamento.

Exemplo de configuração para adicionar ao arquivo `.gitlab-ci.yml` do projeto que utilizará a validação:

```yaml
stages:
  - policy

code_freezing_check:
  stage: policy
  image: python:3.10
  before_script:
    - pip install --no-cache-dir -r requirements.txt
  script:
    - python code-freezing.py
```

Nesse exemplo, mantenha `code-freezing.py`, `config.yml` e `requirements.txt` disponíveis no repositório do pipeline. Caso a ferramenta fique em um repositório separado, será necessário disponibilizar esses arquivos ao job, por exemplo, por meio de um pacote, artefato ou etapa de checkout.

O exemplo acima é uma sugestão de integração: o repositório atual ainda não contém um `.gitlab-ci.yml` configurado.

## Ambiente de laboratório GitLab com Docker Compose

O arquivo `docker-compose.yml` sobe três serviços:

| Serviço | Imagem | Finalidade |
|---|---|---|
| `gitlab` | `gitlab/gitlab-ce:17.5.3-ce.0` | Instância GitLab Community Edition |
| `dind` | `docker:dind` | Serviço Docker-in-Docker para jobs |
| `runner` | `gitlab/gitlab-runner:alpine` | Executor de pipelines |

Inicie o ambiente:

```bash
docker compose up -d
```

Confira os contêineres:

```bash
docker compose ps
```

A inicialização inicial do GitLab pode levar alguns minutos. Consulte os logs:

```bash
docker compose logs -f gitlab
```

### Endereços e portas

| Serviço | Endereço ou porta publicada |
|---|---|
| Interface web do GitLab | http://localhost |
| SSH do GitLab | Porta `2222` no host |
| Docker-in-Docker | Porta `2376` no host |

O Runner inicia como contêiner, mas o arquivo Compose não realiza seu registro automaticamente. Para executar pipelines, é necessário registrar o Runner na instância GitLab e associá-lo ao projeto ou grupo, utilizando um token de registro fornecido pelo GitLab.

Para interromper os serviços:

```bash
docker compose down
```

Os dados do GitLab, Runner e Docker-in-Docker são armazenados nos volumes nomeados declarados no Compose. O comando acima preserva esses volumes. Para removê-los permanentemente, seria necessário utilizar `docker compose down -v`; essa ação apaga os dados persistidos do laboratório.

### Cuidados de segurança

Este Compose é voltado a um laboratório local, não a uma instalação pública pronta para produção:

- O serviço Docker-in-Docker utiliza modo privilegiado.
- As portas são publicadas no host e precisam ser protegidas pelo firewall.
- Configure credenciais e controles de acesso adequados no GitLab.
- Não exponha o daemon Docker nem o GitLab sem revisar autenticação, rede, TLS e regras de firewall.
- Não armazene tokens de registro ou credenciais nos arquivos versionados.

## Limitações atuais

- O caminho do arquivo `config.yml` está fixo no script e é relativo ao diretório de trabalho atual.
- A comparação de logins é exata e sensível a maiúsculas/minúsculas.
- A validação utiliza a data local do sistema que executa o script; não há configuração explícita de fuso horário.
- Não há validação detalhada da ordem ou do formato dos intervalos de datas.
- O projeto ainda não possui testes automatizados.
- O repositório não inclui um pipeline GitLab pronto nem configura automaticamente o Runner.

## Melhorias futuras

- Adicionar argumentos CLI para informar o caminho do arquivo de configuração.
- Validar datas, períodos invertidos e campos obrigatórios com mensagens mais claras.
- Permitir configurar fuso horário para a avaliação dos períodos.
- Criar testes automatizados para bypass, datas inicial/final e períodos sobrepostos.
- Adicionar um pipeline de CI para lint e testes.
- Documentar e automatizar o registro do Runner em um ambiente de laboratório isolado.

## Autor

**Ricardo Germano Dias**

- GitHub: [@ricardodiass](https://github.com/ricardodiass)
