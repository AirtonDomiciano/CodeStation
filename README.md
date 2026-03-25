# 🚀 CodeStation

> Switch your development context. Instantly.

CodeStation é uma extensão para VS Code que permite alternar rapidamente entre diferentes ambientes de desenvolvimento (stacks), organizados por **contexto** (empresa, projeto ou uso pessoal).

---

# 🧠 Visão

Desenvolvedores trabalham com múltiplas stacks diariamente:

- Angular + NestJS
- Go + Docker
- React + Next
- Python / AI
- Backend / SQL

Cada stack exige um conjunto diferente de extensões.

O CodeStation resolve isso com:

> 🔥 Troca de ambiente com 1 clique + organização por contexto

---

# 🏗 Estrutura
CodeStation
├── xpert
│ ├── Angular + Nest
│ └── SQL Server
├── aluai
│ ├── Finance
│ └── AI / Agents
└── pessoal
├── Go + Docker
└── Estudos


- **Contexto** → Empresa / Projeto / Vida
- **Station (Perfil)** → Stack de desenvolvimento

---

# ⚙️ Funcionalidades

## ✅ Core (MVP)

- Seleção de station via Command Palette
- Habilitar/desabilitar extensões automaticamente
- Suporte a:
  - extensões globais (sempre ativas)
  - extensões controladas (gerenciadas)
- Organização por contexto
- Status Bar com station atual

---

## 🧠 Sugestões Inteligentes (V1)

- Detecta stack do projeto:
  - package.json
  - angular.json
  - nest-cli.json
  - go.mod
  - Dockerfile
- Sugere extensões recomendadas
- Permite criar station a partir das sugestões

---

## 🤖 Assistente (V2)

- Perguntas em linguagem natural:
  - "Melhores extensões para Angular + NestJS"
  - "Quais plugins usar para Go + Docker?"
- Recomendações baseadas em contexto
- Possível integração com IA

---

# ⚙️ Configuração

Adicionar no `settings.json`:

```json
{
  "codestation.globals": [
    "eamodio.gitlens",
    "esbenp.prettier-vscode"
  ],
  "codestation.controlled": [
    "angular.ng-template",
    "nrwl.angular-console",
    "dbaeumer.vscode-eslint",
    "golang.go",
    "ms-azuretools.vscode-docker"
  ],
  "codestation.contexts": {
    "xpert": {
      "Angular + Nest": [
        "angular.ng-template",
        "nrwl.angular-console",
        "dbaeumer.vscode-eslint"
      ],
      "SQL Server": [
        "ms-mssql.mssql"
      ]
    },
    "aluai": {
      "Finance": [
        "dbaeumer.vscode-eslint"
      ],
      "AI": [
        "ms-python.python"
      ]
    }
  }
}

Como funciona

Ao selecionar uma station:

Junta:
extensões globais
extensões da station
Para cada extensão controlada:
se estiver no conjunto → habilita
senão → desabilita
