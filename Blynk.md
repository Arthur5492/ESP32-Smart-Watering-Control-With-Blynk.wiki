# Criando as Datastreams e Montando a HUD para Monitorar os Sensores da Horta

Aqui vamos ajudar você a criar as **datastreams** (variáveis que guardam o fluxo de dados) e montar a **HUD** para monitorar os sensores de sua horta. Assumimos que você já seguiu os passos de [instalação e configuração inicial da Blynk](https://github.com/Arthur5492/ESP32-Smart-Watering-Control-With-Blynk/wiki/Installation#tutorial-blynk---configura%C3%A7%C3%A3o-inicial).

### Datastreams

Você precisará criar as seguintes **datastreams** para monitorar os sensores de sua horta:

<details>
<summary>Sensor de Temperatura</summary>
Crie uma **datastream** para capturar os valores de temperatura em graus Celsius.
</details>

<details>
<summary>Sensor de Umidade do Solo</summary>
Crie uma **datastream** para capturar os valores de umidade do solo.
</details>

<details>
<summary>Estados do Tanque de Água</summary>
Crie uma **datastream** para monitorar o nível de água no tanque.
</details>

<details>
<summary>Irrigação</summary>
Crie uma **datastream** para monitorar o status da irrigação (ligado/desligado).
</details>

<details>
<summary>Erros no Sistema</summary>
Crie uma **datastream** para monitorar quaisquer erros no sistema.
</details>

### Montando a HUD

Agora, vamos configurar a **HUD** (Heads-Up Display) para visualizar os dados sendo transmitidos dos sensores para o aplicativo. Para isso:

1. Abra o modo desenvolvedor no aplicativo Blynk.
2. Adicione os widgets de **Texto**, **Gráfico**, **Indicador** ou **Botões** para as **datastreams** que você criou.
3. Configure cada widget para mostrar os dados específicos de cada sensor ou status.
4. Ajuste os parâmetros de exibição conforme necessário para uma visualização eficiente e clara.

A HUD será fundamental para monitorar o funcionamento do sistema de irrigação e a saúde da sua horta em tempo real!
