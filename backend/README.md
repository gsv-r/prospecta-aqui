# Backend do Prospecta Aqui

API REST que consulta empresas no Google Places Text Search e devolve os dados formatados. Faz parte do projeto Prospecta Aqui e funciona de forma independente do frontend.

## Requisitos

- Bun 1.0 ou superior.
- Chave da Places API (New) com a API ativada no Google Cloud.

## Instalação e configuração

```bash
bun install
cp .env.example .env
```

Variáveis do arquivo `.env`. `PORT` define a porta do servidor, com padrão 3000. `GOOGLE_PLACES_API_KEY` é obrigatória: sem ela o processo encerra na inicialização. `CORS_ORIGIN` lista as origens permitidas, separadas por vírgula, com padrão `http://localhost:5173`.

No Google Cloud Console, ative a Places API (New), gere uma credencial em APIs e serviços, aba Credenciais, e copie o valor para o `.env`.

## Execução

```bash
bun run dev
```

A API escuta em `http://localhost:3000` por padrão. O comando `bun run build` gera a pasta `dist`, `bun run start` executa o build, `bun run lint` roda o ESLint e `bun run format` aplica o Prettier.

## Endpoints

`GET /health` devolve `{"status":"ok"}`.

`POST /api/negocios/buscar` recebe um corpo com `segmento` e `localidade`, ambos com no mínimo 2 caracteres, e devolve uma lista de empresas. Cada item traz `id`, `nome`, `telefone`, `endereco`, `avaliacao`, `quantidadeAvaliacoes`, `site`, `googleMaps` e `possuiSite`.

```bash
curl -X POST http://localhost:3000/api/negocios/buscar \
  -H "Content-Type: application/json" \
  -d '{"segmento":"restaurante","localidade":"Barretos, SP"}'
```

A busca usa `textQuery` no formato `<segmento> em <localidade>`, página de 20 resultados e timeout de 8 segundos. Não há banco de dados nem cache. O limite é de 30 requisições por minuto por IP.

Erros possíveis: 400 para corpo inválido, 404 para rota inexistente, 429 para limite de requisições, 502 para falha na consulta externa e 504 para timeout. Corpos de erro têm o campo `erro`, e erros de validação incluem `detalhes` com campo e mensagem.

## Tecnologias

TypeScript, Express 4, Zod, Bun e Google Places API (New). As chamadas externas usam `fetch` nativo.
