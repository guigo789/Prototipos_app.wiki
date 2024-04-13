## Descrição do APP
O TurismoSP vai servir como um guia de certos lugares de São Paulo para que as pessoas posssam visitar, sendo tanto pessoas de fora (estrangeiros ou pessoas que estão visitando pela 1° vez) ou para até mesmo para pessoas que ja estão vivendo em São Paulo, mas buscam lugares novos para poder passar seu tempo de lazer.

A tela inicial vai conter uma imagem no fundo da ponte estaiada em São Paulo junto do nome do aplicativo em cima, também vai contar com duas TextField, para escrever o nome e a senha do usuário, e quando escrever, vai poder enviar os dados com o botão entrar, e vai ter acesso à seu perfil, caso o usuário não tenha um perfil ainda, ele poderá se cadastrar com o botão Cadastre-se, que levará o usuário para a segunda tela.

A segunda tela vai ser uma tela de cadastro, com basicamente o mesmo design que a da primeira tela, continuando com os mesmos TextField, e mudando os botões, contendo apenas um agora, Criar conta, depois que o usuário colocar seu email e senha, ele cria sua conta e vai ser direcionado a primeira tela novamente.

Na terceira tela, vai ser a tela de seleção de tema, onde o usuário vai escolher a categoria de lugar (ou evento) que ele quer explorar, no qual essas categorias serão representadas por IconButtons, ele vai ter temas como: parques, shoppings, edifícios famosos, etc, após ele escolher qualquer um dos temas, ele vai ser direcionado para a próxima dela.

e na próxima tela, vai ser a tela do tema escolhido, onde o usuário vai ter acesso à uma "lista" de lugares contendo nome, endereço, descrição, imagem e classificação, do lugar com o determinado tema, cada tema vai ter alguns locais com a mesma categoria, no qual a tela será como um "ScrollView".

## Mapa de navegação entre telas
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/0b66950d-fc0f-4b65-bcb7-e6d9a36b60b0)

Como podemos ver, temos uma sequência de imagens um pouco "diferente", mas irei explicar, bom, primeiramente, o cliente verá a tela de login ao iniciar o APP, caso ele não tenha uma conta, ao clicar no botão "cadastre-se" e irá ser redirecionado para a tela de cadastro para poder criar a conta, logo após isso, o usuário será direcionado para a tela de login para inserir as informações da sua conta, após ter efetuado o login, aparecerá uma tela com as devidas categorias (Edifícios Famosos, Museus, Pontos Turísticos, Shoppings, Parques e Eventos), no qual serão representadas por IconButtons, Como o app está em fase inicial de desenvolvimento, por enquanto iremos exibir apenas a tela de Edifícios famosos, como mostrado na imagem acima.

## Telas da primeira versão do app (MVP)
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/132ec8db-a1e9-4714-9d8b-1f2cad0b2a64)

A nossa primeira versão terá as mesmas 4 telas utilizadas para representar a imagem anterior, pois acreditamos que com elas, já dá para ter uma noção básica de como o Aplicativo irá funcionar.

## Widgets

Image - utilizado para mover ou redimensionar as imagens que serão utilizadas.

Text - Elemento para inserir texto visual.

TextField - Um campo para que o usuário possa escrever.

ElevatedButton - elemento para criação de botões

IconButton - Botão que será representado por imagens.


### Tela de Login
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/6191d918-5b81-429f-aca5-bc311680b9b0)

imagem de fundo - Image

TurismoSP - Text ou Image

Login - Text

Email e Senha - TextField

Entrar e Cadastrar - ElevatedButton

### Tela de Cadastro
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/d3e86767-9dee-490f-8597-6637ad8080b4)

imagem de fundo - Image

TurismoSP - Text ou Image

Login - Text

Email e Senha - TextField

Criar Conta - ElevatedButton

### Tela de Seleção de Tema
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/3cacc0fb-0873-4ade-a810-98b39225104d)

imagem de fundo - Image

Seleção de Tema - Text

Icone dos eventos - IconButtons

Nome dos Eventos - Text

### Tela do Tema Escolhido
![image](https://github.com/guigo789/Prototipos_app/assets/128047894/89be4e59-6082-4e11-b6e1-a2e49661f1e4)

imagem de fundo do título - Image

Edifícios Famosos - Text

imagem do local - Image

nome do local - Text

Descrição - Text

Estrelas de avaliação - Image (Será meramente ilustrativa por um tempo).