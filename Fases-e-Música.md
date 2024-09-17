# Músicas
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cada fase terá uma musica relacionada com o local ou com o tema abordado na fase. Será mostrado qual musica cada fase vai ter e uma explicação do porque.
## Fase 1:Bexiga
![Bixiga Fase 1 (Imagem)](https://github.com/GuilhermeM777/Animalia/assets/127865701/433ee887-9e3e-42cb-8423-217ef37d9473)

***

A escolha visual artística, foi baseada em fotos que vi do bairro do bixiga, tanto para as casas, tanto para as cores, o céu ensolarado vem a remeter a agitação que é nessa bairro, com toda a escolha artística voltada a consegui trazer a lembrança desse local. Sendo esse primeiro local a Etapa 1 da fase o protagonista terá que passar pelo telhados das construções, usando os fios como base, feito uma plataforma para chegar ao outro lado.

***

![Bixiga Etapa 2  (Imagem)](https://github.com/GuilhermeM777/Animalia/assets/127865701/a822c5c2-c1ec-4abd-8630-dc896ba33feb)

Mantendo a mesma escolha na Etapa 1, mas agora com o objetivo diferente, ao fundo uma escada bem famosa no bairro do bixiga, aonde o desafio principal de se enfrentar Joãozão se encontra. Deixando de lado desafios mundanos como o de atravessar obstáculos, começa uma intensa luta para ajuda Joãozão.

# Canção
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A canção escolhida aqui foi **Tiro ao Alvaro** criado por Adoniran Barbosa, alguém bem artístico nascido em Valinhos São Paulo, e fez obras famosas como "Trem das Onze". Além da ligação com o local que ele tem (Por ter nascido lá), a canção cita tiro ao alvo, um aspecto inserido nessa primeira fase, onde o João de Barro arremessa barro no alvo (Suçu) com o objetivo de derrubá-la.

### Iluminação
Aqui estarei anexando o arquivo que detalha como a iluminação está sendo utilizada na cena.
[Iluminação - Unity.docx](https://github.com/GuilhermeM777/Animalia/files/15476784/Iluminacao.-.Unity.docx)

***

## Fase 2:Cemitério da Consolação
### Conceito inicial do mapa<br>
![Cemiterio consolação PT I](https://github.com/GuilhermeM777/Animalia/assets/127852225/41a5759f-49d3-4120-886e-825f50e061d2)
![Cemiterio consolação PT II](https://github.com/GuilhermeM777/Animalia/assets/127852225/37035473-c33a-41ca-9c7f-ab58e40b7f65)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Como pode ser visto, este e a fase que menos tem inimigos, isso porque queremos passar um sentimento diferenciado nesta fase. Há somente dois inimigos no inicio, que são dois simples ratos controlados pela rainha dos ratos, após isso toda a fase começa a se tornar varias pisos com buracos entre eles.  O intuito do cemitério e ser um lugar silencioso, triste e vazio, e é isso que queremos passar nessa fase, deixando o local com pouquíssimos inimigos e a coloração com cores mais escuras e "Tristes". As principais cores utilizadas são:<br>
 * Marrom escuro: Escolhido por conta de simular a terra pútrida de um cemitério, uma terra completamente sem vida.
 * Tons de Cinza: Bom, essa cor por si só já pode ser atrelada a sentimentos negativos. Aqui ela e utilizada para diversos propósitos, como para as construções e túmulos(Além de simular o enxame de ratos). 
 * Azul escuro: Cor de fundo para simular a noite, é também e uma cor que simula tranquilidade, um dos sentimentos que queremos passar
 * Roxo: Usado de forma leviana para as arvores e para um dos túmulos. Usada na tonalidade escura, representa também o sentimento de calma.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As principais referencias que tivemos para fazer esse mapa foi obviamente o cemitério da consolação, onde foi recriado alguns dos túmulos existentes no cemitério da consolação, além da construção da entrada ter sido feita com base na entrada do original (Alguns dos túmulos possuem os nomes de pessoas que foram enterradas lá).<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A jogabilidade vai consistir principalmente em não cair nos buracos de espinhos ao invés de correr e matar inimigos, focando mais no "parkour". Os dois ratos do inicio serão inimigos normais e a estátua vai atacar o jogador da surpresa, porém não conseguirá se mexer. No meio da fase vão surgir plataformas que se mexem para a direita e a esquerda (Movidas por enxames de ratos), e isso vai acabar se tornando uma das mecânicas principais da fase, já que, no chefão final, ele vai estar em cima de uma dessas plataformas e o objetivo do jogador vai ser perseguir o chefe, subir em sua plataforma, e causar dano ate o derrotar. 


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Neste a composição selecionada foi **Ponteio No.30** composta por Guiomar Novaes, uma pianista brasileira que ficou bem conhecida no exterior. Ela nasceu em São João da Boa vista, que fica em São Paulo, já tendo uma ligação natural com a região metropolitana, além de ter sido importante para divulgação de Villa-Lobos no Exterior. Por ser uma pessoa do Brasil que foi importante no exterior e a composição ter tons bem melancólicos e tristes, combinando com o cemitério, pensamos que ficaria perfeito essa combinação.


### Iluminação
Clique na lâmpada ao lado para saber como a iluminação está sendo utilizada no cenário: [💡 ](https://docs.google.com/document/d/1IpwfLnDjX2z3to5YUhrRF379du0Gr0eo/edit?usp=sharing&ouid=113096220553143540087&rtpof=true&sd=true)

### Programação e Desenvolvimento
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As principais mecânicas da fase desta fase são: As plataformas e ratos que se movem; Sistema de dialogo e o sistema de dano e vida.<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primeiramente as plataformas de movimentação, o código para faze-las se movimentar foi feito baseado em variáveis de medição de tempo. Ou seja, as plataformas se moviam para um lado e quando o Cronômetro chegava a um tempo especifico, uma variável booleana se ativava/desativa e invertia o movimento das plataformas, zerando o cronômetro. Isso se mantém em ciclo durante a fase, fazendo assim o movimento das plataformas. O mesmo código e usado em todas plataformas (Inclusive a plataforma da rainha), com a única mudança sendo a velocidade e o tempo necessário para zerar o cronometro.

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


## Fase 3:Pacaembu
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A música utilizada aqui será a **Não te esqueço Pacaembu** por Dani Turcheto. Pois além dela ter o nome do local onde se passa a fase, a letra cita saudades de alguém que partiu do seu lar amado, algo abordado na historia de Suçu precisando trazer seus amigos de volta ao lar. 

![New Piskel (2)](https://github.com/GuilhermeM777/Animalia/assets/129300311/15729ec1-3989-4532-abfe-c6b1ef987d53)

A fase foi constituída por tons escuros para dar tensão. Fase ainda em planejamento mas o objetivo é fazer algumas formas do personagem utilizar o Pacaembu para se movimentar enquanto enfrenta o Boss "Bico de ferro". 


## Fase 4:Sesc Pompeia

![image](https://github.com/GuilhermeM777/Animalia/assets/101134295/bfb18a5a-9852-462e-858f-5c35c2161b9d)
![image](https://github.com/GuilhermeM777/Animalia/assets/101134295/5c688e18-8cf0-4d5b-921e-928875790236)
![image](https://github.com/GuilhermeM777/Animalia/assets/101134295/2a1aef2b-c7c9-4d7f-bfec-888cc76719ea)
![image](https://github.com/GuilhermeM777/Animalia/assets/101134295/48b4705c-618e-47c6-bc4c-321fb3c355ee)
![image](https://github.com/GuilhermeM777/Animalia/assets/101134295/7bdbdde5-d005-45cb-9411-65aed0944e8c)<br>
A escolha visual foi baseada no Sesc Pompeia, tanto as casas o prédio e a paleta de cor foi tudo baseada ao local, querendo passar uma lembrança de quem já foi ou quem nunca foi ter uma ideia de como que é 

## Fase 5:Parque Juquery
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finalizando então com **Asas da vingança** tocada originalmente por Ratos do Porão, uma banda formada na expansão do movimento punk paulista, então tem que estar aqui por conta dessa sua ligação importante com a cultura punk paulista. **Asas da Vingança** fala de guerra e terras devastadas, e o final de nosso jogo vai mostrar o reflexo da sociedade e de seus tratos aos animais, sendo uma boa forma de fazer essa conexão entre a musica e a fase.

![Fase 05 (3)](https://github.com/GuilhermeM777/Animalia/assets/129300311/83e5b52c-7ba3-4e93-b8e1-c9ab1c1b8dba)



As cores utilizar as cores que vemos em um parque o verde da grama e das folhas das arvores. Diferentes tons de marrom para representar a terra que escurece com a profundidade e a umidade. Um céu azul escuro durante o confronto e azul claro quando o nível é concluído. As partes claras das arvores são onde o personagem consegue usar como plataforma para o combate durante o nível.

# Vídeo da jogatina
https://drive.google.com/file/d/1kG500ZKuhZjXApg_iR8jlAq6IuhDQXLf/view?usp=drive_link

# Link para baixar as fases.
https://drive.google.com/drive/folders/1LC1uvp8sedmD_TQ2oJjK7RDGhTo5PtAO?usp=drive_link

