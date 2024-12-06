## **Instalação do projeto**

Siga as instruções abaixo para configurar o projeto em seu ambiente local:

1. Clone este repositório:
    
- **Use o seguinte comando no terminal:**
    ```bash
    git clone https://github.com/Arthur5492/ESP32-Smart-Watering-Control-With-Blynk/
    ```
2. Instale as dependências:
    
- **Instalar o PlatformIO IDE:**
     - Abra o Visual Studio Code (VS Code).
     - Acesse a aba de extensões (ícone de quadrados no menu lateral ou Ctrl+Shift+X).
     - Pesquise por PlatformIO IDE e clique em "Instalar".

3. Abra o projeto:
     
- **Abrir o Projeto no VS Code:**
     - No VS Code, vá em Arquivo > Abrir Pasta.
     - Selecione o diretório do projeto clonado.

## **Conexão Blynk**
<details>
<summary>**Conexão Blynk:**</summary>
Microcontrolador responsável pelo funcionamento geral do sistema, recebendo sinais dos sensores, controlando os dispositivos, assim como enviando os dados recebidos para o usuário.
</details>

## **Conexão do Circuito**
- **Foto do Hardware**
- Colocar: !Cuidado! Você pode modificar a conexão dos pinos dos componentes, mas se atente que alguns pinos não funcionarão, veja(colocar link do Hardware necessario pra mostrar os pinos do esp), caso queira, basta mudar a seção de pinos no main.cpp: 
´´´  
//PINS
  waterTank.setWaterLevelPins(18,19);
  soilMoisture.setPIN(34);
  dht11.setPIN(33);
  waterTank.setSolenoidPin(14);
  irrigationSystem.setPumpPIN(27);
  //ENDPINS
´´´

- **Enviar o Código para o ESP32:**
     - Conecte seu ESP32 ao computador via cabo USB.
     - No VS Code, clique no ícone do PlatformIO no canto esquerdo.
     - Escolha a opção Upload ou clique no botão em forma de seta para carregar o código para o ESP32.
     - Use o seguinte comando para rodar o programa:
    ```bash
    pio run --target upload
    ```