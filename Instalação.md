* [Instalação via clone (usual)](#via-clone)
* [Instalação via deploy para o Heroku](deploy-para-o-heroku)

## Via clone
1. Instalar [Node.js](https://nodejs.org/en/)
2. Clonar repositório e instalar dependências
	```
	git clone https://github.com/guipenedo/fenix-discord-bot.git
	cd fenix-discord-bot
	npm install
	```
3. Instalar [MongoDB](https://docs.mongodb.com/manual/installation/)
4. Copiar o ficheiro *.env.default* para *.env* e preenchê-lo (ver [configuração](https://github.com/guipenedo/fenix-discord-bot/wiki/Configura%C3%A7%C3%A3o))
	```
	cp .env.default .env
	```
5. Correr o bot
	```
	npm start
	```

## Deploy para o Heroku
1. Carregar no botão abaixo

	[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/guipenedo/fenix-discord-bot)
2. Definir um nome e região
3. Preencher Config Vars (ver [configuração](https://github.com/guipenedo/fenix-discord-bot/wiki/Configura%C3%A7%C3%A3o))
4. Carregar em "Deploy app"