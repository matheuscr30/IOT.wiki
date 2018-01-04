Existem três maneiras de testar a API: por linha de comando, utilizando ferramentas gráficas como **Postman** e **Advanced Rest Client**, ou utilizando da aplicação Web localizada na pasta IOT/web.

# Via linha de comando

O comando ```curl``` pode ser utilizado para enviar requisições HTTP para uma determinada URL. Sua sintaxe é a seguinte:

``` $ curl -H "Content-Type: application/json" -d '{"key": "value", "key": "value"}' -X GET/POST/PUT/DELETE -i http://localhost:3000/RESOURCE_URI ```

### Exemplos de requisições:

* Desligar o Sensor de Presença  
``` $ curl -H "Content-Type: application/json" -d '{"option": "off"}' -X POST -i http://localhost:3000/api/presenca ```

* Ligar a Lampada 1  
``` $ curl -H "Content-Type: application/json" -d '{"option": "on"}' -X POST -i http://localhost:3000/api/lampadas/0 ```

# Utilizando uma ferramenta

O [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?hl=pt-BR) é um *Web App* do Chrome que facilita o envio de requisições HTTP para testar APIs.  
 
O arquivo [(1)](https://gist.github.com/matheuscr30/b1edef464dd63deceabc7fb194ea88ef) contém várias requisições e configurações prontas para a API do IOT. 
Para utilizá-los faça a importação dos arquivos em seu Postman local, altere o ambiente para ``` IOT ```, escolha a requisição a ser enviada e em seguida pressione **Send**.

# Aplicação Web

A Aplicação Web precisa ser instalada e inicializada aonde o passo-a-passo está disponivel [aqui](https://github.com/matheuscr30/IOT/wiki/Instalação).
Depois da instalação é só acessar no http://localhost:1500 