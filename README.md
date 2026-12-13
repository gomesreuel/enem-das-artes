# ENEM das Artes

![ENEM das Artes](icons/icon-512.png)

**Trilha gamificada com 300 questões de Arte no estilo ENEM, para alunos do Ensino Médio.**

ENEM das Artes é um jogo web gratuito para revisar conteúdos de Arte (Linguagens): 3 unidades × 5 capítulos × 20 questões, com XP, moedas, sequência de acertos, vidas, conquistas e mapa de trilha. Ao final de cada etapa, o resultado do aluno é enviado automaticamente por e-mail ao(à) professor(a), via Google Forms — sem precisar de servidor próprio.

Acesse: https://gomesreuel.github.io/enem-das-artes/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25142572.svg)](https://doi.org/10.5281/zenodo.25142572)

## Instalar no celular, tablet ou computador

O ENEM das Artes funciona como app (PWA): abre em tela cheia, tem ícone próprio e funciona sem internet depois da primeira visita.

- **Android (Chrome):** abra o site e toque em **Instalar o app** no topo, ou no menu ⋮ → **Instalar app**.
- **iPhone e iPad (Safari):** abra o site, toque em **Compartilhar** → **Adicionar à Tela de Início**.
- **Computador (Chrome/Edge):** clique no ícone de instalação (⊕) na barra de endereço, ou no menu ⋮ → **Instalar ENEM das Artes**.
- Se o link foi aberto dentro do WhatsApp ou do Instagram, abra-o primeiro no navegador (Chrome ou Safari): navegadores internos não instalam apps.

## O que o app faz

- 300 questões originais de Arte, organizadas em 3 unidades e 15 capítulos, com texto-base, comando e 5 alternativas comentadas.
- Progresso, XP, moedas, vidas e conquistas salvos no navegador do aluno (não depende de login).
- Modo livre (vidas infinitas) para estudo sem pressão, e modo normal com vidas limitadas.
- Ao concluir cada etapa, o jogo identifica o aluno (nome e turma) e envia automaticamente ao(à) professor(a), por e-mail, a pontuação, a etapa concluída, o XP total, a melhor sequência de acertos e a data/hora.
- Painel do(a) professor(a) com estatísticas de uso e conquistas desbloqueadas.

## Tecnologia

Aplicativo 100% client-side (HTML, Tailwind CSS e JavaScript puro), sem back-end próprio: os dados dos alunos ficam no navegador de cada um (localStorage) e o envio de resultados usa o Google Forms como receptor gratuito.

## Como citar

Consulte o arquivo [`CITATION.cff`](CITATION.cff).
