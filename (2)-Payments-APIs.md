**Pixelvip allow your players to use the transaction ID as key to self activation.**  
  
Download the necessary API jars from this URL: [https://github.com/FabioZumbi12/PixelVip/tree/master/apis](https://github.com/FabioZumbi12/PixelVip/tree/master/apis)  

# Setup your products:

Pixelvip uses the REF or product ID number to use on activation. If the REF or id is empty, will use name/title of the item to get the "**id**".  

The id need to be like this: **910 - Vip4 King 30 days**  
If the id is on product name, need to be on first or need to have **#<id>** and this can be in any position of item name like:
* **910 Vip4 King 30 days**
* **Vip4 King 30 days #910**
* **Vip4 #910 King 30 days**

Pixelvip will get the id **910** on activation.


The **id** configuration its on file `apis.yml`:

```yml
# =============== PixelVip Payment APIs Options ================
# The configuration is commented! If you need more help or have issues, use our github:
# https://github.com/FabioZumbi12/PixelVip/wiki/(2)-Payments-APIs
# 
# Pixelvip by FabioZumbi12

apis:
  # Set this to true until you is testing the APIs.
  # In test, we will not save the transaction codes.
  # DONT FORGET TO SET THIS TO FALSE WHEN DONE YOUR TESTS!!
  in-test: false
  # Wiki: https://github.com/FabioZumbi12/PixelVip/wiki/(2)-Payments-APIs#pagseguro-brazil
  pagseguro:
    use: false
    email: 'your@email.com'
    token: 'yourtoken'
    ignoreOldest: '11/05/2017'
    debug: false
    sandbox: false
    # Define se a identificação do produto vai ser pelo ID ou pela descrição.
    # As opções são: "ID" ou "DESCRICAO"
    # ID: Iremos verificar o REF, SKU ou ID do produto
    # DESCRICAO: Iremos verificar se na descrição do produto, a primeira palavra é o id, ou se o id esta no meio da descrição iniciado com #
    # Exemplo com código de pacote do PixelVip 999: 
    #  - "999 - Vip4 Elite"
    #  - "Vip4 Elite #999"
    product-id-location: 'ID'
  # Wiki: https://github.com/FabioZumbi12/PixelVip/wiki/(2)-Payments-APIs#mercadopago
  mercadopago:
    use: false
    sandbox: false
    access-token: 'ACCESS-TOKEN'
    ignoreOldest: '11/04/2019 05:38:00'
    # Define se a identificação do produto vai ser pelo ID ou pela descrição.
    # As opções são: "ID" ou "DESCRICAO"
    # ID: Iremos verificar o REF, SKU ou ID do produto
    # DESCRICAO: Iremos verificar se na descrição do produto, a primeira palavra é o id, ou se o id esta no meio da descrição iniciado com #
    # Exemplo com código de pacote do PixelVip 999: 
    #  - "999 - Vip4 Elite"
    #  - "Vip4 Elite #999"
    product-id-location: 'ID'
  # Wiki: https://github.com/FabioZumbi12/PixelVip/wiki/(2)-Payments-APIs#paypal
  paypal:
    use: false
    sandbox: false
    username: 'username'
    password: 'password'
    signature: 'signature'
    ignoreOldest: '11/04/2019 05:38:00'
    # Define se a identificação do produto vai ser pelo ID ou pela descrição.
    # As opções são: "ID" ou "DESCRICAO"
    # ID: Iremos verificar o REF, SKU ou ID do produto
    # DESCRICAO: Iremos verificar se na descrição do produto, a primeira palavra é o id, ou se o id esta no meio da descrição iniciado com #
    # Exemplo com código de pacote do PixelVip 999: 
    #  - "999 - Vip4 Elite"
    #  - "Vip4 Elite #999"
    product-id-location: 'ID'
  commandIds:
    1: 'darvip {p} Vip1 15'
    2: 'silk give {p} iron_golem 2'
    3: 'eco give {p} 10000'
```

In the configuration path `commandIds` its where you setup the id commands reference to the product description.

# Payments Configuration:

## MercadoPago:
Get your credentials here: [https://www.mercadopago.com/mlb/account/credentials](https://www.mercadopago.com/mlb/account/credentials)  

Your clients will find the code to activation on email in this position:
![](https://image.prntscr.com/image/28huTN2lSBu9njQESNQU3Q.png)

## PayPal:
1. Go to this page: [https://www.paypal.com/businessmanage/credentials/apiAccess](https://www.paypal.com/businessmanage/credentials/apiAccess)
1. Go to botton of page and click on "**Manage API Credentials**"
1. Generate a new API credentials and get the "**API Username**", "**API Password**" and "**Signature**" (click on "**Show**" to show all)  

Your clients will find the code to activation on email in this position:
![](https://image.prntscr.com/image/krYHDpNtSBeGYIKTSs61mg.png)

## PagSeguro (Brazil):
1. Acesse a sua conta e siga os menus "**Venda Online > Configurações > Integrações**" (ou por esta url: [https://pagseguro.uol.com.br/preferencias/integracoes.jhtml](https://pagseguro.uol.com.br/preferencias/integracoes.jhtml))
1. Em "**Utilização das API's**" clique na primeira opção "**Gerar Token**"
1. Use o toquem gerado, ou se já gerou antes, envie por e-mail.
