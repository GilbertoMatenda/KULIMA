# KULIMA

Plataforma web de estudo e preparação para os exames de acesso ao ensino superior em Angola.

## O que o sistema faz

- **Página inicial (`index.html`)**: Apresentação das disciplinas e modais para entrar ou criar conta.
- **Painel (`dashboard.html`)**: Resumo do desempenho semanal, média geral, sequência de estudo e atividades recentes.
- **Matérias (`materias.html`)**: Lista de disciplinas (Matemática, Física, Química, Português, História e Geografia) com barra de pesquisa e progresso por matéria.
- **Simulados (`simulados.html` e `prova.html`)**: Exames divididos por disciplina e nível, com temporizador, mapa de questões e cálculo automático da nota de 0 a 20 valores.
- **Explicações (`explicacoes.html`)**: Resoluções comentadas passo a passo para revisão de conteúdos.
- **Progresso (`progresso.html`)**: Tabela com o histórico de notas e estatísticas de acerto.
- **Perfil (`perfil.html`)**: Edição dos dados do candidato, província e curso pretendido.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- PHP e MySQL (em implementação)

## Estrutura de pastas

```text
kulima/
├── index.html
├── dashboard.html
├── materias.html
├── simulados.html
├── prova.html
├── explicacoes.html
├── progresso.html
├── perfil.html
├── dash.css
└── styles/
    └── style.css
```

## Como testar localmente

1. Faz o clone do repositório:
   ```bash
   git clone https://github.com
   ```
2. Abre o ficheiro `index.html` no navegador ou usa o Live Server no VS Code.

## Tarefas pendentes

- Converter as páginas para PHP
- Criar a base de dados MySQL para utilizadores, questões e notas
- Configurar o login com sessões em PHP
