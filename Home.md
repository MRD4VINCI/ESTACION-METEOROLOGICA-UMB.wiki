## **Bienvenidos al Wiki proyecto de Estación Metorológica UMB!**
En esta Wiki se consignarán todas los hallazgos experimentales, códigos y montajes de la estación meterológica de la Universidad Manuela Beltrán - Sede Bogotá DC.

## Descripción General del Proyecto
Los recientes incendios en Colombia, atribuidos al fenómeno del Niño, han resaltado la necesidad crítica de monitorear y comprender las condiciones climáticas en tiempo real. En respuesta a esta necesidad, se propone el desarrollo de una estación meteorológica de tamaño reducido y fácilmente desplegable. Esta estación proporcionará información en tiempo real sobre varios aspectos climáticos clave para mejorar la vigilancia y la respuesta ante situaciones ambientales adversas.

## Diagrama de Entradas y Salidas
### Sensores
### Salidas
### Rutinas de diagnóstico

## Prueba inicial de sensores
### **Descripción General del GPS**
El módulo NEO-6M v2 de u-blox es un receptor GPS compacto y preciso diseñado para dispositivos electrónicos. Utiliza tecnología de posicionamiento satelital para calcular la ubicación con alta precisión. Sus características incluyen conexión UART para comunicarse con dispositivos, consumo eficiente de energía, actualizaciones rápidas de posición, tamaño compacto y compatibilidad con el estándar NMEA. Además, es capaz de rastrear múltiples constelaciones de satélites, como GPS, GLONASS y Galileo, mejorando la precisión y disponibilidad de la señal en diferentes regiones del mundo.

#### Montaje
[1]
![](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/Connect-ESP32-with-GPS-Modu.png)

#### Código
[1]
```c
#include <TinyGPS++.h>

#define GPS_BAUDRATE 9600  // The default baudrate of NEO-6M is 9600

TinyGPSPlus gps;  // the TinyGPS++ object

void setup() {
  Serial.begin(9600);
  Serial2.begin(GPS_BAUDRATE);

  Serial.println(F("ESP32 - GPS module"));
}

void loop() {
  if (Serial2.available() > 0) {
    if (gps.encode(Serial2.read())) {
      if (gps.location.isValid()) {
        Serial.print(F("- latitude: "));
        Serial.println(gps.location.lat());

        Serial.print(F("- longitude: "));
        Serial.println(gps.location.lng());

        Serial.print(F("- altitude: "));
        if (gps.altitude.isValid())
          Serial.println(gps.altitude.meters());
        else
          Serial.println(F("INVALID"));
      } else {
        Serial.println(F("- location: INVALID"));
      }

      Serial.print(F("- speed: "));
      if (gps.speed.isValid()) {
        Serial.print(gps.speed.kmph());
        Serial.println(F(" km/h"));
      } else {
        Serial.println(F("INVALID"));
      }

      Serial.print(F("- GPS date&time: "));
      if (gps.date.isValid() && gps.time.isValid()) {
        Serial.print(gps.date.year());
        Serial.print(F("-"));
        Serial.print(gps.date.month());
        Serial.print(F("-"));
        Serial.print(gps.date.day());
        Serial.print(F(" "));
        Serial.print(gps.time.hour());
        Serial.print(F(":"));
        Serial.print(gps.time.minute());
        Serial.print(F(":"));
        Serial.println(gps.time.second());
      } else {
        Serial.println(F("INVALID"));
      }

      Serial.println();
    }
  }

  if (millis() > 5000 && gps.charsProcessed() < 10)
    Serial.println(F("No GPS data received: check wiring"));
}
```
##Referencias
**[1]** https://circuitdigest.com/microcontroller-projects/interfacing-neo6m-gps-module-with-esp32

### **Descripción General del Barómetro**
El sensor BMP280 funciona utilizando un sensor piezoresistivo para medir la presión barométrica. La presión barométrica es la presión del aire que ejerce sobre la superficie de la Tierra. Esta presión varía con la altitud, por lo que el sensor BMP280 se puede utilizar para determinar la altitud.

El sensor BMP280 también incluye un sensor de temperatura. La temperatura afecta a la medición de la presión barométrica, por lo que es importante medir la temperatura al mismo tiempo que la presión.

**Especificaciones del sensor BMP280:**
* Rango de medición de presión: 300 hPa a 1100 hPa
* Precisión de la presión: ±1 hPa
* Rango de medición de temperatura: -40 °C a 85 °C
* Precisión de la temperatura: ±1 °C
* Interfaz digital: I2C o SPI
* Consumo de energía: 0,3 μA en modo de espera

#### Montaje
![](https://how2electronics.com/wp-content/uploads/2019/10/ESP32-BME280-Connection.jpg)


#### Código
[2]
```c
#include <BMP280_DEV.h>  //Biblioteca
float temperatura, presion, altitud;
BMP280_DEV bmp280;  //Inicializar el Sensor

void setup() {
  Serial.begin(9600);  //Velocidad del serial
  bmp280.begin(BMP280_I2C_ALT_ADDR);
  bmp280.setTimeStandby(TIME_STANDBY_2000MS);  // Medir cada 2 segs
}

void loop() {
  bmp280.startNormalConversion();
  if (bmp280.getMeasurements(temperatura, presion, altitud))

  {
    Serial.print(temperatura);
    Serial.print(F(" °C "));  // Imprima Temperatura En hPa

    Serial.print(presion);
    Serial.print(F(" hPa "));  // Imprima Presion En hPa

    Serial.print(altitud);
    Serial.println(F(" m"));  // Imprima Altura a nivel del mar
  }
}
```
### Librerías Usadas 


## Referencias
**[2]** https://www.electronicwings.com/esp32/bmp280-barometer-sensor-interfacing-with-esp32

### Descripción General del sensor de calidad del aire
#### Montaje
![](https://how2electronics.com/wp-content/uploads/2021/02/CCS811-ESP32.jpg)
#### Código
[3]
```c
#include "Adafruit_CCS811.h"

Adafruit_CCS811 ccs;

void setup() {
  Serial.begin(9600);

  Serial.println("CCS811 test");

  if(!ccs.begin()){
    Serial.println("Failed to start sensor! Please check your wiring.");
    while(1);
  }
  while(!ccs.available());
}

void loop() {
  if(ccs.available()){
    if(!ccs.readData()){
      Serial.print("CO2: ");
      Serial.print(ccs.geteCO2());
      Serial.print("ppm, TVOC: ");
      Serial.println(ccs.getTVOC());
    }
    else{
      Serial.println("ERROR!");
      while(1);
    }
  }
  delay(500);
}
```
### Descripción General del sensor de temperatura/humedad relativa
#### Montaje
#### Código
[4]
```c
#include "Adafruit_Sensor.h"
#include "Adafruit_AM2320.h"

Adafruit_AM2320 am2320 = Adafruit_AM2320();

void setup() {
  Serial.begin(9600);
  while (!Serial) {
  }

  Serial.println("Adafruit AM2320 Basic Test");
  am2320.begin();
}

void loop() {
  Serial.print("Temp: "); Serial.println(am2320.readTemperature());
  delay(500);
  Serial.print("Hum: "); Serial.println(am2320.readHumidity());

  delay(2000);
}
```
### Descripción General del sensor de iluminación
#### Montaje
#### Código

[5]
```c
#include <BH1750.h>
#include <Wire.h>

BH1750 lightMeter(0x23);

void setup() {

  Serial.begin(9600);

  // Initialize the I2C bus (BH1750 library doesn't do this automatically)
  Wire.begin();
 
  if (lightMeter.begin(BH1750::CONTINUOUS_HIGH_RES_MODE)) {
    Serial.println(F("BH1750 Advanced begin"));
  } else {
    Serial.println(F("Error initialising BH1750"));
  }
}

void loop() {
  if (lightMeter.measurementReady()) {
    float lux = lightMeter.readLightLevel();
    Serial.print("Light: ");
    Serial.print(lux);
    Serial.println(" lx");
  }
}
```

### Descripción General del Datalogger
#### Montaje
#### Código
### Descripción General del Servidor Web (Websocket)
#### Montaje
#### Código
[2]
```c
#include <WiFi.h>       // Añade ibreria
#define LED 2           // Indica pin que se usará (D2)

String p="off";         // dato de apagado del led

// Credenciales de wifi 
// Reemplazar con datos de tu red
const char *ssid = "SSID";
const char *password = "Contraseña";

// Crea servidor llamado "server" y establece el puerto 80 para acceder
WiFiServer server(80);      

void setup() {
  //Configura D2 como salida y lo pone en un estado bajo (0)
  pinMode(LED, OUTPUT);
  digitalWrite(LED, LOW);

  //Inicia puerto serial a velocidad de 115200 baudios
  Serial.begin(115200);  
  Serial.println();
  Serial.println("Configurando");

  // Inicia conexión WiFi con las datos de la red especificados
  WiFi.begin(ssid, password);     //configurando las credenciales

  Serial.print("Conectandome");
  while (WiFi.status() != WL_CONNECTED)    // Espera conexión a la red
  {
    delay(500);
    Serial.print(".");                      // Imprime puntos 
  }

  Serial.println();
  Serial.print("Conectado, La dirección IP es: ");
  Serial.println(WiFi.localIP());                    // Imprime la IP del ESP32
 
  server.begin();                                   // Inicia el servidor
  Serial.println("Servidor iniciado");
}

void loop() {
  WiFiClient client = server.available();   // Recibe las conexciones de clientes

  if (client) {                             // Si hay un cliente
    Serial.println("Nuevo cliente.");       // Indica el acceso de un cliente
    String currentLine = "";                // Variable para datos de fin de linea
    while (client.connected()) {            // Cliente conectado
      if (client.available()) {             // Datos disponibles para ser leido
        char c = client.read();             // Lectura de byte en variable C
        Serial.write(c);                    // Muestra los datos
        
        if (c == '\n') {                    // Si el byte es un caracter de nuevo salto de linea

          if (currentLine.length() == 0) {    // Si no hay caracteres, entonces lanza el codgo HTML
            client.println("HTTP/1.1 200 OK");
            client.println("Content-type:text/html");
            client.println("Connection: close");
            client.println();

            client.println("<!DOCTYPE html><html>");
            client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");
            client.println("<META HTTP-EQUIV='Refresh' CONTENT='0.5'>");
            client.println("<link rel=\"icon\" href=\"data:,\">");
            client.println("<style>html{font-family: Helvetica; display: inline-block; margin: 0px auto; text-align: center;}");
            client.println("</style></head>");

            // HTML de la estación meteorológica
            client.println("<body><h1>Estacion Meteorologica</h1>");
            client.println("<h2>Ubicacion</h2>");
            client.println("<p>Dato del sensor de ubicacion: <span id=\"ubicacion\"></span></p>");
            client.println("<h2>Sensor Touch esp32: </h2>"+ String(touchRead(T0)));
            client.println("<h2>Medicion de Barometro</h2>");
            client.println("<p>Medicion de Temperatura: <span id=\"temperatura\"></span></p>");
            client.println("<p>Medicion de Presion del Aire: <span id=\"presion_aire\"></span></p>");
            client.println("<h2>Calidad del Aire</h2>");
            client.println("<p>Medicion del sensor de la calidad del aire: <span id=\"calidad_aire\"></span></p>");
            client.println("<h2>Iluminacion</h2>");
            client.println("<p>Medicion del sensor de iluminacion: <span id=\"iluminacion\"></span></p>");



            client.println("</body></html>");

            // Romper el ciclo while-loop
            break;
          } else {
            currentLine = "";
          }
        } else if (c != '\r') {
          currentLine += c;
        }
      }
    }
    client.stop();
    Serial.println("Cliente Desconectado");
  }
}
```

## Referencias
**[4]** https://todomaker.com/blog/esp32-webserver/, Henry Mora, consultada 8/3/2024