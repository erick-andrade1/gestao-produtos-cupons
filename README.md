# Gestão de Produtos e Cupons

Aplicação full stack para cadastro de produtos e aplicação de descontos, seja por percentual direto ou por cupons com regras de validade e limite de uso.

O backend é uma API REST em **Node.js + TypeScript** construída com **arquitetura hexagonal**, e o frontend é uma SPA em **React + Vite** com **TailwindCSS** e **shadcn/ui**.

---

## Funcionalidades

### Produtos

- Cadastro, edição e consulta de produtos (nome, descrição, preço e estoque)
- Listagem paginada com busca, filtro por faixa de preço, produtos com desconto, com cupom aplicado ou sem estoque, e ordenação
- Desativação (soft delete) e restauração de produtos inativos
- Aplicação de **desconto percentual direto** ao produto
- Aplicação de **desconto via cupom**
- Remoção do desconto aplicado

### Cupons

- Cadastro, edição, consulta e exclusão de cupons
- Cupons do tipo **percentual** ou **valor fixo**
- Período de validade (`valid_from` / `valid_until`)
- Cupons de **uso único** (`one_shot`) ou com **limite de usos** (`max_uses`)
- Histórico de aplicações de cupom por produto

## Regras de negócio

As regras ficam concentradas na camada de domínio (`backend/src/core`), em entidades e objetos de valor:

- **Código do cupom** é normalizado (sem acentos, sem espaços, minúsculo), deve ter de 4 a 20 caracteres alfanuméricos e não pode usar palavras reservadas (`admin`, `auth`, `null`, `undefined`).
- **Desconto percentual** deve estar entre **1% e 80%**; desconto fixo deve ser maior que zero.
- O **preço final** de um produto com cupom nunca pode ficar abaixo de **R$ 0,01**.
- Um produto só pode ter **um desconto ativo** por vez.
- A validade de um cupom não pode ultrapassar **5 anos** após a data de início.
- Ao atingir o limite de usos (ou após o primeiro uso, se for de uso único), o cupom é desativado automaticamente.
- Nome do produto: de 3 a 100 caracteres; preço entre R$ 0,01 e R$ 1.000.000,00.

## Tecnologias

| Camada   | Stack                                                                                       |
| -------- | ------------------------------------------------------------------------------------------- |
| Backend  | Node.js, TypeScript, Express, Prisma (SQLite), InversifyJS, Zod, Winston                    |
| Frontend | React 19, Vite, TypeScript, TailwindCSS, shadcn/ui, React Router, React Hook Form, Zod, TanStack Query, Axios |

## Arquitetura

```plaintext
.
├── backend/     # API REST (arquitetura hexagonal)
│   └── src/
│       ├── core/          # Domínio: entidades, objetos de valor, casos de uso, serviços e contratos
│       ├── controllers/   # Entrada HTTP
│       ├── repositories/  # Implementações dos repositórios com Prisma
│       ├── external/      # Banco de dados e validadores (Zod)
│       ├── inject/        # Módulos de injeção de dependência (InversifyJS)
│       └── routes/        # Definição das rotas
├── frontend/    # SPA em React
└── resources/   # Requisições de exemplo (.http) para a extensão REST Client
```

O domínio (`core`) não depende de framework nem de banco: os casos de uso dependem de interfaces de repositório, e as implementações concretas (Prisma) são injetadas via InversifyJS. Mais detalhes nos READMEs de cada pasta:

- [backend/README.md](backend/README.md)
- [frontend/README.md](frontend/README.md)

## Endpoints

### Produtos — `/products`

| Método   | Rota                          | Descrição                              |
| -------- | ----------------------------- | -------------------------------------- |
| `GET`    | `/products`                   | Lista produtos (paginação e filtros)   |
| `GET`    | `/products/:id`               | Busca produto por ID                   |
| `POST`   | `/products`                   | Cria produto                           |
| `PATCH`  | `/products/:id`               | Atualiza produto                       |
| `DELETE` | `/products/:id`               | Desativa produto (soft delete)         |
| `POST`   | `/products/:id/restore`       | Restaura produto inativo               |
| `POST`   | `/products/:id/discount/percent` | Aplica desconto percentual          |
| `POST`   | `/products/:id/discount/coupon`  | Aplica cupom de desconto            |
| `DELETE` | `/products/:id/discount`      | Remove o desconto do produto           |

### Cupons — `/coupons`

| Método   | Rota                 | Descrição                    |
| -------- | -------------------- | ---------------------------- |
| `GET`    | `/coupons`           | Lista todos os cupons        |
| `GET`    | `/coupons/paginate`  | Lista cupons com paginação   |
| `GET`    | `/coupons/:code`     | Busca cupom pelo código      |
| `POST`   | `/coupons`           | Cria cupom                   |
| `PUT`    | `/coupons/:code`     | Atualiza cupom               |
| `DELETE` | `/coupons/:code`     | Exclui cupom                 |

Exemplos de corpo das requisições estão em [`resources/`](resources).

## Como rodar

**Requisitos:** Node.js 18+ e npm.

### Backend

```bash
cd backend
cp .env.example .env
npm install
npx prisma generate
npm start
```

A API sobe em `http://localhost:8000` (porta configurável no `.env`). O banco SQLite já vem com cupons de exemplo para testar.

Para visualizar as tabelas:

```bash
npx prisma studio
```

### Frontend

Em outro terminal:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Acesse `http://localhost:8080`.

## Testando a API pelo VS Code

A pasta [`resources/`](resources) contém arquivos `.http` com todas as requisições da aplicação. Com a extensão [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client), dá para executá-las direto no editor, sem Postman.

## Autor

**Erick Veríssimo** — [github.com/erick-andrade1](https://github.com/erick-andrade1)
