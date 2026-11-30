# Precix.AI

Precificação inteligente para varejo físico (armarinho, papelaria,
artesanato). O sistema reúne catálogo, estoque, margens e promoções num
console web: regras sobre os dados de venda apontam os produtos parados, um
LLM sugere o desconto, uma pessoa aprova e o preço muda, inclusive nas
etiquetas eletrônicas de prateleira.

## Funcionalidades

| Tela | Rota | O que faz |
|---|---|---|
| **Produtos** | `/` | Catálogo e estoque na mesma tabela: cadastro e edição, categorias, códigos de barras/QR, ajuste de estoque e alerta de estoque baixo. |
| **Entradas** | `/entradas` | Entrada de mercadoria com custo (recalcula o custo médio), últimas entradas e **reposição sugerida**: o que vai faltar no ritmo atual, quanto comprar e o custo estimado. |
| **Margens e preços** | `/precificacao` | Produtos com margem abaixo da meta, com preço sugerido e reprecificação do preço de tabela. |
| **Promoções** | `/promocoes` | Geração de sugestões por IA, comparação com o preço de mercado, aprovação ou rejeição com observação e encerramento de promoções ativas. |
| **Indicadores** | `/indicadores` | Painel por período: receita por dia, dias mais fortes, efeito das promoções, decisões sobre as sugestões da IA, descontos, produtos a repor e capital parado. |
| **Histórico** | `/historico-precos` | Todas as alterações de preço, com preço anterior, novo e variação. |
| **Displays** | `/displays` | Cadastro das etiquetas eletrônicas, vínculo com produtos, bateria, sinal, última sincronização e token de cada dispositivo. |

O acesso exige login (JWT), com os papéis **admin** e **operador**. A
interface é responsiva, tem **modo claro e escuro** (segue o sistema até
haver uma escolha) e pode ser instalada como **PWA**.

## Como funcionam as promoções

1. **Candidatos.** Regras determinísticas (`ai/rules.py`) analisam as vendas
   dos últimos 90 dias e selecionam produtos com estoque que estão sem vender
   há 30 dias ou mais, ou com cobertura de 60 dias ou mais. Cada um leva seus
   sinais: giro, dias sem venda, estoque, margem e proximidade de data
   comemorativa.
2. **Preço de mercado.** Quando há uma fonte configurada, a faixa de preços
   de anúncios semelhantes é anexada como referência.
3. **Sugestão.** O LLM devolve desconto, preço, justificativa e prioridade.
   O provedor principal é o Groq (`openai/gpt-oss-120b`), com o Gemini
   (`gemini-2.5-flash`) como alternativa. A falha em um produto não
   interrompe os demais.
4. **Guard-rails.** Nenhuma promoção deixa o preço abaixo de
   `custo × (1 + margem mínima)` nem passa do teto de desconto, seja ela
   sugerida pela IA ou aprovada por uma pessoa. Também são recusadas
   promoção sobre promoção e respostas em que o percentual e o preço não
   batem.
5. **Decisão.** O preço só muda com aprovação. A promoção vale **1 dia** por
   padrão (a validade pode ser ajustada), volta ao preço normal quando vence
   e pode ser encerrada manualmente antes disso.

As sugestões são geradas apenas sob demanda, no botão **Gerar sugestões
agora**. Toda mudança de preço passa por `services/price_service.py` e fica
registrada no histórico.

### Preço de mercado de referência

Antes de chamar o LLM, cada candidato recebe mediana, mínimo, máximo e número
de amostras dos primeiros resultados da busca, descartando preços mais de 3×
acima ou abaixo da mediana (`ai/market_price.py`). A referência só ancora a
sugestão: os guard-rails não mudam.

- **Fontes:** Mercado Livre (exige OAuth, com `ML_CLIENT_ID` e
  `ML_CLIENT_SECRET`; há relatos de 403 mesmo com token) e, como
  alternativa, Google Shopping via [Serper](https://serper.dev)
  (`SERPER_API_KEY`).
- **Anúncios usados:** os detalhes da sugestão listam preço, loja, título e
  link (quando a fonte informa) de cada anúncio. O preço é o do momento da
  consulta. Sem link direto, o botão **Pesquisar no Google** abre uma busca
  por título e loja, que não é necessariamente o anúncio usado no cálculo.
- **Cache:** a última consulta de cada produto vale 7 dias quando encontra
  preços e 2 dias quando não encontra.
- **Sem referência:** a sugestão é gerada normalmente, com o selo "Sem
  referência de mercado". `PRECO_MERCADO_HABILITADO=false` desliga a busca e
  o selo.
- **Limitação:** a busca é textual (marca e nome) e não confirma que o
  anúncio é o mesmo produto, na mesma quantidade. Confira os anúncios antes
  de decidir.

## Displays de prateleira

Cada display é vinculado a um produto e se autentica com um token próprio.
Há duas variantes de firmware para ESP32:

| Variante | Comunicação | Energia | Estado do firmware |
|---|---|---|---|
| [E-paper](firmware/esp32_display_preco_epaper_pull/) | Polling HTTP | Bateria com deep sleep | Rede pronta; falta a função de desenho, que depende do modelo de tela |
| [OLED + MQTT](firmware/esp32_display_preco_oled_mqtt/) | HTTP no boot e push MQTT | Fonte ou USB | Completo |

Com `MQTT_ENABLED=true`, o backend publica o novo preço em
`loja/displays/{id}/preco` quando uma promoção é aprovada ou expira. O push é
*best-effort*: uma falha no broker nunca desfaz a mudança de preço. Para
conferir as publicações sem hardware, use
`python -m scripts.ouvir_displays` (em `backend/`).

Arquitetura, contrato da API e montagem:
[`docs/displays-fisicos.md`](docs/displays-fisicos.md). Compilação e
gravação: [`firmware/README.md`](firmware/README.md).

## Stack

- **Backend:** Python 3.13, FastAPI, SQLAlchemy, Alembic e APScheduler.
- **Banco:** PostgreSQL (Neon), com SQLite local quando `DATABASE_URL` está
  vazio.
- **Frontend:** React, TypeScript e Vite, com PWA (`vite-plugin-pwa`) e
  gráficos em SVG próprios.
- **IA:** Groq e Gemini via REST.
- **Displays:** ESP32 (Arduino), HTTP e MQTT.
- **Infra:** Render (API), Vercel (frontend) e GitHub Actions (CI e simulação
  diária).

## Rodando localmente

Pré-requisitos: Python 3.13 e Node.js 22.

### Backend

```bash
cd backend
python -m venv venv
source venv/Scripts/activate    # Git Bash no Windows
# PowerShell: .\venv\Scripts\Activate.ps1  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload
```

A API sobe em `http://127.0.0.1:8000`, com Swagger em `/docs` e verificação
de saúde em `/health`, que também informa se o SQLite local está em uso.

### Frontend

```bash
cd frontend
npm install
cp .env.example .env            # ajuste VITE_API_URL se necessário
npm run dev
```

A aplicação sobe em `http://localhost:5173`.

### Os dois de uma vez

Depois de criar o `venv` e instalar as dependências do backend:

```bash
./start.sh --local              # Git Bash, Linux ou macOS
```

### Primeiro acesso

O seed cria o administrador `admin@loja.com`, com a senha `admin123`.

> ⚠️ Essa credencial é pública, pois está no código. Não a use em um ambiente
> exposto. Novos usuários são criados por um admin em
> `POST /auth/funcionarios`.

## Configuração

As variáveis do backend ficam em `backend/.env`. A lista comentada está em
[`backend/.env.example`](backend/.env.example). As principais:

| Variável | Padrão | Para quê |
|---|---|---|
| `DATABASE_URL` | vazio (SQLite) | Conexão com o PostgreSQL |
| `ENVIRONMENT` | `development` | Em `production`, a API não sobe com o `JWT_SECRET_KEY` padrão |
| `JWT_SECRET_KEY` | valor de exemplo | Assinatura dos tokens de login |
| `CORS_ORIGINS` | `http://localhost:5173` | Origens autorizadas do frontend |
| `GROQ_API_KEY`, `GEMINI_API_KEY` | vazio | Provedores do LLM |
| `ML_CLIENT_ID`, `ML_CLIENT_SECRET`, `SERPER_API_KEY` | vazio | Fontes de preço de mercado |
| `MARGEM_MINIMA_PERCENTUAL` | `10` | Piso do preço promocional, sobre o custo |
| `MARGEM_ALVO_PERCENTUAL` | `35` | Meta de margem sobre o preço, usada em Margens e preços |
| `DESCONTO_MAXIMO_PERCENTUAL` | `70` | Teto de desconto |
| `PERMITIR_PROMOCAO_SEM_CUSTO` | `true` | Permite promover produto sem custo cadastrado |
| `ENABLE_SCHEDULER` | `false` | Limpeza a cada 15 min (promoções vencidas e pedidos abandonados) |
| `DADOS_SIMULADOS` | `true` | Habilita a simulação; use `false` com dados reais da loja |
| `SIMULATION_API_KEY` | vazio (desligado) | Chave do endpoint de simulação |
| `MQTT_ENABLED` e `MQTT_*` | desligado | Push de preços para os displays |

No frontend, a única variável é `VITE_API_URL`.

## Dados de demonstração

### Seed

O seed deriva catálogo e vendas do dataset público
[Online Retail II (UCI)](https://archive.ics.uci.edu/dataset/502/online+retail+ii),
o histórico de um atacadista de presentes do Reino Unido (2009 a 2011).
Baixe o CSV antes; o script não faz download.

```bash
cd backend
python -m app.seed --csv "caminho/online_retail_II.csv"
python -m app.seed --conferir    # apenas resume o que está no banco
```

Sem `--csv`, é usado o `CAMINHO_CSV` definido em `app/seed.py`.

> ⚠️ **O seed substitui o conteúdo do banco**, incluindo produtos, estoque,
> pedidos, histórico, sugestões, displays e usuários. Confira o banco de
> destino exibido no aviso. A leitura e a derivação acontecem antes de apagar:
> se o CSV faltar ou o processamento falhar, nada é alterado.

Com a mesma semente e o mesmo CSV, o resultado se repete. Resumo do
processamento:

- **Limpeza:** remove cancelamentos, quantidades e preços inválidos, códigos
  que não são produtos e linhas com mais de 500 unidades.
- **Recorte:** usa os 100 produtos mais vendidos e os últimos 180 dias do
  dataset, deslocados para terminar na data de hoje. Produtos sem venda no
  período ficam de fora. O deslocamento muda os dias da semana e a posição da
  sazonalidade no calendário.
- **Escala:** `FATOR_PORTE=30` reduz o volume do atacado ao de uma loja
  pequena. Pedidos são agrupados por produto e dia.
- **Preços:** converte a escala de libras para reais por um fator fixo (não é
  conversão cambial).
- **Textos:** categorias vêm de palavras-chave do nome original; os nomes em
  português estão em `app/seed_traducoes.py`.

Os parâmetros ficam no topo de `app/seed.py`, onde a metodologia completa
também está documentada.

> **Estes não são dados de uma loja real do segmento.** Quantidades e preços
> partem das vendas do dataset, mas são filtrados e reescalados. Custo,
> estoque, ponto de reposição, categorias, nomes em português e datas são
> derivados ou estimados. O custo estimado deixa a margem sobre o preço entre
> cerca de 28,6% e 33,3%; com a meta padrão de 35%, o catálogo aparece com
> margem defasada. O seed não cria promoções nem sugestões históricas. A API
> identifica a origem no campo `origem_dados` de `/analytics/resumo`.

### Simulação do dia a dia

`POST /simulacao/executar` simula as vendas e as compras de mercadoria de um
dia, para manter a demonstração em movimento. A autenticação usa o header
`X-Simulation-Key`. Sem `SIMULATION_API_KEY`, o endpoint fica desligado
(503); com `DADOS_SIMULADOS=false`, é bloqueado (403).

```bash
curl -X POST "https://SEU-BACKEND/simulacao/executar" -H "X-Simulation-Key: SUA_CHAVE"
# opcionais: ?dia=AAAA-MM-DD  ?dias=7 (retroativo, máximo 31)  ?semente=1 (repetível)
```

- **Vendas:** partem do ritmo histórico de cada produto e variam com dia da
  semana, dia de pagamento, fases de alta e baixa da loja e de cada produto,
  promoções ativas e ruído.
- **Compras:** repõem o que está com pouca cobertura e incluem atrasos,
  falhas do fornecedor, excesso de compra e variação de custo. As entradas
  recebem a marca `[simulacao]`.
- **Idempotência:** cada dia é processado uma única vez.

O workflow
[`simulacao-diaria.yml`](.github/workflows/simulacao-diaria.yml) chama o
endpoint todos os dias às 23h (Brasília) e também pode ser disparado
manualmente. Ele usa o secret `SIMULATION_API_KEY` do GitHub; em outra
instalação, ajuste a URL do backend no arquivo.

Para preencher um histórico inicial de vendas e promoções simuladas:

```bash
python -m scripts.simular_historico_vendas --dias 15
```

## Testes e avaliação

```bash
cd backend && pytest             # testes do backend, sem chamar o LLM real
cd frontend && npm run lint      # análise estática
cd frontend && npm run build     # checagem de tipos e build
```

O CI ([`ci.yml`](.github/workflows/ci.yml)) executa os testes do backend com
SQLite e o build do frontend em pushes na `main` e em pull requests, sem
precisar de segredos.

### Avaliação do LLM

```bash
cd backend
python -m scripts.avaliar_llm --dry-run                      # sem rede nem quota
python -m scripts.avaliar_llm --produtos 10 --repeticoes 5
```

O script repete os mesmos produtos em cada provedor e mede consistência dos
descontos, respostas inválidas, latência, diferenças entre Groq e Gemini,
comparação com uma referência determinística e bloqueios dos guard-rails. Os
resultados vão para `backend/scripts/resultados/` em CSV, com um JSON de
metadados (commit, modelos, hash do prompt e semente). Coletas com prompts
diferentes não são comparáveis.

## Deploy

O backend roda no **Render** e o frontend no **Vercel**. Com os dois
conectados ao repositório, cada push na `main` gera um deploy.

**Backend (Render)**

1. Em [dashboard.render.com](https://dashboard.render.com), escolha **New →
   Blueprint** e conecte o repositório. O [`render.yaml`](render.yaml)
   configura build, inicialização e healthcheck, aplica as migrations a cada
   start e liga o scheduler.
2. Preencha os segredos: `DATABASE_URL`, `JWT_SECRET_KEY` (gere uma nova com
   `python -c "import secrets; print(secrets.token_hex(32))"`),
   `CORS_ORIGINS` e as chaves dos recursos que for usar.

**Frontend (Vercel)**

1. Em [vercel.com](https://vercel.com), importe o repositório com
   `frontend` como diretório raiz (preset Vite).
2. Defina `VITE_API_URL` com a URL do backend.
3. Atualize o `CORS_ORIGINS` no Render com a URL gerada pelo Vercel.

O [`vercel.json`](frontend/vercel.json) já trata as rotas da SPA.

> No plano gratuito, o Render suspende o serviço após um período sem
> requisições. A primeira chamada seguinte demora mais, e a limpeza agendada
> só roda com o serviço ativo. As promoções vencidas também são expiradas
> antes de cada geração e por `POST /promocoes/expirar-agora`.

Como alternativa, há configuração para o Railway em `backend/Procfile` e
`backend/railway.toml`.

## Estrutura

```
backend/
  app/
    core/        # configuração, banco e segurança (JWT)
    models/      # modelos SQLAlchemy
    schemas/     # schemas Pydantic
    routers/     # endpoints FastAPI
    services/    # regras de negócio
    ai/          # regras de candidatos, LLM e preço de mercado
    jobs/        # limpeza agendada
    seed.py      # carga de dados de demonstração
  alembic/       # migrations
  scripts/       # simulação de histórico, avaliação do LLM e diagnóstico MQTT
  tests/         # testes automatizados

frontend/src/
  funcionario/   # telas e componentes do console
  components/    # componentes compartilhados
  context/       # estado global
  api/           # cliente HTTP

firmware/        # sketches ESP32 (e-paper e OLED + MQTT)
docs/            # documentação dos displays
.github/         # CI e simulação diária
```
