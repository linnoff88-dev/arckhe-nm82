# Sistema de GestÃ£o de Convites e Afiliados

Sistema completo para gerenciamento de convites, afiliados e cÃ³digos promocionais.

## Tecnologias

- **Framework**: Next.js 14 (App Router)
- **Linguagem**: TypeScript
- **Banco de Dados**: PostgreSQL (Supabase)
- **ORM**: Prisma
- **AutenticaÃ§Ã£o**: NextAuth.js
- **UI**: React + Tailwind CSS + Radix UI
- **Monorepo**: Turborepo

## Estrutura do Projeto

```
Convites/
â”œâ”€â”€ apps/
â”‚   â””â”€â”€ web/              # AplicaÃ§Ã£o Next.js principal
â”œâ”€â”€ packages/
â”‚   â”œâ”€â”€ database/         # Prisma schema e migraÃ§Ãµes
â”‚   â””â”€â”€ ui/              # Componentes compartilhados
â”œâ”€â”€ scripts/             # Scripts utilitÃ¡rios
â””â”€â”€ docs/               # DocumentaÃ§Ã£o
```

## ConfiguraÃ§Ã£o Inicial

### 1. PrÃ©-requisitos

- Node.js 18+ e npm
- Conta no Supabase (gratuita)
- Git

### 2. Clone o repositÃ³rio

```bash
git clone <seu-repositorio>
cd Convites
```

### 3. Instale as dependÃªncias

```bash
npm install
```

### 4. Configure as variÃ¡veis de ambiente

#### 4.1. Configure o banco de dados

Copie o arquivo de exemplo e configure suas credenciais:

```bash
cp packages/database/.env.example packages/database/.env
```

Edite `packages/database/.env` e configure:

```env
DATABASE_URL="postgresql://..."  # Sua connection string do Supabase
```

#### 4.2. Configure a aplicaÃ§Ã£o web

```bash
cp apps/web/.env.example apps/web/.env
```

Edite `apps/web/.env` e configure:

```env
# Supabase (obtenha em: https://app.supabase.com/project/YOUR_PROJECT/settings/api)
NEXT_PUBLIC_SUPABASE_URL="https://seu-projeto.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="sua-anon-key"
SUPABASE_SERVICE_ROLE_KEY="sua-service-role-key"

# NextAuth Secret (gere com: openssl rand -base64 32)
NEXTAUTH_SECRET="seu-secret-gerado"

# URLs
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 5. Configure o banco de dados

Execute as migraÃ§Ãµes do Prisma:

```bash
cd packages/database
npx prisma migrate deploy
npx prisma generate
```

### 6. Execute o projeto

Volte para a raiz e execute:

```bash
npm run dev
```

A aplicaÃ§Ã£o estarÃ¡ disponÃ­vel em `http://localhost:3000`

## Screenshots das Telas

Veja exemplos visuais do sistema:

![Tela do Sistema](./telas/photo_4918103494183553796_x.jpg)

![Dashboard](./telas/photo_4915851694369868596_w.jpg)

*Screenshots demonstrando a interface do sistema de gestÃ£o de convites e afiliados.*

## Scripts DisponÃ­veis

```bash
npm run dev          # Inicia o servidor de desenvolvimento
npm run build        # Build de produÃ§Ã£o
npm run start        # Inicia o servidor de produÃ§Ã£o
npm run lint         # Executa o linter
```

## SeguranÃ§a

### Arquivos que NÃƒO devem ser commitados

Os seguintes arquivos/diretÃ³rios estÃ£o protegidos pelo `.gitignore`:

- `reais/` - Dados sensÃ­veis reais
- `.env` e `.env.local` - Credenciais
- `*.db` e `*.sqlite` - Bancos de dados locais
- `node_modules/` - DependÃªncias

### Gerando Secrets

Para gerar um `NEXTAUTH_SECRET` seguro:

```bash
openssl rand -base64 32
```

## Obtendo Credenciais do Supabase

1. Acesse [https://app.supabase.com](https://app.supabase.com)
2. Selecione seu projeto
3. VÃ¡ em **Settings** â†’ **API**
4. Copie:
   - **URL** â†’ `NEXT_PUBLIC_SUPABASE_URL`
   - **anon/public key** â†’ `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role key** â†’ `SUPABASE_SERVICE_ROLE_KEY` (âš ï¸ Mantenha secreto!)

## Database Connection String

Para obter a connection string do Supabase:

1. Acesse **Settings** â†’ **Database**
2. Escolha **Connection Pooling** (recomendado para produÃ§Ã£o)
3. Modo: **Transaction**
4. Copie a URI que comeÃ§a com `postgresql://`

## Contribuindo

1. Nunca commite arquivos `.env`
2. Nunca commite dados sensÃ­veis
3. Use o arquivo `.env.example` como referÃªncia
4. Mantenha as credenciais seguras

## LicenÃ§a

[Especifique sua licenÃ§a aqui]

## Suporte

Para dÃºvidas ou problemas, abra uma issue no repositÃ³rio.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe