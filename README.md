# diamond-war-robo

Botão para ligar um **adversário online** no Diamond War (diamond.tapitgo.com.br) e testar as salas sem precisar de
outra pessoa. Fica num repositório público porque assim o GitHub Actions não gasta minutos. Aqui só há o botão: o
código do jogo continua no repositório privado e é baixado na hora, com uma chave só de leitura.

## Como usar

1. Aba **Actions** → **Robô online** → **Run workflow** (no celular dá pelo app do GitHub ou pelo site).
2. Escolha:
   - **Modo de jogo:** Individual (1 contra 1), Time (até 3 × 3) ou Survival (todos contra todos, de 4 a 10).
   - **Quantos para quantos:** no Time, lado do robô × outro lado (ex.: 2x2); no Survival, o total de lutadores
     (ex.: 6; se escolher 3x3, vira 6). No Individual não importa.
   - **Quantos robôs**, contando com ele. Ex.: Survival 6 com 4 robôs = ele começa quando 2 pessoas estiverem prontas
     e o servidor completa as outras 3 vagas com robôs. Com 1, ele espera a sala encher de gente.
   - O **nome** dele (Alex Rider, se não mudar) e a **força** dos robôs.
3. Confirme. Em cerca de 1 minuto a sala aparece no jogo em **Salas → Salas abertas**, com o nome escolhido. O
   código também aparece no resumo da execução.
4. Entre e toque em **"Estou pronto"**. No 1 × 1 a partida começa na hora; em Time e Survival o robô começa assim que
   todos estão prontos (vagas vazias viram robôs do servidor).

O robô aceita revanche e desliga sozinho quando você sai, se ninguém entrar em 15 minutos, ou depois de 30
minutos. Partidas contra ele não contam no ranking.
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
