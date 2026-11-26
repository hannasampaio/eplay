# 🎮 EPLAY — Loja de videojogos

Frontend de uma **loja online de videojogos**: destaque do dia, promoções, lançamentos e categorias, página de detalhe de cada jogo com galeria, carrinho de compras e checkout com validação de formulários. Os dados vêm de uma API REST.

🔗 **Demo:** [eplay-mocha.vercel.app](https://eplay-mocha.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat&logo=redux&logoColor=white)
![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=flat&logo=styledcomponents&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

![Página inicial](screenshots/home.jpg)

---

## 📸 Ecrãs

| Página do jogo | Carrinho |
|---|---|
| ![Página do jogo](screenshots/produto.jpg) | ![Carrinho](screenshots/carrinho.jpg) |

| Checkout |
|---|
| ![Checkout](screenshots/checkout.jpg) |

## ✨ Funcionalidades

- Página inicial com **destaque do dia**, **promoções** e **em breve**
- Página de **categorias** (Ação, Desporto, Simulação, Luta, RPG)
- Página de **detalhe do jogo** com descrição, ficha técnica e galeria de imagens e vídeos
- **Carrinho lateral**: adicionar e remover jogos, total e número de itens
- **Checkout** com dados de cobrança, entrega digital e pagamento (boleto ou cartão de crédito)
- Validação de formulários com **Formik + Yup** e máscaras nos campos (CPF, cartão, validade)
- Envio da encomenda para a API (POST) e confirmação do pedido
- Loaders durante o carregamento e **menu responsivo** para telemóvel

## 🛠️ Tecnologias

| Área | Tecnologia |
|---|---|
| Base | React 18 + TypeScript |
| Estado global | Redux Toolkit |
| Pedidos à API | RTK Query |
| Rotas | React Router, React Router Hash Link |
| Formulários | Formik + Yup, react-input-mask |
| Estilos | Styled Components |
| Deploy | Vercel |

## 🔌 API

Os dados vêm de `https://api-ebac.vercel.app/api/eplay`:

| Método | Endpoint | Utilização |
|---|---|---|
| GET | `/destaque` | Jogo em destaque |
| GET | `/promocoes` · `/em-breve` | Listas da página inicial |
| GET | `/acao` · `/esportes` · `/simulacao` · `/luta` · `/rpg` | Jogos por categoria |
| GET | `/jogos/:id` | Detalhe do jogo |
| POST | `/checkout` | Envio da encomenda |

## 📁 Estrutura

```
src/
├── components/   # Header, Banner, Card, ProductsList, Gallery, Cart, Footer…
├── pages/        # Home, Categories, Product, Checkout
├── services/     # API com RTK Query
├── store/        # Store Redux e slice do carrinho
├── utils/        # Formatação de preços e totais
└── routes.tsx    # Rotas da aplicação
```

## ▶️ Como executar

```bash
git clone https://github.com/hannasampaio/eplay.git
cd eplay
npm install
npm start
```

## 📚 Contexto

Projeto desenvolvido no âmbito da formação **Full Stack Java da EBAC**, a partir de um repositório base fornecido no curso.

---

Desenvolvido por **Hanna Sampaio** · [LinkedIn](https://www.linkedin.com/in/hannasampaio7/) · [GitHub](https://github.com/hannasampaio)
