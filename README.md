# Justify

Plataforma escolar para registro e acompanhamento de justificativas de ausência/atraso, com comunicação entre **aluno** e **gestão**.

## Perfis
- **Aluno**: editar perfil, lançar justificativas, visualizar avisos/notificações e falar com a gestão.
- **Gestão**: gerenciar justificativas (aprovar/recusar/pendente), gerenciar usuários, publicar avisos com prazo de validade, configurar regras/modelos.

> O acesso de professor foi desativado nesta versão.

## Avisos com prazo (importante)
Os avisos suportam expiração automática no painel do aluno. Para isso, a tabela `avisos` deve ter a coluna `expira_em`:

```sql
alter table public.avisos
add column if not exists expira_em timestamptz null;

create index if not exists avisos_expira_em_idx on public.avisos (expira_em);
```

O front-end faz fallback caso a coluna não exista (o aviso será publicado, mas sem expiração automática até a migração ser aplicada).

## Configuração
O projeto é estático (HTML/CSS/JS) e usa Supabase no front-end. As chaves/configurações do Supabase estão nos arquivos HTML.

## Publicação
Pode ser hospedado como site estático (ex.: GitHub Pages).
