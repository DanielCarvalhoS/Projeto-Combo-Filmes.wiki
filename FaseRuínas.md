>[!Important]
 > `Projeto:`
>- Dupla: Christian Varandas e Nicollas Lemes
>- Link da cena: [FaseRuínas](https://drive.google.com/drive/folders/1GxQgzUnqQJaYzf7Q5wHLlq-2SxpJOeVZ?usp=drive_link)

> [!NOTE]
 >- `Vídeo`: Houve uma tentativa falha de gravar o vídeo da cena pelo OBS, porém, ficou muito travado. Optamos por gravar pela tela do celular, que apesar de não possuir a mesma qualidade, daria uma noção melhor da cena rodando.

# Cena

## Descrição

A cena consiste em dois corredores com armadilhas variadas, desde lanças que saem do chão, até machados presos ao teto, ou até mesmo que balançam de um lado para o outro. No meio do caminho, como se não bastassem as armadilhas, há também algumas caixas jogadas para atrapalhar a passagem. São inofensivas, porém, irritantes. No final, um buraco no chão o leva à um último corredor, onde no fim deste, está o tesouro perdido que o personagem tanto deseja encontrar.

## Assets utilizados

`Assets`
| Nome | Foto |
| --- | --- |
| First Person Controller | ![image](https://github.com/user-attachments/assets/98ee30ba-49fe-4e86-aded-fe82cd7e5b8d) |
| Box_02 | ![image](https://github.com/user-attachments/assets/1760409a-df3f-4ddc-bdfd-369239d42e01) |
| SpikeTrapD | ![image](https://github.com/user-attachments/assets/e4215057-dd91-4355-9d5b-b0515c341300) |
| Blade01D | ![image](https://github.com/user-attachments/assets/4fedaf86-dd8d-419b-b0df-72d662eb6bd3) |
| SwingTrapD | ![image](https://github.com/user-attachments/assets/17b2336d-57ad-4f56-9a86-ce141093ddba) |
| Light_08 | ![image](https://github.com/user-attachments/assets/06206c2d-7388-4b06-a0b8-0975fa553b3b) |
| Wall_27 | ![image](https://github.com/user-attachments/assets/495cbf39-e8b9-4c08-b66b-e7237afae75f) |
| ChestTD | ![image](https://github.com/user-attachments/assets/e4b83d79-45f1-43ed-a94b-ffd695bd9c9c) |
| ChestBD | ![image](https://github.com/user-attachments/assets/d6a40cf2-d0b1-413e-9ba9-1a49b4e15b44) |

## Imagens
![image](https://github.com/user-attachments/assets/2b7ef8e8-ebb6-4a06-980a-a2d260bfc3ea)

![image](https://github.com/user-attachments/assets/daa533d7-e292-4435-8151-153f72786a40)

![image](https://github.com/user-attachments/assets/3b7d2df3-ddbe-4d70-b68a-9ee34ffc9871)

![image](https://github.com/user-attachments/assets/c66bd391-8043-424b-9e95-509cee713edb)

# Scripts

## personagemColisao

O código a seguir tem como principal função retirar as vidas do jogador (inicialmente são 3), ao entrar em contato com um obstáculo. Caso no final da fase, o jogador entre em contato com o baú, uma mensagem escrito "Objetivo concluído!" é enviada no console.

Inicialmente é criada uma classe Jogador, na qual através de um construtor de mesmo nome, daremos um valor a vida inicial do personagem (vidaInicio), essa sendo armazenada em "life". A variável do tipo Int "life" é publica para visualização, mas só pode ser alterada ao criar uma instância de Jogador, através do vidaInicio. Logo em seguida são criados os métodos "PerdeVida()" e "Derrotado()". O primeiro possui a função de retirar vidas do jogador, subtraindo-a em 1. Já o segundo possui a função de indicar que a vida do jogador é igual ou menor que 0, utilizando "return", que irá retornar o valor como false ou true.

![image](https://github.com/user-attachments/assets/be430706-71d8-407f-a350-c07767773de6)

Após criada a classe com seus atributos e métodos, o código segue para a parte da colisão. Inicialmente é criada uma variável jogador para a classe Jogador, logo em seguida sendo chamada para a instância da classe de mesmo nome, no método "Start()". Ao instanciar a classe, é indicado entre os parênteses o valor 3 para "vidaInicio"

Em seguida, vamos ao método "OnCollisionEnter", que dirá o que vai acontecer com o jogador ao entrar em colisão. Primeiramente, é imposta uma situação onde ao entrar em contato com um objeto, ele irá buscar sua Tag. Caso a Tag seja "obstaculo" (como o nome já diz, é referente aos obstáculos no cenário), ele puxará o método "PerdeVida()" usando a variável jogador, logo depois mostrando a quantidade de vidas restantes no console. Se o método "Derrotado()" for verdadeiro, o jogo irá carregar a cena novamente, reiniciando a fase. E por fim, caso a Tag seja "tesouro" (referente ao baú, o objetivo da fase), será enviada uma mensagem ao consola, dizendo "Objetivo conluído!".

![image](https://github.com/user-attachments/assets/a4780fb9-d0b3-46fc-afea-ec56443acb46)

# Scripts da asset store

Os scripts a seguir foram pegos da Asset Store, para o movimento do jogador, vindo com algumas funções de pulo, correr e agachar. Consiste em um controle do jogador em primeira pessoa. Esses scripts já prontos serão algo temporário, utilizados aqui agora pois o foco da cena não é o movimento em si, mas sim a mecânica dos obstáculos. Ao longo do projeto até a data da Mostra, possivelmente serão alterados ou até mesmo descartados, substituídos por scripts nossos. Por isso, estarão documentados aqui os três ligados ao GameObject do jogador.

## FirstPersonMovement

Este script é responsavel pela movimentação do jogador enquanto no chão, andando e correndo.

Inicialmente são criadas variáveis públicas (As quais podemos modificar os valores pelo unity depois). A variável speed indicará sua velocidade, com um valor inicial igual a 5. Logo abaixo um Header coloca um título de "Running", para separar no unity as variáveis do movimento comum, do movimento enquanto correndo. canRun retornará true ou false, indicando se o jogador poderá correr ou não. IsRunning será utilizada mais a frente, para indicar que o jogador está correndo, também retorna true ou false. RunSpeed indica a velocidade enquanto correndo, num valor float, inicialmente definido como 9 (obviamente será maior que o valor da caminhada normal). runningKey indicará a tecla Shift Esquerdo como a que ativará a corrida. E por fim, uma variável rigidbody. Em seguida, ele cria uma lista de funções que retorna float, chamada speedOverrides, será utilizada mais a frente. No método Awake, ele pega o componente do rigidbody do objeto, antes de qualquer coisa.

![image](https://github.com/user-attachments/assets/43816cb4-dd94-4dbc-81e5-a44d7a00a3f7)

Num método FixedUpdate() ele indica que a variável IsRunning será verdadeira se o jogador possuir permissão para correr, e se a tecla Shift Esquerdo for ativada. Logo abaixo cria uma variável chamada targetMovingSpeed, indicando que se IsRunning retornar verdadeiro, a variável utilizará runSpeed. Caso contrário, utilizará speed.

Em seguida, uma condição dizendo que, se speedOverrides possuir alguma função (ser maior que zero), irá acessar a última função na lista e atribuir seu valor a targetMovingSpeed.

Por último, ele utiliza GetAxis na horizontal e vertical, multiplicando pela velocidade (targetMovingSpeed). Isso se refere as teclas de movimento AWSD, ou as setas do teclado. A última linha permite que o personagem se mova fisicamente pelo cenário, indo na direção que o jogador estiver olhando.

![image](https://github.com/user-attachments/assets/2be5271c-70ae-4a2f-baf8-618d19b1e161)

A velocidade foi alterada no unity para 10, e a velocidade de corrida para o dobro.

![image](https://github.com/user-attachments/assets/41d0cb44-59a5-42e9-880b-65e4fea8a2e2)


## Jump

Este script possui a função de aplicar o pulo no personagem.

São criadas variáveis para rigidbody e a força do pulo (velocidade com que o personagem sobe no ar), e um evento jumped, que será chamado mais a frente. Em seguida, referencia uma classe groundCheck, e acima dela, mostra uma mensagem no unity, dizendo que a mesma previne que ocorra um pulo no meio do ar.

No método Void Reset(), ele pega o componente do script GroundCheck (o qual confere se o jogador está ou não no chão, para impedir o pulo no ar). E logo abaixo, no método Awake(), ele pega o componente rigidbody e o liga à variável de mesmo nome.

![image](https://github.com/user-attachments/assets/1d1048fa-65b8-4860-8fb1-b51f58e4bf45)

No método LateUpdate(), ele então confere se o jogador apertou a tecla de pulo (barra de espaço no padrão do unity), e se se ele está ou não no chão. Se as condições forem atingidas, ele aplica uma força vertical para cima, permitindo o pulo com física, multiplicando por um valor para intensidade do pulo.  E por fim, ativa o evento jumped, criado no começo do script.

![image](https://github.com/user-attachments/assets/e44b4296-7c75-4992-9c13-0a44f7d67885)

A força do pulo foi alterada no unity para 5

![image](https://github.com/user-attachments/assets/189a1f2c-fbc6-483c-9fbb-2ed13c784a40)



## Crouch

Este script é responsável pela função do personagem andar agachado.

Ele inicia definindo a tecla Ctrl Esquerdo, como a que ativará a mecânica de agachar. Logo depois, alguns títulos para organizar os elementos públicos no Inspector do unity. Primeiramente, a variável movement, usando de referência o script FirstPersonMovement, e uma variável movementSpeed com valor 2. Essas duas respectivamente, irão dizer que a velocidade será diminuída ao agachar, e então atribui uma nova velocidade ao jogador (no caso, 2).

Em seguida, ele pega o objeto que representa a cabeça/câmera do personagem, armazena sua altura original, e então dá uma nova posição para ela enquanto agachado. Novamente com títulos e mensagens organizando no Inspector do unity.

Após a cabeça, ele referencia o collider do objeto, que será ajustado, e então armazena a colisão original. Por último, cria uma propriedade IsCrouched, que retornará true ou false, podendo ser alterada apenas por essa classe. E em seguida, dois eventos que serão chamados quando o jogador agachar e levantar (CrouchStart e CrouchEnd).

![image](https://github.com/user-attachments/assets/8a749236-a871-4a40-9346-b18d629878cb)

Após declaradas as variáveis, no primeiro método Void Reset(), ele pega os componentes do script FirstPersonMovement, para o movimento. Do script Camera (o qual é responsável pela visão em primeira pessoa do jogador), para a altura da cabeça do personagem. E por último o collider do objeto, para a nova colisão.

![image](https://github.com/user-attachments/assets/eb8b0e04-2990-4f45-b9d8-68ab01f8a69e)

No método LateUpdate(), ele confere se a tecla Ctrl Esquerdo está sendo apertada, confere se o código de abaixar a cabeça foi executado. Caso não tenha, ele salva uma vez a posição original onde ela estava. Caso tenha, ele então coloca a cabeça na nova posição, enquanto agachado.

O código confere se há um collider, então garante que a sua altura original seja armazenada uma vez.

![image](https://github.com/user-attachments/assets/a74d1506-b91a-4908-8d7b-8d5dc16a8f8c)

É criada uma variável loweringAmount, que dirá o quanto o personagem vai se abaixar. Em seguida, se a altura da cabeça foi salva, ele calcula a altura original, menos a altura agachado. Caso não tenha sido salva, ele apenas diminui a altura do colisor pela metade, garantindo o funcionamento.

Logo abaixo, ajusta a altura do colisor, de forma que não seja negativa. E por último, ajeita o centro, para mantê-lo alinhado ao corpo.

Se o jogador ainda não estiver agachado, efine então IsCrouched como true, reduz a velocidade, e ativa o evento CrouchStart.

![image](https://github.com/user-attachments/assets/b685ec5e-de65-43ec-97fa-24246efdac44)

Por fim, esta parte do código cuidará da parte onde o jogador se levanta novamente.

Se ele estiver agachado, ele retorna a cabeça/câmera para a posição original. Após a câmera, ele retorna o colisor para a posição original também, alinhando seu centro novamente.

Ele então define IsCrouched como false, cancela o modificador da velocidade, fazendo-a voltar para seu estado original, e então ativa o evento de CroucnEnd, indicando o fim do estado de agachado do personagem.

![image](https://github.com/user-attachments/assets/0c594634-b41d-445d-9c36-15864b1f0098)

A velocidade de movimento enquanto agachado foi alterada para 5 no unity.

![image](https://github.com/user-attachments/assets/5a762e9b-ab38-480a-8303-140157c6f66f)

# Vídeo

https://github.com/user-attachments/assets/d647bddd-01d5-4bfb-ba87-fb44b4b4d54c

# Referências

https://assetstore.unity.com/packages/3d/environments/dungeons/dungeon-low-poly-toon-battle-arena-tower-defense-pack-109791
https://assetstore.unity.com/packages/3d/environments/dungeons/low-poly-dungeons-lite-177937
https://assetstore.unity.com/packages/tools/input-management/mini-first-person-controller-174710

# Avaliação da dupla

- Para não haver confusão na leitura: A avaliação de um integrante será escrita pelo outro, ou seja, onde estiver o nome de um, o outro integrante que escreveu.<br>
`Nicollas Lemes`: Nicollas ajudou com a codificação e me tirou muitas dúvidas durante o desenvolvimento da cena.<br>
`Christian Varandas`: