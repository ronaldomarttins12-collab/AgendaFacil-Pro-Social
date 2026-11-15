# AgendaFácil Pro Social — pacote atualizado

Este pacote reúne a versão revisada do aplicativo e os arquivos necessários para o fluxo de comandas por QR Code.

## Arquivos na raiz do repositório

- `index.html` — aplicativo principal (painel comercial e consumidor).
- `qr.html` — cardápio público para o cliente fazer pedido ao ler o QR Code da mesa.
- `sw.js` — Service Worker atualizado para armazenar também a página `qr.html` e renovar o cache.
- `manifest.webmanifest` — configuração de instalação PWA.

## Envio manual para o GitHub

1. Abra o repositório `ronaldomarttins12-collab/AgendaFacil-Pro-Social`.
2. Entre na raiz do repositório (a mesma pasta onde está o `index.html`).
3. Use **Add file → Upload files**.
4. Extraia este ZIP e envie os quatro arquivos da raiz, substituindo os arquivos de mesmo nome.
5. Envie também a pasta `supabase/migrations` para manter no GitHub o histórico das duas correções feitas no banco.
6. Confirme em **Commit changes**.

Não envie os arquivos dentro de uma pasta extra `AgendaFacil_Pro_Social_FINAL`; os arquivos da raiz deste pacote devem ficar diretamente na raiz do repositório.

## Supabase

Projeto: `rmxhglhqcclzajpypzrk` (São Paulo).

As quatro migrações presentes em `supabase/migrations` já foram aplicadas ao projeto Supabase em 08/11/2026. Elas ficam no pacote para controle de versão; não é necessário executá-las manualmente novamente.

O bucket `business-media` aceita imagens JPG, PNG, WEBP e GIF de até 10 MB. A leitura é pública para exibição no catálogo; envio, alteração e exclusão são restritos a proprietário, administrador ou gerente da empresa. Os arquivos são guardados em pastas cujo primeiro nível é o UUID da empresa.

## O que foi atualizado no aplicativo

- Fechamento de caixa automático, com opção de conferência manual e validação de valor contado.
- Histórico identifica corretamente os fechamentos automáticos sem simular uma contagem física.
- Envio de imagens direto do celular para logo/capa da empresa, produtos, publicações e Stories.
- Página pública `qr.html` para cardápio e pedido pelo QR Code, sem exigir conta do cliente e sem processar pagamento.
- Service Worker com cache v2 e inclusão do cardápio QR no shell do app.

## Verificações realizadas

- Sintaxe JavaScript do `index.html` verificada com `node --check`.
- Sintaxe JavaScript do `qr.html` verificada com `node --check`.
- Fluxo transacional de criação de produto/estoque, pedido, agendamento e fechamento automático foi testado em transações revertidas; nenhum dado de teste ficou salvo.
- Fluxo de estorno em dinheiro e Pix foi testado em transações revertidas, incluindo reposição de estoque e atualização do status da venda.
- Fluxo completo de comanda QR foi testado: gerar token, abrir cardápio público, enviar pedido como visitante, aprovar no painel, fechar no PDV e conferir baixa do estoque. A transação foi revertida ao final; nenhum dado de teste ficou salvo.
- O banco está com 34 tabelas públicas verificadas, todas com RLS habilitado; 54 migrações estão registradas no projeto.
- RLS está habilitado nas tabelas públicas verificadas.

## Configuração final recomendada no painel Supabase

O verificador de segurança ainda indica que a proteção contra senhas vazadas está desativada. Ative em **Authentication → Settings → Password Security → Leaked Password Protection** antes de abrir o cadastro ao público. Os dois RPCs públicos de QR Code são intencionais: validam um token secreto da mesa e são necessários para o pedido de visitante sem login.
