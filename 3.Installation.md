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



## **Tutorial Blynk - Configuração Inicial**

Acesse a documentação da Blynk por esse [link](https://docs.blynk.io/en/getting-started/template-quick-setup) ou siga o nosso tutorial.

### Passos para Configuração:

1. **Crie sua conta na plataforma Blynk.**

2. **Habilitar modo desenvolvedor**
   *Atualmente, apenas 1 desenvolvedor é permitido por organização no modo free para evitar problemas de sincronização.*

3. **Criar o projeto:**
   - Clique em **Developer Zone** e, em seguida, **My templates**.
   - Crie um novo template.  
   ![Gif de criação de template](https://docs.blynk.io/~gitbook/image?url=https%3A%2F%2F1839001309-files.gitbook.io%2F~%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MBFTVMf7L6S67HOuqVC%252Fuploads%252FkEei6AaL3AdxYEAbFZtk%252F2-template%2520quick%2520setup.gif%3Falt%3Dmedia%26token%3D90ecb3f4-a215-4f7d-aa7c-4b978e40869f&width=768&dpr=4&quality=100&sign=bede33c6&sv=2)

4. **Configurar o projeto:**
   - Crie o projeto, preencha com um nome e, na seção de hardware, selecione **ESP32** e configure a conexão com o Wi-Fi.

![image](https://docs.blynk.io/~gitbook/image?url=https%3A%2F%2F1839001309-files.gitbook.io%2F~%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MBFTVMf7L6S67HOuqVC%252Fuploads%252F0pYDWlOfOUuSsK5kshHz%252F3-template%2520quick%2520setup-new%2520template%25201.png%3Falt%3Dmedia%26token%3D86d6a364-c264-4f65-99d2-101e328cebb2&width=768&dpr=4&quality=100&sign=62ccfdc6&sv=2)

5. **Crie um dispositivo:**
   - Clique em Devices, New Device e selecione para criar a partir do template
![Captura de tela 2024-12-06 104102](https://github.com/user-attachments/assets/76b2cfa1-8c9f-4a86-a21d-07ec36b619fa)
   - Então, selecione seu template criado previamente
![imagem_2024-12-06_104532833](https://github.com/user-attachments/assets/6611afc4-a031-476a-b989-0c679cc2853d)

6. **Tenha acesso aos tokens da Blynk
   - Para ser enviado os dados do seu projeto para a plataforma Blynk, esses tokens servem como uma conexão entre o seu projeto com um sistema de autenticação via Tokens.
   - Para acessar seus tokens, clique no seu dispositivo e em Developer tools, em Firmware info terá os seus **3** tokens

![imagem_2024-12-06_105356249](https://github.com/user-attachments/assets/8169fd6b-9ce3-4db8-9988-90ed45b4c01a)

![imagem_2024-12-06_105500144](https://github.com/user-attachments/assets/19254f46-130b-4972-a1a2-334938858de5)




7. **Crie sua HUD:**
   - Em Dispositivos, clique em Editar Dashboard.
   - Lá, você montará sua HUD para visualizar os dados sendo enviados para o celular.

![imagem_2024-12-06_110446974](https://github.com/user-attachments/assets/00320f06-7596-42df-bb96-ce75133a3c40)


Para continuar com esse tutorial, acesse a página da Blynk na nossa wiki [aqui](https://github.com/Arthur5492/ESP32-Smart-Watering-Control-With-Blynk/wiki/Blynk). Lá vamos ensinar a como montar sua hud e ligar os dados dos seus sensores com os componentes que a blynk oferece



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