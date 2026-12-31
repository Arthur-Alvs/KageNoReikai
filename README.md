<p align="center">
  <img src="screenshots/titulo.jpg" alt="Kage no Rekai — personagem diante do portão torii ao pôr do sol" width="100%">
</p>

<h1 align="center">Kage no Rekai</h1>

<p align="center">
  <img src="https://img.shields.io/badge/versão-0.11.1-blue" alt="Versão 0.11.1">
  <img src="https://img.shields.io/badge/plataforma-Windows-0078D6?logo=windows" alt="Plataforma: Windows">
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-orange" alt="Status: em desenvolvimento">
  <img src="https://img.shields.io/badge/engine-Godot-478CBF?logo=godotengine&logoColor=white" alt="Engine: Godot">
</p>

<p align="center">
  Jogo de ação em que o combate gira em torno do <strong>parry</strong>: aparar no momento
  certo atordoa os inimigos e abre espaço para o contra-ataque. Explore,
  enfrente chefes e evolua nas pedras de descanso.
</p>

> **Versão atual: 0.11.1 (Windows)** — parry, dash e a troca com o tronco.

## Capturas de tela

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/exploracao-neve.jpg" alt="Exploração na região nevada">
      <br><em>Exploração — região nevada</em>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/chefe-guardiao.jpg" alt="Luta contra o chefe Guardião do Limiar">
      <br><em>Chefe — Guardião do Limiar</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/chefes-shoji.jpg" alt="Luta contra as chefes As Que Voltaram atrás da porta de shoji rompida">
      <br><em>Chefes — As Que Voltaram</em>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/buda-quebrado.jpg" alt="O Buda colossal com o selo rompido, entre plataformas flutuantes">
      <br><em>O selo rompido</em>
    </td>
  </tr>
</table>

## Como jogar

1. Baixe o arquivo `KageNoReikai_v0.11.1_Windows.zip` na
   [página de Releases](https://github.com/Arthur-Alvs/KageNoReikai/releases).
2. Extraia tudo em uma pasta.
3. Abra `KageNoReikai.exe`.

O jogo abre em tela cheia (`F11` alterna para janela). Como o executável não
tem assinatura digital, o Windows pode avisar que o aplicativo não é
reconhecido: clique em **Mais informações > Executar assim mesmo**.

## Controles

| Tecla | Ação |
| --- | --- |
| `A` / `D` | Andar |
| `Espaço` | Pular |
| `Shift` | Dash (gasta energia; segure para correr) |
| `J` | Golpe leve |
| `K` | Golpe pesado |
| `Q` | Parry (aparar) |
| `R` | Sacar ou guardar a katana |
| `E` | Interagir (descansar, entrar, destrancar, examinar) |
| `Tab` | Tela do personagem |
| `F10` | Começar do zero (recomeçar a história) |

## O combate

- Não existe mais postura: o **parry certo atordoa** os inimigos comuns, e o
  golpe leve logo depois sai mais forte.
- O dash corta qualquer parte do seu ataque e gasta um pouco de energia
  (a barra azul). Até o risco da barra azul a energia volta sozinha; daí para
  cima, só acertando e aparando.
- O chefe fica atordoado por pouco tempo depois de levar um certo dano, e o
  corpo dele é sólido — só o dash passa por ele.
- Nos chefes, o parry só evita o dano: o ataque continua.
- Quando aparece o **ideograma vermelho** acima da cabeça do chefe, o golpe
  é pesado e não dá para aparar. Use o dash ou o pulo.
- No **Bosque dos Troncos Altos**, o inimigo vencido deixa um tronco no lugar
  e volta pelas suas costas com outra barra de vida.

## Habilidades

- **Onda de lâmina** — na laje que brilha em azul, no vilarejo. Segure `K`
  para lançar.
- **Cortes da bainha** — ao vencer o primeiro chefe, o **Guardião do Limiar**.
- **Queda da lua**, **Sombra do passado** e **Corte mundial** virão dos
  próximos chefes. Para experimentar todas agora, aperte `F6`:
  - Queda da lua: `K` no ar
  - Sombra do passado: `S` + `K`
  - Corte mundial: segure `Q` e solte na hora do golpe inimigo
  - Cortes da bainha: acerte três dashes com corte (`Shift` + `J`) e depois
    aperte `R`

## Evolução e história

- Evolua nas **pedras de descanso**: aperte `E` para descansar e `E` de novo
  para evoluir.
- Para começar do zero, aperte `F10` na primeira vez (em casa).
- Nas conversas, `E` continua, `A`/`D` escolhe a resposta e `Esc` pula
  (nunca pula uma escolha).
- O jogo salva nas pedras de descanso, ao evoluir e depois do chefe.

## Atalhos de teste

| Tecla | Função |
| --- | --- |
| `F1` | Mostra os comandos |
| `F2` | Menos efeitos |
| `F4` | Enche a energia |
| `F6` | Libera tudo e dá 1000 cinzas |
| `F7` | Vai direto ao chefe |
| `F8` | Arena de treino |
| `F10` | Recomeça do zero |
| `2` | Rompe ou restaura a região |

## Status

Jogo em desenvolvimento ativo. Esta página reúne a versão pública mais
recente (build Windows); novas versões serão publicadas como Releases.
