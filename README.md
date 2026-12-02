# Exame Já — front-end

Site para **buscar, comparar e agendar exames médicos** em clínicas e laboratórios próximos.
O paciente escolhe o exame, informa onde está e vê as clínicas por distância ou preço, filtrando
pelo convênio. Depois do login, pode agendar, conversar com a clínica e avaliar o atendimento.

Projeto acadêmico (UNAMA / SuperNova-Sebrae). Este repositório tem só o **front-end**; o back-end
(Express + Firestore) fica em um repositório separado.

> O público-alvo inclui pessoas mais velhas, então acessibilidade é requisito do projeto:
> texto base de 18px, alvos de toque de 44px, foco visível, rótulos em todos os campos e
> estados que nunca dependem só de cor.

## Funcionalidades

**Visitante (sem login)**
- Página inicial com busca, convênios atendidos, funcionalidades e perguntas frequentes
- Busca de exames pelo catálogo TUSS, por endereço ou pela localização do navegador
- Filtros por convênio, raio e faixa de preço; ordenação por distância ou preço
- Lista de resultados com mapa (Leaflet + OpenStreetMap)
- Mapa com todas as clínicas e página de detalhes da clínica, com exames, preços e avaliações
- Cadastro de paciente e de clínica, login e recuperação de acesso

**Paciente**
- Agendamento a partir dos horários livres publicados pela clínica
- Meus agendamentos, histórico de exames concluídos e avaliação do atendimento
- Chat com a clínica, notificações e perfil (dados de contato e convênio usado na busca)

**Clínica**
- Painel com o status do cadastro (em análise, aprovado ou rejeitado, com o motivo)
- Pedidos de agendamento, exames e preços, horários livres e convênios aceitos
- Conversas com os pacientes

**Administração**
- Fila de aprovação de clínicas (aprovar ou rejeitar com motivo)
- Lista de clínicas (suspender e reativar), usuários e denúncias

## Tecnologias

| Uso | Tecnologia |
|---|---|
| Interface | React 19 + Vite 8 |
| Rotas | React Router 6 |
| Componentes | Chakra UI v3 (com tokens próprios em CSS) |
| Mapa | Leaflet + react-leaflet + OpenStreetMap |
| Ícones | react-icons |
| Testes | Vitest + Testing Library + jsdom |
| Lint | oxlint |

O projeto é em **JavaScript** (sem TypeScript). O alias `@` aponta para `src/`.

## Como rodar

Pré-requisitos: **Node.js 20.19+ (ou 22.12+)** e o **back-end do Exame Já rodando**, por padrão em
`http://localhost:3333`, com a origem do front liberada no CORS.

```sh
git clone https://github.com/Danielfarias44/Exame-Ja-Frontend.git
cd Exame-Ja-Frontend
npm install
cp .env.example .env.local
npm run dev
```

O Vite abre o site em `http://localhost:5173`.

### Variáveis de ambiente

| Variável | Padrão | Para que serve |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3333` | Endereço do back-end (sem `/api` no final) |
| `VITE_MODO_TESTE` | `false` | Com `true`, libera as telas `/teste/*` para criar contas de teste |

Arquivos `.env` e `.env.*` ficam fora do git; só o `.env.example` é versionado.

### Scripts

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento com recarga automática |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o conteúdo de `dist/` localmente |
| `npm test` | Roda os testes uma vez |
| `npm run test:watch` | Roda os testes em modo observação |
| `npm run lint` | Verifica o código com o oxlint |

## Modo de teste

Com `VITE_MODO_TESTE=true`, o site ganha um roteiro em três etapas para testar todos os perfis
sem preencher cadastros à mão. As contas são criadas **de verdade no back-end**, com dados fictícios.

1. **`/teste/cadastro`** — cria pacientes, um admin e clínicas de teste (para aprovar, rejeitar e
   reenviar), usando CNPJs públicos válidos.
2. **`/teste/admin`** — o admin não tem cadastro próprio: é uma conta comum que recebe a permissão
   por um script do back-end. A tela mostra o comando pronto para copiar:
   ```sh
   npm run admin:claim -- conceder <UID>
   ```
   (rodado no repositório do back-end; o UID aparece no Firebase, em Authentication → Users).
3. **`/teste/login`** — entra com qualquer uma das contas criadas.

## Rotas

| Rota | Tela | Acesso |
|---|---|---|
| `/` | Página inicial | Público |
| `/busca` | Busca de exames (lista + mapa) | Público |
| `/mapa` | Mapa das clínicas | Público |
| `/estabelecimento/:id` | Detalhes da clínica | Público |
| `/cadastro`, `/login`, `/recuperar-acesso` | Conta | Público |
| `/paciente` | Busca (área logada) | Paciente |
| `/paciente/agendar` | Agendamento | Paciente |
| `/paciente/agendamentos` | Meus agendamentos | Paciente |
| `/paciente/historico` | Histórico | Paciente |
| `/paciente/avaliacao` | Avaliar atendimento | Paciente |
| `/paciente/chat` | Conversas | Paciente |
| `/paciente/notificacoes` | Notificações | Paciente |
| `/paciente/perfil` | Perfil | Paciente |
| `/clinica`, `/clinica/chat` | Painel e conversas da clínica | Clínica |
| `/admin`, `/admin/clinicas`, `/admin/usuarios`, `/admin/denuncias` | Administração | Admin |
| `/styleguide` | Catálogo vivo dos componentes | Público |
| `/teste/*` | Roteiro de contas de teste | Só com `VITE_MODO_TESTE=true` |

As rotas protegidas usam o componente `RotaProtegida`, que confere o perfil da sessão. Quem chega
sem login a uma ação que exige conta (como "Entrar para agendar") vai para `/login?redirect=...`
e volta ao mesmo ponto depois de entrar.

## Estrutura

```
src/
├── main.jsx, App.jsx    entrada da aplicação e roteador
├── theme.js             liga os tokens e as fontes ao Chakra
├── styles/              tokens.css (todas as variáveis) e global.css (reset e base)
├── routes/              AppRoutes.jsx — todas as rotas, carregadas sob demanda
├── layouts/             LayoutPublico, LayoutLogado, LayoutPainel (clínica e admin), MainLayout
├── components/
│   ├── ui/              componentes base: Button, CampoTexto, Select, Card, Alert, EmptyState,
│   │                    ErrorState, Skeleton, StatusBadge, SeletorConvenios, PageHeader...
│   ├── establishment/   busca e clínicas: SearchBar, EstablishmentCard, EstablishmentMap,
│   │                    PriceTag, RatingSummary, InsuranceBadges, OfferActions
│   ├── chat/            lista de conversas, conversa, balão e campo de mensagem
│   ├── landing/         seções da página inicial
│   └── layout/          alternador de tema claro/escuro
├── pages/
│   ├── paciente_deslogado/   página inicial, busca, mapa, detalhes, cadastro, login
│   ├── paciente_logado/      agendamento, agendamentos, histórico, avaliação, chat, perfil...
│   ├── clinica/              painel e chat da clínica
│   ├── admin/                aprovação, clínicas, usuários, denúncias
│   ├── teste/                roteiro do modo de teste
│   └── Styleguide.jsx
├── services/            chamadas à API (httpClient, api, autenticacao, chat, admin, contasTeste)
├── hooks/               useSessao, useTema
├── constants/           perfis e rota inicial de cada perfil
├── utils/               formatação de datas e horários, status de agendamento, rotas de oferta
└── test/                configuração e utilitários dos testes
```

Os testes ficam ao lado do arquivo testado, com o sufixo `.test.js` ou `.test.jsx`.

## Integração com o back-end

Todo acesso a dados passa pela API do back-end; o navegador não fala com o Firestore.

- **Sessão por cookie**: todas as requisições vão com `credentials: "include"`.
- **CSRF**: antes de cada `POST`, `PUT`, `PATCH` ou `DELETE`, o front busca um token em
  `GET /api/auth/csrf` e o envia no cabeçalho `X-CSRF-Token`. Leituras não precisam dele.
- **Sessão expirada**: uma resposta 401 dispara o evento `exameja:sessao-expirada`, que leva o
  usuário de volta ao login.
- **Erros**: as mensagens mostram o código `X-Request-ID` quando o back-end o envia, para facilitar
  o suporte.
- **Adaptador único**: os nomes da API (`clinica.uid`, `nomeFantasia`, `preco.valor`,
  `conveniosAceitos`...) são traduzidos para os nomes dos componentes (`id`, `name`, `price`,
  `insurances`...) só em `src/services/api.js`, nunca nas telas.

Principais rotas usadas:

| Área | Endpoints |
|---|---|
| Busca | `GET /api/clinics/search`, `GET /api/clinics/map`, `GET /api/exams`, `GET /api/convenios` |
| Clínica | `GET /api/clinics/:id`, `.../reviews`, `.../availability`, `POST/DELETE /api/clinics/me/availability` |
| Conta | `/api/auth/login`, `/session`, `/me`, `/logout`, `/register`, `/password-reset`, `/email-verification` |
| Agendamento | `GET/POST /api/appointments`, `GET/PUT /api/appointments/:id`, `POST /api/reviews` |
| Chat | `GET/POST /api/conversations`, `GET/POST /api/conversations/:id/messages` |
| Admin | `/api/admin/clinics`, `/establishments`, `/users`, `/reports` |

A busca exige um exame do catálogo TUSS (`codigoExame`) e uma localização (endereço **ou**
latitude e longitude). Os preços e exames do ambiente de demonstração são fictícios.

Mais detalhes em [docs/contrato-admin-frontend.md](docs/contrato-admin-frontend.md).

## Design system

A regra principal: **nenhuma cor, tamanho, fonte, borda, sombra, z-index ou duração escrita solta
no código.** Tudo vem de [src/styles/tokens.css](src/styles/tokens.css), usando sempre o token
semântico (`var(--color-primary)`, `var(--color-text)`, `var(--space-4)`), não o da paleta bruta.

- Cores da marca: `#2980BA`, `#2B3D4F`, `#EDF1F2`, `#7E8B8C`, `#795499`. Para texto, o azul
  primário é escurecido (`#1F6A9A`) para passar no contraste AA.
- Fontes: Josefin Sans nos títulos e Intel One Mono no corpo.
- Tema claro e escuro, com alternador no cabeçalho.
- Breakpoints: celular até 639px, tablet de 640 a 1023px, desktop a partir de 1024px.
- Use sempre `Button`, `CampoTexto` e `Select` de `components/ui`, nunca os do Chakra direto.

Antes de criar um componente, confira o **`/styleguide`**: se já existir, reuse. Componente novo
entra em `components/ui` e é registrado no styleguide no mesmo PR.

### Checklist de acessibilidade

- Rótulo visível em todo campo (`placeholder` não é rótulo)
- Navegação completa por Tab, com foco visível
- Grupos de opções em `fieldset` + `legend`; erro ligado ao campo e foco no primeiro erro
- Estado sempre indicado com texto ou ícone, nunca só com cor
- Teste em tela de celular e com zoom de 200%
- Texto só para leitor de tela com a classe `.sr-only`

## Como contribuir

1. Crie uma branch por funcionalidade a partir da `main` (ex.: `feat/busca-filtros`).
2. Rode `npm test`, `npm run lint` e `npm run build` antes de abrir o PR.
3. Abra um PR pequeno, revisado pela outra pessoa do front. Mudanças em `components/ui`,
   `components/establishment` e `tokens.css` sempre passam por revisão.
4. Na revisão, a pergunta de sempre: **"isso usa os tokens e os componentes do sistema?"**

Não faça commits direto na `main`.

## Equipe

| Pessoa | Área |
|---|---|
| Daniel | Front-end — descoberta: página inicial, busca, filtros, resultados, mapa, detalhes |
| Bruno | Front-end — conta: cadastro, login, perfil, agendamento, chat, histórico, avaliações |
| Leticia | Back-end — autenticação, usuários, busca, integrações externas |
| Felipe | Back-end — operações, clínicas, chat, avaliações, administração |
