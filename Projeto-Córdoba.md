## O que é?
O Projeto Córdoba é um plugin desenvolvido pela Microsoft ainda em fase de testes, para ser usado no Excel. Com ele é possível conectar um microcontrolador ao Excel e visualizar em tempo real os dados captados por sensores. 

## Como usar o Projeto Córdoba?
O objetivo é utilizar dessa tecnologia a fim de apresentar e ensinar conteúdos da Física de uma forma mais interativa. 

### Instalação:
1.	Clicar no link de instalação: [Instalar](http://tinyurl.com/jykmkkl)
2.	Será gerado um download
3.	Salve o arquivo, clique duas vezes no arquivo baixado e complete a instalação.

Se a instalação for feita corretamente, ao abrir uma planilha do Excel haverá uma aba chamada “Project Córdoba” :

> OBS: Caso a instalação não seja finalizada, o CTIC poderá ajudar pois o antivírus utilizado nos computadores do Inatel pode bloquear esse plugin.


![Figura 1 - Plugin Córdoba](https://i.imgur.com/Jph4ScR.png)

### Funções do Plugin:
Na aba Project Córdoba:
 ![Figura 2 – Project Córdoba](https://i.imgur.com/7p3dLSp.png)

* A-Conectar um dispositivo - escolha seu dispositivo para transmitir dados ao vivo.
* B- Importar arquivo de dados - Se você já gravou dados anteriormente, pode carregá-los aqui para reproduzi-los.
* C- Iniciar Dados / Reproduzir Dados - Inicie a transmissão de dados a partir do seu dispositivo ou arquivo gravado.
* D- Parar Dados / Pausar Dados - Para a transmissão de dados do seu dispositivo ou arquivo gravado.
* E- Gravar dados - Grave seus dados em um arquivo para que você possa reproduzi-lo em outro momento.
* F- Parar Gravação - Para a gravação de dados e, em seguida, solicita que você salve o arquivo como um arquivo CSV.
* G- Capturar Visualização - Faz uma captura de tela da janela e planilha atual do Excel para um PNG.
* H- Avançado - contém configurações e ferramentas para usuários avançados. A funcionalidade em Avançado não é suportada.
* I- Ajuda - Mostra este conteúdo e diálogo de ajuda.

# Aplicações do Projeto Córdoba na Física:
## Projeto 1 - Medindo distâncias:
O projeto desenvolvido utiliza um sensor ultrassônico com a finalidade de medir distâncias e mostrar um gráfico com essas distâncias na planilha do Projeto Córdoba. É possível mostrar o sinal de uma onda gerada pela escala de Perroquet. Pode-se mostrar também o conceito de ondas em molas, por exemplo, sendo uma mola pendurada, ao definir uma distância padrão da mola até o chão, e depois exercer uma força sobre ela, o código consegue ler a nova distância da mola ao chão e consequentemente calcular o deslocamento “x” da mola (x_final – x_inicial), sabendo o peso aplicado sobre a mola para gerar tal deslocamento, é possível calcular a constante elástica dessa mola. Sendo, pela lei de Hooke: F = k∙x .

### Hardware:
O pino “Trig” do sensor ultrassônico deve ser conectado na entrada 4 do Arduíno, o pino “Echo” deve ser conectado à entrada 5, o pino “VCC” deve ser ligado à 5V, e o “GND” deve ser ligado ao GND do microcontrolador. 

### Firmware:
Utilizando o arduíno como microcontrolador e a IDE arduíno, o código desenvolvido foi o seguinte:
 
![Figura 3 – Código 1 desenvolvido](https://i.imgur.com/yBaz1hX.png)


Na primeira linha, foi necessário importar uma biblioteca para o funcionamento do código. Para isso, basta ir na aba “Sketch” da IDE do Arduíno -> Incluir biblioteca -> Adicionar biblioteca.zip. E então selecionar o arquivo da biblioteca.
Em ferramentas -> Placa deve-se selecionar o tipo de Arduíno que está sendo utilizado.
Para enviar o programa para o Arduíno basta carregar o código com a placa conectada ao computador.

### Conectando ao Córdoba:
Após compilar o código para o microcontrolador, deve-se abrir uma planilha do Excel, abrir a aba “Project Córdoba” clicar na opção “Conect Device” mostrada acima, e em seguida clicar em “Start Data”. Então serão mostrados os dados coletados pelo microcontrolador em função do tempo, sendo duas colunas “Time” e “CH1”, porém os dados mostrados no canal 1 são dados em forma de texto, então, deve-se criar uma nova coluna e criar uma função que transforma texto para número nessa nova coluna.
Na imagem abaixo, pode-se ver que foi criada uma nova coluna A, e a essa coluna foi atribuída a função =VALOR(), e selecionada a coluna de dados entregue pelo Córdoba, assim, é possível adicionar um gráfico em tempo real dos dados lidos.

![Figura 4 – Tabela de dados lidos](https://i.imgur.com/XxWC3sK.png) 

Para adicionar o gráfico: Selecionar os dados da coluna Time e a nova coluna criada -> clicar com o botão direito -> selecionar a opção Análise Rápida:

![Figura 5 – Criando gráfico](https://i.imgur.com/eJuRjbP.png)

Selecionar a opção Gráficos de linha:

![Figura 6 – Criando gráfico](https://i.imgur.com/QwLqEEm.png) 

Então será possível ver gráficos dos dados em tempo real:
 
![Figura 7 – Gráfico do sinal](https://i.imgur.com/DL92po5.png)

Caso o gráfico não apresente os dados da maneira desejada, basta clicar com o botão direito sobre o eixo a ter os dados ajustados-> Selecionar dados:
 
![Figura 8 – Configurando gráfico](https://i.imgur.com/JxjQVz3.png)

Na nova aba, em Rótulos do Eixo Horizontal -> Editar:
 ![Figura 9 – Configurando gráfico](https://i.imgur.com/oI71IZ2.png)

E selecionar a coluna de dados que devem aparecer no eixo horizontal:

![Figura 10 - Configurando Gráfico](https://i.imgur.com/PiKZsdG.png) 

Então o gráfico da distância em cm pelo tempo fica da seguinte forma:

![Figura 11 - Gráfico Pronto ](https://i.imgur.com/cSldAiZ.png) 

## Projeto 2 - Comportamento do sensor ultrassônico:
Esse projeto analisa o comportamento do sensor ultrassônico, relacionando o tempo em alta de pino “Echo” do sensor ultrassônico com os valores correspondentes em metros, a partir da seguinte fórmula: distância=(tempo do pulso em nível alto * velocidade do som)/2, a velocidade do som é 340m/s, então se substituído esse valor, a distância será encontrada em metros.

### Hardware:
O pino “Trig” do sensor ultrassônico deve ser conectado na entrada 4 do Arduíno, o pino “Echo” deve ser conectado à entrada 5, o pino “VCC” deve ser ligado à 5V, e o “GND” deve ser ligado ao GND do microcontrolador. 

### Firmware:
Utilizando o arduíno como microcontrolador e a IDE arduíno, o código desenvolvido foi o seguinte:
 
![Figura 12 - Código desenvolvido](https://i.imgur.com/jIwnlez.png)

No monitor serial, observa-se o tempo em que o pino Echo fica em alta (em microssegundos), a distância calculada em metros e em centímetros e a distância encontrada utilizando o código da biblioteca Ultrasonic.h, entre essas medidas há uma pequena diferença:
 
![Figura 13 - Monitor Serial](https://i.imgur.com/WTXI2vE.png)

### Conectando ao Córdoba:
Para conectar esse código ao Córdoba no Excel, os dados mostrados na serial devem ser separados por vírgulas na saída, e como será feito o gráfico do tempo em alta do pino Echo e a distância calculada, somente essas informações serão mantidas no código, o qual ficará da seguinte forma:
 
![Figura 14 - Código 3 finalizado](https://i.imgur.com/bzuFVvX.png)

A separação por vírgula deve ocorrer porque estão sendo analisados mais de um dado, então dessa forma cada informação será mostrada em colunas separadas, o que é necessário para gerar o gráfico.
Para gerar o gráfico basta seguir o mesmo passo a passo mostrado no primeiro projeto, criar novas colunas com a função =VALOR() e selecionar os dados das colunas originais, então selecionar as novas colunas e com o botão direito selecionar a opção Análise Rápida:
 
![Figura 15 - Gerando gráfico](https://i.imgur.com/3GQCnbN.png)

Então em gráficos -> Mais...
 
![Figura 16 - Gerando gráfico](https://i.imgur.com/fk036nU.png)

Selecionar em gráfico de linhas, a primeira opção:

![Figura 17 - Gerando gráfico](https://i.imgur.com/ADYv5Pk.png)

Então o gráfico será gerado. Para configurar os dados desejados, clicar sobre o eixo dos dados com o botão direito -> Selecionar Dados...

![Figura 18 - Configurando gráfico](https://i.imgur.com/F1QhuFM.png) 

Em rótulos do eixo horizontal clicar em Editar:
 

![Figura 19 - Configurando gráfico](https://i.imgur.com/zm0YjX5.png)

E selecionar o intervalo de dados a ser representado nesse eixo:
 
![Figura 20 - Configurando gráfico](https://i.imgur.com/vtsrzjz.png)

Para configurar o eixo vertical, deixar selecionada somente a série de dados desejada, no caso a Série 2:
 
![Figura 21 - Configurando gráfico](https://i.imgur.com/HmC9GLy.png)

Então o gráfico já está pronto mostrando os valores medidos em tempo real:

![Figura 22 - Gráfico pronto](https://i.imgur.com/gQVgQvD.png)



