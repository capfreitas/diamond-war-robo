# diamond-war-robo

Botão para ligar um **adversário online** no Diamond War (diamond.tapitgo.com.br) e testar as salas sem precisar de
outra pessoa. Fica num repositório público porque assim o GitHub Actions não gasta minutos. Aqui só há o botão: o
código do jogo continua no repositório privado e é baixado na hora, com uma chave só de leitura.

## Como usar

1. Aba **Actions** → **Robô online** → **Run workflow**.
2. Escolha o formato (lado do Robô × outro lado) e a força, e confirme.
3. Em uns 30 segundos a sala aparece no jogo em **Salas → Salas abertas**, com o dono **"Robô"**. O código também
   aparece no resumo da execução.
4. Entre e toque em **"Estou pronto"**. No 1 × 1 a partida começa na hora; nos times, o Robô começa assim que todos
   estão prontos (vagas vazias viram robôs do servidor).

O Robô aceita revanche e desliga sozinho quando você sai, se ninguém entrar em 5 minutos, ou depois de 30 minutos.
Só quem tem acesso de escrita a este repositório consegue apertar o botão.

## Configuração (uma vez)

O segredo **`DIAMOND_WAR_TOKEN`** precisa de uma chave do GitHub que só lê o repositório `capfreitas/Diamond-War`:

1. GitHub → foto → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** →
   **Generate new token**.
2. **Repository access**: *Only select repositories* → `capfreitas/Diamond-War`.
3. **Permissions** → **Repository permissions** → **Contents**: *Read-only* (nada mais).
4. Gere e copie a chave.
5. Neste repositório: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**, nome
   `DIAMOND_WAR_TOKEN`, cole a chave e salve.

A chave tem validade; quando vencer, gere outra e troque o segredo.
