>[!Important]
 > `Projeto:`
>- Dupla: Gabriel Barbosa e Nicollas Lemes
>- Link Cena: https://drive.google.com/drive/u/0/folders/1F7xRVs-3EAE4ORgSiO7XcHsLwjEoci6Z
>- Video da cena: https://youtu.be/yXjyrB_uNGw

# Cena

## Descrição

A cena consiste A cena é um flashback do personagem principal sobre os ensinamentos de sua mestre, como ele aprendeu a desviar de obstáculos, tudo isso em um limite de tempo, onde caso o tempo acabe, o jogador perde. <br>
Para o desenvolvimento da fase, foram utilizados principalmente assets da Assets Store e elementos do Unity. Os obstáculos servem para atrasar o jogador em chegar no final a tempo.

## Assets utilizados

Na parte dos obstáculos foi utilizado pedras, caixas, barris, cercas e carrinhos de madeira <br>
Na parte do cenário, foi utilizado montanhas, casas abandonadas, itens de lugares destruídos ou abandonados no geral.<br>
Como mestre foi usado um asset da Kureha de One Piece, já como o player foi usado o First Person Controller.<br>

| Objeto | Imagem |
| --- | --- |
| Obstáculos | <img width="832" height="237" alt="obstaculos" src="https://github.com/user-attachments/assets/de187ce0-1b8d-4b44-9c48-10462ca0b634" />
| Casa | <img width="505" height="235" alt="Captura de tela 2025-09-09 220421" src="https://github.com/user-attachments/assets/64f6d262-6c6b-47e8-a50a-a763874a3faf" />
| Casinhas | <img width="370" height="404" alt="Captura de tela 2025-09-09 220510" src="https://github.com/user-attachments/assets/e733be06-a33a-4b4d-9f5e-c92e638e4fca" />
| Outros itens | <img width="475" height="157" alt="Captura de tela 2025-09-09 220456" src="https://github.com/user-attachments/assets/143ce437-4ec8-4313-a504-0ecf98eb7a5f" />
| Montanha | <img width="411" height="328" alt="Captura de tela 2025-09-09 220614" src="https://github.com/user-attachments/assets/36a13746-3b79-41ff-a5ee-7eb1c0a85cfa" />
| Mestre | <img width="268" height="466" alt="Captura de tela 2025-09-09 220544" src="https://github.com/user-attachments/assets/d2332b35-eb79-4aa1-bde5-c3886ad282eb" />
| First Person Controller | <img width="213" height="264" alt="Captura de tela 2025-09-09 220558" src="https://github.com/user-attachments/assets/05228cc1-2e39-4f1f-ad0d-e0dbf12989ec" />


# Scripts

## Movimento
 
Como o mesmo é usado para várias fases, então ele tem uma página exclusiva para ele e outros códigos usados bastante. <br>
Link: https://github.com/DanielCarvalhoS/Projeto-Combo-Filmes/wiki/Scripts <br>
A única alteração feita foi usada para essa fase <br>
<img width="328" height="40" alt="parte 1movi" src="https://github.com/user-attachments/assets/a46d7b17-b2bd-49e2-bffa-9587af9357d0" /> <br>
- Aqui é definido as telas de diálogo com o mestre e a de objetivo principal <br>

<img width="414" height="163" alt="parte 2movi" src="https://github.com/user-attachments/assets/d11b9187-e810-4bd9-a794-5bc298e8693c" /> <br>
- Quando o jogador colidir com o GameObject de tag `Mestre` o texto do objetivo irá sumir e irá aparecer o diálogo

## Dialogos
```csharp

public class Dialogo : MonoBehaviour
{

    [SerializeField] public Transform dialogo1;
    [SerializeField] public Transform dialogo2;
    public string Fase2_2;


    public void Falas()
    {
        dialogo1.gameObject.SetActive(false);
        dialogo2.gameObject.SetActive(true);
    }

    public void Falas2()
    {
        dialogo2.gameObject.SetActive(false);
        Time.timeScale = 1;
        SceneManager.LoadScene(Fase2_2);
    }
}


```

- Primeiro são definidos os transforms, que irão servir para pegar os dialogos. Além do Fase2_2 que servirá para chamar a outra parte da cena. <br>
- O `Falas()` é usado para a troca de dialogo do mestre com o personagem. <br>
- O `Falas2()` é usado para terminar o dialogo do mestre e trocar de cena. <br>

## Cronometro

```csharp

public class CRONOMETRO : MonoBehaviour
{
    public Transform crono;
    public Transform gameOver;
    [SerializeField] TextMeshProUGUI timerText;
    public float tempoAtual;


    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        Tempo();
    }
    public void Tempo()
    {
        tempoAtual -= 1 * Time.deltaTime;
        int minutos = Mathf.FloorToInt(tempoAtual / 60);
        int segundos = Mathf.FloorToInt(tempoAtual % 60);
        timerText.text = string.Format("{0:00}:{1:00}", minutos, segundos);

        if (tempoAtual <= 0)
        {
            crono.gameObject.SetActive(false);
            tempoAtual = 0;
            gameOver.gameObject.SetActive(true); 
        }
    }
}

```

- Primeiro é definido as variáveis que serão usadas para criar o cronometro; <br>
- No `Tempo()` é definido que o tempoAtual irá diminuir 1 segundo sempre. Depois é definido o formato que o tempo irá aparecer na tela; <br>
- No 'if' é colocado que caso o tempo seja menor ou igual a zero, o cronometro irá sumir e a tela de Game Over irá aparecer.

## Raycast

```csharp

public class Raycast : MonoBehaviour
{
    Ray ray;
    RaycastHit hitdata;


    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKey(KeyCode.Mouse0))
        {
            ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            Lancar(ray);
        }
    }

    private void Lancar(Ray ray)
    {
       
        if (Physics.Raycast(ray, out hitdata))
        {
            GameObject hitObject = hitdata.transform.gameObject;
            string tag = hitdata.collider.tag;


            if (tag == "alvo")
            {
                Destroy(hitObject);
            }
        }
    }
}

```

- No início do script, são criadas classes para o Raio, Acerto. <br>
- Void Update: No update, ele mostra que se clicarmos no botão esquerdo do mouse, ele pega a posição do mesmo na tela, e chama o método Lancar. <br>
- Void Lancar: Nesse método, ele pega a classe do raio. Primeiramente se o alvo for acertado, ele transforma o objeto, e pega sua tag. Por fim, se a tag for "alvo", ele utiliza o comando para destruir o objeto.


# Avaliação da dupla

`Nicollas Lemes`: Nicollas ajudou com o desenvolvimento da cena e a montagem do cenário.<br>
`Gabriel Barbosa`: Gabriel fez a parte de jogabilidade e a codificação.