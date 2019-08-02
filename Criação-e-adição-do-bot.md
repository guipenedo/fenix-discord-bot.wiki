Para utilizar a app é necessário criar um bot de discord e adicioná-lo ao servidor onde se pretende que este corra.

## Criar o bot e obter o token
1. Ir a https://discordapp.com/developers/applications/
2. Carregar em _New Application_
3. Escolher um nome para a aplicação (isto não é o nome do bot)
4. Ir ao tab _Bot_ (painel da esquerda)
5. Carregar em _Add bot_ e confirmar a criação do bot
6. Escolher um nome, um avatar (opcional), e garantir que as duas opções (público e oauth grant) estão desativadas
7. Guardar as alterações
8. Por baixo de _Token_, carregar em _Copy_, e guardar o token.

**Nota importante:** *Qualquer pessoa com acesso ao bot token poderá controlar o vosso bot.*

## Adicionar o bot ao servidor
1. Ir a https://discordapp.com/developers/applications/
2. Selecionar a aplicação que contém o bot
3. Substituir o _CLIENTID_ no link abaixo pelo presente nessa página 
	```
	https://discordapp.com/oauth2/authorize?client_id=CLIENTID&scope=bot
	```
4. Navegar até ao URL com _CLIENTID_ substituído e adicionar o bot ao server pretendido.