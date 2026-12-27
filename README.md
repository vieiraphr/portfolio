# Portfólio · Pedro Vieira

Meu portfólio pessoal: um site bilíngue (PT/EN) com meus projetos, minha stack e minha jornada como desenvolvedor Full Stack em formação.

**🔗 No ar em [www.vieiraphr.dev](https://www.vieiraphr.dev/pt)** · [Português](https://www.vieiraphr.dev/pt) · [English](https://www.vieiraphr.dev/en)

## O que tem no site

- **Sobre:** quem sou, com um grafo interativo de habilidades e cards para mexer: teclado e violão tocáveis, kimono de Jiu-Jitsu e livros.
- **Projetos:** os trabalhos listados abaixo, com o que aprendi em cada um.
- **Stack, Jornada e Contato:** o que uso hoje, o que estou aprendendo e como falar comigo.

### Projetos em destaque

| Projeto | Descrição | Links |
|---|---|---|
| Pokédex | Busca por nome ou número consumindo a PokéAPI | [Ver ao vivo](https://vieiraphr.github.io/pokedex.github.io/) · [Código](https://github.com/vieiraphr/pokedex.github.io) |
| Estudos Acadêmicos | Algoritmos em Python e POO em Python e JavaScript | [Código](https://github.com/vieiraphr/estudos-academicos) |
| Este portfólio | Site bilíngue em Next.js | [Ver ao vivo](https://www.vieiraphr.dev/pt) |

## Tecnologias

- [Next.js 16](https://nextjs.org) (App Router) e React 19
- TypeScript
- Tailwind CSS 4
- [Three.js](https://threejs.org), no violão 3D
- [Lenis](https://github.com/darkroomengineering/lenis), na rolagem suave
- Web Audio API, nos sons do teclado e do violão (sem arquivos de áudio)

## Detalhes de implementação

- **Dois idiomas:** a raiz (`/`) redireciona para `/en` se o navegador estiver em inglês e para `/pt` nos demais casos.
- **Movimento reduzido:** as animações respeitam a preferência `prefers-reduced-motion`.
- **Modo leve:** sem aceleração de vídeo, o site desliga os efeitos pesados e troca o violão 3D por uma versão em foto, que também toca.

## Rodar localmente

Requer Node.js 20.9 ou mais recente.

```bash
git clone https://github.com/vieiraphr/portfolio.git
cd portfolio
npm install
npm run dev
```

Abra http://localhost:3000.

| Comando | O que faz |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção (precisa de internet para baixar as fontes do Google) |
| `npm run start` | Serve a versão de produção já gerada |
| `npm run lint` | Verifica o código com o ESLint |

## Onde editar

| O quê | Arquivo |
|---|---|
| Textos em português | `src/content/pt.ts` |
| Textos em inglês | `src/content/en.ts` |
| E-mail, links, stack e links dos projetos | `src/content/index.ts` (objeto `profile`) |
| Layout das seções | `src/app/[lang]/page.tsx` |
| Cards interativos | `src/components/fun/` |
| Cores, fundo e animações | `src/app/globals.css` |
| Redirecionamento por idioma | `src/proxy.ts` |

`en.ts` usa o mesmo tipo de `pt.ts`, então o TypeScript avisa se faltar algum texto traduzido.

A pesquisa e o questionário que deram origem ao site estão em [`docs/questionario-portfolio.md`](docs/questionario-portfolio.md).

## Contato

Pedro Vieira · Curitiba/PR

[Site](https://www.vieiraphr.dev/pt) · [LinkedIn](https://www.linkedin.com/in/pedro-vieira-212046295) · [GitHub](https://github.com/vieiraphr) · [pedrovieira2705@gmail.com](mailto:pedrovieira2705@gmail.com)
