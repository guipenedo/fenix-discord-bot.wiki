A configuração da aplicação é realizada em dois sítios diferentes:
* No ficheiro .env, para deployments feitos via git clone (copiar o ficheiro .env.default para .env e editá-lo)
* Nas config vars, para deployments para o heroku (Settings -> Config vars -> Reveal config vars)

## Configurações do bot
### BOT_TOKEN
Token do bot de discord. Instruções para o obter podem ser encontradas [aqui](https://github.com/guipenedo/fenix-discord-bot/wiki/Cria%C3%A7%C3%A3o-e-adi%C3%A7%C3%A3o-do-bot#criar-o-bot-e-obter-o-token).

**Nota importante:** *Qualquer pessoa com acesso ao bot token poderá controlar o vosso bot.*
### BOT_CHANNEL
ID do channel onde o bot irá postar os anúncios do Fénix. Pode ser obtido [ativando o developer mode do discord](https://discordia.me/developer-mode), indo até ao servidor onde o bot está e carregando com o botão do lado direito do rato no channel pretendido, e clicando seguidamente em _Copy ID_.
### BOT_PREFIX
O prefixo para os comandos do bot. Por exemplo, lista de comando com !help.

**Default:** !

### BOT_ANNOUNCEMENT
Formato da mensagem enviada quando há um novo anúncio do Fénix. Pode conter as seguintes tags, que serão substituídas com a informação do anúncio:
* **{course_acronym}** - acrónimo/sigla da cadeira
* **{course_name}** - nome da cadeira
* **{title}** - título do anúncio
* **{description}** - descrição/conteúdo do anúncio
* **{date}** - data do anúncio
* **{author}** - autor do anúncio (professor)
* **{link}** - link para o anúncio

**Default:**
```
**[{course_acronym}] {course_name}**
__{title}__

{description}

{date} - *{author}*

<{link}>
```
## Configurações do Fénix
### FENIX_URL
URL para a API do Fénix (o default está para a API do técnico).

**Default:** https://fenix.tecnico.ulisboa.pt/api/fenix/v1/
### FENIX_DEGREE
ID do curso/degree. Pode ser obtido em FENIX_URL/degrees (ou [aqui](https://fenix.tecnico.ulisboa.pt/api/fenix/v1/degrees/), para o técnico).

**Default:** 2761663971480 _(MeAER)_

## Configurações do feed/anúncios
### FEED_UPDATE_INTERVAL
Intervalo de tempo em segundos entre pedidos para procurar novos anúncios do Fénix.

**Default:** 30
### FEED_SEND_FIRST
Se quando o feed é adicionado pela primeira vez os anúncios anteriores devem ser enviados.

**Default:** false
## Outros
### LOCALE
Locale para mostrar as strings de tempo.

**Default:** pt

