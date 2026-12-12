# Conversões Meta Ads — 12/12/2026

Solicitação: configurar e publicar o rastreamento de conversões para Facebook e Instagram. Autorização explícita do usuário para publicar os eventos no Meta usando o Tag Manager. Esta solicitação sucede a verificação anterior de GTM e autoriza a liberação do Pixel existente, antes pendente de autorização.

- Contêiner: GTM-TJQTRT8Q. Pixel já instalado: 1922189732103836.
- Eventos GA4 na camada de dados, mapeados pela tag Meta existente: page_view → PageView; view_item → ViewContent; add_to_cart → AddToCart; begin_checkout → InitiateCheckout; add_payment_info → AddPaymentInfo; purchase → Purchase.
- AddToCart corresponde à seleção explícita de um plano que leva à compra; não existe carrinho com múltiplos itens. Links genéricos de navegação não contam.
- InitiateCheckout acontece ao abrir a etapa de dados/pagamento para uma oferta disponível. AddPaymentInfo acontece após a API devolver um link Asaas válido.
- Purchase depende da consulta de um pedido efetivamente pago no backend, vinculado ao usuário autenticado ou ao cookie HttpOnly do comprador visitante. Somente produção; status pendente, cancelamento, acesso manual, parâmetro de retorno e liberação administrativa não comprovam venda. O valor vem do servidor e o identificador do evento é estável por pedido.
- Identificadores dos checkouts iniciados ficam no navegador por até sete dias. A consulta ocorre no retorno e enquanto o site permanece aberto, também ao voltar à aba. Pedidos anteriores à instalação não são reenviados.
- Deduplicação local por pedido e identificador estável da compra para o Pixel. Não se enviam nome, e-mail, telefone, senha, respostas dos simulados ou conteúdo dos estudos para a camada de eventos.
- Não se registram visualizações das páginas internas, login ou recuperação de senha. Rastreamento limitado aos domínios principal e www.
- CSP autoriza os endereços necessários do Pixel, mantendo bloqueio de eval e scripts inline arbitrários.
- Supabase: função somente leitura sp_conversion_receipt, executável apenas pelo service_role; Edge 55 mantém os outros 14 arquivos da Edge 54 e altera somente gateway.mjs.
- GTM: Get_Event_ID passa a usar a chave event_id da camada de dados, sem JavaScript avaliado; acionador limitado aos seis eventos comerciais; removido disparo adicional por DOM pronto para não duplicar visualizações e não iniciar o Pixel em recuperação de senha.

Validação: 17 testes de gateway/comercial/eventos passaram e mais nove verificações de eventos/montagem passaram. Chrome isolado nas larguras 390 e 1440 percorreu seleção, checkout, criação simulada de link, retorno pendente, confirmação verificada e recarga sem duplicação. Nenhuma compra ou venda fictícia foi enviada à Meta; testes de pagamento são locais.

Limites: o rastreamento aqui é feito pelo navegador por meio do Tag Manager. Sem retorno ou reabertura do site pelo comprador, com armazenamento apagado, ou com o Pixel bloqueado pelo navegador, uma venda pode não chegar à Meta. Isso não constitui envio independente por webhook/CAPI. A opção Meta-enabled CAPI previamente existente no modelo não foi alterada. Não foi criada nova credencial CAPI. O Gerenciador de Eventos pediu login na sessão disponível, portanto permissões da conta de anúncios e configurações internas do conjunto de dados não puderam ser confirmadas por esse acesso.

Ajustes finais de compatibilidade:
- GTM versão 5: variável SP - Dados comerciais Meta lê sp_meta e é fornecida explicitamente às propriedades do Pixel. Assim, moeda, valor, conteúdos e order_id independem da ativação automática da integração GA4 no SDK. O site oferece ecommerce, eventModel e sp_meta.
- CSP inclui somente os caminhos exatos das bibliotecas auxiliares da Meta em jsDelivr e unpkg; não libera os CDNs inteiros. Fontes: modelo oficial Meta GoogleTagManager-WebTemplate-For-FacebookPixel e meta/capi-param-builder.
- O redirecionamento ao Asaas aguarda a conclusão do processamento da tag ou um limite de 750 ms, sem impedir o pagamento se o rastreamento estiver indisponível.
- O contêiner real publicado foi testado com o SDK de transporte substituído por um simulador: PageView, ViewContent, AddToCart, InitiateCheckout, AddPaymentInfo e Purchase; a chamada Purchase continha BRL, 69.9, produto sp-all, order_id e eventID estável. Nenhuma compra fictícia foi enviada ao servidor da Meta. O teste com o SDK real em Chrome headless foi bloqueado pela própria detecção de robôs da Meta, portanto não comprova aceitação no Gerenciador de Eventos.
