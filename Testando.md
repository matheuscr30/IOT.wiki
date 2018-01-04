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
 
Os arquivos [(1)](https://gist.github.com/lucascb/77d0d7d50a947f1fefbf92379b69de25) e [(2)](https://gist.github.com/lucascb/b9d73fa355295a628e8d7bf63c0c4c64) contém várias requisições e configurações prontas para a API do Libraryfree. 
Para utilizá-los faça a importação dos arquivos em seu Postman local, altere o ambiente para ```Libraryfree```, escolha a requisição a ser enviada e em seguida pressione **Send**.
