# Lógica de controle da programação EV3

![Registro da programação em blocos](../materiais-didaticos/programacao-ev3.png)

## Inicialização

Ao iniciar o programa, os blocos visíveis estabelecem:

1. Velocidade do motor **B** em **25%**.
2. Velocidade do motor **C** em **25%**.
3. Comportamento de parada dos motores B e C como **manter a posição**.

## Monitoramento contínuo

A lógica fica dentro de um bloco **repete para sempre**. A condição avalia a cor lida pelo sensor indicado como **1** e executa uma das alternativas:

| Cor detectada pelo sensor 1 | Motor B | Motor C |
| --- | --- | --- |
| Vermelho | Parar | Iniciar no sentido horário |
| Preto | Parar | Iniciar no sentido horário |
| Azul | Parar | Iniciar no sentido horário |
| Outra leitura | Iniciar no sentido horário | Parar |

As três cores são verificadas por uma cadeia de condições `se / senão`. Se nenhuma delas for reconhecida, executa-se a alternativa final.

## Interpretação funcional

A programação seleciona qual motor deve ser acionado em função da cor detectada. A direção física do deslocamento não pode ser determinada apenas pela imagem, pois depende da montagem e orientação dos motores no robô.

## Limites do registro

- **25%** é o parâmetro de velocidade definido no programa, não uma medição de velocidade real.
- O registro mostra **um sensor identificado pela porta 1**, embora dois sensores de cor tenham sido adquiridos para o torneio.
- A imagem não revela a versão exata do ambiente de programação, o arquivo editável, nem dados de desempenho.
- Não há comprovação de que a programação mostrada seja a versão final otimizada.
