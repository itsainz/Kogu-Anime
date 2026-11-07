<div align="center">

# Kogu — Multiverse Gacha, Cards & RPG Bot

**Bot de Discord para invocação de cartas colecionáveis seriadas (`1/1`), economia e RPG.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Discord.js](https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.js.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Drizzle_ORM-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://orm.drizzle.team/)

[Site](https://yo-apollon.github.io/kogu/) • [Termos de Serviço](./docs/TERMS.md) • [Política de Privacidade](./docs/PRIVACY.md) • [Segurança](./SECURITY.md)

</div>

---

## O que é

Kogu transforma um servidor de Discord em um universo de cartas colecionáveis. Cada carta de alta raridade é única no servidor: quem invoca primeiro, fica com ela.

## Funcionalidades

- **Raridades com tiragem limitada**: Mítico `1/1` por servidor, Lendário até 3 cópias, Épico até 10 cópias.
- **Catálogo multiversal**: animes e mangás (AniList / Jikan), games (IGDB), cinema, séries e doramas (TMDB) e ícones da música.
- **Motor gráfico** (`@napi-rs/canvas`): renderização de cartas com molduras por raridade e variantes cosméticas.
- **Progressão**: tutorial interativo, Torre de Éter, caixas e relíquias.
- **Arena e minijogos**: duelos 1v1, captura de mascotes, `$blacktea` e `$quiz`.
- **Comandos híbridos**: prefixo (`$`) e slash commands, com i18n pt-BR e en-US.

---

## Comandos principais

| Categoria | Comandos Principais | Descrição |
| :--- | :--- | :--- |
| **Início & Tutorial** | `$tuto`, `$skiptuto`, `$fc` (`$freeclaim`), `$rt` | Guia de 5 passos, pacote inicial e carga de Pacto Livre |
| **Invocação (`Summon`)** | `$w`, `$h`, `$m`, `$wa`, `$wg`, `$wc`, `$ha`, `$hg`, `$hc`, `/roll` | Sorteio de cartas por gênero e universo com proteção anti-snipe |
| **Panteão (`Collection`)** | `$pt` (`$mm`), `$im`, `$trade`, `$give`, `$fm`, `$divorce`, `$note` | Gestão da coleção, trocas seguras e customização |
| **Economia & Torre** | `$ktower`, `$build`, `$destroy`, `$kl`, `$relics`, `$daily`, `$givekakera` | Torre de Éter (12 andares), Lootboxes Astrais, Relíquias e Daily |
| **Combate & Jogos** | `$arena`, `$slot` (`$pokemon`), `$bt` (`$blacktea`), `$quiz` | Duelos RPG por turnos, Pokéslot e jogos de palavras/trivia |
| **Lista de Desejos** | `$wish` (`$wl`), `$starwish` (`$sw`), `$wishremove` | Notificações automáticas e bônus de chance de aparição |
| **Configuração** | `$settings`, `$prefix`, `$lang`, `$gamemode`, `$setrolls`, `$disable` | Painel administrativo interativo e ajustes por servidor |

---

## Como funciona por dentro

```text
src/
├── canvas/          # Motor de renderização de cartas
├── catalog/         # Ingestão de AniList, Jikan, TMDB, IGDB e curadoria
├── config/          # Balanceamento de Gacha e validação de ambiente
├── core/            # Roteador híbrido ($prefixo + /slash), middlewares e cooldowns
├── i18n/            # Internacionalização (pt-BR e en-US)
├── infra/           # PostgreSQL (Drizzle ORM), Redis, logger e requisições seguras
├── modules/         # Domínios: summon, collection, economy, progression, wishlist, config, admin, help
└── ui/              # Componentes visuais, paginadores e embeds padronizados
```

Testes automatizados (Vitest) cobrem proteção contra SSRF, renderização do Canvas e as regras de invocação, wishlist, economia e progressão.

---

## Status e licença

Projeto em desenvolvimento ativo. Não há licença open source definida: todos os direitos reservados.
