tá um rascunho inicial:

🚀 Integração CRM 3C Plus + n8n + Chatwoot + Evolution API

Este projeto automatiza a gestão de leads, disparos de campanhas e atribuição de consultores utilizando o CRM 3C Plus, o n8n como orquestrador de fluxos, o Chatwoot para atendimento e a Evolution API para envio de mensagens no WhatsApp.

🎯 Objetivo

O intuito é eliminar processos manuais na criação de campanhas de discagem e URA dentro da 3C Plus, integrando-os com planilhas do Google Sheets, automações no n8n e distribuição de contatos para consultores através do Chatwoot e Evolution API.

Assim, garantimos que:

Leads sejam importados automaticamente para o CRM.

Consultores recebam contatos de forma justa e controlada.

O disparo de mensagens e campanhas de URA aconteça de forma automatizada.

Todo o processo seja registrado em planilhas do Google Sheets para auditoria e acompanhamento.

🔄 Fluxos
1. Listagem 3C (LISTAGEM 3C.json)

Fonte: Google Sheets com base de leads.

O n8n converte os dados em CSV e faz upload para a 3C Plus via API.

São criadas duas campanhas:

Discador normal

Campanha URA

Isso garante que os consultores tenham leads disponíveis para contato imediato.

2. Qualificação e Indicação (3C.json)

Quando um consultor está em ligação, ele pode indicar o lead através de um botão de qualificação no 3C Plus.

O evento chega no Webhook do n8n.

O fluxo valida:

Se a qualificação foi realmente "INDICAR".

Se o lead pertence à URA ou ao Discador normal.

O lead é registrado em uma planilha Google Sheets com os dados principais (CNPJ, Razão Social, Telefone, Consultor).

3. Disparo URA (disparo ura - 3c.json)

Leads indicados são monitorados por um gatilho do Google Sheets.

O n8n distribui os contatos entre consultores de forma equilibrada (controle de índice).

A mensagem é enviada via Evolution API, atribuída automaticamente ao consultor correto dentro do Chatwoot.

Fluxo de mensagens inclui:

Boas-vindas e apresentação.

Confirmação do interesse (ex: digitar "SIM").

A URA automatizada também sobe contatos que apertaram 1 na ligação para a planilha, permitindo disparos automáticos.

🛠️ Tecnologias e Integrações

n8n → Orquestração dos fluxos.

3C Plus (CRM) → Discador e campanhas URA.

Google Sheets → Controle de leads, status e logs.

Chatwoot → Atribuição e atendimento humano.

Evolution API → Disparo de mensagens no WhatsApp.

📂 Estrutura do Repositório

LISTAGEM 3C.json → Fluxo para subir leads para o CRM.

3C.json → Fluxo para capturar qualificações e registrar indicações.

disparo ura - 3c.json → Fluxo de disparo de mensagens e atribuição aos consultores.

✅ Benefícios

Redução de tarefas manuais (conversão CSV, upload em CRM).

Garantia de distribuição justa de leads para os consultores.

Comunicação mais rápida com leads via WhatsApp.

Integração entre ligação (3C), planilhas (Google Sheets) e atendimento (Chatwoot).

Escalabilidade: fácil adicionar novos consultores ou novas campanhas.
