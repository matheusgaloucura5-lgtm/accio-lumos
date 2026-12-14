# ✨ Accio Lumos

Aplicativo web pessoal de **organização da rotina**: tarefas, compromissos, rotina diária e planos de estudo em um só lugar.

> 🚧 **Projeto em desenvolvimento.** O código ainda não está publicado: esta página apresenta a ideia, as funcionalidades e as decisões técnicas.

## A ideia

Agendas comuns separam tarefas, compromissos e estudos em aplicativos diferentes. O Accio Lumos junta tudo isso num só lugar, com um visual temático, e permite que **duas pessoas da mesma casa** organizem a rotina juntas sem perder a privacidade.

## Funcionalidades

- **Tarefas**
- **Compromissos**
- **Rotina diária**
- **Planos de estudo**
- **Contas separadas** com login por e-mail e senha
- **Compartilhamento com privacidade** entre as contas

## Evolução do projeto

| Versão | Tecnologias | Situação |
|---|---|---|
| 1ª versão | App web na Cloudflare, banco D1 | Protótipo |
| 2ª versão | Next.js, Supabase Auth e PostgreSQL | Em desenvolvimento |

A migração para o Supabase traz autenticação própria e um banco relacional com regras de acesso por usuário, base para o compartilhamento entre contas.

## Decisões técnicas

- Cada usuário acessa só os próprios dados e o que foi compartilhado com ele
- Projeto Supabase separado dos meus outros projetos, na região de São Paulo, para responder mais rápido
- Desenvolvimento assistido por **IA (Claude Code)**

## Autor

**Matheus Almeida**: Sistemas de Informação | Dados e BI · Automação · Desenvolvimento Web
[LinkedIn](https://www.linkedin.com/in/matheus-almeida-73477715b/)
