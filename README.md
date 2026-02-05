# 🎨 Projeto 4 - Next.js + Docker

Para este exemplo, vamos criar uma aplicação **Next.js** com **TypeScript** otimizada para rodar em containers Docker. O foco é na leveza e performance, usando multi-stage builds e o modo standalone do Next.js.

Imagine que estamos criando uma aplicação web moderna com roteamento e componentes React, pronta para deployment em um container.

### O Código Integrado

A configuração envolve três partes principais: a configuração do Next.js, o Dockerfile otimizado e os comandos para rodar tudo.

**1. Configurar o Next.js (next.config.ts):**

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: 'standalone', // <--- Essencial para o Docker leve
};

export default nextConfig;

```

**2. O Dockerfile Otimizado:**

```dockerfile
# Etapa 1: Instalar dependências
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Etapa 2: Build da aplicação
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Etapa 3: Runner (Imagem final mínima)
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]

```

---

### O papel de cada componente no exemplo:

1. **Next.js (`output: 'standalone'`):** Configura o framework para gerar um arquivo de servidor otimizado que não precisa do `node_modules` gigante, reduzindo a imagem para ~100MB.
2. **Docker Multi-stage (`FROM ... AS`):** Divide o build em três etapas - instalação de dependências, build da aplicação e execução - evitando carregar ferramentas desnecessárias na imagem final.
3. **Alpine Linux:** Substitui a imagem Node padrão por uma versão extremamente leve (~5MB), economizando espaço e recursos.

### Como criar o projeto de uma vez:

Para começar um novo projeto Next.js com as melhores práticas, execute:

```bash
npx create-next-app@latest meu-projeto-light --typescript

```

Recomendamos estas opções durante a instalação:
- **ESLint:** Yes
- **Tailwind CSS:** Yes (opcional, mas leve e moderno)
- **src/ directory:** Yes (melhor organização)
- **App Router:** Yes (padrão recomendado pela Vercel)
- **Import Alias:** Yes (`@/*`)

### Como rodar com Docker:

```bash
# Construir a imagem
docker build -t nextjs-light-app .

# Rodar o container
docker run -p 3000:3000 nextjs-light-app

# Ou com limite de memória
docker run -p 3000:3000 --memory="512m" nextjs-light-app

```

### Estrutura do Projeto

| Arquivo/Pasta | Descrição |
| --- | --- |
| `src/app/` | Rotas e componentes usando App Router |
| `public/` | Arquivos estáticos (imagens, favicons) |
| `next.config.ts` | Configurações do framework |
| `Dockerfile` | Build multi-stage da aplicação |
| `.dockerignore` | Arquivos ignorados no build |

### Dica Bônus: .dockerignore

Crie esse arquivo na raiz do projeto para evitar copiar arquivos desnecessários:

```text
node_modules
.next
out
build
.git

```

<div align="center">

**[⬆ voltar ao topo](#-projeto-3---nextjs--docker)**

</div>