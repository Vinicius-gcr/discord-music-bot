# 0800 Beats

Bot de música para Discord em Python. Toca músicas do YouTube (por link ou busca) e de links do Spotify, com fila, histórico e controles por botões.

O objetivo é ser uma alternativa gratuita aos bots de música pagos: roda no seu próprio servidor e usa apenas bibliotecas abertas.

## Funcionalidades

- Reprodução de músicas do YouTube por link ou pesquisa.
- Suporte a links de músicas, álbuns e playlists do Spotify.
- Fila de reprodução e histórico de músicas.
- Pausar, retomar, avançar e voltar.
- Repetir a música atual (loop).
- Volume de 0% a 150%.
- Iniciar uma música a partir de um tempo específico.
- Barra de progresso com o tempo atual e o total.
- Botões para controlar a música direto pelo Discord.
- Comandos tradicionais (`!comando`) e Slash Commands (`/comando`).
- Fila independente para cada servidor.

## Comandos

| Comando | Função |
|---|---|
| `!play` | Tocar uma música (ou adicionar à fila) |
| `!pausar` | Pausar |
| `!retomar` | Retomar |
| `!avancar` | Pular para a próxima |
| `!voltar` | Voltar para a música anterior |
| `!loop` | Ativar ou desativar a repetição |
| `!volume` | Alterar o volume (0 a 150) |
| `!np` | Mostrar a música atual e o progresso |
| `!parar` | Parar e desconectar |

Todos os comandos também funcionam com `/`.

## Requisitos

- Python 3.10 ou superior
- [FFmpeg](https://ffmpeg.org/download.html) instalado e disponível no `PATH`

## Como executar

Clone o repositório:

```bash
git clone https://github.com/Vinicius-gcr/discord-music-bot.git
cd discord-music-bot
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Crie um bot no [Discord Developer Portal](https://discord.com/developers/applications) e copie o token. Depois defina as variáveis de ambiente:

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DISCORD_TOKEN` | Sim | Token do bot |
| `SPOTIFY_CLIENT_ID` | Não | ID da aplicação Spotify (para usar a API oficial) |
| `SPOTIFY_CLIENT_SECRET` | Não | Secret da aplicação Spotify |

Linux/macOS:

```bash
export DISCORD_TOKEN="seu_token_aqui"
python main.py
```

Windows (PowerShell):

```powershell
$env:DISCORD_TOKEN="seu_token_aqui"
python main.py
```

## Spotify

A integração com a API do Spotify é opcional. Sem as credenciais, o bot usa o endpoint público de oEmbed do Spotify para obter os dados dos links.

## Estrutura

```
main.py            # código do bot: comandos, player, fila e integração Spotify
requirements.txt   # dependências
```
