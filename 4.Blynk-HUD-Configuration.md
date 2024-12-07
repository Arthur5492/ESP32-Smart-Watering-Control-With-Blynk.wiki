# Criando as Datastreams e Montando a HUD para Monitorar os Sensores da Horta

Aqui vamos ajudar você a criar as **datastreams** (variáveis que guardam o fluxo de dados) e montar a **HUD** para monitorar os sensores de sua horta. Assumimos que você já seguiu os passos de [instalação e configuração inicial da Blynk](https://github.com/Arthur5492/ESP32-Smart-Watering-Control-With-Blynk/wiki/Installation#tutorial-blynk---configura%C3%A7%C3%A3o-inicial).

Para visualizar sua HUD, clique em Web Dashboard, lá está todos os widgets disponíveis para implementação, nesse tutorial nos limitaremos a apenas os Widgets permitidos no modo Free

### Datastreams

Você precisará criar as seguintes **datastreams** para monitorar os sensores de sua horta:

![WhatsApp Image 2024-12-06 at 10 59 26](https://github.com/user-attachments/assets/f7583498-287f-472c-87fb-901a698a07b4)

<details>
<summary>Sensor de Temperatura</summary>

- Crie uma datastream para capturar os valores de temperatura em graus Celsius, crie como um virtual pin, a unidade vamos usar Celsius(ºC).

![image](https://github.com/user-attachments/assets/266dd866-60f2-42df-9617-b2e72d475136)

![image](https://github.com/user-attachments/assets/26a39e14-7d0d-4b46-b58e-7231af4d8b55)

- Selecione esse Widget e arraste para seu dashboard

![image](https://github.com/user-attachments/assets/78003b0c-483a-48e3-9e77-434d560832b4)


</details>

<details>
<summary>Sensor de Umidade do Solo</summary>

- Crie uma datastream para capturar os valores de umidade do solo, também como virtual pin, a unidade usaremos Porcentagem(%).

![image](https://github.com/user-attachments/assets/3f83bc0d-f2ef-4fc6-baf5-251e4d8b024e)

- Arraste esse Widget para a dashboard

![image](https://github.com/user-attachments/assets/9d880834-e8f7-43df-bc2a-c669debd1df8)


</details>

<details>
<summary>Estados do Tanque de Água</summary>

- Crie uma datastream para monitorar o nível de água no tanque, criaremos como Enum.

![image](https://github.com/user-attachments/assets/c30028cb-1123-4f77-8552-a5b0f09414e7)

- Arraste esse Widget para a dashboard

![image](https://github.com/user-attachments/assets/b06ced4b-ff5f-477c-990c-69ed908a4631)

</details>

<details>
<summary>Irrigação</summary>

- Crie uma datastream para monitorar o status da irrigação com um gráfico por tempo (ligado/desligado), vamos criar como virtual pin.

![image](https://github.com/user-attachments/assets/9f016acd-730e-4f0a-b6cb-8153afed75ee)

- Arraste esse widget

![image](https://github.com/user-attachments/assets/466b4d15-2081-4d58-bffa-d4e61cb5a119)

</details>

<details>
<summary>Erros no Sistema</summary>

- Crie uma datastream para monitorar quaisquer erros no sistema, criaremos como Enum.

![image](https://github.com/user-attachments/assets/688bf16f-34b0-4b5e-9e8a-a18d921689d2)

- Arraste esse widget

![image](https://github.com/user-attachments/assets/8bd75a2a-1a4e-4157-9127-9c865ea1692c)


</details>

### Considerações

- Deverá ficar assim

#### Dashboard(HUD)

![image](https://github.com/user-attachments/assets/f4ace975-5c51-47d1-8bdc-57f7f49f617c)

### Alterações Necessárias no código

- No arquivo blynkHandler.h troque os TOKENS para o seu especifico da Blynk previamente ensinado:

![image](https://github.com/user-attachments/assets/fb595f4d-e775-452f-a01e-701f38a36f72)

