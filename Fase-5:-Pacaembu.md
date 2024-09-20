Fase feita por
- Vincenzo Monaco
- Guilherme Matos de Oliveira 


# Sobre a Fase
Pacaembu está sendo a algum tempo por uma grande ave que anda perturbando todos que estão querendo apenas passear ou assistir a um jogo, aterrorizando qualquer um que ouse pisar no lugar que agora é seu ninho. Suçu precisa salvar o Bico de Ferro (Como ficou apelidado após tais ataques).

## Códigos Fase
![image](https://github.com/user-attachments/assets/c7bc76b5-cd2f-4bbf-8f98-0e7ede792fba)

> Movimentação Inimigo

###  Variáveis
- pontosDoCaminho: Um array (Transform[]) que armazena posições que o inimigo seguirá. Cada elemento do array representa um ponto de um caminho.
- pontoAtual: Um inteiro que mantém o índice atual do ponto que o inimigo está seguindo.
- velocidadeDeMovimento: Um valor float que define a velocidade com que o inimigo se move entre os pontos do caminho.
- ultimaPosicaoX: Armazena a posição horizontal anterior do inimigo para determinar se ele deve se espelhar.

### Método Start()
- Executado uma vez quando o jogo começa.
- Inicializa pontoAtual como 0 (primeiro ponto do caminho) e define a posição inicial do inimigo para a posição do primeiro ponto (pontosDoCaminho[pontoAtual].position).

### Método Update()
- Executado a cada frame.
- Chama dois métodos:
- MovimentarInimigo(): Controla o movimento entre os pontos do caminho.
- EspelharNaHorizontal(): Espelha o sprite do inimigo horizontalmente, dependendo da direção do movimento. 

### Método MovimentarInimigo()
- Usa o método Vector2.MoveTowards para mover o inimigo de sua posição atual até o próximo ponto do caminho, com base na velocidadeDeMovimento e o tempo entre frames (Time.deltaTime).
- Quando o inimigo atinge o ponto atual (a posição do inimigo é igual à posição do ponto), incrementa pontoAtual para mover-se ao próximo ponto.
- Caso tenha alcançado o último ponto do caminho, o índice pontoAtual é reiniciado para 0, criando um ciclo.

### Método EspelharNaHorizontal()
- Compara a posição atual do inimigo no eixo X com a posição X anterior (ultimaPosicaoX).
- Se o inimigo está se movendo para a esquerda (transform.localPosition.x < ultimaPosicaoX), ele se alinha sem espelhamento (transform.localScale = new Vector3(1f, 1f, 1f)).
- Se o inimigo está se movendo para a direita (transform.localPosition.x > ultimaPosicaoX), o inimigo é espelhado horizontalmente (transform.localScale = new Vector3(-1f, 1f, 1f)).

### Resumo:
O inimigo segue um caminho de pontos em loop e muda sua direção visual dependendo se ele está se movendo para a direita ou esquerda. A velocidade do movimento pode ser ajustada pela variável velocidadeDeMovimento, e o espelhamento horizontal é controlado pelo método EspelharNaHorizontal().

***

![image](https://github.com/user-attachments/assets/914f9440-580d-4330-bde9-899cec69c24c)

> Movimento Player

### Variáveis
- horizontalInput: Um valor float que captura a entrada horizontal do jogador, ou seja, as teclas pressionadas para mover o personagem para a esquerda ou direita.
- rb: Um componente Rigidbody2D, que permite aplicar física no personagem.
- velocidade: Um valor int que define a velocidade com que o personagem se move horizontalmente.
- peDoPersonagem: Um Transform que marca a posição dos pés do personagem, utilizado para verificar se ele está no chão.
- chaoLayer: Um LayerMask que define qual camada será considerada como o chão (para verificar colisão com o chão).
estaNoChao: Um booleano que indica se o personagem está ou não no chão, sendo true se estiver no chão e false se estiver no ar.

###  Método Awake()
- Chamado no início da execução do script, antes do método Start().
- Obtém a referência do componente Rigidbody2D associado ao personagem (GetComponent<Rigidbody2D>()), armazenando-o na variável rb.

###  Método Update()
Executado a cada frame.
- horizontalInput = Input.GetAxis("Horizontal"): Captura a entrada horizontal do jogador (teclas A/D ou setas direcionais), retornando um valor entre -1 e 1, onde -1 significa esquerda e 1 significa direita.
- Pulo: Se a tecla Espaço (KeyCode.Space) for pressionada e o personagem estiver no chão (estaNoChao for true), um impulso é aplicado para fazer o personagem pular, usando rb.AddForce(Vector2.up * 2000) (um valor arbitrário de força para o pulo).
- Verificação do chão: Usa Physics2D.OverlapCircle para criar uma área circular em torno da posição dos pés do personagem (peDoPersonagem.position), e verifica se essa área está colidindo com um objeto na camada do chão (chaoLayer).

###  Método FixedUpdate()
- Executado a cada intervalo fixo, geralmente usado para lógica de física no Unity.
- Movimento horizontal: Define a velocidade do Rigidbody2D (rb.velocity) no eixo X com base na entrada horizontal do jogador (horizontalInput * velocidade), enquanto preserva a velocidade no eixo Y (rb.velocity.y), garantindo que o movimento seja suave.

### Resumo:
O personagem se move horizontalmente de acordo com a entrada do jogador (teclas A/D ou setas direcionais), com uma velocidade definida pela variável velocidade.
Se o jogador pressiona a tecla Espaço e o personagem está no chão, ele pula.
O método Physics2D.OverlapCircle verifica se o personagem está no chão, evitando múltiplos pulos no ar.

***

![image](https://github.com/user-attachments/assets/37a80fee-2e75-4b12-9870-4331e323de6d)

> Vida do Player

###  Variáveis
- health: Um inteiro que representa a vida inicial do jogador. No exemplo, o valor inicial é 3, indicando que o jogador começa com três pontos de vida.

### Método TakeDamage(int damage)
- Este método é chamado para aplicar dano ao jogador.
- health -= damage;: Subtrai o valor de damage da saúde atual do jogador.
- Verificação da saúde: Após aplicar o dano, o método verifica se a saúde é menor ou igual a zero (if (health <= 0)).
- Se a saúde for zero ou negativa, o método Die() é chamado para lidar com a morte do jogador.

### Método Die()
- Este método contém a lógica que será executada quando a saúde do jogador chegar a zero.
- Destroy(gameObject);: Este comando remove o objeto que contém este script do jogo, efetivamente "matando" o jogador. O gameObject refere-se ao objeto em que o script está anexado.

### Resumo:
O script gerencia a saúde do jogador, permitindo que ele receba dano através do método TakeDamage().
Se a saúde do jogador chegar a zero, o método Die() é chamado, que destrói o objeto do jogador no jogo, representando sua morte.
Esse sistema é simples e pode ser expandido para incluir animações de morte, efeitos sonoros ou reinício de jogo, dependendo das necessidades do jogo.

***

![image](https://github.com/user-attachments/assets/24777cf9-858c-4cb2-87c1-3ca573749a5d)

> Troca de Cena

### Método Fase1()
- SceneManager.LoadScene("Fase 3");: Este método carrega uma nova cena chamada "Fase 3". Para que isso funcione, a cena deve estar adicionada nas configurações de build do Unity (em "File" > "Build Settings").
- O método é geralmente chamado em resposta a algum evento, como clicar em um botão.

### Método Sair()
- Application.Quit();: Este método encerra o aplicativo. No editor do Unity, isso pode não funcionar como esperado, mas ao construir o jogo e executá-lo, ele fechará a aplicação.
- É uma prática comum usar este método em um botão de "Sair" ou "Fechar".

### Resumo:
O script permite mudar para a cena "Fase 3" quando o método Fase1() é chamado e encerra o aplicativo quando Sair() é chamado.
Para usar esses métodos, geralmente você os vincula a botões na interface do usuário do jogo, permitindo ao jogador navegar entre diferentes partes do jogo ou sair.

***

# Vídeo Demonstração
https://drive.google.com/file/d/1hnAtFO1ztFTq15kdGLZRC3ktBt2vk9gd/view?usp=sharing

### Considerações
Eu membro Guilherme Matos, entendo que nosso projeto não está de extrema excelência, mas eu havia terminado a parte que foi me determinada a meses atrás, e a parte da programação foi deixada para ser feita 2 semanas antes da entrega do projeto, se tivessem começado antes, daria para fazer algo mais apresentável e melhor, não vejo sendo minha culpa a entrega do trabalho estar desse jeito, pois estava cuidando do aplicativo também, a grande maior parte dele. Então vejo que minha dupla não exerceu bem seu trabalho a não ser por causa do prazo.





