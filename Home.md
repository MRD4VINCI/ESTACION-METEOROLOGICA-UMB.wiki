## **Bienvenidos al Wiki proyecto de Estación Metorológica UMB!**
En esta Wiki se consignarán todas los hallazgos experimentales, códigos y montajes de la estación meterológica de la Universidad Manuela Beltrán - Sede Bogotá DC.

## Descripción General del Proyecto

## Diagrama de Entradas y Salidas
### Sensores
### Salidas
### Rutinas de diagnóstico

## Prueba inicial de sensores
### Descripción General del GPS
#### Montaje
#### Código



### **Descripción General del Barómetro**
##### El sensor BMP280 funciona utilizando un sensor piezoresistivo para medir la presión barométrica. La presión barométrica es la presión del aire que ejerce sobre la superficie de la Tierra. Esta presión varía con la altitud, por lo que el sensor BMP280 se puede utilizar para determinar la altitud.

El sensor BMP280 también incluye un sensor de temperatura. La temperatura afecta a la medición de la presión barométrica, por lo que es importante medir la temperatura al mismo tiempo que la presión.

#### **Especificaciones del sensor BMP280:**
##### * Rango de medición de presión: 300 hPa a 1100 hPa
##### * Precisión de la presión: ±1 hPa
##### * Rango de medición de temperatura: -40 °C a 85 °C
##### * Precisión de la temperatura: ±1 °C
##### * Interfaz digital: I2C o SPI
##### * Consumo de energía: 0,3 μA en modo de espera

#### Montaje
![](https://how2electronics.com/wp-content/uploads/2019/10/ESP32-BME280-Connection.jpg)


#### Código
[2]
```c

```
### Librerías Usadas 


## Referencias
**[2]** https://www.electronicwings.com/esp32/bmp280-barometer-sensor-interfacing-with-esp32

### Descripción General del sensor de calidad del aire
#### Montaje
#### Código
### Descripción General del sensor de temperatura/humedad relativa
#### Montaje
### Descripción General del sensor de iluminación
#### Montaje
#### Código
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
            client.println("<link rel=\"icon\" href=\"data:,\">");

            client.println("<style>html{font-family: Helvetica; display: inline-block; margin: 0px auto; text-align: center;}");
            client.println(".button {border: none;color: white;padding: 15px 32px; text-align: center;");
            client.println("text-decoration: none;display: inline-block;font-size: 16px; margin: 4px 2px;cursor: pointer;}");
            client.println(".button1 {background-color: #4CAF50;} /* Green */");
            client.println(".button2 {background-color: #008CBA;} /* Blue */");
            client.println("</style></head>");
            
            // Creación de botones 
            client.print("<body><h1>WebServer con ESP32</h1>");

            if(p=="off"){
              client.println("<button type='button' class='button button1' onClick=location.href='/LED=ON'> ENCENDER </button><br><br>");                          
                }
            else{
              client.println("<button type='button' class='button button2' onClick=location.href='/LED=OFF'> APAGAR </button><br><br>");                                               
              }
         
            client.print("</body></html>");
            client.println();
            
            // Rompe el codigo del while-loop
            break;
          } else {    // Limpiando variable
            currentLine = "";
          }
        } else if (c != '\r') {  // Si no hay retorno de carro
          currentLine += c;      // agrega al final de la linea
        }

        // Revisando el datos recibido del url
        if (currentLine.indexOf("GET /LED=ON") != -1) {
          digitalWrite(LED, HIGH);               // GET /LED=ON
          p="on";
        }
        if (currentLine.indexOf("GET /LED=OFF") != -1) {
          digitalWrite(LED, LOW);                // GET /LED=OFF
          p="off";
        }
      }
    }
    // cerrando la conexión
    client.stop();
    Serial.println("Cliente Desconectado");
  }
}
```

## Referencias
**[4]** https://todomaker.com/blog/esp32-webserver/, Henry Mora, consultada 8/3/2024