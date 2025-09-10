>[!Important]
 > `Dupla:`
>- Daniel Carvalho
>- Gabriel Barbosa
>- LINK DA CENA: [FaseCarro](https://drive.google.com/drive/folders/1F7xRVs-3EAE4ORgSiO7XcHsLwjEoci6Z?usp=drive_link)
>- Video: https://youtu.be/v_Q5pW5iBPA

# Cena

O jogador irá controlar o carro e passará por pedras que estão na estrada, caso o jogador acerte alguma delas, irá aparecer a tela de game over, mas caso ele passe da fase (ou chegue no limite estabelecido) irá aparecer uma tela que indica que o jogo ainda está em desenvolvimento. <br>
A cena ainda irá passar por aprimorações até a versão final.

## Jogabilidade

O jogador precisa desviar dos obstáculos que estão no meio da pista, para isso ele precisa apenas usar as teclas A e D ou as setas para direita e esquerda.

## Assets Utilizados

Decidimos usar assets que ajudem a simular um cenário de deserto, como cactos, pedras, plano com morros e textura de areia, postes de madeira, plano com textura de estrada.

### Fotos assets

| Objeto | Imagem |
| --- | --- |
| Obstáculo | ![image](https://github.com/user-attachments/assets/fec0fac7-5619-4c58-9e5a-cd5ffdce8ccf)
| Carro | ![image](https://github.com/user-attachments/assets/fa0e6f07-70f0-4ff8-bbd1-b772ffd54965)
| Chão e Estrada | ![image](https://github.com/user-attachments/assets/0d28b57a-a481-4190-8c30-5a3597d77b86)
| Templo | ![Templo](https://github.com/user-attachments/assets/5a90f682-09e5-4b13-940e-98e11cc39ea1)


# Scripts
## Classe Carro
```csharp

 public class Carro
 {


    public float velocidade { get; set; }
    public float velocidadehorizontal { get; set; }
    public float limitedireita { get; set; }
    public float limiteequerda { get; set; }

    public Carro(float velocidade, float velocidadehorizontal, float limitedireita, float limiteequerda)
    {
        this.velocidade = velocidade;
        this.velocidadehorizontal = velocidadehorizontal;
        this.limitedireita = limitedireita;
        this.limiteequerda = limiteequerda;
    }
 }

```

- Define os atributos e suas variáveis no objeto

`{ get; set; }:` Controlam o acesso e modificação de atributos privados de uma classe.<br>
`public Carro():` Pega os atributos e transferir as informações para outro script.<br>
`this.` Instanciar as informações

## Classe Geração
```csharp
public class Geracao
{
    public int  posz { get; set; }
    public bool criarsegmento { get; set; }

    public Geracao(int posz, bool criarsegmento)
    {
        this.posz = posz;
        this.criarsegmento = criarsegmento;

    }
}
```
- Define os atributos e suas variáveis no objeto

`{ get; set; }:` Controlam o acesso e modificação de atributos privados de uma classe.<br>
`public Geracao():` Pega os atributos e transferir as informações para outro script.<br>
`this.` Instanciar as informações

## Movimentação
```csharp
public class MOVIMENTO : MonoBehaviour
{
    public Carro car = new Carro(10f, 6f, 5f, -0.5f);
   
    void Start()
    {
        Time.timeScale = 1f;
    }
    void Update()
    {
        if (Time.timeScale == 1f)
        {
            movimento();
        }
       
    }
    public void movimento()
    {
        transform.Translate(Vector3.forward * Time.deltaTime * car.velocidade, Space.World);

        if (Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.LeftArrow))
        {
            if (this.gameObject.transform.position.x > car.limiteequerda)
            {
                transform.Translate(Vector3.left * Time.deltaTime * car.velocidadehorizontal);
            }
        }
        if (Input.GetKey(KeyCode.D) || Input.GetKey(KeyCode.RightArrow))
        {
            if (this.gameObject.transform.position.x < car.limitedireita)
            {
                transform.Translate(Vector3.right * Time.deltaTime * car.velocidadehorizontal);
            }
        }
    }
}
```
- Instancia o objeto car e define os valores dos atributos.
- No `Start` o Time.timescale estará em 1, isso serve para quando o jogador reiniciar a fase, o jogo voltará a funcionar normalmente.
- No `Uptade` caso o Time.timescale seja 1, irá chamar a função `movimento`.
- Na função `movimento` irá definir que o jogador sempre seguirá para frente no `transform.Translate`, depois é definido que caso a tecla A (ou a seta para esquerda) seja apertada e enquanto sua posição x seja maior que o limite imposto, o carro irá para a esquerda. E quando a tecla D (ou a seta para direita) seja apertada e enquanto sua posição x seja menor que o limite imposto, o carro irá para a direita

`new Carro()` Chama o objeto carro (da classe Carro) e define valores em seus atributos <br>
`Time.timeScale` Define a continuidade do jogo, caso seja 1 o jogo funciona normalmente, caso seja 0 o jogo irá congelar


## Mapa
```csharp
public class MAPA : MonoBehaviour
{
    public GameObject[] segmento;
    int segmentoNum;
    public Geracao mapa = new Geracao(60, false);

    void Start()
    {
        Time.timeScale = 1f;
    }

    // Update is called once per frame
    void Update()
    {
        if (Time.timeScale == 1f)
        {
            if (mapa.criarsegmento == false)
            {
                mapa.criarsegmento = true;
                StartCoroutine(Gerasegmentos());
            }
        }
        
    }

    IEnumerator Gerasegmentos()
    {
        Instantiate(segmento[segmentoNum], new Vector3(-5,-22 ,mapa.posz), Quaternion.identity);
        segmentoNum = Random.Range(0, 2);
        mapa.posz += 30;
        yield return new WaitForSeconds(1);
        mapa.criarsegmento=false;
    }
}
```
- Instancia o objeto mapa e define os valores dos atributos. <br>
- No `Start` o Time.timescale estará em 1, isso serve para quando o jogador reiniciar a fase, o jogo voltará a funcionar normalmente.<br>
- No `Uptade` caso o Time.timescale seja 1, irá gerar os mapas infinitamente
- Na função `Gerasegmentos()` é instanciado o GameObject segmento, que será escolhido aleatóriamente entre 2 GameObjects, sua posição em Vector3 + a posição z do mapa e mantendo a posição de sua rotação. Depois ele adiciona mais 30 na posição de z, a cada 1 segundo ele gera mais mapas e iguala a falso o atributo criarsegmento. Tudo isso para ele se manter em loop e gerar infinitos mapas.

## FIM
```csharp
public class FIM : MonoBehaviour
{
    public Transform menuContinuacao;
    public Transform gameOver;
    [SerializeField] private string reiniciar;
    [SerializeField] private string ProxFase;

    // Update is called once per frame

    public void Botao()
    {
        SceneManager.LoadScene(reiniciar);
    }
    public void Botao2()
    {
        SceneManager.LoadScene(ProxFase);
        Time.timeScale = 1f;
    }

    private void OnCollisionEnter(Collision collision) 
    {
        switch (collision.gameObject.tag)
        {
            case "obstaculo":
                gameOver.gameObject.SetActive(true);
                Time.timeScale = 0f;
                break;

            case "templo":
                menuContinuacao.gameObject.SetActive(true);
                Time.timeScale = 0f;
                break;
        }
    }
}

```
- No `Uptade` caso o jogador passe da distância definida, irá abrir o menu que mostra que o jogo ainda está em desenvolvimento e o timescale igualará a 0. <br>
- Quando apertar o botão, o jogador irá reiniciar, no Game Over é a mesma coisa. Esse código foi utilizado para todos os menus, já que eles apresentam apenas um botão. <br>
- No Botao2(), o jogador passa para a próxima fase e retorna o timeScale para 1f.
- Caso o jogador colida com o GameObject com a tag `obstáculo`, irá ativar o menu de Game Over e o timescale igualará a 0. <br>
- Caso o jogador colida com o GameObject com a tag `templo`, irá ativar a tela de continuação do jogo e o timescale igualará a 0.

# Atribuição dupla
`Daniel Carvalho:` Pesquisou e Auxiliou na parte da programação e fez o cenário da cena. <br>
`Gabriel Barbosa:` Fez a programação da fase e ajudando em cada parte dele.