# Sistema de Irrigação para Horta Medicinal

Este espaço é dedicado à documentação do projeto **ESP32 Smart Watering Control With Blynk**. Aqui você encontrará informações úteis para entender, usar e contribuir com este projeto.

---

## **Índice**
1. [Introdução](#introdução)
2. [Hardware Necessário](#hardware-necessário)
3. [Guia de Instalação](#guia-de-instalação)
4. [Estrutura do Projeto](#estrutura-do-projeto)


---


## **Introdução**

O objetivo desse projeto é desenvolver um sistema de irrigação automática para uma Horta Medicinal contida na UFSC - Campus Araranguá. Esse trabalho é destinado a matéria Projeto Integrador I, contendo 4 membros no grupo: Arthur Rodrigues, Fernando Moretti, Lucas Schemes e Pedro Magnavita. Ao criar o sistema, ele torna mais eficiente o processo de monitoramento da horta, uma vez que possui sensores de controle de temperatura e umidade, trazendo como solução a irrigação automática quando for necessário, visando tornar mais fácil a rotina dos responsáveis por ela. 



## **Hardware Necessário**

Neste tópico serão listados os componentes/materiais essenciais utilizados para o seu funcionamento geral do projeto, contendo seus nomes e informações necessárias para o entendimento da organização e montagem dele, tendo como base o microcontrolador(ESP32), sendo o núcleo do sistema, assim como sensores conectados a ele para o envio e recebimento de dados.

<details>
  <summary> ESP32:</summary>
Microcontrolador responsável pelo funcionamento geral do sistema, controlando os sensores, assim como enviando os dados recebidos para o usuário.

![image](https://github.com/user-attachments/assets/37ea4bbb-8f1e-4767-b633-c8272073e4ed)

Código genérico em C++:
```cpp
#include <WiFi.h>

const char* ssid = "SEU_SSID";
const char* password = "SUA_SENHA";

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println("Conectando ao WiFi...");
  }
  
  Serial.println("Conexão estabelecida!");
}

void loop() {
  Serial.println("ESP32 funcionando!");
  delay(2000);
}

```
</details>


<details>
  <summary> DHT11:</summary>
Sensor de temperatura e umidade do ar.

![image](https://github.com/user-attachments/assets/febe7744-fd0c-448d-90e5-4257bd5daaed)

Código genérico em C++:
```cpp
#include <DHT.h>

#define DHTPIN 4    // Pino do ESP32 conectado ao DHT11
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  float temperatura = dht.readTemperature();
  float umidade = dht.readHumidity();

  if (isnan(temperatura) || isnan(umidade)) {
    Serial.println("Falha ao ler do sensor DHT11!");
    return;
  }

  Serial.printf("Temperatura: %.1f°C | Umidade: %.1f%%\n", temperatura, umidade);
  delay(2000);
}
```
</details>


<details>
  <summary> Soil Moisture sensor:</summary>
Sensor de umidade do solo.

![image](https://github.com/user-attachments/assets/51d7ffd2-15f6-45db-8018-580211f19da1)

Código genérico em c++:
```cpp
#define SOIL_PIN 34 // Entrada analógica do ESP32 conectada ao sensor

void setup() {
  Serial.begin(115200);
}

void loop() {
  int leitura = analogRead(SOIL_PIN);
  float umidade = map(leitura, 0, 4095, 100, 0); // Converte para percentual (0-100%)
  
  Serial.printf("Umidade do solo: %.1f%%\n", umidade);
  delay(2000);
}
```
</details>


<details>
  <summary> RS385(12v):</summary>
Bomba d'agua responsável por bombear a agua para irrigar a horta medicinal.

![image](https://github.com/user-attachments/assets/28d1a18e-fff2-4fee-a839-01020e0b8638)

Código genérico em c++:
```cpp
#define BOMBA_PIN 27 // Pino digital para controlar o relé da bomba

void setup() {
  pinMode(BOMBA_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  Serial.println("Ligando a bomba...");
  digitalWrite(BOMBA_PIN, HIGH);
  delay(5000); // Liga a bomba por 5 segundos

  Serial.println("Desligando a bomba...");
  digitalWrite(BOMBA_PIN, LOW);
  delay(5000); // Desliga a bomba por 5 segundos
}
```
</details>


<details>
  <summary> Solenoide:</summary>
Dispositivo utilizado para abrir e fechar válvulas de água no sistema de irrigação.

![image](https://github.com/user-attachments/assets/52bec764-fd37-4ba8-826d-19189be3b9c6)

Código genérico em c++:
```cpp
#define SOLENOIDE_PIN 26 // Pino digital para controlar o relé da válvula

void setup() {
  pinMode(SOLENOIDE_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  Serial.println("Abrindo válvula...");
  digitalWrite(SOLENOIDE_PIN, HIGH);
  delay(5000); // Abre a válvula por 5 segundos

  Serial.println("Fechando válvula...");
  digitalWrite(SOLENOIDE_PIN, LOW);
  delay(5000); // Fecha a válvula por 5 segundos
}
```
</details>


<details>
  <summary> Relé:</summary>
Interruptor controlado eletricamente, permitindo o acionamento de dispositivos de maior potência, como válvulas e bombas.

![image](https://github.com/user-attachments/assets/aef2c849-6fe2-42a3-965e-e74557469b1c)

Código genérico em c++:
```cpp
#define RELE_PIN 25 // Pino digital conectado ao relé

void setup() {
  pinMode(RELE_PIN, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  Serial.println("Ligando o relé...");
  digitalWrite(RELE_PIN, HIGH);
  delay(3000); // Relé ligado por 3 segundos

  Serial.println("Desligando o relé...");
  digitalWrite(RELE_PIN, LOW);
  delay(3000); // Relé desligado por 3 segundos
}
```
</details>


- **Cabo Micro USB**: acessório de conexão utilizado para transferir dados e fornecer energia.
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

