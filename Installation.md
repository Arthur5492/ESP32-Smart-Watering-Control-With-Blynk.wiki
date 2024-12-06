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
<summary>Conexão Blynk:</summary>
# Tutorial Blynk - Configuração Inicial

Acesse a documentação da Blynk por esse [link](https://docs.blynk.io/en/getting-started/template-quick-setup) ou siga o nosso tutorial.

## Passos para Configuração:

1. **Crie sua conta na plataforma Blynk.**

2. **Habilitar modo desenvolvedor**
   *Atualmente, apenas 1 desenvolvedor é permitido por organização no modo free para evitar problemas de sincronização.*

3. **Criar o projeto:**
   - Clique em **Developer Zone** e, em seguida, **My templates**.
   - Crie um novo template.  
   ![Gif de criação de template](insert-a-gif-link-here)

4. **Configurar o projeto:**
   - Crie o projeto, preencha com um nome e, na seção de hardware, selecione **ESP32** e configure a conexão com o Wi-Fi.

5. **Obter o Token do Projeto:**
   - Acesse seu projeto e veja o seu **token** na seção **Firmware Configuration**. Ele é necessário para conectar seu projeto à plataforma Blynk pelo código.

6. **Baixe o aplicativo Blynk no celular:**
   - Acesse sua conta e vá para o modo desenvolvedor.
   - Lá, você montará sua HUD para visualizar os dados sendo enviados para o celular.

Para continuar com esse tutorial, acesse a página da Blynk na nossa [wiki aqui](https://github.com/Arthur5492/ESP32-Smart-Watering-Control-With-Blynk/wiki/Blynk).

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