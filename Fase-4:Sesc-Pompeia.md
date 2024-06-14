# Descrição
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Uma fase baseada no local de mesmo nome, que é e dividido em duas partes: O lado de fora e o lado dentro.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; No lado de fora o personagem vai poder explorar o local, falando com Joãozinho escondido encima dos tetos e eventualmente entrar dentro do Sesc. Sendo o lado de dentro, lá dentro Suçu vai ter que fugir de um enxame de lontras para não ser devorada e evitar os obstáculos do caminho.O cenário foi feito no Piskel pelo Mateus Seabra, e os códigos por mim (Kauan Jesus).<br>
![Sesc Pompeia 1](https://github.com/GuilhermeM777/Animalia/assets/127852225/a2f2cd2b-2a29-4132-b96c-3a544b94d863)
![Sesc Pompeia 2](https://github.com/GuilhermeM777/Animalia/assets/127852225/15e249c6-8d4d-4782-907e-43b3c559c3ef)
![Sesc Pompeia 3](https://github.com/GuilhermeM777/Animalia/assets/127852225/a2d35a8f-aa78-4406-9637-95a61a2b76ca)
![Sesc Pompeia 4](https://github.com/GuilhermeM777/Animalia/assets/127852225/74f35352-682e-4a3f-8cb6-e5d2d78b6b98)
![Sesc Pompeia 5](https://github.com/GuilhermeM777/Animalia/assets/127852225/b252a2d9-ecad-4425-b7fc-1e5a7062e76e)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A escolha visual foi baseada no Sesc Pompeia, tanto as casas o prédio e a paleta de cor foi tudo baseada ao local, querendo passar uma lembrança de quem já foi ou quem nunca foi ter uma ideia de como que é.<br>
## Personagens
**Joãozinho**<br>
![joãozinho](https://github.com/GuilhermeM777/Animalia/assets/127852225/4960fd32-dfd2-4a41-8507-6cb5113fd9c1)
## Inimigos
**Lontras e seus enxames**<br>
![Lontra](https://github.com/GuilhermeM777/Animalia/assets/127852225/6decdf3e-e7d3-43c1-a501-effe40e6fa4c)
# Desenvolvimento
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primeiro foi idealizado como íamos utilizar o Sesc Pompeia dentro do conceito de nosso game, após pensado nisso, foi pego referências e o mapa foi criado no Piskel. Depois de criado, comecei o desenvolvimento para o script de movimento da personagem principal, como isso ia ser importante, dei uma grande importância para esse código. Primeiro foi criado as variáveis publicas, responsáveis pela velocidade, salto da personagem e o "GetComponent" para pegar alguns efeitos de física do 2D:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class Mov : MonoBehaviour
    {
      public float jumpCooldown = 0.01f; // tempo de cooldown em segundos
      public float nextJumpTime = -0.1f; // tempo do próximo pulo permitido

      public float forwardSpeed = 3f;


      private Rigidbody2D rb;
    // Start is called before the first frame update
    void Start()
    {
          rb = GetComponent<Rigidbody2D>();
    }
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Abaixo se tem um encadeamento de IFs e Else, que pegam teclas do teclado para o movimento (W,A,S,D e as setas) e acionam o movimento para a respectiva direção. Existe também a opção de saltar, que está atrelado a um encadeamento especifico (Saltar e mover para frente e saltar e mover para trás), esse encadeamento utiliza todas variáveis declarado no inicio, e o movimento sem salto utiliza uma versão mais simples do "Translate" (Método responsável por mover a personagem em vetores). O salto nessa previa só funciona corretamente se a Suçu estiver selecionada ao iniciar a cena, além disso, pressionar a seta numa direção e o W,A,S,D na mesma direção ira fazer a personagem parar.<br>

      void Update()
      {
           if (Input.GetKey(KeyCode.D) && Input.GetKey(KeyCode.RightArrow)) {
               transform.Translate(0.0f, 0f, 0f);
        // Ambas as teclas estão sendo pressionadas, não faça nada (movimento anulado)
    
       }   if (Input.GetKey(KeyCode.RightArrow) ^ Input.GetKey(KeyCode.D) && Input.GetKey(KeyCode.Space) && Time.time > nextJumpTime)
        {
            // Move para frente
            transform.Translate(Vector3.right * forwardSpeed * Time.deltaTime);
            // Aplica a força de pulo
            transform.Translate(0f, 0.2f, 0f);
            
            nextJumpTime = Time.time - jumpCooldown;
        }
       if (Input.GetKey(KeyCode.LeftArrow) ^ Input.GetKey(KeyCode.A) && Input.GetKey(KeyCode.Space) && Time.time > nextJumpTime)
        {
            // Move para frente
            transform.Translate(-Vector3.right * forwardSpeed * Time.deltaTime);
            // Aplica a força de pulo
            transform.Translate(0f, 0.2f, 0f);
            
            nextJumpTime = Time.time - jumpCooldown;
        }  else if (Input.GetKey(KeyCode.A) && Input.GetKey(KeyCode.LeftArrow)) {
       transform.Translate(0f, 0f, 0f);
    // Ambas as teclas estão sendo pressionadas, não faça nada (movimento anulado)
    
    }  else if (Input.GetKey(KeyCode.D) ^ Input.GetKey(KeyCode.RightArrow)) {
    // Apenas a tecla D está sendo pressionada, mova para a direita
    transform.Translate(0.019f, 0f, 0.0f);
    } 
     else if (Input.GetKey(KeyCode.A) ^ Input.GetKey(KeyCode.LeftArrow)) {
    // Apenas a tecla D está sendo pressionada, mova para a direita
    transform.Translate(-0.019f, 0f, 0.0f); }
     else if (Input.GetKey(KeyCode.Space) && Time.time > nextJumpTime)
        {
            // Aplica a força de pulo
            transform.Translate(0f, 0.2f, 0f);
            
            nextJumpTime = Time.time - jumpCooldown;
        } 
 
    // O Input.GetKey diz que quando a tecla for apertada, algo vai acontecer.
	// KeyCode."nome_da_tecla" serve pra botar qual teclar o GetKey vai pegar.

     }
        }

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Depois do movimento ter sido criado, criei vários GameObjects na cena para corrigir algumas partes do cenário faltando e criei colisores para a Suçu não cair do mapa e conseguir interagir fisicamente com ele. Ao final da primeira parte do mapa, tem um colisor com um "Trigger" (Gatilho) atrelado a ele, localizado na entrada do Sesc. O código abaixo mostra isso:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;
  
    public class trocarcenario : MonoBehaviour
    {
        // Muda de cena quando o player entra no trigger da casa
        void OnTriggerEnter2D(Collider2D col){
          Debug.Log("colisão");
            if(col.gameObject.CompareTag("Player")){
                SceneManager.LoadScene (1);
            }
        }
    }

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; O mesmo código e utilizado para o final da segunda parte da fase, ao final (Na porta do final). Só que ao invés de ter o numero "1" no .LoadScene, tem o número "0" (Número que leva para a primeira parte da fase), representando o jogador finalizando esta fase e voltando ao inicio. Esse código também e utilizado para o enxame de lontras, que quando Suçu os toca, volta para a primeira parte da fase, representando uma derrota.

# Vídeo da jogatina
https://drive.google.com/file/d/1kG500ZKuhZjXApg_iR8jlAq6IuhDQXLf/view?usp=drive_link

# Link dessa fase (Compactado)
https://drive.google.com/file/d/1O1TNxJGd2ixXjUbZ_39g6eZ4JOcH9u3B/view?usp=drive_link

