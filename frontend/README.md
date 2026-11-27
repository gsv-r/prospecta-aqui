# Frontend do Prospecta Aqui

Interface web do projeto Prospecta Aqui. Hoje é uma landing page institucional com páginas de login e cadastro. Os formulários validam os campos, mas não autenticam: os dados são exibidos no console do navegador. A interface não chama a API do backend.

## Requisitos

Bun 1.0 ou superior.

## Instalação e execução

```bash
bun install
bun run dev
```

O servidor abre em `http://localhost:3000`. Para gerar o build, use `bun run build`, e para servi-lo, `bun run start`. O comando `bun run lint` roda o ESLint.

## Estrutura

As rotas ficam em `app`, com início, login e cadastro. Os componentes da landing page estão em `components/home`, os formulários em `components/login` e `components/signup`, e os componentes de interface em `components/ui`. Os schemas de validação ficam em `zod`.

## Tecnologias

Next.js 16 com App Router, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, React Hook Form, Zod e Bun.
