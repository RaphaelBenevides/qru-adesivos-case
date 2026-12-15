# QRU Adesivos — Site comercial + Sistema de gestão (CRM, estoque e propostas)

> **Full stack web application for a real Brazilian manufacturer**: product catalog with quote requests, plus an internal admin system (CRM pipeline, inventory with batches, PDF proposals, role-based access and reports).
> Next.js · React · TypeScript · Node.js · Express · PostgreSQL · Drizzle ORM

🌐 **No ar:** [qruadesivos.com.br](https://qruadesivos.com.br)

📌 **Este repositório é uma vitrine do projeto.** O código-fonte fica em um repositório privado porque é o sistema de uma empresa real. Aqui estão o contexto, a arquitetura, as decisões técnicas e as telas. Os prints usam **dados fictícios**.

---

## O problema

A QRU Adesivos fabrica e vende **adesivo perfurado** (vinil microperfurado para vidros e vitrines) e **adesivo destrutível** (filme de segurança "casca de ovo" e "casca de cebola", usado em lacres de garantia e etiquetas de patrimônio). As vendas são em bobinas, para gráficas, fabricantes de etiquetas e empresas de comunicação visual.

Antes, os pedidos chegavam soltos pelo WhatsApp, o controle de estoque era manual e as propostas eram montadas uma a uma. A empresa precisava de:

1. um **site** que explicasse bem os produtos e gerasse pedidos de orçamento organizados;
2. um **painel interno** para acompanhar cada negociação, controlar o estoque e emitir propostas.

## A solução

### 🌐 Site público
- Catálogo com páginas de produto e de tipo, ficha técnica e **tabela comparativa** entre Casca de Ovo e Casca de Cebola.
- **Formulário de cotação** que salva o pedido no sistema e abre o WhatsApp com a mensagem pronta.
- **Experiência 3D** interativa dos materiais (React Three Fiber).
- Layout responsivo, pensado para pessoas leigas (alto contraste, botões grandes).
- SEO: metadados, Open Graph, `sitemap.xml`, `robots.txt` e dados estruturados (schema.org).
- **Sem pagamento online e sem coleta de CPF**: decisão de negócio para não guardar dados sensíveis.

### 🗂️ Painel de gestão (área restrita)
| Módulo | O que faz |
|---|---|
| **Dashboard** | Indicadores (cotações, conversão, ticket médio, valor fechado, estoque) e gráficos por período |
| **Pipeline (Kanban)** | Cotações por etapa, com arrastar e soltar: novo → em contato → proposta enviada → negociação → fechado/perdido |
| **Cotações e clientes** | Filtros, histórico de cada negociação, observações, motivo de perda, próximo contato, exportação em CSV |
| **Estoque** | Itens por produto/tipo/largura, **lotes**, entradas, saídas (FIFO por validade), ajustes de inventário e alerta de estoque mínimo |
| **Propostas em PDF** | Proposta comercial com numeração por ano (ex.: 2026-0001), itens, desconto, validade e condições, gerada no servidor |
| **Perfis de acesso** | Administrador, Comercial e Estoque, com permissões validadas **na API** e não só na tela |
| **Relatórios** | Vendas por produto, melhores clientes, taxa de fechamento, motivos de perda, tempo até fechar |

---

## Arquitetura

```mermaid
flowchart LR
    U[Cliente no navegador] --> W
    A[Equipe no painel] --> W
    subgraph Hostinger
      W[Site · Next.js 16 + React 19<br/>Tailwind CSS v4]
      API[API · Node.js + Express 5<br/>TypeScript + Zod]
      PDF[PDFKit<br/>propostas]
      API --> PDF
    end
    W -- "/api → REST/JSON + JWT" --> API
    API -- Drizzle ORM --> DB[(PostgreSQL<br/>Neon)]
    W -. abre conversa .-> WA[WhatsApp]
```

**Fluxo de uma requisição:** o navegador fala só com o site. Chamadas para `/api/...` são repassadas pelo próprio Next.js para a API, que valida os dados (Zod), confere o login e a permissão, consulta o PostgreSQL e devolve JSON. Assim o navegador nunca acessa a API direto, e a política de segurança (CSP) pode liberar só o próprio domínio.

- **Monorepo** com `web/` (Next.js), `api/` (Express) e `docs/` (documentação de cada fase).
- **Banco versionado por migrations SQL**, aplicadas por um runner próprio que registra o que já rodou. As migrations só **adicionam** estruturas, porque rodam direto em produção.

## Tecnologias

**Front-end:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Recharts (gráficos), dnd-kit (kanban), React Three Fiber / Three.js (3D), Lucide icons
**Back-end:** Node.js, Express 5, TypeScript (ESM), Zod (validação), Drizzle ORM, PostgreSQL, JWT, bcrypt, PDFKit, express-rate-limit
**Infra:** Hostinger (site e API como aplicações Node.js), Neon (PostgreSQL gerenciado), Git e GitHub, GitHub Actions

## Segurança

O sistema passou por uma auditoria interna em duas etapas, usando o **OWASP Top 10** como referência, sempre em ambiente local com **dados fictícios** (nunca em produção).

**O que foi feito**
- **57 testes automatizados de regressão de segurança** (Vitest + Supertest, com PostgreSQL real de teste), cobrindo:
  - controle de acesso em todas as rotas do painel e permissões por perfil;
  - expiração e invalidação de login (JWT);
  - *mass assignment*, injeção (SQL, XSS, fórmulas em CSV) e validação de entradas;
  - CORS, cabeçalhos de segurança e mensagens de erro;
  - **concorrência no estoque**: saídas simultâneas nunca deixam o saldo negativo.
- Varredura com **OWASP ZAP**: nenhum alerta de risco alto.
- `npm audit`: 0 vulnerabilidades nas dependências de produção.
- **CodeQL**, **Dependabot** e um pipeline de CI configurados para rodar os testes a cada mudança.

**Práticas adotadas:** senhas com bcrypt, login com expiração e invalidação na troca de senha, permissões validadas no servidor, consultas parametrizadas, Content-Security-Policy e outros cabeçalhos de segurança, CORS restrito, segredos fora do código, consentimento da LGPD registrado, e nenhum pagamento online ou CPF armazenado.

**O que a auditoria encontrou e corrigiu:** sessões que continuavam válidas depois da troca de senha, respostas de erro com status incorreto e alguns cabeçalhos de segurança que faltavam. Os pontos que ainda podem melhorar estão mapeados e priorizados.

> Nenhum sistema é 100% seguro. Isso foi uma autoavaliação técnica, não um pentest profissional. Os detalhes técnicos ficam no repositório privado.

## Autenticação e autorização
- **Login** com e-mail e senha; senhas guardadas só como hash (bcrypt). A mensagem de erro é a mesma para e-mail inexistente ou senha errada.
- **Token JWT** com validade de 8 horas e algoritmo fixado no servidor. Se a senha é trocada, os tokens antigos deixam de valer.
- **Três perfis de acesso** (administrador, comercial e estoque). Todos podem consultar; criar, editar e excluir dependem do perfil, e a checagem é feita **na API**, não só escondendo botões na tela.
- **Limite de tentativas** de login para dificultar ataques de força bruta.

## Testes automatizados
- **57 testes de regressão de segurança** com Vitest + Supertest, rodando contra um PostgreSQL de teste criado do zero a cada execução (nunca contra o banco de produção).
- Os testes recusam rodar se o banco não for local, para evitar acidente com dados reais.
- O pipeline do GitHub Actions roda checagem de tipos, os testes e `npm audit` a cada mudança.

## Deploy
- **Site e API publicados como duas aplicações Node.js na Hostinger**, com domínio próprio e HTTPS. O banco fica no Neon.
- Variáveis de ambiente (conexão do banco, chave do JWT, origem permitida) ficam só no painel da hospedagem, nunca no código.
- Migrations do banco são **aditivas** e aplicadas antes de cada versão nova.

## Desafios técnicos e aprendizados
- **Build do Next.js 16 no servidor de hospedagem:** o compilador padrão (Turbopack) exigia uma biblioteca de sistema mais nova do que a do servidor. Resolvi trocando o build para webpack e a configuração para JavaScript puro, testando antes num ambiente que simulava o servidor.
- **Dependências de build em produção:** com `NODE_ENV=production`, o TypeScript não era instalado e o build da API falhava. Movi só o necessário para compilar para as dependências de produção.
- **Um único endereço público:** para o site funcionar tanto num link temporário de demonstração quanto em produção, o Next.js passou a repassar `/api` para a API. Isso simplificou CORS e a política de segurança.
- **Estoque com acessos simultâneos:** baixas feitas ao mesmo tempo não podem deixar o saldo negativo. Usei transações no banco e um teste que dispara 12 saídas em paralelo para comprovar.
- **Sessões após troca de senha:** a auditoria mostrou que um login antigo continuava válido depois da troca de senha. Corrigi registrando a data da troca e recusando tokens anteriores.

## Telas (dados fictícios)

### Site
| Início | Página de produto |
|---|---|
| ![Início](prints/01-site-inicio.png) | ![Produto](prints/02-site-produto.png) |

| Comparação entre tipos | Celular |
|---|---|
| ![Comparação](prints/03-site-comparacao.png) | <img src="prints/04-site-celular.png" width="260"> |

### Painel de gestão
| Dashboard | Pipeline (Kanban) |
|---|---|
| ![Dashboard](prints/06-painel-dashboard.png) | ![Pipeline](prints/07-painel-pipeline.png) |

| Cotações | Detalhe da cotação |
|---|---|
| ![Cotações](prints/08-painel-cotacoes.png) | ![Detalhe](prints/09-painel-cotacao-detalhe.png) |

| Estoque | Lotes e movimentações |
|---|---|
| ![Estoque](prints/10-painel-estoque.png) | ![Item](prints/11-painel-estoque-item.png) |

| Nova proposta | Proposta em PDF |
|---|---|
| ![Nova proposta](prints/14-painel-nova-proposta.png) | ![PDF](prints/15-proposta-pdf.png) |

| Relatórios | Perfis de acesso |
|---|---|
| ![Relatórios](prints/12-painel-relatorios.png) | ![Perfis](prints/13-painel-perfis.png) |

---

## Como o projeto foi construído
Fiz o projeto **em 6 fases**, cada uma documentada e testada antes da próxima:
1. Diagnóstico e site público com cotação
2. CRM: clientes, cotações, pipeline e histórico
3. Estoque com lotes e movimentações
4. Propostas comerciais em PDF
5. Perfis de acesso e usuários
6. Relatórios

Antes de cada entrega: checagem de tipos (`tsc`), lint, build de produção e testes de ponta a ponta das telas e da API com um banco de teste.

## Minha participação
Projeto feito por mim, **Raphael Benevides**, do levantamento das necessidades com a empresa até o sistema funcionando, com apoio de IA generativa no desenvolvimento. Fiz:
- o levantamento dos requisitos com a dona da empresa (produtos, especificações, fluxo de venda);
- a modelagem do banco e as migrations;
- a API REST com validação, autenticação e permissões;
- o site e o painel, incluindo os testes em PC e celular;
- as decisões de negócio e segurança (sem pagamento online, sem CPF, perfis de acesso).

## Status
✅ Publicado em dezembro de 2026: site em [qruadesivos.com.br](https://qruadesivos.com.br) e API em subdomínio próprio, hospedados na Hostinger, com banco PostgreSQL (Neon).
✅ Em uso pela empresa: catálogo e cotações no site público; CRM, estoque e propostas no painel interno.

---

**Raphael Benevides** — Estudante de Engenharia de Software (FIAP) · Tecnólogo em Redes de Computadores (UNIP)
[LinkedIn](https://www.linkedin.com/in/raphael-benevides) · [GitHub](https://github.com/RaphaelBenevides)
