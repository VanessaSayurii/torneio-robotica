# Descrição técnica da programação em blocos

## Origem do registro

Esta descrição foi elaborada **após a atividade**, a partir da imagem fornecida pela equipe. Não representa uma apostila ou um roteiro distribuído aos participantes.

![Registro da programação em blocos](programacao-ev3.png)

## Configuração inicial

Ao iniciar o programa:

1. A velocidade do motor conectado à porta **B** é definida como **25%**.
2. A velocidade do motor conectado à porta **C** é definida como **25%**.
3. Os motores **B** e **C** são configurados para **manter a posição ao parar**.

## Lógica de controle

A execução entra em um laço **“repete para sempre”**, no qual a cor identificada pelo sensor indicado como **1** determina os comandos dos motores:

| Condição lida no sensor 1 | Comando no motor B | Comando no motor C |
| --- | --- | --- |
| Vermelho | Parar | Iniciar no sentido horário |
| Preto | Parar | Iniciar no sentido horário |
| Azul | Parar | Iniciar no sentido horário |
| Outra cor ou condição não contemplada | Iniciar no sentido horário | Parar |

As condições são verificadas por uma cadeia de blocos **se / senão**. Assim, o último caso corresponde às leituras que não atendem às três condições anteriores.

## Observações importantes

- A imagem permite identificar comandos e condições, mas **não permite determinar com segurança** o objetivo físico do robô, o percurso executado ou o resultado obtido durante a atividade.
- O valor de **25%** é o ajuste de velocidade mostrado nos blocos, não uma medição de velocidade real do robô.
- A imagem mostra comandos de acionamento e parada, mas não comprova por si só a orientação física dos motores na montagem.
- Não foi disponibilizado um arquivo de projeto editável; a imagem constitui o registro visual disponível.

## Contexto de aplicação

Os participantes já tinham familiaridade com LEGO MINDSTORMS EV3. A equipe desenvolveu a programação e ofereceu suporte técnico durante a atividade, sem fornecer material didático formal.
