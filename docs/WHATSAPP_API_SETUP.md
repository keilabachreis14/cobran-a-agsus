# Integração WhatsApp Cloud API — Robô AGSUS

## Decisões
- Manter o número atual da empresa no WhatsApp Business App.
- Priorizar onboarding por coexistência (App + Cloud API), sujeito à elegibilidade confirmada pela Meta.
- Atendimento disponível no painel AGSUS e no aplicativo WhatsApp Business.
- Operação híbrida: cobranças exigem aprovação humana; respostas simples podem ser classificadas automaticamente; exceções vão para atendimento humano.

## Regras de segurança
- Não desinstalar o WhatsApp Business nem remover/desregistrar o número durante a preparação.
- Não inserir tokens, segredos ou códigos de verificação no GitHub.
- Guardar credenciais em variáveis de ambiente/gerenciador de segredos.
- Validar assinatura dos webhooks da Meta e deduplicar eventos por ID.
- Registrar auditoria de mensagens, aprovações, status e alterações.
- Não marcar uma assinatura como recebida sem armazenar e conferir o documento.
- Respeitar a janela de atendimento de 24 horas e usar templates aprovados fora dela.

## Variáveis previstas
- META_APP_ID
- META_APP_SECRET
- WHATSAPP_PHONE_NUMBER_ID
- WHATSAPP_BUSINESS_ACCOUNT_ID
- WHATSAPP_ACCESS_TOKEN
- WHATSAPP_WEBHOOK_VERIFY_TOKEN
- WHATSAPP_API_VERSION

Nenhum valor real deve ser versionado.

## Componentes planejados
1. Cliente HTTP da Cloud API para envio de mensagens.
2. Endpoint HTTPS de webhook para mensagens recebidas e atualizações de status.
3. Caixa de entrada no painel com histórico por município/contato.
4. Fila de aprovação para cobranças.
5. Classificador inicial de respostas e fila de exceções humanas.
6. Banco de dados com deduplicação, auditoria e vínculo entre município, NF, entrega e conversa.

## Pré-requisitos antes de conectar o número real
1. Confirmar que o número está ativo no WhatsApp Business App e que a versão do aplicativo está atualizada.
2. Confirmar que o portfólio empresarial Meta possui acesso administrativo e uma WABA disponível.
3. Iniciar o fluxo oficial de Embedded Signup que ofereça coexistência para esse número.
4. Conferir a elegibilidade exibida pela Meta e revisar as permissões e a sincronização de histórico antes de confirmar.
5. Configurar webhook HTTPS, credenciais permanentes e templates aprovados.
6. Testar primeiro em ambiente de teste; só depois habilitar o número de produção.

## Critérios de aceite
- O aplicativo continua utilizável no mesmo número após o onboarding.
- Mensagens de teste enviadas/recebidas aparecem no painel.
- Webhooks duplicados não geram mensagens ou cobranças duplicadas.
- Cobranças só são enviadas após aprovação.
- Respostas não reconhecidas ficam pendentes para um operador.
- Toda ação relevante tem data, usuário/origem e status registrados.
