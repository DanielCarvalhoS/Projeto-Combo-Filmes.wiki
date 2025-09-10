>[!Important]
 > `Projeto:`
>- Dupla: Christian Varandas e Daniel Carvalho
>- Link da cena: [FaseRuínas](https://drive.google.com/drive/folders/1yr5Q99pG1mSLBtnPoQPMCpjn1sDGqcQM?usp=drive_link)

---

# Cena
## Descrição

A cena é a continuação direta da cena 3. Ao pegar o tesouro, o jogador precisa sair do local, uma parede se abre ao fim do corredor. Para escapar, ele precisa passar pelo labirinto, onde existem duas saídas, uma verdadeira e outra falsa. Caso o jogador passe pela saída falsa, é fim de jogo. E obviamente, se passar pela verdadeira, passa para a próxima e última fase. Enquanto vaga pelo labirinto, esqueletos perseguem o jogador.

A fase foi desenvolvida com assets da `Assets Store`, a maioria deles reutilizados da fase 3, tendo em mente que ambas as fazes se passam no mesmo local na narrativa. Colisões foram utilizadas para as saídas falsa e verdadeira.

---

## Assets utilizados

| Nome | Foto |
| --- | --- |
| First Person Controller | ![image](https://github.com/user-attachments/assets/d78cef4f-2114-4ede-bfed-fb8a0e6fef38) |
| Light_08 | ![image](https://github.com/user-attachments/assets/82f992c1-7855-48bc-8200-23634acd84ab) |
| Wall_27 | ![image](https://github.com/user-attachments/assets/137b8c34-0b0a-4da7-a55d-3bce32f09cfc) |
| Inimigo | ![image](https://github.com/user-attachments/assets/be8cc9ca-fa49-4c1f-a10a-6bb870aef2f0) |
| SpikeTrapD | ![image](https://github.com/user-attachments/assets/fbcbef46-f180-4271-be86-836f3b47918d) 

---

# Scripts

## [PersonagemColisao](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#personagemcolisao)

A função do script consiste em, diminuir a vida do jogador sempre que colidir com um obstáculo. O número máximo de vidas do jogador é 4.

---

## [BarraVida](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#barravida)

É utilizado durante a fase para diminuir o valor do Slider (barra de vida) junto da vida do jogador.

---

## [MenuBotao](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#menubotao)

Possui sua função na tela de derrota, nos dois botões do painel, de reiniciar e voltar ao menu.

---

# Scripts da `Asset Store`

Os scripts a seguir foram pegos da `Asset Store`, para o movimento do jogador, vindo com algumas funções de pulo, correr e agachar. Consiste em um controle do jogador em primeira pessoa. Esses scripts já prontos serão algo temporário, utilizados aqui agora pois o foco da cena não é o movimento em si, mas sim a mecânica dos obstáculos. Ao longo do projeto até a data da Mostra, possivelmente serão alterados ou até mesmo descartados, substituídos por scripts nossos. Por isso, estarão documentados aqui os três ligados ao GameObject do jogador.

---

## [FirstPersonMovement](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#firstpersonmovement)

Script responsável pela movimentação do personagem.
A velocidade foi alterada no unity para 20, e a velocidade de corrida para o dobro.


<img width="318" height="158" alt="image" src="https://github.com/user-attachments/assets/a2dcfe7d-15ee-4098-9cc1-5d7599ed0154" />

---

## [Jump](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#jump)

Script responsável pelo pulo.

A força do pulo foi alterada no unity para 5

![image](https://github.com/user-attachments/assets/189a1f2c-fbc6-483c-9fbb-2ed13c784a40)

---

## [Crouch](https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts#crouch)

Script responsável pelo personagem poder agachar enquanto se movimenta.

A velocidade de movimento enquanto agachado foi alterada para 5 no unity.

![image](https://github.com/user-attachments/assets/5a762e9b-ab38-480a-8303-140157c6f66f)

---

# Vídeo


https://github.com/user-attachments/assets/9ca928ec-79d4-4086-8532-42f5a61dae9f


https://github.com/user-attachments/assets/8b7b4c5e-9601-4193-be0f-7f655abb67fa


https://github.com/user-attachments/assets/1d856c53-7669-4001-a8b1-cada87a142d4


---

# Referências

| Ideia | Links |
| --- | --- |
| Controle de personagem | [Mini-First-Person-Controller](https://assetstore.unity.com/packages/tools/input-management/mini-first-person-controller-174710) |
| Dungeon | [Low-Poly-Dungeon-Lite](https://assetstore.unity.com/packages/3d/environments/dungeons/low-poly-dungeons-lite-177937) |
| Dungeon Objetos | [Toon-Battle-Arena-Tower-Defense-Pack](https://assetstore.unity.com/packages/3d/environments/dungeons/dungeon-low-poly-toon-battle-arena-tower-defense-pack-109791) |

---


# Avaliação da dupla

`Christian Varandas`: Fiz o cenário da fase reutilizando assets da anterior, tendo em mente que fazem parte do mesmo local na narrativa. Coloquei as colisões nas saída falsa e na verdadeira, arrumando o script do personagemColisao. Para que assim, ao colidir com a saída falsa, fosse puxada a tela de derrota, e ao colidir com a verdadeira, carregasse a próxima fase. Trabalhei também na UI da tela de derrota e no código da mesma, fazendo com que o jogo pause quando esta for mostrada, e volte ao normal clicando no botão de reiniciar.
<br>
`Daniel Carvalho`: Eu efetuei o melhoramento do cenário. Fiz o script para o `Inimigo` e também para o `Joint` na qual foi utilizado para as armadilhas. Para os inimigos se movimentarem eu apliquei o NavMesh para a IA do NPC conseguir se movimentar pelas áreas específicas. Também modifiquei o ambiente, adicionando uma iluminação diferente e também colocando um "fog" para que o ambiente ficasse mais "sombrio".
<br>