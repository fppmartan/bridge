# Bridge — Central de Atendimento

## Sobre o projeto

O **Bridge** é uma aplicação web de central de atendimento técnico voltada para a solicitação e o acompanhamento de serviços (instalação, manutenção e vistoria/orçamento) em um único lugar.

Entre as principais funcionalidades disponíveis no protótipo estão:
- **Página inicial e abertura de chamados (`index.html`):** apresentação dos serviços, formulário completo para registro de novas solicitações com geração automática de número de protocolo e barra de consulta para acompanhar o status de atendimentos em andamento.
- **Autenticação e gestão de acesso (`login.html`):** tela de login com validação de formulário, exibição/ocultação de senha, opção *Lembrar de mim*, cadastro de novos usuários, simulação de recuperação de senha e integração com o cabeçalho da página inicial (exibindo o usuário conectado e opção de sair).
- **Dashboard administrativo (`admin.html`):** painel interno com contadores de chamados por status (abertos, em andamento e concluídos), listagem dos atendimentos recentes e modal para atribuir técnicos e atualizar o status dos chamados.

---

## Arquitetura do projeto

O projeto foi construído em **frontend puro** (HTML5, CSS3 e JavaScript Vanilla), sem necessidade de backend ou instalação de dependências externas — utilizando apenas a fonte **Inter** via Google Fonts e ilustrações/ícones em **SVG inline**. A persistência dos dados é simulada no navegador por meio da API `localStorage`.

### Estrutura de arquivos

```text
bridge/
├── README.md
└── bridge/
    ├── index.html   # Página inicial, abertura de chamados e consulta de protocolo
    ├── login.html   # Tela de autenticação, cadastro de usuários e recuperação de senha
    └── admin.html   # Dashboard administrativo para gestão de chamados e atribuição de técnicos
```

### Persistência no navegador (`localStorage`)

| Chave | Responsabilidade |
| :--- | :--- |
| `chamados_bridge` | Lista de chamados registrados pelo cliente em `index.html` (inclui o protocolo `2026-000123`) |
| `chamados_conecta` | Lista de chamados gerenciados pelo painel administrativo em `admin.html` (inclui os protocolos `2026-000123` e `2026-000122`) |
| `usuarios_bridge` | Lista de usuários cadastrados (inicializada automaticamente com o administrador padrão) |
| `usuario_logado_bridge` | Sessão do usuário autenticado (`nome`, `email`, `perfil`, `logadoEm`) |
| `bridge_lembrar_email` | E-mail salvo quando a opção **Lembrar de mim** está marcada |

---

### Como executar

1. Navegue até a pasta `bridge/`.
2. Abra o arquivo `index.html` diretamente no seu navegador de preferência.


### Dados de teste pré-carregados
- **Login de administrador padrão** (criado automaticamente ao acessar `login.html`):
  - **E-mail:** `admin@bridge.com`
  - **Senha:** `admin123`
- **Protocolo de exemplo para consulta** (criado automaticamente ao acessar `index.html`):
  - **Número:** `2026-000123`

---

## Equipe de desenvolvimento

- **Curso:** `Engenharia de Computação`
- **Disciplina:** `Modelos, métodos e técnicas da Engenharia de Software`
- **Semestre / Ano:** `2026/2`

| Aluno(a) | ID / RA da Faculdade |
| :--- | :--- |
| `Davi Monteiro Cardoso` | `1262524674` |
| `Vitor dos Santos Ferreira` | `1262523019` |
| `Felippe Martan Berto De Miranda` | `1262523044` |
| `Diego Gomes de Araujo` | `1262526385` |
