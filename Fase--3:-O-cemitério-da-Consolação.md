&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O cemitério da Consolação, a maior fase de nosso jogo. Isso não e atoa, o objetivo e aqui e ser uma fase de percursos de plataforma, onde o objetivo e chegar ao final e derrotar a Rainha dos ratos. Em tons escuros e cinzentos, o objetivo e trazer um sentimento melancólico e vazio. Com poucos inimigos e um lugar vazio, apenas com a presença de Zeca, o urubu, e a imponente Rainha dos ratos.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na Boss Fight dessa fase, o objetivo e alcançar o topo da plataforma flutuante da rainha e subir em cima, para conseguir causar dano nela e derrota-la. Isso enquanto desvia da própria plataforma e dos vários ratos nos pilares.
# Imagem das fases
Agora será apresentado todo o percurso da fase ate a Rainha dos ratos.
## Parte 1
![Parte 1 cemiterio](https://github.com/user-attachments/assets/628c9178-c914-4768-8475-72909c440e7a)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Inicio da fase, as únicas mecânicas apresentadas aqui é o sistema de dialogo e um inimigo rato andando de um lado para o outro. 
### Sistema de dialogo
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Apesar de inicialmente parecer complicado, a partir do momento que se realiza um dialogo pela primeira vez, fica fácil entender. Este código esta quase inteiramente comentado, e os diálogos se baseiam principalmente em uma matriz onde são guardados os textos e o índice para controlar a ordem dos diálogos.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; No entanto, antes de criar o código deve ser necessário criar o Canvas do Unity, criando:Um painel, caixa de texto; caixa de texto para o nome e uma imagem do NPC falando. Como será visto no código, deve se nomear cada um desses itens com o mesmo nome das variáveis. Adicionalmente, foi criado um bloco de texto em azul ensinando a interagir com os NPCS.<br>

    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.UI;

    public class NewBehaviourScript : MonoBehaviour
    {

    public string[] dialogueNpc;//Guarda os dialogo do NPC, em matriz
    public int dialogueIndex;// INidice de um dialogo especifico do NPC

    public GameObject dialoguePanel;// Acesso ao Painel de Dialogo
    public GameObject TutorialInteracao;//Acesso ao texto de tutorial de interacao
    public Text dialogueText;//Acesso ao texto do painel de Dialogo

    public Text nameNpc;//Acesso ao texto do nome do npc
    public Image imageNpc;//Acesso a imagem do NPC e conseguir alterar
    public Sprite spriteNpc;//Acesso aos sprites da imagem e podermos definir o sprite

    public bool readyToSpeak;//Mostrar quando o NPC esta pronto para falar
    public bool startDialogue;//Mostrar quando o dialogo ja comecou para indicar quando o painel esta ativo ou nao


    // Start is called before the first frame update
    void Start()
    {
        
        dialoguePanel.SetActive(false);
        TutorialInteracao.SetActive(false);

    }

    // Update is called once per frame
    void Update()
    {     //Verifica quando o dialogo ira comecar, baseado na tecla "E" e na variavel "readyToSpeak" estar ativa.
        if (Input.GetKeyDown(KeyCode.E) && readyToSpeak)
        {
            if(!startDialogue)
            {      // Inicia o Dialogo e zera a velocidade do player
                FindObjectOfType<movimento>().velocidade = 0;
                StartDialogue();
            }
            else if(dialogueText.text == dialogueNpc[dialogueIndex])
            {// Se o Dialogo do texto for igual ao indice, ele passa para o proximo dialogo
                NextDialogue();
            }
        }
        void NextDialogue()
        {// Acrescenta +1 no indice do Dialogo (Assim passando para o proximo dialogo)
           dialogueIndex++;

            if(dialogueIndex < dialogueNpc.Length)
            {//Analisa se o indice do dialogo e menor que a quantidade de elementos dele.
                StartCoroutine(ShowDialogue());// Se for, ele mostra o dialogo
            }// Se nao for
            else
            {
                dialoguePanel.SetActive(false);//Desativa o Painel
                startDialogue = false;// Coloca a variavel start Dialogue para falso
                dialogueIndex = 0;//Zera o indice do dialogo
                FindObjectOfType<movimento>().velocidade = 5;//Volta a velocidade para o normal

            }
        }
        void StartDialogue()
        {
            nameNpc.text = "Zeca";//Atribui um nome
            imageNpc.sprite = spriteNpc;//Atribui uma imagem
            startDialogue = true;//Comeca o Dialogo
            dialogueIndex = 0;//Comeca o indice pelo inicio
            dialoguePanel.SetActive(true);//Mostra o painel de dialogo
            StartCoroutine(ShowDialogue());//Comeca a corotina para mostrar o dialogo
        }
        IEnumerator ShowDialogue()//Coroutine:Permite controlar a execucao de funcoes e eventos dentro unity, por exemplo, pausar e depois continuar apos 
        um tempo e etc
        {
            dialogueText.text = "";//Comeca com o dialogo zerado
            foreach (char letter in dialogueNpc[dialogueIndex])//Para cada letra do dialogo
            {
                dialogueText.text += letter;
                yield return new WaitForSeconds(0.05f);// Adiciona letra por letra no dialogo
            }
        }
        if(readyToSpeak == true)
        {
            TutorialInteracao.SetActive(true);
        }
        else
        {
            TutorialInteracao.SetActive(false);
        }
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {

        if (collision.CompareTag("Player"))//Indentifica quando o colisor do player colidir com o npc
        {

            readyToSpeak = true;//A opcao de dialogo fica aberta
        }

    }

    private void OnTriggerExit2D(Collider2D collision)// Indentifica quando o colisor do player sai do colisor do npc
    {
        
        if(collision.CompareTag("Player"))
        {

            readyToSpeak = false;//A opcao de dialogo se fecha
        }


      }
    }

## Parte 2
![Parte 2 Cemiterio](https://github.com/user-attachments/assets/a76444d9-80c4-4fee-8bba-b72226823645)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aqui e a parte central da fase, onde e apresentado a mecânica de plataformas que se movem de um lado para o outro.
### Sistema de dialogo
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O código para faze-las se movimentar foi feito baseado em variáveis de medição de tempo. Ou seja, as plataformas se moviam para um lado e quando o Cronômetro chegava a um tempo especifico, uma variável booleana se ativava/desativa e invertia o movimento das plataformas, zerando o cronômetro. Isso se mantém em ciclo durante a fase, fazendo assim o movimento das plataformas. O mesmo código e usado em todas plataformas (Inclusive a plataforma da rainha), com a única mudança sendo a velocidade e o tempo necessário para zerar o cronometro.
 public class PlataformaMov : MonoBehaviour
    {
      public bool InverterP;
      public bool Contador;
      public float Cronometro = 0; 

    // Start is called before the first frame update
    void Start()
    {
        InverterP = false;
        Contador = true;
    }

    // Update is called once per frame
    void Update()
    {
       if(Contador == true)
        {
            Cronometro += 1 * Time.deltaTime;

        }
        if (Cronometro > 3)
        {
            InverterP = !InverterP;
            Cronometro = 0;
        }
        if (InverterP == false)
        {
            transform.Translate(0.009f, 0f, 0f);

        }
        else
        {
            transform.Translate(-0.009f, 0f, 0f);
        }
      }
    }


## Batalha contra a Rainha dos ratos
![Batalha Contra a rainha dos ratos](https://github.com/user-attachments/assets/04b32622-6233-4e5f-81a4-3478a516e557)<br>

# Ilustração dos personagens
## Zeca
![Zeca_Idlle](https://github.com/user-attachments/assets/a650f6d6-70a8-442c-8ce3-7b964f7bb888)
## Ratinho
![Ratinhooo_Idle](https://github.com/user-attachments/assets/1d8efad4-43ff-488c-b61e-35164b3604d1)

# Video
https://drive.google.com/file/d/1DoO0SNQBNs6zu6kbb0p_aGMVylHdvbRc/view?usp=drive_link





