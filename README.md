# PhotoBoard — Storyboards para Cinema

Aplicativo web completo para pré-produção de filmes: abas de storyboards, planos paginados em grade 3×2, imagens alternativas por plano, colaboração em tempo real e exportação em PDF A4 paisagem. Interface em português do Brasil, visual escuro e cinematográfico (grafite `#121212` + âmbar `#F5B83D`).

O storyboard principal **Filme Principal** já vem com os **69 planos extraídos do PDF `STORYBOARD PRIMAVERAALBOR.pdf`**, com desenhos originais recortados individualmente. O PDF de origem e a imagem de referência de design estão em [`reference/`](reference/).

![Tela inicial do PhotoBoard](screenshots/01-login.png)

## Publicação atual — link estável

### 👉 [https://gaboliveira12.github.io/photoboard/](https://gaboliveira12.github.io/photoboard/) · senha `primavera123`

**Compartilhe este link.** Ele é o portal estático do PhotoBoard no GitHub Pages da conta **GabOliveira12** (repositório [`GabOliveira12/photoboard`](https://github.com/GabOliveira12/photoboard)) e redireciona automaticamente para o endereço público vigente do app. O endereço técnico do túnel muda quando ele é renovado; o portal não muda.

O app em si continua rodando localmente (Supabase local + `scripts/public-server.mjs` + Cloudflare Quick Tunnel). O portal é só a porta de entrada fixa.

### Como o link estável se mantém no ar

1. **Portal no GitHub Pages** (`GabOliveira12/photoboard`): `index.html` busca a URL vigente em `current-url.json` pela API do GitHub (leitura imediata; fallback para `raw.githubusercontent.com`) e redireciona. O portal não precisa ser reconstruído quando o túnel muda.
2. **Watchdog local** ([`scripts/public-watchdog.mjs`](scripts/public-watchdog.mjs)):
   - verifica a saúde do servidor público e do túnel a cada 20 s;
   - após duas falhas, recria o Cloudflare Quick Tunnel, aguarda DNS + health check e grava a nova URL em `.public-demo/url.txt`;
   - atualiza `current-url.json` no repositório **GabOliveira12/photoboard** usando explicitamente o token da conta **GabOliveira12** (`gh auth token --user GabOliveira12`; o token não é gravado em arquivo);
   - no macOS, inicia `caffeinate -ims -w <pid>` para evitar suspensão por inatividade.
3. **Servidor público** ([`scripts/public-server.mjs`](scripts/public-server.mjs)): serve `dist-public/` e encaminha apenas `/rest/`, `/storage/` e `/realtime/` do Supabase local no mesmo domínio HTTPS.

**Teste de recuperação realizado:** o processo do túnel foi encerrado manualmente; o watchdog detectou, criou um novo túnel em ~30 s e atualizou `current-url.json` no repositório correto. O portal passou a redirecionar para a nova URL e uma busca externa via `r.jina.ai` (fora desta rede) retornou o conteúdo do app pelo link estável.

> **Limite:** a publicação ainda depende deste Mac, do Supabase local e da internet local. O `caffeinate` evita o sono por inatividade, mas não cobre desligamento, reinício do Mac ou queda de internet. Se o Mac reiniciar, rode `./scripts/start-public-demo.sh` — o túnel é recriado, o watchdog volta e o portal continua o mesmo (o script imprime o link direto e o portal).
>
> Para disponibilidade **24/7 independente deste computador**, é necessário publicar com **Supabase em nuvem + hospedagem estática** — veja [Configurando o Supabase em produção](#configurando-o-supabase-em-produção).

### Religar / parar a publicação local

```bash
# Pré-requisito: Supabase local ativo (supabase start)
./scripts/start-public-demo.sh    # sobe proxy + túnel + watchdog e imprime o link direto e o portal
./scripts/stop-public-demo.sh     # encerra watchdog, túnel e servidor público
```

- Portal estável: <https://gaboliveira12.github.io/photoboard/>
- Link direto vigente: `.public-demo/url.txt`
- Logs: `.public-demo/logs/` (`watchdog.log`, `tunnel.log`, `public-server.log`)
- PIDs: `.public-demo/*.pid`
- Repositório do portal: <https://github.com/GabOliveira12/photoboard>

## Demonstração local

Nesta máquina, a demonstração está preparada com Supabase local + Vite:

- **URL:** <http://127.0.0.1:4173/>
- **Senha:** `primavera123`
- **Supabase local:** `http://127.0.0.1:54321` (serviços gerenciados pelo Supabase CLI/Colima)
- **Banco:** 1 storyboard principal, 69 planos; abas extras e uploads feitos durante a demonstração são preservados
- **PDF de exemplo:** [`exports/Filme Principal.pdf`](exports/Filme%20Principal.pdf) — 13 páginas (capa + 12 páginas de planos)

Se os processos locais não estiverem mais ativos, siga [Rodando localmente](#rodando-localmente). Para publicar de verdade, siga [Configurando o Supabase em produção](#configurando-o-supabase-em-produção).

## Capturas

| Storyboard principal | Detalhes do plano |
| --- | --- |
| ![Storyboard principal](screenshots/02-filme-principal.png) | ![Detalhes do plano](screenshots/03-detalhes-do-plano.png) |

| Página em branco | Adicionar plano |
| --- | --- |
| ![Página em branco](screenshots/05-pagina-em-branco.png) | ![Adicionar plano](screenshots/04-adicionar-plano.png) |

| Celular — storyboard | Celular — uploads |
| --- | --- |
| ![Mobile storyboard](screenshots/07-mobile-storyboard.png) | ![Mobile uploads](screenshots/09-mobile-uploads.png) |

| Capa do PDF | Página de planos do PDF |
| --- | --- |
| ![Capa do PDF](screenshots/pdf-capa.png) | ![Página de planos do PDF](screenshots/pdf-planos.png) |

| `+` — Cópia do Primavera | Menu `⋯` da aba visível |
| --- | --- |
| ![Novo storyboard — cópia do Primavera](screenshots/11-novo-storyboard-copia.png) | ![Menu de opções da aba](screenshots/12-menu-da-aba.png) |

## O que está implementado

### 1. Login
- Tela inicial com campo de senha, mostrar/ocultar e botão **Entrar**.
- Senha única validada no servidor via RPC `verify_app_password` (hash SHA-256; padrão `primavera123`).
- Mensagem de erro clara para senha incorreta ou vazia.
- Sessão gravada em `localStorage` (`photoboard.session.v1`); recarregar mantém o login.
- Botão **Sair** no topo limpa a sessão.

### 2. Estrutura geral
- Barra de abas em estilo navegador, com aba ativa em âmbar, ícone de claquete, rolagem horizontal e botão `+`.
- A primeira aba (e ordenada em primeiro lugar) é o **Filme Principal**, marcado com cadeado.
- O principal **não pode ser renomeado, excluído nem alterado na estrutura**:
  - na interface não existem ações de renomear/excluir/adicionar plano, e os campos do plano são somente leitura;
  - no banco, triggers `storyboards_protect_principal` e `shots_protect_principal` bloqueiam alterações estruturais mesmo fora da interface (testado via API);
  - só é permitido trocar a imagem ativa, adicionar/remover uploads e mexer no original do plano.
- **`+`** abre o modal **Novo storyboard**, com **Cópia do Primavera** selecionada por padrão:
  - cria um storyboard novo com os **69 planos** do Filme Principal (números, descrições, cenas, tipos e movimentos) e os **desenhos originais**;
  - **não importa uploads** nem a imagem ativa do principal — todos os planos começam com a imagem **Original** em uso;
  - os arquivos originais são copiados para caminhos próprios da nova aba (ex.: `shots/<novoShotId>/original.webp`), então trocar imagens, editar ou excluir a cópia **não afeta o principal**;
  - a cópia é um storyboard personalizado editável (renomear, excluir, adicionar/editar/excluir planos e enviar novos uploads).
- No mesmo modal, a opção **Em branco** continua disponível para quem quiser começar do zero, com uma página vazia e botão **Adicionar plano**.
- Storyboards personalizados podem ser **renomeados**, **excluídos** (com confirmação) e ter planos **adicionados/editados/excluídos**.
- O menu **`⋯`** da aba abre um dropdown em portal (fora do contêiner com rolagem horizontal), com o nome da aba e as opções **Renomear** e **Excluir** — sempre visível, sem ser cortado pelo topo/overflow. As ações do cabeçalho oferecem as mesmas operações.
- **Exportar PDF** fica fixo no topo (sticky) e sempre exporta a aba atual.

### 3. Storyboard principal
- 69 planos carregados do PDF, preservando a ordem de leitura do documento e a numeração original (`1.1`, `1.2`, …, `16.3`).
- Grade responsiva: 3 colunas no desktop, 2 no tablet, 1 no celular; **6 planos por página** (3×2).
- Paginação **Anterior / Próxima** com indicador `Página X de 12` e intervalo de planos.
- Cada card mostra número, imagem ativa, descrição e selo verde **Em uso**.
- Clicar no card abre o painel do plano.

### 4. Imagens alternativas por plano
- Painel do plano com pré-visualização grande, selo **Em uso**, botão de ampliar (lightbox) e descrição.
- **Original** + **Uploads 1 a 5**:
  - upload do computador por seletor ou arrastando e soltando; aceita JPG, PNG e WebP; limite de 10 MB por arquivo;
  - miniaturas numeradas de 1 a 5, com botão de excluir em cada uma, prévia ao clicar e lightbox para ampliar;
  - seletor de imagem ativa (`Original`, `Upload 1`…`Upload 5`) — a escolhida aparece no card e no PDF;
  - upload novo entra automaticamente em uso;
  - ao excluir o upload ativo, o plano volta a exibir o original;
  - exclusão de upload e de plano pedem confirmação;
  - **6º arquivo bloqueado** com o aviso `Máximo de 5 imagens` (toast + aviso fixo `5/5`), tanto pelo botão quanto por arrastar/soltar ou input de arquivo; o banco também limita a 5 por plano.
- Para o principal, os campos de número/descrição/metadados são somente leitura; para storyboards personalizados, podem ser editados inline, com validação de número duplicado e botão **Salvar alterações**.
- Formatos de arquivo e tamanho são validados antes do upload (mensagens claras em português).

### 5. Colaboração em tempo real
- Todos os dados — storyboards, planos, uploads e imagem ativa — ficam no **Supabase** (Postgres + Storage).
- O cliente assina **Supabase Realtime → Postgres Changes** nas tabelas `storyboards`, `shots` e `shot_images`.
- Qualquer troca de imagem, upload, exclusão, criação/renomeação/exclusão de aba ou edição de plano aparece **sem recarregar** para os demais.
- Alterações remotas disparam o toast discreto **“Alteração feita por outro usuário”**; o autor da ação não recebe o aviso.
- Indicador **Tempo real ativo** no cabeçalho e no rodapé; reconexão automática e ressincronização ao voltar o foco para a aba.
- Se a aba ativa for excluída por outra pessoa, volta para o principal; se a página ficar inválida, ela é ajustada automaticamente.
- Imagens ficam no bucket público **`shot-images`**, no Supabase Storage; exclusões removem os arquivos do Storage (melhor esforço, com o banco como fonte da verdade).

### 6. Exportar PDF
- Gera o PDF **no navegador** com **jsPDF** (sem backend de geração), com layout vetorial próprio — texto selecionável e imagens nítidas.
- **A4 paisagem**, capa com nome do storyboard + data + resumo (planos, páginas, formato) e pequenos quadros com imagens ativas.
- Depois da capa: **6 planos por página**, sempre usando a **imagem ativa** de cada plano, com número, descrição e indicação `ORIGINAL`/`UPLOAD N`.
- Baixa com o nome do storyboard (ex.: `Filme Principal.pdf`, `Cena Teste.pdf`), preservando acentos.
- Para o principal: 69 planos → **13 páginas** (capa + 12). Para storyboard vazio: apenas a capa.
- Estado de carregamento no botão (`Gerando PDF…`), bloqueio de clique duplo, feedback de sucesso/erro e fallback de imagem indisponível.
- O PDF de exemplo gerado pelo app está em [`exports/Filme Principal.pdf`](exports/Filme%20Principal.pdf).

### 7. Extras
- Layout responsivo (testado em 1536×1024, 1440×960 e 390×844; breakpoints para tablet também).
- Estados de carregamento, erro de conexão com **Tentar novamente**, banco vazio e configuração pendente.
- Confirmação antes de excluir **storyboard, plano ou upload**; foco preso em modais, fechamento com `Esc`, clique no fundo, `aria-*` e labels.
- Toasts acessíveis, com deduplicação e fechamento manual.
- Fontes locais (Sora e Manrope via `@fontsource-variable`), sem CDN em tempo de execução.
- `prefers-reduced-motion` respeitado; imagens com fallback visual.
- Textos e erros em português do Brasil.

## Stack

- **Frontend:** React 19 + Vite 7 (JavaScript/JSX), CSS próprio com design tokens.
- **Backend:** Supabase (Postgres 17, Storage, Realtime/Postgres Changes, RPC).
- **PDF:** jsPDF 3 (geração direta, sem html2canvas).
- **Ícones:** lucide-react. **Fontes:** Sora Variable + Manrope Variable.
- **Testes:** Playwright Core com Google Chrome + `@supabase/supabase-js` (admin apenas no teste/seed).
- **Sem servidor de aplicação:** o app é estático e fala direto com o Supabase; o seed é um script Node local.

## Rodando localmente

Pré-requisitos: Node 20+ (recomendado 22/24), Docker (ou Colima em macOS), Supabase CLI e Google Chrome (para os testes).

```bash
# 1) subir o Supabase local (na raiz de photoboard/)
supabase start
supabase db reset          # aplica a migration e cria tabelas, RLS, realtime e o bucket

# 2) instalar dependências e carregar os 69 planos + imagens no Storage
npm install
npm run seed

# 3) abrir o app
npm run dev                # http://127.0.0.1:4173
```

O arquivo `.env.local` de demonstração local já vem preenchido com as chaves padrão do Supabase CLI (`127.0.0.1:54321`). Para outro projeto, substitua pelos valores do seu Supabase (veja abaixo).

> **Versão do Supabase CLI:** o projeto foi criado com o CLI 3.5 (`supabase/config.jsonc`). Em versões 2.x, rode `supabase init` para gerar `config.toml` e mantenha a migration em `supabase/migrations/`; o fluxo `supabase start` + `db reset` continua o mesmo. A configuração de produção recomendada é aplicar o SQL diretamente no painel do Supabase, independente da versão do CLI.

Comandos úteis:

```bash
npm run build              # gera dist/
npm run preview            # serve dist/ em 127.0.0.1:4173
npm run build:public       # gera dist-public/ (modo same-origin para o proxy público)
npm run merge:data         # revalida e recombina os lotes extraídos do PDF
npm test                   # e2e completo (requer Supabase + seed + dev server)
```

Para limpar o estado local: `supabase db reset && npm run seed`. O seed é idempotente.

## Configurando o Supabase em produção

### 1. Criar o projeto
Crie um projeto em <https://supabase.com/dashboard>. Em **Project Settings → API**, copie:
- Project URL;
- chave `anon` / publishable;
- chave `service_role` (secreta — usada apenas no seed local, nunca no frontend).

### 2. Aplicar a migration
Abra **SQL Editor → New query**, cole todo o conteúdo de:

[`supabase/migrations/20261217000000_photoboard_init.sql`](supabase/migrations/20261217000000_photoboard_init.sql)

E clique em **Run**. Em um único script, ela cria:

- `app_config` e a RPC `verify_app_password` (senha em hash SHA-256);
- tabelas `storyboards`, `shots`, `shot_images`, índices e constraints;
- triggers de integridade (proteção do principal, imagem ativa, limite de uploads, `updated_at`);
- políticas RLS de acesso compartilhado;
- `REPLICA IDENTITY FULL` e publicação `supabase_realtime` para as três tabelas;
- bucket público `shot-images` (10 MB, apenas JPG/PNG/WebP) e políticas de leitura/envio/exclusão no Storage.

Alternativa via CLI (com o projeto linkado):

```bash
supabase link --project-ref SEU_PROJECT_REF
supabase db push
```

> Se o seu plano/instalação não permitir criar o bucket via SQL, crie manualmente em **Storage → New bucket**: nome **`shot-images`**, **Public bucket** ligado, limite 10 MB, MIME types `image/jpeg`, `image/png`, `image/webp`; depois rode apenas o bloco de políticas de `storage.objects` da migration.

### 3. Configurar as variáveis
Copie [`.env.example`](.env.example) para `.env.local` e preencha:

```env
# Frontend (embutidas no bundle — podem ser públicas)
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=sua_anon_key
VITE_SUPABASE_BUCKET=shot-images
VITE_APP_PASSWORD=primavera123

# Apenas para o seed (NÃO use prefixo VITE_ e não exponha)
SUPABASE_URL=https://SEU-PROJETO.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sua_service_role_key
```

`VITE_APP_PASSWORD` é somente um fallback usado se a RPC de verificação ainda não existir; a validação normal acontece no banco pelo hash de `app_config`.

### 4. Carregar dados e imagens
```bash
npm install
npm run seed
```

O seed:
1. garante o storyboard principal (`Filme Principal`), sem alterar um principal já existente;
2. envia as 69 imagens WebP de `public/shots/` para `shot-images/principal/shot-XXX.webp`;
3. grava os 69 planos com IDs determinísticos (`20000000-0000-4000-8000-000000000001` … `…069`), ordem e metadados;
4. pode ser executado novamente sem duplicar dados.

> Se o principal já tiver sido alterado manualmente, os triggers de proteção podem bloquear o upsert; nesse caso limpe o principal ou rode o seed em um banco novo.

### 5. Publicar o frontend
```bash
npm run build
```
Publique a pasta `dist/` em Vercel, Netlify, Cloudflare Pages ou qualquer host estático, com as variáveis `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` e `VITE_SUPABASE_BUCKET` configuradas no ambiente de build. Não há rotas de servidor; sirva na raiz do domínio.

### 6. Trocar a senha compartilhada
A senha padrão é `primavera123`. Para trocar, execute no SQL Editor (a senha não é armazenada em texto puro):

```sql
update public.app_config
set value = encode(sha256(convert_to('SUA-NOVA-SENHA', 'UTF8')), 'hex')
where key = 'app_password_sha256';
```

Atualize também `VITE_APP_PASSWORD` se quiser manter o fallback coerente. A sessão existente nos navegadores continua válida até clicar em **Sair**/limpar o `localStorage`; não há expiração automática.

### Checklist de verificação no Supabase hospedado
- [ ] `storyboards` tem exatamente 1 linha `is_principal = true` (`Filme Principal`).
- [ ] `shots` tem 69 linhas para o principal.
- [ ] Bucket `shot-images` é público e contém `principal/shot-001.webp` … `shot-069.webp`.
- [ ] `verify_app_password('primavera123')` retorna `true`; senha errada retorna `false`.
- [ ] Em **Database → Publications → `supabase_realtime`**, as tabelas `storyboards`, `shots` e `shot_images` estão incluídas.
- [ ] O cabeçalho mostra **Tempo real ativo** ao entrar.
- [ ] Abrir o app em duas janelas anônimas, trocar a imagem ativa em uma e ver o card + toast na outra.

## Modelo de dados

### `public.storyboards`
| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | `uuid` PK | gerado no cliente/seed |
| `name` | `text` | 1–80 caracteres |
| `is_principal` | `boolean` | índice único parcial garante no máximo 1 principal |
| `sort_order` | `integer` | principal = 0; personalizados = 1… |
| `updated_by` | `text` | ID da aba/cliente que gravou (usado no aviso de alteração remota) |
| `created_at`, `updated_at` | `timestamptz` | `updated_at` via trigger |

### `public.shots`
| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | `uuid` PK | gerado no cliente/seed |
| `storyboard_id` | `uuid` FK | `on delete cascade` |
| `number` | `text` | número exibido, ex.: `1.1`; único por validação de UI |
| `description` | `text` | descrição do plano |
| `scene` | `text` nullable | ex.: `Cena 1` |
| `shot_type` | `text` nullable | preenchido quando explícito na legenda (`Close`, `Insert`…) |
| `camera_movement` | `text` nullable | ex.: `Aproximação lenta` |
| `dialogue` | `text` nullable | suporte a diálogo; `null` nos dados do PDF |
| `sort_order` | `integer` | ordem do plano no storyboard |
| `original_path` | `text` | caminho no bucket da imagem original |
| `active_image_id` | `uuid` FK nullable | `null` = Original; senão aponta para um `shot_images.id` do mesmo plano (`on delete set null`) |
| `updated_by` | `text` | autor da última gravação |
| `created_at`, `updated_at` | `timestamptz` | |

### `public.shot_images`
| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | `uuid` PK | |
| `shot_id` | `uuid` FK | `on delete cascade` |
| `slot` | `smallint` | 1–5; `unique (shot_id, slot)` |
| `storage_path` | `text` unique | ex.: `shots/<shotId>/uploads/<uuid>.jpg` |
| `file_name`, `mime_type`, `size_bytes` | | metadados do arquivo |
| `updated_by` | `text` | autor do upload |
| `created_at`, `updated_at` | `timestamptz` | |

### Tabela auxiliar e RPC
- `public.app_config(key, value)` — guarda apenas `app_password_sha256`; RLS ligada e **sem políticas para anon/authenticated**.
- `public.verify_app_password(p_password text) → boolean` — `security definer`, compara SHA-256. Executável por `anon`/`authenticated`.

### Caminhos no bucket `shot-images`
```text
principal/shot-001.webp … principal/shot-069.webp   # imagens originais do principal (seed)
shots/<shotId>/original.<ext>                       # imagem original de plano criado pela UI
shots/<shotId>/uploads/<uuid>.<ext>                 # uploads 1–5
```

### Proteções no banco
- `storyboards_protect_principal`: bloqueia rename/delete/alteração de `sort_order` do principal para usuários da API.
- `shots_protect_principal`: bloqueia inserir, excluir ou alterar estrutura (número, descrição, cena, tipo, movimento, diálogo, ordem, `original_path`) de planos do principal; permite `active_image_id` e `updated_by`.
- `shots_validate_active_image`: a imagem ativa precisa pertencer ao próprio plano.
- `shot_images_max_five` + `CHECK (slot between 1 and 5)` + `UNIQUE(shot_id, slot)`: limite de 5 uploads por plano.
- `updated_at` automático via `touch_updated_at`.
- `service_role`, `postgres` e `supabase_admin` passam pelas proteções do principal para permitir seed/manutenção.

## Realtime e colaboração

- A assinatura é feita em [`src/hooks/usePhotoboard.js`](src/hooks/usePhotoboard.js) com `supabase.channel(...).on('postgres_changes', { event: '*', schema: 'public', table })` para as três tabelas.
- Ao receber qualquer evento, a lista completa é recarregada em segundo plano (debounce de 120 ms, com controle de concorrência), garantindo que inserções, updates, deletes em cascata e uploads fiquem consistentes.
- `updated_by` recebe um ID de cliente por aba (`sessionStorage`). Em `INSERT/UPDATE`, se `updated_by` não for o meu ID, mostro o toast remoto. Em `DELETE`, como o payload antigo carrega o último editor e não quem apagou, uso uma janela de ação local recente para distinguir a autoria.
- O toast é deduplicado (`key: 'remote-change'`) para rajadas de eventos em cascata e não é exibido para as próprias ações.
- Ao reconectar (`CHANNEL_ERROR`/`TIMED_OUT`), o canal é recriado após 3 s. Foco/visibilidade da janela também dispara uma ressincronização.
- O indicador de status usa `live`, `connecting`, `reconnecting` e `idle`.

> O Realtime depende de a publicação `supabase_realtime` incluir as três tabelas (a migration faz isso) e de as políticas de `SELECT` permitirem leitura (elas permitem para `anon`/`authenticated`).

## Exportação PDF — detalhes técnicos

Arquivo: [`src/lib/pdf.js`](src/lib/pdf.js).

1. Resolve a imagem ativa de cada plano (`active_image_id` → upload; caso contrário, `original_path`).
2. Baixa cada imagem via `fetch`, converte com `createImageBitmap` + canvas para JPEG (corte “cover” centralizado, 1200 px de largura) com fallback para `HTMLImageElement`.
3. Monta o PDF com jsPDF:
   - A4 paisagem (`297 × 210 mm`), fundo grafite, cartões, tipografia Helvetica embutida e destaques âmbar;
   - capa: marca, data por extenso em pt-BR, título adaptativo, resumo (planos/páginas/formato) e até três quadros com imagens ativas;
   - páginas de planos: cabeçalho com storyboard + `Página X de N`, 6 cards (3×2), pill do número, selo `ORIGINAL`/`UPLOAD N`, descrição com até 4 linhas e rodapé;
   - imagens em JPEG de alta qualidade; PDF final do principal ≈ 4,2 MB.
4. `doc.save(`${nome-do-storyboard}.pdf`)` — o nome é sanitizado apenas para caracteres proibidos; acentos são preservados.

Se uma imagem falhar no download, o card mostra “Imagem indisponível” e o PDF continua sendo gerado para os demais planos. Para usar a imagem ativa correta, o export usa exatamente o mesmo resolvedor dos cards (`resolveActiveImage`).

## Dados do storyboard principal

- **Origem:** [`reference/STORYBOARD PRIMAVERAALBOR.pdf`](reference/STORYBOARD%20PRIMAVERAALBOR.pdf) (9 páginas digitalizadas com **69 quadros**: 8 em cada uma das páginas 1–8 e 5 na página 9).
- **Recortes:** 69 WebP em `public/shots/shot-001.webp` … `shot-069.webp`, ~960 px de largura, proporção ≈ 1,68, sem moldura preta nem legenda.
- **Dados:** [`src/data/principal-shots.json`](src/data/principal-shots.json), gerado por `npm run merge:data` a partir de `part-a.json` (planos 001–032) e `part-b.json` (033–069).
- **Contatos de conferência:** `public/shots/contact-a.jpg` e `public/shots/contact-b.jpg`.
- **Transcrição:** legendas revisadas visualmente contra as páginas renderizadas, com acentuação e pontuação originais preservadas. A ordem e a numeração do PDF foram mantidas (há saltos de cena no documento original: 3.3 → 4.1, 5.1 → 6.1 etc.).
- **Metadados opcionais:** `scene` derivada do número (`1.1` → `Cena 1`); `shotType` apenas quando explícito (`Close`, `Insert`); `cameraMovement` apenas quando explícito (`Aproximação lenta`, `Afastamento`, `Passeio da câmera pela kitnet`, `Movimento lento até a porta`); `dialogue` é `null` (o PDF não traz falas).
- Os scripts de extração ficam em `scripts/extract-part-a.py` e `extract-part-b.py` e leem o PDF em `reference/` (dependem de `pymupdf`, `Pillow` e `numpy`).

Distribuição: 12 páginas de planos (11 páginas com 6 planos + 1 página com 3) e 13 páginas totais no PDF com capa. 69 planos em 16 cenas.

## Testes

[`tests/e2e.mjs`](tests/e2e.mjs) cobre 19 verificações de ponta a ponta em Chrome real, com duas sessões simultâneas:

- login errado/correto, persistência de sessão e logout;
- dados do principal, paginação 6/página, proteção da estrutura;
- modal somente leitura, upload inválido, uploads 1–5, bloqueio do 6º, seletor de ativa, lightbox;
- exclusão de upload não ativo e ativo (com confirmação e fallback para Original);
- PDF do principal (13 páginas, 69 imagens, nome do arquivo);
- Realtime entre duas sessões: troca de imagem ativa, exclusão de upload, criação e exclusão de aba, toast remoto;
- **`+` → Cópia do Primavera**: 69 planos, 12 páginas, zero uploads, originais próprios, upload na cópia sem afetar o principal, exclusão da cópia sem afetar o principal;
- opção **Em branco**, validação de nome, adicionar 2 planos com metadados, edição com número duplicado, exclusão de plano;
- **menu `⋯` visível sem clipping** (bounding box dentro da viewport), Renomear, PDF personalizado (2 páginas), excluir aba (cancelar + confirmar), retorno ao principal;
- integridade final do principal e limpeza apenas do que é do teste.

Como rodar:

```bash
# 1) Supabase local ativo, com seed e plano 1.1 sem uploads
#    (o teste preserva outras abas; só apaga abas com prefixo "E2E ")
supabase db reset
npm run seed

# 2) em outro terminal, servidor de desenvolvimento
npm run dev

# 3) em um terceiro terminal
npm test
```

O teste usa `SUPABASE_SERVICE_ROLE_KEY` de `.env.local` para limpar apenas o que ele criou: abas com prefixo **`E2E `** e os uploads do plano 1.1. **Outras abas são preservadas** (o teste não usa `cleanStoragePrefix` global). Ele exige o plano 1.1 sem uploads no início; por isso, para rodar o teste, não aponte o `.env.local` de teste para um projeto de produção com dados reais. No fim, os uploads de teste do plano 1.1 são removidos e a imagem Original é restaurada. Ele usa o Google Chrome instalado em `/Applications/Google Chrome.app/...`; em outro caminho, defina `CHROME_PATH`. A URL padrão é `http://127.0.0.1:4173` (ajuste com `PHOTOBOARD_URL`).

Os dados/PDFs de teste são gravados em `/tmp/pb-e2e-*.pdf`; o estado do banco é restaurado ao final.

## Estrutura de pastas

```text
photoboard/
├── src/
│   ├── App.jsx                  # orquestração: sessão, abas, modais, exportação, toasts
│   ├── main.jsx / styles.css    # entrada e design system completo
│   ├── components/
│   │   ├── LoginScreen.jsx
│   │   ├── TopBar.jsx           # marca, abas, +, exportar, sair
│   │   ├── BoardHeader.jsx      # título, contadores, status realtime, ações
│   │   ├── ShotCard.jsx / ShotGrid.jsx
│   │   ├── Pagination.jsx / EmptyBoard.jsx
│   │   ├── ShotModal.jsx        # painel do plano (info, imagens, uploads, exclusões)
│   │   ├── AddShotModal.jsx     # novo plano com upload e metadados opcionais
│   │   ├── ImageLightbox.jsx
│   │   ├── BoardNameModal.jsx   # criar/renomear storyboard
│   │   ├── ConfirmDialog.jsx / Modal.jsx
│   │   ├── Toasts.jsx
│   │   ├── StatusScreens.jsx    # carregando, erro, banco vazio, configuração
│   │   ├── ImageWithFallback.jsx
│   │   └── Brand.jsx
│   ├── hooks/usePhotoboard.js   # carga, refresh, Realtime, cliente/aba, status
│   ├── lib/
│   │   ├── supabase.js          # client + URL pública do bucket
│   │   ├── api.js               # queries, uploads, exclusões, validação, erros
│   │   ├── images.js            # resolução da imagem ativa / slots
│   │   ├── pdf.js               # geração do PDF (jsPDF)
│   │   ├── format.js            # datas, bytes, nomes de arquivo
│   │   └── session.js           # sessão no localStorage
│   └── data/                    # principal-shots.json + lotes da extração
├── public/
│   ├── shots/                   # 69 WebPs + contatos de conferência
│   └── favicon.svg
├── scripts/
│   ├── seed-supabase.mjs        # dados + upload das imagens
│   ├── merge-data.mjs           # valida e combina os lotes do PDF
│   ├── public-server.mjs        # estáticos + proxy same-origin (REST/Storage/Realtime)
│   ├── public-watchdog.mjs      # monitora/recria o túnel e atualiza o portal GabOliveira12/photoboard
│   ├── start-public-demo.sh     # sobe proxy + túnel + watchdog e imprime o portal estável
│   ├── stop-public-demo.sh
│   └── extract-part-a.py / b.py # extração reprodutível do PDF
├── supabase/
│   ├── migrations/20261217000000_photoboard_init.sql
│   ├── seed.sql                 # vazio de propósito (seed é via npm run seed)
│   └── config.jsonc
├── tests/
│   ├── e2e.mjs                  # 19 etapas
│   └── fixtures/                # 6 imagens de teste para upload
├── screenshots/                 # capturas usadas neste README
├── exports/Filme Principal.pdf  # PDF de exemplo (capa + 12 páginas)
├── reference/                   # PDF original + imagem de referência
├── dist-public/                 # build same-origin servido no link público (gerado)
├── .public-demo/                # PID/URL/logs do túnel público (gerado, gitignored)
├── .env.example / .env.local
└── README.md
```

## Segurança, limites e decisões

- **Senha compartilhada ≠ autenticação por usuário.** O portão de senha é único para toda a equipe, como pedido. A chave `anon` do Supabase é pública no bundle; as políticas RLS permitem leitura/escrita a quem tem essa chave. Quem souber a URL/chave consegue falar diretamente com a API, mesmo sem a tela de login. Para dados sensíveis ou múltiplas equipes, migre para **Supabase Auth** com RLS por usuário/organização. O README não promete isolamento multi-tenant.
- A senha é guardada como SHA-256 no servidor (`app_config`), não em texto puro. O fallback `VITE_APP_PASSWORD` é apenas uma conveniência caso a RPC ainda não tenha sido instalada; não é uma proteção real.
- O bucket é **público** (URLs diretas para o PDF e o carregamento de imagens). Para conteúdo privado, use bucket privado + URLs assinadas e políticas mais restritas.
- O storyboard principal é protegido por UI e por triggers no banco; administradores com `service_role` conseguem manutenção/seed. O seed usa essa chave apenas no servidor/local.
- **Sessão:** `localStorage` sem expiração; sair limpa. Não há “esqueci a senha” — a troca é via SQL.
- **Limites:** até 5 uploads por plano, 10 MB por imagem, JPG/PNG/WebP; número do plano até 24 caracteres; descrição até 2000; nome do storyboard até 80.
- **`Em uso`:** aparece em todos os cards, inclusive quando a imagem ativa é o Original — cumprindo literalmente “a imagem ativa mostra um selo Em uso”. O seletor e o PDF indicam `ORIGINAL` vs `UPLOAD N`.
- **`Ativo` e exclusão:** excluir o upload ativo faz o FKs `on delete set null` voltarem o plano para o Original; o front também reflete imediatamente.
- **Numeração dos planos:** o documento original tem saltos (ex.: 3.3 → 4.1); nada foi renumerado. A paginação é pela ordem do PDF, 6 por página.
- **PDF:** feito com jsPDF diretamente (não html2canvas). A imagem ativa é cortada em “cover” no quadro do card; o desenho original inteiro pode ser visto no modal/lightbox. O PDF não é armazenado no Supabase; é baixado pelo navegador.
- **Navegadores:** modernos com suporte a ES2022, `createImageBitmap` (fallback incluído) e `crypto.randomUUID`. Testado em Chrome headless/real; Safari/Firefox modernos devem funcionar.
- **Realtime:** o `DELETE` não carrega quem apagou; usamos janela de ação local para o toast. Se outra pessoa excluir algo imediatamente após uma ação sua, a interface atualiza mas o toast remoto pode ser suprimido nessa janela.
- **Idioma:** interface, erros e PDF em pt-BR; nomes de arquivos preservam acentos.
- **Sem backend próprio / sem uploads de vídeo / sem histórico de versões:** o escopo é o pedido: abas, planos, até 5 alternativas, ativa, realtime, PDF.

## Solução de problemas

| Sintoma | Causa provável / solução |
| --- | --- |
| Tela “O banco ainda não tem storyboards” | Rode `npm run seed` com `SUPABASE_SERVICE_ROLE_KEY` configurada. |
| “O bucket `shot-images` não foi encontrado” | A migration não foi aplicada ou o bucket não foi criado; rode o bloco de Storage da migration ou crie o bucket manualmente. |
| Erro de permissão / `row-level security` | Verifique se a migration completa rodou (políticas + grants). |
| Realtime não atualiza | Confirme as três tabelas na publicação `supabase_realtime`; veja o status **Tempo real ativo**; recarregue a página. |
| Tela “Conecte o PhotoBoard ao Supabase” | Faltam `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` em `.env.local`; reinicie o `npm run dev`. |
| Login não aceita `primavera123` | A RPC/hash de `app_config` não existe. Rode a migration ou redefina o hash com o SQL de troca de senha. |
| `supabase start` não encontra `config.toml` | Você está com CLI 2.x; rode `supabase init` e preserve a migration (ou use o fluxo de SQL Editor em produção). |
| Seed falha em “estrutura do storyboard principal está protegida” | O principal já foi carregado/alterado. Em banco novo o seed funciona; para recomeçar, `supabase db reset` (local) ou limpe o principal no projeto. |
| Exportar PDF abre e não baixa | Pop-up/download bloqueado pelo navegador? Verifique CORS do bucket público e o console. O botão mostra `Gerando PDF…` enquanto baixa as 69 imagens. |
| Teste e2e falha ao abrir o Chrome | Defina `CHROME_PATH` com o executável do Chrome/Chromium instalado. |

---

Feito para pré-produção: **cada plano no lugar certo**.
