# Roadmap de Desenvolvimento - ConsultaALL (Splits de Entrega)

## SPLIT 1: Fundação, Design e Estrutura Core (✅ CONCLUÍDO)
*Este split foca na base sólida do sistema e na experiência do usuário.*
- [x] Arquitetura Next.js 16 + Prisma + PostgreSQL.
- [x] **UI/UX Premium:** Interface Glassmorphism com suporte a Dark/Light Mode.
- [x] **Mobile-First Real & Acessibilidade:** Refatoração de componentes públicos (`page.tsx`, `HomeSearchBox`, `HomeTabs`, `NavbarClient`, `Footer`) com touch targets de 44px+, ausência de scroll horizontal em viewports estreitas (320px-414px) e tipografia fluida.
- [x] **Otimização Estratégica & SEO da Home Page:** Concluída landing page definitiva com H1 único, 5 modalidades de busca no hero, seção editorial, fontes, casos de uso, FAQ ampliado e Schemas semânticos JSON-LD.
- [x] **Sistema de Autenticação:** Login seguro via JWT e Gestão de Perfil.
- [x] **SEO Gerenciável:** Painel para controle de Metadados e Branding.
- [x] **Estrutura de Dashboard:** Menu lateral funcional e navegação responsiva.

## SPLIT 2: Financeiro, Auditoria e Inteligência de Dados (✅ CONCLUÍDO)
*Este split foca na monetização, controle administrativo e performance.*
- [x] **Wallet System:** Carteira digital em Reais (R$) com histórico de transações.
- [x] **Integração PushinPay:** Automação total de depósitos via Pix (Webhook).
- [x] **Painel Administrativo Analítico:** Visão de faturamento, lucros e logs técnicos.
- [x] **Tabela de Preços e Gestão de Módulos:** Controle administrativo de valores por módulo (`ModulePricing`).
- [x] **Consulta de Processos Judiciais:** Página ativa com tabela de preços oficial, detalhamento do que pode ser pesquisado (CNJ, Varas, Fases, Partes, Tribunais) e busca por CPF, CNPJ e Nome.
- [x] **Auditoria e Segurança:** Rastreamento de IDs externos e central de logs proativa.
- [x] **Sistema de Cache Inteligente (48h):** Redução de custos operacionais e prevenção de gastos duplicados.
- [x] **Integração Real (CPF/CNPJ/Veículos/Processos):** Conexão oficial com o provedor de consultas e Modo Demo para Admin.
- [x] **Migração Cloud:** Banco de dados migrado para Neon PostgreSQL e pronto para Vercel.

## SPLIT 3: Deploy Docker, Segurança Admin e API V3 (✅ 100% CONCLUÍDO)
*Este split foca na escala final, infraestrutura de produção e blindagem do sistema.*

### 🚀 Deploy e Infraestrutura Profissional (✅ 100% CONCLUÍDO)
- [x] **Containerização com Docker:**
    - `Dockerfile` e `docker-compose.yml` otimizados para modo standalone.
    - Persistência de volumes e isolamento de banco de dados.
- [x] **Deploy em VPS:**
    - Deploy realizado com sucesso na VPS Hostinger (srv1664973).
    - Automação de backup diário às 03:00 AM.
- [x] **Certificados e Proxy:**
    - Configuração de Nginx para Proxy Reverso.
    - Certificados SSL (HTTPS) via Certbot.

### 💎 Identidade e Conversão (✅ CONCLUÍDO)
- [x] **Landing Page "WolfBuscas":** Nova interface premium em Dark Mode com foco em conversão.
- [x] **Mecanismo de Isca (SearchTeaser):** Simulação de busca com animação e loading para atrair cadastros.
- [x] **Branding Dinâmico:** Gerenciamento de Logo e Favicon via Painel Admin com URL externa.
- [x] **Metadata Inteligente:** SEO Dinâmico gerado automaticamente a partir do banco de dados.

### 🔐 Segurança e Gestão Admin (✅ CONCLUÍDO)
- [x] **Exportação de Consultas em PDF (Dossiê Cadastral & Inteligência):** Utilitário nativo de alta definição (`pdf-report.ts`) integrado ao `DataViewer` permitindo emissão de dossiês timbrados confidenciais com protocolo, grids formatados, processos judiciais e conformidade LGPD.

- [x] **Enriquecimento de Filiação e Dados Básicos Obrigatórios no CPF:** Resiliência total na busca por CPF garantindo entrega perpétua de Nome da Mãe, filiação e dados civis com fallback automático para Pesquisa Avançada V2 caso a API direta não localize a mãe.

- [x] **Painel Administrativo 100% Responsivo & Mobile-First:** Refatoração de todas as tabelas e métricas do Admin (/admin, /admin/usuarios, /admin/vendas, /admin/custos, /admin/bloqueios) com padrão dual (cards móveis ergonômicos + touch targets 44px+ no mobile e tabelas completas no desktop) sem overflow horizontal.

- [x] **Gestão de Preços:** Aba administrativa para alterar valores de cada módulo em tempo real.
- [x] **Checkpoint de Segurança Admin:** Senha secundária mestra (@212121@) no ambiente (.env).
- [x] **Proteção Anti-Brute Force:** Limite de 3 tentativas na senha admin com bloqueio automático de 1h.

### 📱 Experiência e Engajamento (V3 & UX) (✅ CONCLUÍDO)
- [x] **Estabilização da API V3:** Migração para DirectData V3 (Smart Search e Enriquecimento) para CPF, Nome, Telefone e Email.
- [x] **Cache Modular:** Prevenção inteligente de dupla cobrança por até 48 horas validando módulos exatos no banco.
- [x] **Visualizador de Dados:** Renderização formatada e legível de arrays/objetos complexos (Endereços).
- [x] **Mobile-First Real:** Implementação da Sidebar retrátil com `React Portal` para quebrar bloqueios de blur e usabilidade de botões gigantes.
- [x] **Fluxo de Conversão (Saldo):** Banner e botões de "Recarregar" integrados a falhas de tentativa de busca sem saldo.

## SPLIT 4: Adaptação de Temas (Clean / Dark) na Área Admin (✅ CONCLUÍDO)
*Este split foca em estender o alternador de temas dinâmico para toda a área administrativa e login de admin.*
- [x] Adaptar o layout do Admin (`src/app/admin/layout.tsx`) com `ThemeToggle` e suporte a contraste.
- [x] Adaptar a página principal de métricas (`src/app/admin/page.tsx` & `DashboardClient.tsx`).
- [x] Adaptar a página de Vendas (`src/app/admin/vendas/page.tsx`).
- [x] Adaptar a gestão de usuários e auditoria (`src/app/admin/usuarios/page.tsx` & `UserTableClient.tsx`).
- [x] Adaptar a página de Configurações de Branding e SEO (`src/app/admin/configuracoes/page.tsx`).
- [x] Adaptar a tabela de Preços de Módulos (`src/app/admin/precos/PrecosClient.tsx`).
- [x] Adaptar os logs do sistema (`src/app/admin/logs/page.tsx`).
- [x] Adaptar a tela de Checkpoint de Login Administrativo (`src/app/admin-login/page.tsx`).

### 🛠️ Próximas Tarefas Prioritárias
- [x] Implementação de Login Social (Google OAuth2).
- [x] Configuração final do SSL/Nginx no domínio oficial.
- [x] Correção técnica e estabilização do Webhook da PushinPay (Resiliência, IDs corretos e idempotência).
- [x] Teste de ponta a ponta do Webhook da PushinPay em ambiente de produção.
- [x] Correção de cálculo de faturamento e vendas no painel administrativo.
- [x] Criação de navegação deslizante premium móvel (AdminMobileMenu) para administradores no celular.
- [x] Implementação de aba e Server Actions para Confirmação/Aprovação Manual de Pix pelo Administrador.
- [x] Correção do menu mobile do administrador com React Portal (solução de aprisionamento de CSS por backdrop-blur).
- [x] Otimização da chamada principal (Hero) na Landing Page para focar em "CPF, Telefone e Placa".
- [x] Criação de opção de validação manual de Pix na Gestão de Usuários para criar e aprovar Pix manualmente (Pix IDs não registrados).
- [x] Correção do erro 400 na busca por Nome (Migrando para a Pesquisa Avançada V2 da DirectData com polling e tratamento de erro robusto).
- [x] Validação simplificada de recargas Pix manuais na Gestão de Usuários (tornando o campo ID opcional com fallback autogerado).
- [x] Implementação de blindagem de SSL (axiosV3 com rejectUnauthorized: false) nas chamadas V3 da DirectData para evitar falhas de carregamento e incompatibilidade de certificados em containers.
- [x] Criação de botão de ação (Promover/Rebaixar Admin) na Gestão de Usuários e Server Action `toggleUserRole` para gerenciar administradores pela interface.
- [x] Criação de campos dinâmicos no Painel de Configurações (`/admin/configuracoes`) para alterar o Token da API PushinPay e o Token do Webhook em tempo real.
- [x] Adição do link "Preços" no menu e da seção de Tabela de Preços Dinâmica na Landing Page (`/` e `#precos`).
- [x] Exibição do horário exato do cadastro dos usuários na coluna "Data Registro" da Gestão de Usuários (`/admin/usuarios`).
- [x] Alteração do nome do menu lateral e cabeçalho de "Histórico" para **"Minhas consultas"**.
- [x] Criação da rota `/dashboard/faturas` para eliminar o erro 404 do botão "Adicionar Saldo" no menu lateral.
- [x] Correção da ordenação cronológica, escala dinâmica e cores do gráfico "Desempenho Diário" no Painel Admin.
- [x] Injeção do evento Google Analytics (`manual_event_PURCHASE`) exatamente no momento de aprovação bem-sucedida do pagamento Pix (em tempo real).
- [x] Correção do Bug de Reset de Preços (removendo `price` do update no prisma seed e adicionando revalidação de cache estático na rota principal `/`).
- [x] Correção Definitiva da Consulta por Nome (ajuste para o Endpoint `api.app` exigido pela DirectData e preenchimento de contrato nulo obrigatório).
- [x] Bypass do WAF (Cloudflare/Firewall) na Busca por Nome migrando a chamada de `axios` para `fetch` nativo e removendo flag insegura de SSL.

## SPLIT 5: Sistema CMS de Páginas SEO, Blog, 301 Redirects e Sitemap (✅ CONCLUÍDO)
*Este split foca na indexação orgânica profissional, aquisição de tráfego (SEO) e gerenciamento de conteúdo institucional.*
- [x] **Modelagem Prisma CMS:** Criação das tabelas `Page`, `Category`, `Article` e `Redirect`.
- [x] **Gerenciador de Páginas SEO no Admin (`/admin/paginas`):** Criação de CRUD completo com controle de slugs, H1, meta descrições, scripts customizados JSON-LD/OpenGraph e status (rascunho/publicado).
- [x] **Gerenciador de Blog no Admin (`/admin/blog`):** Cadastro de categorias de artigos e gerenciamento completo de publicações de blog.
- [x] **Rotas Dinâmicas Públicas:** Renderização automática de páginas na raiz `/[slug]` e feed do blog em `/blog` / `/blog/[slug]`.
- [x] **Redirecionamento 301 Automático:** Criação automática de redirecionamentos permanentes de slugs antigos ao editar URLs, evitando erros 404 e links quebrados.
- [x] **Evitação de Redirecionamentos em Cadeia:** Atualização de links históricos redundantes quando um slug já redirecionado é renomeado novamente.
- [x] **Sitemap.xml e Robots.txt Dinâmicos:** Sitemap síncrono e limpo, contendo apenas URLs válidas e indexáveis. Robots.txt blindando painéis internos (`/admin`, `/dashboard/`), APIs (`/api/`), login, cadastro e URLs com parâmetros (`/*?*`).
- [x] **Injeção de Metadados e Canonical:** Tags `<link rel="canonical">` auto-referentes injetadas no layout e controle dinâmico da tag `robots` (`noindex, nofollow` em painéis protegidos).
- [x] **Blocos de Links Internos:** Exibição dinâmica de links de consulta adicionados pelo admin e das últimas 3 postagens do blog diretamente na homepage para indexação natural.

## SPLIT 6: Reestruturação Comercial, Páginas Institucionais e Busca por Nome (✅ CONCLUÍDO)
*Este split foca no aumento da taxa de conversão cadastral (CRO), conformidade jurídica avançada e refinamento das buscas por nome.*
- [x] **Campo de Busca Interativo no Hero (Teaser):** Simulação de busca com loading de conformidade e preview mascarado para atrair cadastros (componente `HomeSearchBox`).
- [x] **Cards de Links Rápidos (CRO/SEO):** Inclusão de 5 cards na Home apontando para as páginas de pesquisas (CPF, Telefone, Placa, CNPJ, Nome).
- [x] **Indicadores Comerciais Reais:** Atualização da faixa de métricas com indicadores focados (24h online, Pix imediato, sem mensalidade, organização por categorias).
- [x] **Páginas Institucionais Legais:** Rotas e páginas estáticas `/sobre`, `/contato`, `/suporte`, `/politica-de-privacidade` e `/politica-de-cookies`.
- [x] **Footer Global Corrigido:** Ajuste dos links e descrições no rodapé para apontar para as novas rotas.
- [x] **SEO Avançado e Schemas JSON-LD:** Configuração de injeção dos metadados Open Graph e schemas JSON-LD `Organization`, `WebSite` e `FAQPage` estruturados.
- [x] **Busca por Nome com Homônimos (Multi-Candidato):** Listagem inicial de candidatos de forma gratuita, permitindo o consumo de saldo somente após confirmação do perfil correto.
- [x] **Eliminação de Carregamento Infinito e Blindagem de Timeouts:** Timeouts seguros no `axiosV3` (8s), otimização da rota veicular (3.5s no gateway estadual com resposta instantânea pelo Senatran nacional), Promise.race em Server Actions (10s) e timeout preventivo no frontend (15s).
- [x] **Auditoria Completa ao Vivo de APIs e Calibragem de Timeouts (30s):** Diagnóstico em tempo real de CPF, CNPJ, Telefone, Email, Processos, Veículos, Nome, PushinPay, Brevo e Banco Neon. Ajuste dos timeouts de Server Action para 30s e ampliação do polling da Pesquisa Avançada por Nome (até 20s).
- [x] **Tratamento Amigável de 'Entidade Não Encontrada' e Logs Ricos no Admin:** Tradução de erros técnicos da DirectData para mensagens humanas e transparentes (informando que o saldo não foi cobrado), suporte a números com `+55` e enriquecimento dos logs do sistema (`/admin/logs`) com dados do cliente (Nome, E-mail, Saldo) e diagnóstico explicativo.
- [x] **Pesquisa Avançada (V2) para Telefone com Multi-Candidatos:** Integração com a API `AdvancedSearch/FilterNaturalPerson` (DirectData V2) com listagem prévia gratuita de candidatos (`telefone_candidatos`), seleção do perfil correto, cobrança somente na confirmação com `ProcessingIds` + `ViewSearch` e fallback automático para V3 (`EnriquecimentoLead`).
- [x] **Auditoria de Custos de APIs para Telefone no Admin:** Inclusão de `telefone_candidatos` (R$ 0,00) e `telefone` V2 (R$ 0,36) nos cálculos de custos operacionais e margem de lucro em `/admin/custos` e no Dashboard Admin.
- [x] **Padronização Visual da Área Interna (Verde Esmeralda):** Migração integral de todos os resquícios de azul (`blue-*`) para verde esmeralda (`emerald-*`) no Sidebar, Dashboard, Faturas, Promoções, Indicações e Perfil.
- [x] **Migração Visual do Painel Administrativo para Verde Esmeralda:** Padronização visual completa no Admin (Sidebar, Métricas, Gráficos, Custos, Tráfego, Usuários, Blog, Páginas SEO e Drawer Mobile) substituindo azul/ciano por verde e esmeralda escuro SaaS.
- [x] **Calibração de Fundo Dark Mode para Verde Escuro Profundo:** Substituição de tons marinho/preto de background da sidebar e área logada (`#0f172a` -> `#04130d` e `#081c14`) com bordas esmeralda escuro (`#133829`) e gradientes de iluminação refinados.
- [x] **Reposicionamento da Barra Lateral para o Lado Direito:** Inversão da posição da Sidebar desktop para fixar à direita (`border-l border-[#133829]`), com drawer mobile abrindo também pelo lado direito e inversão simétrica de saldo/ThemeToggle no header.
- [x] **Otimização Crítica do Webhook PushinPay (Anti-Timeout 2000ms):** Diagnóstico de latência da rota e aceleração da resposta para menos de 400ms através de validação em memória do token, transação atômica enxuta e desacoplamento assíncrono de logs, comissões e push notifications.
- [x] **Blindagem na Consulta de Telefone e Eliminação de Erro Inesperado:** Tratamento com `try/catch` no `FilterNaturalPerson` (V2) para garantir acionamento do fallback V3 e resposta transparente sem erros não tratados, com alinhamento de timeout no frontend para 32s.

## SPLIT 7: Rebranding Oficial - ConsultasBrasil & Domínio `.net` (✅ CONCLUÍDO)
*Este split foca na transição completa da identidade da marca para ConsultasBrasil e unificação do domínio `consultasbrasil.net`.*
- [x] **Atualização Global de Nomes:** Substituição cuidadosa de todas as referências ao nome antigo ('Detetive Buscas', 'DetetiveBuscas', 'Detetive') por 'ConsultasBrasil' e 'Consultas Brasil'.
- [x] **Unificação do Domínio Oficial:** Atualização de todas as referências de URL e domínio de `https://detetivebuscas.com` para `https://consultasbrasil.net`.
- [x] **Mapeamento de Assets:** Apontamento da logo para `/logo.png` e favicon para `/favicon.png`.
- [x] **Sitemap, Robots e CMS:** Blindagem de metadados, canonicals, sitemap.xml, robots.txt e validações de redirecionamento 301.
- [x] **Interface e Experiência:** Alinhamento completo nas páginas públicas, componentes institucionais, telas de autenticação e documentações técnicas.

## SPLIT 8: Refatoração Visual Padrão Awwwards / Apple Design (✅ CONCLUÍDO)
*Este split foca na transformação estética para nível Awwwards/Apple, com Glassmorphism, Bento Grid e paleta dark-green profunda.*
- [x] **Color Theory e Profundidade Calibrada:** Fundo dark-green refinado (`#04130d`), cartões em `#081c14`, bordas perimetrais sutis em `#133829` e acentos luminosos esmeralda (`#10b981`).
- [x] **Glassmorphism e Soft Shadows:** Implementação de `.glass-card`, `.glass-card-hover` com backdrop-blur 20px e iluminação sutil.
- [x] **Bento Grid System:** Reformulação da seção de Escolha de Consultas em formato Bento Grid responsivo com microinterações suaves.
- [x] **Hero Section de Alto Impacto:** Gradientes de texto, grid técnico em background, box de busca integrado e novo mockup dinâmico com visual tecnológico.
- [x] **Refatoração de Componentes Públicos:** Alinhamento de `HomeTabs`, `HomeSearchBox`, `Como Funciona`, `Tabela de Preços`, `Aplicações B2B`, `FAQ Accordion` e `Blog`.
- [x] **Reativação da Consulta Processual:** Módulo `/dashboard/processos` desbloqueado e link reativado na Sidebar para consultas de processos judiciais por CPF, CNPJ e Nome.
- [x] **Validação Técnica de Build:** Compilação do Next.js via Turbopack finalizada com 100% de sucesso sem erros de sintaxe ou lint.

## SPLIT 9: Acessibilidade e Ergonomia Mobile na Área Logada (✅ CONCLUÍDO)
*Este split foca na ergonomia de toque, eliminação de overflow e experiência mobile-first de alto padrão no Dashboard.*
- [x] **Touch Ergonomics (44x44px):** Área de toque mínima garantida em todos os botões (`min-h-[44px]` e `min-h-[48px]`), links da barra lateral, seletores de valores pré-definidos de recarga Pix, botões de ação e paginação de candidatos.
- [x] **Sidebar Direita Responsiva (`MobileSidebar`):** Otimização da gaveta deslizante da direita via React Portal com `max-w-[85vw]` e largura fixa ergonômica em smartphones, garantindo que o menu nunca ultrapasse o limite de tela em dispositivos compactos.
- [x] **Eliminação de Auto-Zoom no iOS Safari:** Ajuste das fontes de inputs e selects (`text-base` / mínimo 16px no mobile) nas telas de busca de processos, busca geral e recargas de saldo via Pix.
- [x] **Controle Rigoroso de Overflow:** Sanitização de quebra de texto (`break-words` / `break-all`) e adição de containers de rolagem horizontal controlada (`overflow-x-auto`) nas tabelas, cards de dados brutos do `DataViewer` e grids de candidatos homônimos.
- [x] **Modais e Diálogos com Safe Padding:** Adaptação ergonômica do `PromoModal` com padding responsivo e botões de toque com tamanho mínimo garantido.
- [x] **Compilação e Verificação de Build:** Execução de `next build` com 100% de sucesso e zero erros de compilação.

## SPLIT 10: Deploy de Produção na VPS Hostinger (✅ CONCLUÍDO)
*Este split foca no provisionamento e deploy em ambiente de produção oficial na VPS com Docker, Nginx e SSL.*
- [x] **Atualização do Repositório Git:** Sincronização de todos os commits e assets para o repositório remoto `origin main`.
- [x] **Clonagem e Estrutura na VPS (`179.236.224.178`):** Provisionamento do repositório em `/root/consultaall-v2` e cópia segura das credenciais de ambiente (`.env`).
- [x] **Build dos Containers Docker:** Execução de build do `Dockerfile` multi-stage em modo `standalone` e deploy do container `consultaall-app` na porta 3000.
- [x] **Configuração do Nginx:** Instalação e configuração de Proxy Reverso de alta performance para `consultasbrasil.net` e `www.consultasbrasil.net`.
- [x] **Certificado SSL Let's Encrypt:** Certificados gerados com sucesso via Certbot com renovação automática e redirecionamento HTTPS permanente (301).
- [x] **Testes de Conectividade:** Verificação de resposta HTTP 200 via `curl` e `Invoke-WebRequest` na Home, telas de Login, API e assets de Branding (`/logo.png` e `/favicon.png`).

## SPLIT 11: Gestão Dinâmica de Preços & Ergonomia Mobile no Admin (✅ CONCLUÍDO)
*Este split foca na usabilidade da tabela de preços administrativa, permitindo busca instantânea, edição simplificada e flexibilidade total no celular e desktop.*
- [x] **Busca Instantânea em Tempo Real:** Campo de busca rápida no topo da tela com filtro por nome, id e descrição do módulo.
- [x] **Filtros por Categoria:** Chips/pills horizontais para isolar qualquer categoria (*Crédito e Histórico*, *Dados pessoais*, *Empresas*, *Veículos*, etc.).
- [x] **Atalho Rápido para Processos Judiciais:** Botão com um clique para destacar e focar o módulo judicial.
- [x] **Layout Mobile Ergonômico:** Cards touch dedicados no mobile com touch targets de 44px+ para edição e salvamento confortável no smartphone.
- [x] **Tolerância a Vírgula e Ponto:** Tratamento automático de input numérico (`3,30` ou `3.30`).
- [x] **Revalidação de Cache Integrada:** Revalidação de `/admin/precos`, `/dashboard/processos`, `/dashboard` e `/` após alteração.

## SPLIT 12: Bloqueio de Consultas por Nome Completo - LGPD (✅ CONCLUÍDO)
*Este split foca na extensão da Blocklist LGPD para permitir o bloqueio direto de consultas por Nome Completo, além de CPF, CNPJ, Placa e Telefone.*
- [x] **Backend & Sanitização (`admin.ts`):** Inclusão do tipo `'NOME'` em `addBlockedData`, com preservação de letras maiúsculas e validação mínima de 3 caracteres.
- [x] **Validação nas Consultas (`consultas.ts`):** Verificação case-insensitive da blocklist para buscas diretas por Nome, bloqueando o acesso e impedindo cobrança.
- [x] **Filtragem de Candidatos Homônimos:** Exclusão automática de pessoas bloqueadas (por Nome ou CPF) no resultado de busca com múltiplos candidatos.
- [x] **Interface Administrativa (`BloqueiosClient.tsx`):** Opção "Nome Completo" no seletor de dados, placeholders dinâmicos, badge exclusiva roxa e touch targets ergonômicos.

## SPLIT 13: Integração do Google Tag Manager & Google Analytics 4 (✅ CONCLUÍDO)
*Este split foca na ativação da tag oficial do Google Analytics 4 para métricas e rastreamento de acessos e eventos.*
- [x] **Instalação da Tag Oficial:** Injeção do script `https://www.googletagmanager.com/gtag/js?id=G-DBX6TJE825` e inicialização do `gtag` com `afterInteractive` no layout raiz.
- [x] **Validação Técnica de Build:** Compilação do Next.js sem avisos ou falhas.

## SPLIT 14: Resiliência de Timeout da DirectData (✅ CONCLUÍDO)
*Este split foca na prevenção de timeouts prematuros no parceiro DirectData durante horários de pico e consultas pesadas de tribunais.*
- [x] **Timeout Global do Axios:** Ampliação de 8s (8000ms) para 18s (18000ms) em `direct-data.ts`.
- [x] **Processos Judiciais Estendido:** Timeout de `consultaProcessos` ampliado de 5s para 16s.
- [x] **Consultas Veiculares Protegidas:** Timers estendidos para bases Senatran (10s) e Detran (8s).


## SPLIT 15: Termos de Uso, Bloqueio Obrigatório e Termo de Ciência LGPD (✅ CONCLUÍDO)
*Este split foca na conformidade jurídica LGPD, termos de uso obrigatórios, bloqueio estrito de cadastro (Email e Google) e fluxo de onboarding com termos de ciência e responsabilidade.*
- [x] **Accordion e Checkboxes no Cadastro:** Inclusão de "Termos de Uso e Responsabilidade" expansível com texto de vedação de ilícitos e 2 checkboxes obrigatórios validados no client e no server.
- [x] **Bloqueio Rigoroso no Cadastro com Google:**
  - O botão de cadastro com o Google intercepta cliques sem o aceite dos termos, alertando o usuário via Toast e expandindo o accordion.
  - Server Action `registerWithGoogle` valida o formulário e emite cookie seguro de consentimento.
  - Callback OAuth `/api/auth/google/callback` rejeita a criação de contas novas sem o consentimento dos termos e redireciona para `/cadastro`. Contas já existentes continuam acessando o login normalmente.
- [x] **Modal de Ciência LGPD no Dashboard:** Criação do `TermoCienciaModal` com os 7 parágrafos jurídicos e botão "Prosseguir".
- [x] **Orquestração com Modal de WhatsApp:** Bloqueio do `PromoModal` até a confirmação formal do termo de responsabilidade.
- [x] **Migração de Banco de Dados:** Campo `hasAcceptedTerms` registrado no Prisma e aplicado na tabela `User` do PostgreSQL na VPS.

## SPLIT 16: Filtro de Mês Atual no Dashboard Administrativo (✅ CONCLUÍDO)
*Este split foca na substituição da janela rolante de 30 dias pelo consolidado do mês civil atual no dashboard e relatórios de desempenho.*
- [x] **Filtros Rápidos (`DashboardClient.tsx`):** Atualização do chip de seleção de período para "Mês Atual".
- [x] **Identificação de Período (`page.tsx`):** Tradução do cabeçalho da visualização panorâmica para "Mês Atual".
- [x] **Agregação e Escala (`admin.ts`):** Ajuste de `startDate` para o dia 1 do mês corrente no horário de Brasília (UTC-3) e preenchimento diário de todo o mês no gráfico (`daysInMonth`).

## SPLIT 17: Clareza Visual na Seleção de Candidatos (✅ CONCLUÍDO)
*Este split ajusta os placeholders de localização não revelados na etapa prévia de seleção de homônimos para indicar claramente que os dados serão entregues após a confirmação.*
- [x] **Substituição de Texto em Candidatos:** Alteração do fallback "Desconhecida" para "Resultado após confirmar e consultar" nas telas de consulta geral, processos judiciais e endereços.
- [x] **Formatação Limpa:** Ocultação de sufixos residuais de UF quando a cidade não estiver presente.

## SPLIT 18: Telefone 100% Pesquisa Avançada V2 (✅ CONCLUÍDO)
*Este split remove o fallback simplificado de Enriquecimento de Lead e unifica as buscas por telefone na Pesquisa Avançada V2 para entrega completa de dados e filiação.*
- [x] **Remoção de Fallback de Lead:** Eliminada a chamada para `EnriquecimentoLead` em `direct-data.ts`.
- [x] **Pesquisa Avançada Completa:** Busca por telefone agora sempre gera e processa via Pesquisa Avançada V2 (`ProcessingIds` + `ViewSearch`).

## SPLIT 19: Bloqueio de E-mail na Blocklist LGPD (✅ CONCLUÍDO)
*Este split adiciona suporte completo ao bloqueio de endereços de e-mail no painel administrativo e na validação de consultas.*
- [x] **Backend (`admin.ts`):** Adicionado tipo `'EMAIL'` em `addBlockedData` com sanitização (`toLowerCase`) e validação de formato.
- [x] **Validação nas Consultas (`consultas.ts`):** Verificação automática na `blockedData` para buscas por e-mail antes da cobrança.
- [x] **Interface Admin (`BloqueiosClient.tsx`):** Nova opção "E-mail" no seletor de tipo, campo dedicado e badge visual.
