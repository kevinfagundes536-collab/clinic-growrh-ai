# Clinic Growth AI — V2 Cloud

PWA de marketing com autenticação Supabase e sincronização de tarefas, ideias e contatos.

## Configuração
- O Project URL e a chave `sb_publishable` estão configurados em `index.html`.
- O app usa Supabase JS v2 por CDN.
- Não inclua `sb_secret` ou `service_role` no frontend.
- As tabelas esperadas são `agents`, `tasks`, `marketing_ideas` e `network_contacts`.
- RLS deve estar ativado e políticas devem restringir tarefas, ideias e contatos a `owner_id = auth.uid()`.

## Limitações
Esta versão ainda não executa agentes de IA autônomos. Os agentes são perfis de trabalho. Requer conexão com internet para login e sincronização.
