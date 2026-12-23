# Web Currículo - Vinicius Silva do Canto

Código-fonte do meu site pessoal e currículo web, publicado em [docanto.net](https://docanto.net).

## Stack

- **Nuxt 4** (Vue 3 com `<script setup>`), gerado como site estático (`nuxt generate`)
- **Tailwind CSS 4**, com modo escuro pela classe `.dark`
- **@nuxtjs/i18n** para português e inglês
- **Lucide** (`lucide-vue-next`) para ícones
- **ESLint, Prettier, Husky e lint-staged** para qualidade de código
- **GitHub Actions** para publicar via FTP

## Estrutura

| Caminho | O que tem |
|---|---|
| `pages/` | Página principal |
| `components/` | Seções do site (Hero, Experience, Projects, Skills, Footer...) |
| `i18n/locales/pt.json` e `en.json` | Todo o texto do site, incluindo experiências e habilidades |
| `assets/` | CSS global e foto de perfil |
| `public/` | Arquivos servidos como estão (favicon, imagens) |
| `PRODUCT.md` | Briefing de design (público, tom, princípios) lido pelas ferramentas de design. Não é publicado no site. |

Para adicionar ou editar uma experiência, altere a lista `experiences` nos dois arquivos de idioma.

## Como rodar localmente

Requer Node.js 22.

```bash
git clone https://github.com/viniciusdocanto/docanto.git
cd docanto
npm install
npm run dev
```

Abra `http://localhost:3000`.

## Scripts

| Comando | Para que serve |
|---|---|
| `npm run dev` | Servidor de desenvolvimento com recarga automática |
| `npm run build` | Build de produção com servidor |
| `npm run generate` | Gera o site estático em `.output/public` (usado no deploy) |
| `npm run preview` | Testa o build localmente |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |

Antes de cada commit, o Husky roda o lint-staged nos arquivos alterados.

## Deploy

Todo push na `main` dispara `.github/workflows/ftp-deploy.yml`: instala o Node 22, roda `npm ci` e `npm run generate`, e envia `.output/public/` por FTP para a hospedagem.

## Licença

O código está sob licença MIT (ver `LICENSE`). O conteúdo em texto (experiências, biografia) e a foto são de uso exclusivo de [Vinicius Silva do Canto](https://linkedin.com/in/viniciusdocanto).
