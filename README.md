# Prospecta Aqui

Projeto de prospecção B2B com duas partes que funcionam de forma independente: uma landing page e uma API REST que busca empresas no Google Places por segmento e localidade. A interface ainda não consome a API.

## Funcionalidades

- Landing page responsiva com apresentação, funcionamento, públicos, planos e FAQ.
- Formulários de login e cadastro com validação. São simulados: os dados aparecem no console do navegador, sem autenticação.
- Busca de empresas por segmento e localidade, com nome, telefone, site, endereço, avaliação e link do Google Maps.
- Limite de 30 requisições por minuto por IP, validação com Zod e erros tratados em um único middleware.
- Endpoint de health check.

## Tecnologias

Frontend: Next.js 16 com App Router, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, React Hook Form, Zod e Bun.

Backend: TypeScript, Express 4, Zod, Bun e Google Places API (New), chamada com `fetch` nativo.

## Como executar

Requisitos: Bun 1.0 ou superior e uma chave da Places API (New) ativada no Google Cloud.

Backend:

```bash
cd backend
bun install
cp .env.example .env
# preencher GOOGLE_PLACES_API_KEY no .env
bun run dev
```

A API abre em `http://localhost:3000`. O `.env.example` também traz `PORT` e `CORS_ORIGIN`, com origem padrão `http://localhost:5173`.

Frontend:

```bash
cd frontend
bun install
bun run dev
```

O site abre em `http://localhost:3000`. Para rodar os dois ao mesmo tempo, mude a porta de um deles.
