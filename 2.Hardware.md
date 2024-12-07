## Conexão Geral

![Conexões drawio (2)](https://github.com/user-attachments/assets/a3f6ba4e-7334-40a6-a27d-d8876bff33ad)

## Hardware Necessário

Neste tópico serão listados os componentes/materiais essenciais utilizados para o seu funcionamento geral do projeto, contendo seus nomes e informações necessárias para o entendimento da organização e montagem dele, tendo como base o microcontrolador(ESP32), sendo o núcleo do sistema, assim como sensores conectados a ele para o envio e recebimento de dados.


<details>
<summary>ESP32:</summary>
Microcontrolador responsável pelo funcionamento geral do sistema, recebendo sinais dos sensores, controlando os dispositivos, assim como enviando os dados recebidos para o usuário.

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
Sensor de umidade do solo. Ele conta com um comparador LM393, que compara dois sinais analógicos e fornece uma saída digital baseada no resultado dessa comparação.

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
  <summary> Sensor de Nível de Água:</summary>
Sensor de nível de agua do tanque. Serão dois, um de nível alto e outro de nível baixo.

![image](https://github.com/user-attachments/assets/a6a02256-d38e-4168-acee-72c46d93c5d3)

```cpp
#define SENSOR_BAIXO_PIN 2  // Pino para o sensor de nível baixo
#define SENSOR_ALTO_PIN 3   // Pino para o sensor de nível alto
#define BOMBA_PIN 4         // Pino para o controle da bomba d'água

void setup() {
  pinMode(SENSOR_BAIXO_PIN, INPUT);  // Configura o sensor de nível baixo como entrada
  pinMode(SENSOR_ALTO_PIN, INPUT);   // Configura o sensor de nível alto como entrada
  pinMode(BOMBA_PIN, OUTPUT);        // Configura a bomba como saída
  
  // Inicializa o sistema
  digitalWrite(BOMBA_PIN, LOW);      // Garante que a bomba começa desligada
  Serial.begin(9600);               // Inicializa a comunicação serial
}

void loop() {
  // Lê os estados dos sensores
  bool nivelBaixo = digitalRead(SENSOR_BAIXO_PIN);
  bool nivelAlto = digitalRead(SENSOR_ALTO_PIN);

  // Exibe os estados no monitor serial
  Serial.print("Nível baixo: ");
  Serial.println(nivelBaixo ? "ATIVO" : "INATIVO");
  
  Serial.print("Nível alto: ");
  Serial.println(nivelAlto ? "ATIVO" : "INATIVO");

  // Lógica de controle da bomba
  if (nivelBaixo == LOW && nivelAlto == LOW) {
    // Ambos os sensores estão inativos: tanque está vazio
    digitalWrite(BOMBA_PIN, HIGH);  // Liga a bomba
    Serial.println("Bomba LIGADA: Enchendo o tanque...");
  } else if (nivelAlto == HIGH) {
    // Sensor de nível alto ativo: tanque está cheio
    digitalWrite(BOMBA_PIN, LOW);   // Desliga a bomba
    Serial.println("Bomba DESLIGADA: Tanque cheio.");
  }

  // Pequeno atraso para estabilizar leituras
  delay(500);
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
  <summary> Válvula Solenoide:</summary>
Dispositivo responsável por abrir e fechar a válvula, controlando a passagem de água para o enchimento do tanque.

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