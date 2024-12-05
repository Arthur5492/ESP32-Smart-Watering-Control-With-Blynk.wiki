# Sistema de Irrigação para Horta Medicinal

Este espaço é dedicado à documentação do projeto **ESP32 Smart Watering Control With Blynk**. Aqui você encontrará informações úteis para entender, usar e contribuir com este projeto.

---

## **Índice**
1. [Introdução](#introdução)
2. [Guia de Instalação](#guia-de-instalação)
3. [Hardware Necessário](#hardware-necessário)
2. [Estrutura do Projeto](#estrutura-do-projeto)
5. [Contribuindo](#contribuindo)
6. [FAQ](#faq)
7. [Referências](#referências)

---

## **Introdução**

O objetivo desse projeto é desenvolver um sistema de irrigação automática para uma Horta Medicinal contida na UFSC - Campus Araranguá. Esse trabalho é destinado a matéria Projeto Integrador I, contendo 4 membros no grupo: Arthur Rodrigues, Fernando Moretti, Lucas Schemes e Pedro Magnavita. Ao criar o sistema, ele torna mais eficiente o processo de monitoramento da horta, uma vez que possui sensores de controle de temperatura e umidade, trazendo como solução a irrigação automática quando for necessário, visando tornar mais fácil a rotina dos responsáveis por ela. 



## **Hardware Necessário**

Neste tópico serão listados os componentes/materiais essenciais utilizados para o seu funcionamento geral do projeto, contendo seus nomes e informações necessárias para o entendimento da organização e montagem dele, tendo como base o microcontrolador(ESP32), sendo o núcleo do sistema, assim como sensores conectados a ele para o envio e recebimento de dados.

- **ESP32**: microcontrolador responsável pelo funcionamento geral do sistema, controlando os sensores, assim como enviando os dados recebidos para o usuário.
- **DHT11**: sensor de temperatura e umidade do ar.
- **Soil Moisture sensor**: sensor de umidade do solo. 
- **RS385(12v)**: bomba d'agua para irrigar a horta medicinal.
- **Cabo Micro USB**: acessório de conexão utilizado para transferir dados e fornecer energia.
- **Solenoide**: dispositivo utilizado para abrir e fechar válvulas de água no sistema de irrigação.
- **Relé**: interruptor controlado eletricamente, permitindo o acionamento de dispositivos de maior potência, como válvulas e bombas.
- **Fios Jumper**: responsáveis pela conexão entre os componentes de hardware do sistema.



## **Guia de Instalação**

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

3. Execute o projeto:
     
     - **Abrir o Projeto no VS Code:**
     - No VS Code, vá em Arquivo > Abrir Pasta.
     - Selecione o diretório do projeto clonado.

     - **Enviar o Código para o ESP32:**
     - Conecte seu ESP32 ao computador via cabo USB.
     - No VS Code, clique no ícone do PlatformIO no canto esquerdo.
     - Escolha a opção Upload ou clique no botão em forma de seta para carregar o código para o ESP32.
     - Use o seguinte comando para rodar o programa:
    ```bash
    pio run --target upload
    ```



## **Estrutura do Projeto**

![image](https://github.com/user-attachments/assets/88fe33f7-acf0-4c17-a19a-dde27ac270ae)


Uma visão geral da organização dos diretórios e arquivos no projeto:

