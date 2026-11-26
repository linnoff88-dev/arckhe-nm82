ï»¿# Sistema de GestêÂ£o de Convites e Afiliados

Sistema completo para gerenciamento de convites, afiliados e cêÂ³digos promocionais.

## Tecnologias

- **Framework**: Next.js 14 (App Router)
- **Linguagem**: TypeScript
- **Banco de Dados**: PostgreSQL (Supabase)
- **ORM**: Prisma
- **AutenticaêÂ§êÂ£o**: NextAuth.js
- **UI**: React + Tailwind CSS + Radix UI
- **Monorepo**: Turborepo

## Estrutura do Projeto

```
Convites/
ê¢âÅê¢ââ¬ê¢ââ¬ apps/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ web/              # AplicaêÂ§êÂ£o Next.js principal
ê¢âÅê¢ââ¬ê¢ââ¬ packages/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ database/         # Prisma schema e migraêÂ§êÂµes
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ ui/              # Componentes compartilhados
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/             # Scripts utilitêÂ¡rios
ê¢ââê¢ââ¬ê¢ââ¬ docs/               # DocumentaêÂ§êÂ£o
```

## ConfiguraêÂ§êÂ£o Inicial

### 1. PrêÂ©-requisitos

- Node.js 18+ e npm
- Conta no Supabase (gratuita)
- Git

### 2. Clone o repositêÂ³rio

```bash
git clone <seu-repositorio>
cd Convites
```

### 3. Instale as dependêÂªncias

```bash
npm install
```

### 4. Configure as variêÂ¡veis de ambiente

#### 4.1. Configure o banco de dados

Copie o arquivo de exemplo e configure suas credenciais:

```bash
cp packages/database/.env.example packages/database/.env
```

Edite `packages/database/.env` e configure:

```env
DATABASE_URL="postgresql://..."  # Sua connection string do Supabase
```

#### 4.2. Configure a aplicaêÂ§êÂ£o web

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

Execute as migraêÂ§êÂµes do Prisma:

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

A aplicaêÂ§êÂ£o estarêÂ¡ disponêÂ­vel em `http://localhost:3000`

## Screenshots das Telas

Veja exemplos visuais do sistema:

![Tela do Sistema](./telas/photo_4918103494183553796_x.jpg)

![Dashboard](./telas/photo_4915851694369868596_w.jpg)

*Screenshots demonstrando a interface do sistema de gestêÂ£o de convites e afiliados.*

## Scripts DisponêÂ­veis

```bash
npm run dev          # Inicia o servidor de desenvolvimento
npm run build        # Build de produêÂ§êÂ£o
npm run start        # Inicia o servidor de produêÂ§êÂ£o
npm run lint         # Executa o linter
```

## SeguranêÂ§a

### Arquivos que NêÆO devem ser commitados

Os seguintes arquivos/diretêÂ³rios estêÂ£o protegidos pelo `.gitignore`:

- `reais/` - Dados sensêÂ­veis reais
- `.env` e `.env.local` - Credenciais
- `*.db` e `*.sqlite` - Bancos de dados locais
- `node_modules/` - DependêÂªncias

### Gerando Secrets

Para gerar um `NEXTAUTH_SECRET` seguro:

```bash
openssl rand -base64 32
```

## Obtendo Credenciais do Supabase

1. Acesse [https://app.supabase.com](https://app.supabase.com)
2. Selecione seu projeto
3. VêÂ¡ em **Settings** ê¢â â **API**
4. Copie:
   - **URL** ê¢â â `NEXT_PUBLIC_SUPABASE_URL`
   - **anon/public key** ê¢â â `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role key** ê¢â â `SUPABASE_SERVICE_ROLE_KEY` (ê¢Å¡Â ê¯Â¸Â Mantenha secreto!)

## Database Connection String

Para obter a connection string do Supabase:

1. Acesse **Settings** ê¢â â **Database**
2. Escolha **Connection Pooling** (recomendado para produêÂ§êÂ£o)
3. Modo: **Transaction**
4. Copie a URI que comeêÂ§a com `postgresql://`

## Contribuindo

1. Nunca commite arquivos `.env`
2. Nunca commite dados sensêÂ­veis
3. Use o arquivo `.env.example` como referêÂªncia
4. Mantenha as credenciais seguras

## LicenêÂ§a

[Especifique sua licenêÂ§a aqui]

## Suporte

Para dêÂºvidas ou problemas, abra uma issue no repositêÂ³rio.

---

Projeto  - ARCKHÉe