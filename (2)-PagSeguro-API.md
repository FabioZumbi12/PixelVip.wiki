# PagSeguro API usage (Not available on Sponge)

_Pagseguro is a popular payment gateway on Brazil. For this reason, this tutorial will be in portuguese._

***

**Agora seus players podem usar o "Transaction ID" do pagseguro para ativar seus VIPs ou items.**  
Basta apenas os players usarem o mesmo comando que usavam pra ativar usando a key: `/usarkey <transaction id>`

***

## Token do Pagseguro:
Primeiro gere um TOKEN no pagseguro. Gere o seu neste link (depois de fazer login no pagseguro):
https://pagseguro.uol.com.br/preferencias/integracoes.jhtml

E deixe as configurações como na imagem abaixo:
![](http://image.prntscr.com/image/38d852cb0e4942f2a80cf54bd6277ecf.jpeg)

Clique no botão Gerar Token (ou enviar por email) para pegar seu token.


***

## Configuração no plugin:
No final do arquivo de configuração vão ter essas opções:  
![](http://image.prntscr.com/image/08ea3a1e92cf4e798eeea84a68c3b27d.jpeg)  

Em `email` coloque seu email do pagseguro;  
Em `token` coloque o token que vc gerou;  
A opção `ignoreOldest` é pra prevenir que compras mais antigas do que esta data sejam ativadas novamente usando o transaction do pagseguro.  

***

## Configurando seu produto na loja
Após configurar seu email e token, agora vc precisa colocar os ids na descrição do seu produto.  
IDs são as identificações dos comandos que vc quer que rode quando o status do produto mudar para pago!
Vc pode configurar as ids na configuração do PixelVip em `commandIDs`:  
![](http://image.prntscr.com/image/cb519055c51944a5943fe1a4ace56c9c.jpeg)

Nesse exemplo temos os ids 1, 2 e 3.


***
Na sua loja, vc deve adicionar o seguinte na descrição do seu produto:  

![](http://image.prntscr.com/image/baced5477fda441fbfedb91c7d9dca4c.jpeg)  


Neste exemplo, adicionei `id:1` na descrição de um produto usando a loja virtual WooCommerce do WordPress, mas é só colocar isso no campo "Descrição" ou "Description" do seu produto na sua loja.  

Feito isso, quando o player usar o comando `/usarkey <transaction id>` e o pagamento do pedido que tem este produto incluso estiver com status de pago, vai rodar o comando das configurações em que esta o id `1`, que nosso exemplo vai rodar o comando `darvip {p} Vip1 15`.  


***

## Download da API do PagSeguro
Para tudo funcionar vc precisa baixar e configurar seu Token e Email no .jar da API do pagseguro também.  
Vc ode baixar ele deste link: [PagSeguro-2.2.0.jar](https://github.com/FabioZumbi12/PixelVip/blob/master/PixelVip-Spigot/libs/PagSeguro-2.2.1.jar?raw=true)  

Após o download:  
* Abra esse arquivo com o WinRar;
* Encontre o arquivo `pagseguro-config.properties` e abra em um editor de texto;
* Coloque seu email, token e o token do sandbox caso queira testar. O `environment` deve etsar em `production`;
* Salve o arquivo e coloque-o devolta no arquivo `.jar`, e coloque este jar na pasta `plugins` do seu servidor;

Feito isso já é pra tudo funcionar corretamente :)