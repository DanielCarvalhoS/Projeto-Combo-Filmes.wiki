>[!Important]
 > `Projeto:`
>- Dupla: Christian Varandas e Nicollas Lemes
>- Link da cena: [FaseRuínas](https://drive.google.com/drive/folders/1GxQgzUnqQJaYzf7Q5wHLlq-2SxpJOeVZ?usp=drive_link)

> [!NOTE]
 >- `Vídeo`: Houve uma tentativa falha de gravar o vídeo da cena pelo OBS, porém, ficou muito travado. Optamos por gravar pela tela do celular, que apesar de não possuir a mesma qualidade, daria uma noção melhor da cena rodando.

# Cena

## Descrição

A cena consiste em dois corredores com armadilhas variadas, desde lanças que saem do chão, até machados presos ao teto, ou até mesmo que balançam de um lado para o outro. No meio do caminho, como se não bastassem as armadilhas, há também algumas caixas jogadas para atrapalhar a passagem. São inofensivas, porém, irritantes. No final, um buraco no chão o leva à um último corredor, onde no fim deste, está o tesouro perdido que o personagem tanto deseja encontrar.

Para o desenvolvimento da fase, foram utilizados assets da Assets Store e elementos do Unity. As armadilhas e obstáculos possuem colisões para afetar o jogador. O baú no final também, porém, para avançar para a fase seguinte.

## Assets utilizados

`Assets`
| Nome | Foto |
| --- | --- |
| First Person Controller | ![image](https://github.com/user-attachments/assets/d78cef4f-2114-4ede-bfed-fb8a0e6fef38) |
| Box_02 | ![image](https://github.com/user-attachments/assets/5acadd81-e651-4c8e-b0bd-0bc6eb307f82) |
| SpikeTrapD | ![image](https://github.com/user-attachments/assets/9acc8bf0-29e9-4567-950a-61e5031670c6) |
| Blade01D | ![image](https://github.com/user-attachments/assets/10cc737a-741d-4c9f-b5a4-b15288de3fbd) |
| SwingTrapD | ![image](https://github.com/user-attachments/assets/39adcd60-120c-43e4-a5e3-6b6c7988d190) |
| Light_08 | ![image](https://github.com/user-attachments/assets/82f992c1-7855-48bc-8200-23634acd84ab) |
| Wall_27 | ![image](https://github.com/user-attachments/assets/137b8c34-0b0a-4da7-a55d-3bce32f09cfc) |
| ChestTD | ![image](https://github.com/user-attachments/assets/0f2156e5-739b-408d-b238-bbfaa8549840) |
| ChestBD | ![image](https://github.com/user-attachments/assets/67f399e8-634a-4881-bad1-d38a54832541) |

# Scripts

## PersonagemColisao

A função do script para essa fase consiste em, diminuir a vida do jogador sempre que colidir com um obstáculo. O número máximo de vidas do jogador é 4.

## BarraVida

É utilizado durante a fase para diminuir o valor do Slider (barra de vida) junto da vida do jogador.

## MenuBotao

Possui sua função na tela de derrota, nos dois botões do painel, de reiniciar e voltar ao menu.

# Scripts da asset store

Os scripts a seguir foram pegos da Asset Store, para o movimento do jogador, vindo com algumas funções de pulo, correr e agachar. Consiste em um controle do jogador em primeira pessoa. Esses scripts já prontos serão algo temporário, utilizados aqui agora pois o foco da cena não é o movimento em si, mas sim a mecânica dos obstáculos. Ao longo do projeto até a data da Mostra, possivelmente serão alterados ou até mesmo descartados, substituídos por scripts nossos. Por isso, estarão documentados aqui os três ligados ao GameObject do jogador.

## FirstPersonMovement

Script responsável pela movimentação do personagem.

A velocidade foi alterada no unity para 10, e a velocidade de corrida para o dobro.

![image](https://github.com/user-attachments/assets/41d0cb44-59a5-42e9-880b-65e4fea8a2e2)


## Jump

Script responsável pelo pulo.

A força do pulo foi alterada no unity para 5

![image](https://github.com/user-attachments/assets/189a1f2c-fbc6-483c-9fbb-2ed13c784a40)

## Crouch

Script responsável pelo personagem poder agachar enquanto se movimenta.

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
`Christian Varandas`: Christian trabalhou principalmente com a parte de jogabilidade e a com a construção gráfica de cena.