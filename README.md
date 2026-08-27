# Sistema Web de Gestão de Tarefas

Projeto inicial para organização e acompanhamento de tarefas de uma equipe.
Nesta etapa, o repositório contém apenas a base reproduzível do projeto: script
executável, ambiente virtual isolado, registro de dependências e controle de versão.

## Pré-requisitos

- Python 3 instalado e disponível no terminal.
- Git instalado.

Para conferir a instalação:

```bash
python --version
git --version
```

Se `python` não for reconhecido, tente `python3` (Linux e macOS) ou `py` (Windows).

## Execução

### 1. Criar o ambiente virtual

Na raiz do projeto:

```bash
python -m venv .venv
```

### 2. Ativar o ambiente virtual

Linux ou macOS:

```bash
source .venv/bin/activate
```

Windows (PowerShell ou Prompt de Comando):

```bash
.venv\Scripts\activate
```

O ambiente está ativo quando o prefixo `(.venv)` aparece no início da linha do terminal.

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Executar o projeto

```bash
python main.py
```

Saída esperada:

```
Sistema Web de Gestão de Tarefas
```

### 5. Desativar o ambiente virtual

Quando terminar de trabalhar no projeto:

```bash
deactivate
```

## Estrutura do projeto

```
sistema-tarefas/
├── .gitignore
├── README.md
├── main.py
├── requirements.txt
└── .venv/            # ambiente local; não versionado
```

- **`main.py`** — ponto de entrada da aplicação; por enquanto apenas exibe o nome do projeto no terminal.
- **`requirements.txt`** — lista as dependências e suas versões exatas, permitindo que outra pessoa recrie o mesmo ambiente.
- **`.gitignore`** — informa ao Git quais arquivos não devem ser versionados, como a pasta `.venv/`, que é específica de cada máquina.
