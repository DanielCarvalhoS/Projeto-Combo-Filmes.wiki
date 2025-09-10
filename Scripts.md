## PersonagemColisao

```csharp

using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;



public class personagemColisao : MonoBehaviour
{

    public class Jogador
    {
        public int life { get; private set; }

        public Jogador(int vidaInicio)
        {
            life = vidaInicio;
        }

        public void PerdeVida()
        {
            life -= 1;

        }

        public bool Derrotado()
        {
            return life <= 0;
        }

    }

    private Jogador jogador;

    public barraVida barra;
    public int life = 4;
    public bool gameOver = false;
    public GameObject painelVida;
    public GameObject painelDerrota;


    void Start()
    {
        Debug.Log("rodou o start");
        jogador = new Jogador(4); //vida inicial
        barra.vidaMaxima(life);

        painelVida.SetActive(true);
        painelDerrota.SetActive(false);
    }

    void OnCollisionEnter(Collision collision)
    {

        switch (collision.gameObject.tag)
        {
            case "obstaculo":
                jogador.PerdeVida();
                barra.mudarHp(jogador.life);
                Debug.Log("Vidas restantes:" + jogador.life);

                if (jogador.Derrotado())
                {
                    //SceneManager.LoadScene("Fase 3");
                    gameOver = true;
                }
                break;

            case "tesouro":
                SceneManager.LoadScene("Fase 4");
                break;

            case "saidaF":
                gameOver = true;
                Debug.Log("colidiu!");
                Debug.Log(gameOver);
                break;

            case "saidaV":
                SceneManager.LoadScene("Fase 5");
                break;
        }

        if (gameOver)
        {
            Time.timeScale = 0f;

            GetComponent<FirstPersonMovement>().enabled = false;
            GetComponent<Jump>().enabled = false;
            GetComponent<Crouch>().enabled = false;
            GetComponentInChildren<FirstPersonLook>().enabled = false;
            GetComponentInChildren<Zoom>().enabled = false;

            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;

            mostrarTela();
        }
    }

    void mostrarTela()
    {
        painelVida.SetActive(false);
        painelDerrota.SetActive(true);
    }

}

```


- O código a seguir tem como principal função lidar com a vida, colisões e as formas de derrota do jogador, ao entrar em contato com um obstáculo ou outra condição. O Script é utilizado nas fases 3, 4 e 5.

- Inicialmente é criada uma classe Jogador, na qual através de um construtor de mesmo nome, daremos um valor a vida inicial do personagem `(vidaInicio)`, essa sendo armazenada em `"life"`. A variável do tipo `Int "life"` é publica para visualização, mas só pode ser alterada ao criar uma instância de Jogador, através do vidaInicio. Logo em seguida são criados os métodos `"PerdeVida()"` e `"Derrotado()"`. O primeiro possui a função de retirar vidas do jogador, subtraindo-a em 1. Já o segundo possui a função de indicar que a vida do jogador é igual ou menor que 0, utilizando `"return"`, que irá retornar o valor como false ou true.


- Após a criação da classe, são criadas algumas variáveis para vida, colisão, derrota e para a tela de game over. Uma variável jogador para a classe Jogador. Uma chamada barra, para chamar o script `barraVida`. Outra chamada life para vida com o valor definido como 4, a qual será utilizada pelo script da barra de vida. Uma booleana nomeada gameOver para a derrota, definida como false. E duas do tipo gameObject públicas, para a barra de vida e tela de derrota, as quais foram arrastadas pelo inspector do Unity.

- No método Start, a classe jogador é instanciada é o valor 4 é definido para life. Em seguida, chamamos o método `vidaMaxima` do script `barraVida`, utilizando life de parâmetro. Essa última serve para, como o nome diz, definir qual será o número da vida máxima do jogador no `Slider`. Por último, definimos o painel que mostra a tela de vida como verdadeiro, e o da tela de derrota como falso, para escondê-la durante a gameplay.


- Em seguida, vamos ao método `"OnCollisionEnter"`, que dirá o que vai acontecer com o jogador ao entrar em colisão. Primeiramente, é imposta uma situação onde ao entrar em contato com um objeto, ele irá buscar sua Tag. Caso a Tag seja `"obstaculo"` (como o nome já diz, é referente aos obstáculos no cenário), ele puxará o método `"PerdeVida()"` usando a variável jogador, logo depois puxando o método `mudarHp` do Script `barraVida`, o qual diminui a vida no Slider utilizando a vida do jogador como parâmetro. Se o método "Derrotado()" for verdadeiro, a variável gameOver será definida como verdadeira, funcionando para puxar a tela de derrota (Sua função será explicada ao longo do código). E por fim, caso a Tag seja "tesouro" (referente ao baú, o objetivo da fase), o jogo irá carregar a cena da próxima fase.

- Em seguida, vamos para as colisões de derrota e vitória da fase 4. Onde ao colidir com a saída falsa, nomeada com a Tag `"saidaF"`, gameOver é definida como true. Caso colida com a saída verdadeira, nomeada com a Tag `"saidaV"`, o jogo carregará a próxima e última fase.


- A próxima parte, após o switch, define o que ocorre quando a variável gameOver retorna como true. Caso ocorra o game over, `time.scale` é definido como 0 para pausar o jogo. Em seguida, os scripts de movimento, agachar, pulo, câmera e zoom são desabilitados, para que o jogador não possa interagir com o jogo enquanto a tela de derrota for mostrada. Por último, o cursor do mouse é habilitado para permitir a interação com os botões, e então o método mostrarTela é chamado.


- Finalizando o Script, o método `mostrarTela` inverte o que foi definido no método Start. Definindo o painel da barra de vida como false, e a tela de derrota como true, escondendo a vida enquanto a tela de derrota aparece.


---


## BarraVida

```csharp

using UnityEngine;
using UnityEngine.UI;

public class BarraVida : MonoBehaviour
{

    public class lifeBar
    {

        public Slider slider;

        public lifeBar(Slider s)
        {
            slider = s;
        }

        public void mudarHp(int life)
        {
            slider.value = life;
        }

        public void vidaMaxima(int life)
        {
            slider.maxValue = life;
            slider.value = life;
        }
    }

    private lifeBar barra;

    void Awake()
    {
        barra = new lifeBar(GetComponent<Slider>());
    }

    public void vidaMaxima(int life)
    {
        barra.vidaMaxima(life);
    }

    public void mudarHp(int life)
    {
        barra.mudarHp(life);
    }
}
```

- Esse é o Script que faz com que o `Slider` diminua junto da vida do jogador. É utilizado junto do `personagemColisao` nas fases 3, 4 e 5.

- No início, é criada uma variável para o Slider, com o mesmo nome. Um constructor atribui uma variável "s" para o Slider. Em seguida, o método mudarHp define que o valor do slider é igual a life. O método `vidaMaxima` define que o valor do slider é igual a life, e seu valor máximo também.


- Após a criação da classe, é criada uma variável para ela, nomeada "barra". No método Awake, criamos uma instância dessa classe. Por último, são criados dois métodos de mesmo nome que os anteriores, com a função de chamá-los através da variável barra, utilizando life como parâmetro.

---


## MenuBotao

```csharp

using UnityEngine;
using UnityEngine.SceneManagement;

public class MenuBotao : MonoBehaviour
{
    
    public void Jogar()
    {
        SceneManager.LoadScene("PrimeiraCutscene");
    }

    
    public void Sair()
    {
        Application.Quit();
        Debug.Log("Você fechou o jogo");
    }

    public void Reiniciar()
    {
        Scene currentScene = SceneManager.GetActiveScene();

        SceneManager.LoadScene(currentScene.buildIndex);

        Time.timeScale = 1f;

        GetComponent<FirstPersonMovement>().enabled = true;
        GetComponent<Jump>().enabled = true;
        GetComponent<Crouch>().enabled = true;
        GetComponentInChildren<FirstPersonLook>().enabled = true;
        GetComponentInChildren<Zoom>().enabled = true;
    }

    public void voltarMenu()
    {
        SceneManager.LoadScene("menu");

        Time.timeScale = 1f;

        GetComponent<FirstPersonMovement>().enabled = true;
        GetComponent<Jump>().enabled = true;
        GetComponent<Crouch>().enabled = true;
        GetComponentInChildren<FirstPersonLook>().enabled = true;
        GetComponentInChildren<Zoom>().enabled = true;
    }
}

```

- Script utilizado para os botões das UI em geral, é utilizado nas cenas 3, 4 e 5.

- Inicialmente, temos os botões do menu principal, sendo o de jogar e o de sair. O de jogar possui a função de carregar a primeira cena, e o de sair, fecha a aplicação.

- O botão de reiniciar funciona para qualquer cena que o método for chamado. Ele recarrega a cena aberta, e então habilita novamente todos os scripts desabilitados pela tela de derrota. Retomando também o `time.scale` para 1, fazendo com que o tempo volte ao normal.

- O botão de voltar ao menu possui exatamente a mesma função do de reiniciar, com a única diferença de que ele carrega a cena do menu.

---

# Scripts da asset store

- Os scripts a seguir foram pegos da `Asset Store`, para o movimento do jogador, vindo com algumas funções de pulo, correr e agachar. Consiste em um controle do jogador em primeira pessoa. Esses scripts já prontos serão algo temporário, utilizados aqui agora pois o foco da cena não é o movimento em si, mas sim a mecânica dos obstáculos. Ao longo do projeto até a data da Mostra, possivelmente serão alterados ou até mesmo descartados, substituídos por scripts nossos. Por isso, estarão documentados aqui os três ligados ao GameObject do jogador.

---

## FirstPersonMovement

```csharp
using System.Collections.Generic;
using UnityEngine;

public class FirstPersonMovement : MonoBehaviour
{
    public float speed = 5;

    [Header("Running")]
    public bool canRun = true;
    public bool IsRunning { get; private set; }
    public float runSpeed = 9;
    public KeyCode runningKey = KeyCode.LeftShift;

    Rigidbody rigidbody;
    /// <summary> Functions to override movement speed. Will use the last added override. </summary>
    public List<System.Func<float>> speedOverrides = new List<System.Func<float>>();



    void Awake()
    {
        // Get the rigidbody on this.
        rigidbody = GetComponent<Rigidbody>();
    }

    void FixedUpdate()
    {
        // Update IsRunning from input.
        IsRunning = canRun && Input.GetKey(runningKey);

        // Get targetMovingSpeed.
        float targetMovingSpeed = IsRunning ? runSpeed : speed;
        if (speedOverrides.Count > 0)
        {
            targetMovingSpeed = speedOverrides[speedOverrides.Count - 1]();
        }

        // Get targetVelocity from input.
        Vector2 targetVelocity =new Vector2( Input.GetAxis("Horizontal") * targetMovingSpeed, Input.GetAxis("Vertical") * targetMovingSpeed);

        // Apply movement.
        rigidbody.linearVelocity = transform.rotation * new Vector3(targetVelocity.x, rigidbody.linearVelocity.y, targetVelocity.y);
    }
}
```

- Este script é responsavel pela movimentação do jogador enquanto no chão, andando e correndo.

- Inicialmente são criadas variáveis públicas (As quais podemos modificar os valores pelo unity depois). A variável speed indicará sua velocidade, com um valor inicial igual a 5. Logo abaixo um Header coloca um título de `"Running"`, para separar no unity as variáveis do movimento comum, do movimento enquanto correndo. canRun retornará true ou false, indicando se o jogador poderá correr ou não. `IsRunning` será utilizada mais a frente, para indicar que o jogador está correndo, também retorna true ou false. `RunSpeed` indica a velocidade enquanto correndo, num valor float, inicialmente definido como 9 (obviamente será maior que o valor da caminhada normal). `runningKey` indicará a tecla Shift Esquerdo como a que ativará a corrida. E por fim, uma variável rigidbody. Em seguida, ele cria uma lista de funções que retorna float, chamada `speedOverrides`, será utilizada mais a frente. No método Awake, ele pega o componente do rigidbody do objeto, antes de qualquer coisa.


- Num método `FixedUpdate()` ele indica que a variável `IsRunning` será verdadeira se o jogador possuir permissão para correr, e se a tecla Shift Esquerdo for ativada. Logo abaixo cria uma variável chamada `targetMovingSpeed`, indicando que se `IsRunning` retornar verdadeiro, a variável utilizará `runSpeed`. Caso contrário, utilizará speed.

- Em seguida, uma condição dizendo que, se `speedOverrides` possuir alguma função (ser maior que zero), irá acessar a última função na lista e atribuir seu valor a `targetMovingSpeed`.

- Por último, ele utiliza `GetAxis` na horizontal e vertical, multiplicando pela velocidade `(targetMovingSpeed)`. Isso se refere as teclas de movimento AWSD, ou as setas do teclado. A última linha permite que o personagem se mova fisicamente pelo cenário, indo na direção que o jogador estiver olhando.


---


## Jump

```csharp

using UnityEngine;

public class Jump : MonoBehaviour
{
    Rigidbody rigidbody;
    public float jumpStrength = 2;
    public event System.Action Jumped;

    [SerializeField, Tooltip("Prevents jumping when the transform is in mid-air.")]
    GroundCheck groundCheck;


    void Reset()
    {
        // Try to get groundCheck.
        groundCheck = GetComponentInChildren<GroundCheck>();
    }

    void Awake()
    {
        // Get rigidbody.
        rigidbody = GetComponent<Rigidbody>();
    }

    void LateUpdate()
    {
        // Jump when the Jump button is pressed and we are on the ground.
        if (Input.GetButtonDown("Jump") && (!groundCheck || groundCheck.isGrounded))
        {
            rigidbody.AddForce(Vector3.up * 70 * jumpStrength);
            Jumped?.Invoke();
        }
    }
}

```
- Este script possui a função de aplicar o pulo no personagem.

- São criadas variáveis para rigidbody e a força do pulo (velocidade com que o personagem sobe no ar), e um evento jumped, que será chamado mais a frente. Em seguida, referencia uma classe `groundCheck`, e acima dela, mostra uma mensagem no unity, dizendo que a mesma previne que ocorra um pulo no meio do ar.

- No método `Void Reset()`, ele pega o componente do script `GroundCheck` (o qual confere se o jogador está ou não no chão, para impedir o pulo no ar). E logo abaixo, no método `Awake()`, ele pega o componente rigidbody e o liga à variável de mesmo nome.

- No método `LateUpdate()`, ele então confere se o jogador apertou a tecla de pulo (barra de espaço no padrão do unity), e se se ele está ou não no chão. Se as condições forem atingidas, ele aplica uma força vertical para cima, permitindo o pulo com física, multiplicando por um valor para intensidade do pulo.  E por fim, ativa o evento jumped, criado no começo do script.

---

## Crouch

```csharp
using UnityEngine;

public class Crouch : MonoBehaviour
{
    public KeyCode key = KeyCode.LeftControl;

    [Header("Slow Movement")]
    [Tooltip("Movement to slow down when crouched.")]
    public FirstPersonMovement movement;
    [Tooltip("Movement speed when crouched.")]
    public float movementSpeed = 2;

    [Header("Low Head")]
    [Tooltip("Head to lower when crouched.")]
    public Transform headToLower;
    [HideInInspector]
    public float? defaultHeadYLocalPosition;
    public float crouchYHeadPosition = 1;
    
    [Tooltip("Collider to lower when crouched.")]
    public CapsuleCollider colliderToLower;
    [HideInInspector]
    public float? defaultColliderHeight;

    public bool IsCrouched { get; private set; }
    public event System.Action CrouchStart, CrouchEnd;


    void Reset()
    {
        // Try to get components.
        movement = GetComponentInParent<FirstPersonMovement>();
        headToLower = movement.GetComponentInChildren<Camera>().transform;
        colliderToLower = movement.GetComponentInChildren<CapsuleCollider>();
    }

    void LateUpdate()
    {
        if (Input.GetKey(key))
        {
            // Enforce a low head.
            if (headToLower)
            {
                // If we don't have the defaultHeadYLocalPosition, get it now.
                if (!defaultHeadYLocalPosition.HasValue)
                {
                    defaultHeadYLocalPosition = headToLower.localPosition.y;
                }

                // Lower the head.
                headToLower.localPosition = new Vector3(headToLower.localPosition.x, crouchYHeadPosition, headToLower.localPosition.z);
            }

            // Enforce a low colliderToLower.
            if (colliderToLower)
            {
                // If we don't have the defaultColliderHeight, get it now.
                if (!defaultColliderHeight.HasValue)
                {
                    defaultColliderHeight = colliderToLower.height;
                }

                // Get lowering amount.
                float loweringAmount;
                if(defaultHeadYLocalPosition.HasValue)
                {
                    loweringAmount = defaultHeadYLocalPosition.Value - crouchYHeadPosition;
                }
                else
                {
                    loweringAmount = defaultColliderHeight.Value * .5f;
                }

                // Lower the colliderToLower.
                colliderToLower.height = Mathf.Max(defaultColliderHeight.Value - loweringAmount, 0);
                colliderToLower.center = Vector3.up * colliderToLower.height * .5f;
            }

            // Set IsCrouched state.
            if (!IsCrouched)
            {
                IsCrouched = true;
                SetSpeedOverrideActive(true);
                CrouchStart?.Invoke();
            }
        }
        else
        {
            if (IsCrouched)
            {
                // Rise the head back up.
                if (headToLower)
                {
                    headToLower.localPosition = new Vector3(headToLower.localPosition.x, defaultHeadYLocalPosition.Value, headToLower.localPosition.z);
                }

                // Reset the colliderToLower's height.
                if (colliderToLower)
                {
                    colliderToLower.height = defaultColliderHeight.Value;
                    colliderToLower.center = Vector3.up * colliderToLower.height * .5f;
                }

                // Reset IsCrouched.
                IsCrouched = false;
                SetSpeedOverrideActive(false);
                CrouchEnd?.Invoke();
            }
        }
    }


    #region Speed override.
    void SetSpeedOverrideActive(bool state)
    {
        // Stop if there is no movement component.
        if(!movement)
        {
            return;
        }

        // Update SpeedOverride.
        if (state)
        {
            // Try to add the SpeedOverride to the movement component.
            if (!movement.speedOverrides.Contains(SpeedOverride))
            {
                movement.speedOverrides.Add(SpeedOverride);
            }
        }
        else
        {
            // Try to remove the SpeedOverride from the movement component.
            if (movement.speedOverrides.Contains(SpeedOverride))
            {
                movement.speedOverrides.Remove(SpeedOverride);
            }
        }
    }

    float SpeedOverride() => movementSpeed;
    #endregion
}

```

- Este script é responsável pela função do personagem andar agachado.

- Ele inicia definindo a tecla Ctrl Esquerdo, como a que ativará a mecânica de agachar. Logo depois, alguns títulos para organizar os elementos públicos no Inspector do unity. Primeiramente, a variável movement, usando de referência o script `FirstPersonMovement`, e uma variável `movementSpeed` com valor 2. Essas duas respectivamente, irão dizer que a velocidade será diminuída ao agachar, e então atribui uma nova velocidade ao jogador (no caso, 2).

- Em seguida, ele pega o objeto que representa a cabeça/câmera do personagem, armazena sua altura original, e então dá uma nova posição para ela enquanto agachado. Novamente com títulos e mensagens organizando no Inspector do unity.

- Após a cabeça, ele referencia o collider do objeto, que será ajustado, e então armazena a colisão original. Por último, cria uma propriedade `IsCrouched`, que retornará true ou false, podendo ser alterada apenas por essa classe. E em seguida, dois eventos que serão chamados quando o jogador agachar e levantar `(CrouchStart e CrouchEnd)`.

- Após declaradas as variáveis, no primeiro método Void Reset(), ele pega os componentes do script `FirstPersonMovement`, para o movimento. Do script Camera (o qual é responsável pela visão em primeira pessoa do jogador), para a altura da cabeça do personagem. E por último o collider do objeto, para a nova colisão.

- No método `LateUpdate()`, ele confere se a tecla Ctrl Esquerdo está sendo apertada, confere se o código de abaixar a cabeça foi executado. Caso não tenha, ele salva uma vez a posição original onde ela estava. Caso tenha, ele então coloca a cabeça na nova posição, enquanto agachado.

- O código confere se há um collider, então garante que a sua altura original seja armazenada uma vez.

- É criada uma variável `loweringAmount`, que dirá o quanto o personagem vai se abaixar. Em seguida, se a altura da cabeça foi salva, ele calcula a altura original, menos a altura agachado. Caso não tenha sido salva, ele apenas diminui a altura do colisor pela metade, garantindo o funcionamento.

- Logo abaixo, ajusta a altura do colisor, de forma que não seja negativa. E por último, ajeita o centro, para mantê-lo alinhado ao corpo.

- Se o jogador ainda não estiver agachado, efine então `IsCrouched` como true, reduz a velocidade, e ativa o evento `CrouchStart`.

- Por fim, esta parte do código cuidará da parte onde o jogador se levanta novamente.

- Se ele estiver agachado, ele retorna a cabeça/câmera para a posição original. Após a câmera, ele retorna o colisor para a posição original também, alinhando seu centro novamente.

- Ele então define `IsCrouched` como false, cancela o modificador da velocidade, fazendo-a voltar para seu estado original, e então ativa o evento de `CroucnEnd`, indicando o fim do estado de agachado do personagem.


---

## StatusInimigo

```csharp

using UnityEngine;
using UnityEngine.AI;
using UnityEngine.SceneManagement;

public class StatusInimigo
{
    public float Velocidade { get; set; }
    public float AlcanceDeteccao { get; set; }
    public float AlcanceColisao { get; set; }

    private NavMeshAgent agent;

    public StatusInimigo(float velocidade, float alcanceDeteccao, float alcanceColisao, NavMeshAgent agent)
    {
        this.Velocidade = velocidade;
        this.AlcanceDeteccao = alcanceDeteccao;
        this.AlcanceColisao = alcanceColisao;
        this.agent = agent;

        this.agent.speed = Velocidade;
    }

    // Perseguir com Raycast (linha de visão)
    public void Perseguir(Transform inimigo, Transform player)
    {
        float distancia = Vector3.Distance(inimigo.position, player.position);

        if (distancia <= AlcanceDeteccao)
        {
            // Direção até o player
            Vector3 direcao = (player.position - inimigo.position).normalized;

            // Lança um Raycast do inimigo até o player
            if (Physics.Raycast(inimigo.position + Vector3.up * 1.0f, direcao, out RaycastHit hit, AlcanceDeteccao))
            {
                if (hit.collider.CompareTag("Player"))
                {
                    // Só segue se enxergar o player
                    agent.SetDestination(player.position);
                }
            }
        }
    }

    // Se encostar no player, derrota
    public void VerificarColisao(Transform inimigo, Transform player)
    {
        float distancia = Vector3.Distance(inimigo.position, player.position);

        if (distancia <= AlcanceColisao)
        {
            Debug.Log("Inimigo alcançou o player!");
            //SceneManager.LoadScene("Fase 4");
        }
    }
}

```

- Para a classe StatusInimigos, colocamos os atributos de `Velocidade`, `AlcanceDeteccao`, `AlcanceColisao` e por fim o atributo agent que irá utilizar da função NavMesh. Feito organizamos uma instância para que seja possível chamar os atributos em nossos métodos.


- A primeiro modo, vamos criar um método `Perseguir`, e este será um dos nosso principais métodos para a funcionalidade de nossa classe. Vamos colocar os  pegar os valores de distância do inimigo e do player e fazer uma função que instâncie a distância em Vector3 que funciona para dizer o quanto o inimigo está longe do player. E caso esteja no alcance de detecção o inimigo vai olhar em direção do player.

- O RayCast lança um raio invisível para verificar se há visão direta sem obstáculos. Assim o `inimigo.position + vector3.up *1.0` faz com que o raio seja lançado da altura dos olhos do inimigo, está sendo normalizada para que o raio se mantenha reto e o hit guardando o objeto atingido pelo raio (Out é uma palavra chave do C# que retorna um valor extra por uma variável de saída, então caso o raio acerte, as informações serão escritas dentro da variável hit. E caso o RayCast acerte o player, o inimigo persegue utilizando o `agent.SetDestination`.

- Por fim o método `VerificarColisao` que resumidamente mede a posição entre inimigo e player e se caso ocorra colisão, ele retorna uma mensagem no console.

---

## InimigoBase

```csharp

using UnityEngine;
using UnityEngine.AI;

public class InimigoBase : MonoBehaviour
{
    private StatusInimigo enemy;
    private NavMeshAgent agent;
    public Transform player;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();

        // Exemplo: velocidade 3, detecção 10, colisão 1.5
        enemy = new StatusInimigo(30f, 35f, 1.5f, agent);

        if (player == null)
        {
            GameObject obj = GameObject.FindGameObjectWithTag("Player");
            if (obj != null) player = obj.transform;
        }
    }

    void Update()
    {
        if (player == null) return;

        enemy.Perseguir(transform, player);
        enemy.VerificarColisao(transform, player);
    }
}

```

- Primeiro pegamos a classe `StatusInimigos` e transformamos ela no objeto enemy, referenciamos ambos `NavMeshAgent` (para movimentação NavMash) e o player para o Inimigo saber onde está o jogador. 

- Pega o `NavMeshAgent` que já está no inimigo (GetComponent) e após criamos o objeto enemy passando os atributos da classe `StatusInimigos`. Caso o player não for arrastado para o inspetor ele vai tentar achar ele pela tag "Player"

- E por fim temos a execução de todo o frame, na qual o player não existe, sai do método `return` mas caso exista ele faz o inimigo perseguir o jogador (com RayCast e NavMesh) e também checa se houve colisão.

---

## ChaoFalso

```csharp

using UnityEngine;

public class ChaoFalso : MonoBehaviour
{
    public float delay = 0.5f; // tempo antes de cair
    private Rigidbody rb;
    private Joint joint;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
        joint = GetComponent<Joint>();
    }

    void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Player"))
        {
            Invoke(nameof(SoltaChao), delay);
        }
    }

    void SoltaChao()
    {
        if (joint != null)
        {
            rb.isKinematic = false; // deixa cair
        }
    }
}

```

- Colocamos um `delay` público para seja possível editar no inspetor caso necessário, junto de um `Rigidbody` e um Joint. Começamos identificando o Rigidbody e o joint pelo `GetComponent`. Colocamos uma função que caso haja colisão, o script vai analisar se foi o objeto com a tag "Player", assim efetuando uma "agenda de execução" (Ordem dos fatores) depois do delay, usando Invoke.

- Por fim, se o chão tiver joint ele vai liberar, além de desativar o `Kinematics`, fazendo com que o objeto libere também a sua física, possibilitando que ele despenque. (O Rigidybody está marcado como Kinematic).

---


## FinalVideo 

```csharp

using UnityEngine;
using UnityEngine.Video;
using UnityEngine.SceneManagement;

public class FinalVideo : MonoBehaviour
{
    public VideoPlayer videoPlayer; 
    public string cenaMenu = "Menu"; 

    void Start()
    {
        // Quando o vídeo terminar, chama a função OnVideoEnd
        videoPlayer.loopPointReached += OnVideoEnd;
    }

    void OnVideoEnd(VideoPlayer vp)
    {
        SceneManager.LoadScene(cenaMenu); // carrega a cena do Menu
    }
}

```

- Uma String com valor default de menu logo de início, na qual começamos o script dizendo que quando o ponto de loop seja chego (final do video) ele vai rodar a função `OnVideoEnd` que vai puxar a cena que está dentro da cenaMenu.

---

