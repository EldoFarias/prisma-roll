# Prisma Roll

[![Build Android](https://github.com/EldoFarias/prisma-roll/actions/workflows/android.yml/badge.svg)](https://github.com/EldoFarias/prisma-roll/actions/workflows/android.yml) [![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-1b2446)](LICENSE) ![Android 7.0 ou superior](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white) ![Kotlin e Jetpack Compose](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)

![Prisma Roll: bola rolando por uma pista neon no céu](store/feature-graphic-1024x500.png)

Jogo casual 3D para Android. A bola rola sozinha por uma pista flutuando no céu: deslize o dedo para os lados,
desvie dos obstáculos, salte os vãos e chegue à linha de chegada sem cair.

Kotlin + Jetpack Compose + OpenGL ES 3.0, sem engine. Monetizado só com AdMob. Android 7.0 ou superior.

**[Baixar o APK de teste](https://github.com/EldoFarias/prisma-roll/releases/download/teste/PrismaRoll-teste.apk)**
(usa anúncios de teste do Google)

## O que tem

- **Fases infinitas e sempre possíveis.** Cada fase é gerada a partir do número dela, em volta de uma linha segura,
  e só é aceita se um robô consegue terminar a pista inteira (`RollLevels` + `RollBot`).
- **Pistas variadas:** rampas, quedas, escadas, vãos, pontes estreitas, pedras soltas, pista inclinada, turbo e trampolim.
- **Obstáculos:** blocos parados e deslizantes, barras giratórias, martelos e muros que sobem e descem.
- **Raspou!** Passar bem perto de um obstáculo dá pontos extras e câmera lenta.
- **Pista chefe** a cada 10 fases, mais longa e com prêmio triplo.
- **Modo sem fim** e desafio diário.
- **Loja:** 13 temas de pista, 23 bolas e 7 rastros, com desenhos feitos no shader.
- **Recompensas:** missões diárias, baú de 7 dias, roleta e 20 conquistas.
- **8 idiomas:** inglês, português, espanhol, francês, alemão, turco, indonésio e hindi.
- **Anúncios:** banner, intersticial entre partidas e vídeo premiado opcional (continuar, escudo e moedas), com tela de
  consentimento UMP para GDPR e LGPD.

## Como o código está dividido

Tudo em `app/src/main/java/com/farias/prismaroll`:

| Pasta | Conteúdo |
|---|---|
| `game/` | Regras, física e gerador de fases (`Roll.kt`, Kotlin puro, roda sem Android) e a partida em si |
| `gl/` | Renderização em OpenGL ES 3.0: malhas, shaders, temas e bolas |
| `ui/` | Telas em Jetpack Compose |
| `data/` | Progresso, missões e conquistas |
| `ads/`, `audio/`, `notify/` | AdMob e consentimento, sons e vibração, lembrete diário |

## Compilar

Com Android Studio ou pela linha de comando, com JDK 17:

```bash
./gradlew assembleDebug
```

Cada `push` na `main` também gera o APK de teste no GitHub Actions e atualiza a Release `teste`.

## Versão de produção

O AAB assinado para a Play Store é gerado quando estes valores existem em
*Settings → Secrets and variables → Actions*:

| Secret | Para quê |
|---|---|
| `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Assinar o AAB |
| `ADMOB_APP_ID`, `ADMOB_BANNER_ID`, `ADMOB_INTERSTITIAL_ID`, `ADMOB_REWARDED_ID` | IDs reais do AdMob |

O passo a passo da publicação está em [store/PUBLICAR.md](store/PUBLICAR.md).

## Licença

[MIT](LICENSE): você pode usar, modificar e distribuir o código, mantendo o crédito. O nome do jogo e o ícone identificam a versão oficial na loja; para publicar uma versão sua, use outro nome e outro ícone.

Feito por [Eldo Farias](https://github.com/EldoFarias).
