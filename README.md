# AgendaFácil Pro Social — versão pública

Pacote preparado para envio manual à raiz do repositório GitHub.

## Arquivos
- `index.html`: aplicativo principal (consumidor e painel comercial).
- `qr.html`: cardápio público para pedidos por QR Code, sem login do cliente e sem processamento de pagamento.
- `sw.js`: Service Worker com atualização de cache e suporte às páginas principais.
- `manifest.webmanifest`: configuração PWA.
- `assets/icon-192.png` e `assets/icon-512.png`: ícones de instalação.
- `supabase/migrations/`: histórico das quatro migrações SQL que já constavam no pacote anterior.

## Publicação
1. Extraia o ZIP.
2. Abra o repositório `ronaldomarttins12-collab/AgendaFacil-Pro-Social`.
3. Envie o conteúdo desta pasta diretamente para a raiz do repositório, mantendo a pasta `assets` e a pasta `supabase`.
4. Substitua os arquivos de mesmo nome.
5. Faça o commit.

Não envie o ZIP como um arquivo único dentro do repositório. Envie os arquivos e pastas extraídos.

## Supabase
O frontend usa o projeto `rmxhglhqcclzajpypzrk` (região São Paulo) e uma chave publishable no cliente. Não coloque `service_role` ou chaves secretas no HTML.

As migrações incluídas são histórico/versionamento. Conforme o registro de continuidade, essas quatro migrações já foram aplicadas ao projeto Supabase em 08/11/2026. Não as execute novamente sem comparar o histórico do banco.

## Importante antes de abrir o cadastro ao público
No painel Supabase, habilite **Authentication → Settings → Password Security → Leaked Password Protection**. A ativação é feita no painel do projeto; este pacote não altera configurações da conta.

O catálogo público depende de empresas reais cadastradas, marcadas como públicas, com módulos ativos e produtos com estoque ou serviços disponíveis. A busca não inventa empresas nem produtos de demonstração.

O aplicativo não processa pagamentos. Pedidos, frete e pagamento são combinados diretamente entre cliente e empresa, conforme os fluxos disponíveis no sistema.

## Verificações realizadas nesta entrega
- Removido o acesso de visitante com catálogo/transações fictícias da versão pública.
- Corrigida a identificação visual do rodapé para “versão pública”.
- Adicionados ícones PWA e atualizada a versão do cache.
- Mantidos os fluxos online do consumidor e do painel comercial do arquivo-base mais recente disponível.
- Sintaxe JavaScript validada com `node --check` para `index.html`, `qr.html` e `sw.js`.

A validação estática não substitui teste funcional com contas reais, dispositivos diferentes e o projeto Supabase ativo.
