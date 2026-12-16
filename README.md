# Réveillon AABB Balsas 50 anos

Hotsite oficial de **O Réveillon da Nossa História**, a festa da virada de 31/12/2026 na sede da AABB Balsas, que celebra os 50 anos do clube.

- `public/`: o site, que é a única pasta publicada
  - `public/index.html`: o site inteiro (página única)
  - `public/assets/`: imagens
  - `public/barracas/`: página de reserva de barracas (lista e fotos em `public/barracas/fotos/`)
  - `public/mesas/`: reserva de mesas com mapa interativo; `public/mesas/admin/`: painel administrativo das mesas
  - `public/painel/`: painel de visitas em português
  - `public/painel/anuncios/`: painel de cliques nos anúncios dos patrocinadores
- `src/mesas.js`: sistema de reservas de mesas (Durable Object `Mesas`)
- `src/worker.js`: busca os números no Cloudflare Web Analytics para o painel (`/api/estatisticas`)
- `wrangler.jsonc`: configuração do Cloudflare (publica só a pasta `public/` e liga o `src/worker.js`)

## Publicação

Hospedado no **Cloudflare Workers**, projeto `reveillon`, ligado a este repositório (branch `main`). Toda atualização enviada para a `main` vai para o ar sozinha.

Configuração do projeto no Cloudflare (Settings → Build):

- Build command: vazio
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

Endereço: https://reveillon.aabbbalsas.workers.dev/

## Estatísticas

Visitas medidas pelo **Cloudflare Web Analytics** (gratuito, sem cookies e sem dados pessoais). O código fica no fim do `public/index.html`. Painel: Cloudflare → Analytics & Logs → Web Analytics → `reveillon.aabbbalsas.workers.dev`.

## Painel de visitas

- Endereço: https://reveillon.aabbbalsas.workers.dev/painel/ (sem senha; não aparece no Google)
- Prévia com dados de exemplo: https://reveillon.aabbbalsas.workers.dev/painel/?demo=1
- Precisa de dois **Secrets** no projeto `reveillon` do Cloudflare (Settings → Variables and Secrets):
  - `CF_API_TOKEN`: chave de API só de leitura, com a permissão **Account → Account Analytics → Read**
  - `ACCOUNT_ID`: ID da conta do Cloudflare
- Os números ficam guardados por 5 minutos para não sobrecarregar a API.
- Filtro de período no painel (Hoje, Ontem, 7 dias, 30 dias, desde o lançamento ou datas personalizadas): `/api/estatisticas?de=AAAA-MM-DD&ate=AAAA-MM-DD` devolve `periodo` com visitas, origens e aparelhos só daqueles dias.

## Barracas

- Página: https://reveillon.aabbbalsas.workers.dev/barracas/ (reserva pelo site, fica "aguardando pagamento" pelo prazo configurado).
- Status e reservas ficam no mesmo Durable Object das mesas (`src/mesas.js`). Controle pelo painel `/mesas/admin/`, seção Barracas: vender no balcão, confirmar pagamento, prorrogar, cancelar, bloquear (admin) e exportar CSV.
- As barracas vendidas antes do sistema (AABB 01, 02, 03, 04, 06, 07, 08) são registradas automaticamente na primeira execução.
- A lista `BARRACAS` em `public/barracas/index.html` é só reserva de segurança caso a API não responda.
- Link direto para uma barraca: `/barracas/#aabb-09` ou `/barracas/#metal-03`.

## Ingressos

- Ingresso individual (desde 16/12): associado R$ 70, não associado R$ 100.
- Os botões "Comprar ingresso" abrem o WhatsApp da secretaria com uma mensagem pronta. Para ligar, preencha `WHATSAPP` no script de `public/index.html` (DDI+DDD+número, só dígitos). Enquanto estiver vazio, os botões levam ao Instagram @aabb.balsas.

## Mesas

- Página: https://reveillon.aabbbalsas.workers.dev/mesas/ · Admin: https://reveillon.aabbbalsas.workers.dev/mesas/admin/
- 40 mesas (Gold 01–15, Marrom 16–30, Royal 31–40), 6 lugares, até 2 cadeiras extras (estoque por setor: 30/30/10).
- As reservas ficam num Durable Object do Cloudflare (`src/mesas.js`), que atende um pedido por vez: duas pessoas nunca reservam a mesma mesa.
- Reserva nova fica "aguardando pagamento" pelo prazo configurado (padrão 24h). Se não for confirmada, a mesa volta a ficar livre sozinha. Operadores podem dar +24h; só administradores podem "Definir prazo" especial (data e hora, até 31/12 23h59, com motivo registrado), para mesas e barracas.
- O Secret **`ADMIN_SENHA`** (Settings → Variables and Secrets) é a senha do **administrador principal**: no painel, deixe o usuário em branco e use essa senha.
- Pelo painel, administradores cadastram outros usuários (operador ou administrador). O sistema gera uma senha provisória (vale 7 dias) e a pessoa cria a própria senha no primeiro acesso. Também geram nova senha provisória, desativam e removem acessos. Senhas guardadas só como hash (PBKDF2). Sessão de 12h. Toda ação fica no histórico com o nome de quem fez.
- Operador: vende mesas no painel ("+ Nova venda" ou tocando numa mesa livre do mapa), confirma pagamentos, valida associados, ajusta cadeiras, prorroga e cancela. Administrador: também preços, estoque, bloqueio de mesas, abrir/fechar vendas, usuários e apagar reservas.
- Dados pessoais (nome, WhatsApp, e-mail e CPF do associado) só aparecem no admin e na planilha exportada. O CPF é conferido pelos dígitos verificadores; a secretaria valida a associação pelo nome + CPF. Apagar as reservas depois do evento (botão "Apagar" em reservas canceladas, ou pedir ao desenvolvedor).
- **Cortesias:** mesas cedidas sem pagamento ficam em `CORTESIAS` no `src/mesas.js` (hoje: mesa 64, Setor Green). Aparecem como reservadas no site; no painel ficam com status "Cortesia", valor R$ 0, e não contam em vendidas nem no arrecadado (há um contador próprio de cortesias).
- Para testar localmente: crie `.dev.vars` com `ADMIN_SENHA=...` e rode `npx wrangler dev`.

## Cliques nos patrocinadores

- Painel: https://reveillon.aabbbalsas.workers.dev/painel/anuncios/ (prévia: `?demo=1`)
- O logo aponta para `/ir/<chave>`; o Durable Object conta o clique por dia, patrocinador e aparelho (sem cookies, ignora robôs e prévias de link) e redireciona.
- Para incluir um patrocinador: adicione em `PATROCINADORES` no `src/mesas.js` e use `href="/ir/<chave>"` no logo.

## Aviso por e-mail de novas reservas

- A cada nova reserva (mesa ou barraca, pelo site ou pelo painel) o sistema envia um e-mail pelo **Brevo** para `aabbbalsas@gmail.com` e `aabbdiretoria@gmail.com` (lista em `EMAIL_DESTINOS` no `src/mesas.js`, ou variável `EMAIL_DESTINOS` separada por vírgula).
- Precisa do Secret **`BREVO_API_KEY`** no projeto `reveillon`. Remetente: `aabbdiretoria@gmail.com` (precisa estar verificado no Brevo; pode mudar com a variável `EMAIL_REMETENTE`).
- O e-mail não traz o CPF. Sem a chave, as reservas funcionam normalmente e só não há aviso.
- Botão "Testar e-mail de aviso" nas Configurações do painel (administradores).

## Setor Green (área externa)

- Mesas 41 a 70, sob tendas às margens do Rio Balsas. Associado R$ 450 (desde 16/12), cadeira extra R$ 50 (máx. 2 por mesa, estoque 60).
- Entra no mesmo mapa, painel, relatório e planilha das mesas do salão.
- **Exclusivo para associados**: o sistema recusa reserva, venda no painel e troca de tipo para não associado nas mesas do Green.
- Cartão: os links antigos da Stone eram de R$ 380 e foram retirados; com R$ 450 a secretaria envia o link. Para voltar a ter link automático, crie links de R$ 450, 500 e 550 e coloque em `LINKS.green.associado`.

