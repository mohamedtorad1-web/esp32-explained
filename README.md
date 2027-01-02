# ESP32 Explained

Example code for the **ESP32 Explained** Shorts by Dr. Mohamed A. Torad (Electronics and Communication Engineering, HTI) on the YouTube channel *Mohamed A. Torad* (@HTI2007).

Board: ESP32 DevKit, Arduino IDE with the ESP32 core 3.x. Serial Monitor at 115200 baud. Replace YOUR_WIFI / YOUR_PASSWORD with your own network.

## Part 1: ESP32 Board Tour

```cpp
void setup(){pinMode(2,OUTPUT);}            // blue LED on GPIO 2
void loop(){digitalWrite(2,!digitalRead(2));delay(500);}
```

## Part 2: Inside the ESP32 Chip

```cpp
void setup(){Serial.begin(115200);
  Serial.printf("Chip: %s rev %d, %d cores, %d MHz\n",ESP.getChipModel(),ESP.getChipRevision(),ESP.getChipCores(),ESP.getCpuFreqMHz());
  Serial.printf("Flash: %d MB, free heap: %d bytes\n",ESP.getFlashChipSize()/1048576,ESP.getFreeHeap());}
void loop(){}
```

## Part 3: ESP32 Pins Explained

```cpp
// Safe general GPIOs: 4, 13, 16-19, 21-23, 25-27, 32, 33. Input-only: 34, 35, 36(VP), 39(VN).
void setup(){pinMode(4,INPUT_PULLUP);pinMode(2,OUTPUT);}
void loop(){digitalWrite(2,digitalRead(4)==LOW);}
```

## Part 4: Analog: ADC, DAC and Touch

```cpp
void setup(){Serial.begin(115200);}
void loop(){int a=analogRead(34);           // ADC1, 0..4095
  dacWrite(25,a/16);                         // DAC1, 0..255
  Serial.printf("ADC=%d  touch T0=%d\n",a,touchRead(4));delay(200);}
```

## Part 5: Communication: UART, I2C, SPI

```cpp
#include <Wire.h>
void setup(){Serial.begin(115200);Wire.begin(21,22);
  for(byte a=1;a<127;a++){Wire.beginTransmission(a);if(Wire.endTransmission()==0)Serial.printf("I2C device at 0x%02X\n",a);}}
void loop(){}
```

## Part 6: PWM, Timers and Motors

```cpp
void setup(){ledcAttach(2,5000,8);}          // ESP32 core 3.x: pin, freq, bits
void loop(){for(int d=0;d<256;d++){ledcWrite(2,d);delay(4);}for(int d=255;d>=0;d--){ledcWrite(2,d);delay(4);}}
```

## Part 7: Wi-Fi, Bluetooth and ESP-NOW

```cpp
#include <WiFi.h>
void setup(){Serial.begin(115200);WiFi.mode(WIFI_STA);int n=WiFi.scanNetworks();
  for(int i=0;i<n;i++)Serial.printf("%s  %d dBm\n",WiFi.SSID(i).c_str(),WiFi.RSSI(i));}
void loop(){}
```

## Part 8: Deep Sleep and Low Power

```cpp
RTC_DATA_ATTR int boots=0;
void setup(){Serial.begin(115200);Serial.printf("Boot #%d\n",++boots);
  esp_sleep_enable_timer_wakeup(10ULL*1000000);esp_deep_sleep_start();}
void loop(){}
```

## Part 9: Connecting Sensors to ESP32

```cpp
#include <DHT.h>
DHT dht(4,DHT22);
void setup(){Serial.begin(115200);dht.begin();}
void loop(){Serial.printf("%.1f C, %.1f %%, light=%d\n",dht.readTemperature(),dht.readHumidity(),analogRead(34));delay(2000);}
```

## Part 10: The ESP32 Family

```cpp
void setup(){Serial.begin(115200);Serial.println(ESP.getChipModel());}   // ESP32, -S2, -S3, -C3, -C6, -H2
void loop(){}
```

## Part 11: Wi-Fi Station Mode

```cpp
#include <WiFi.h>
void setup(){Serial.begin(115200);WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");
  while(WiFi.status()!=WL_CONNECTED){delay(300);Serial.print(".");}
  Serial.printf("\nConnected, IP: %s\n",WiFi.localIP().toString().c_str());}
void loop(){}
```

## Part 12: Wi-Fi Access Point Mode

```cpp
#include <WiFi.h>
void setup(){Serial.begin(115200);WiFi.softAP("ESP32-AP","12345678");
  Serial.printf("AP IP: %s\n",WiFi.softAPIP().toString().c_str());}
void loop(){}
```

## Part 13: ESP32 Web Server

```cpp
#include <WiFi.h>
#include <WebServer.h>
WebServer srv(80);
void setup(){WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  pinMode(2,OUTPUT);
  srv.on("/",[](){srv.send(200,"text/html","<a href=/on>ON</a> <a href=/off>OFF</a>");});
  srv.on("/on",[](){digitalWrite(2,1);srv.send(200,"text/plain","LED on");});
  srv.on("/off",[](){digitalWrite(2,0);srv.send(200,"text/plain","LED off");});
  srv.begin();}
void loop(){srv.handleClient();}
```

## Part 14: MQTT for IoT

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
WiFiClient net; PubSubClient mq(net);
void setup(){WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  mq.setServer("broker.hivemq.com",1883);}
void loop(){if(!mq.connected())mq.connect("esp32-demo");mq.loop();
  mq.publish("hti/room1/light",String(analogRead(34)).c_str());delay(5000);}
```

## Part 15: Bluetooth Low Energy (BLE)

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
BLECharacteristic* ch;
void setup(){BLEDevice::init("ESP32-BLE");auto s=BLEDevice::createServer();
  auto svc=s->createService("4fafc201-1fb5-459e-8fcc-c5c9c331914b");
  ch=svc->createCharacteristic("beb5483e-36e1-4688-b7f5-ea07361b26a8",BLECharacteristic::PROPERTY_READ|BLECharacteristic::PROPERTY_NOTIFY);
  svc->start();BLEDevice::startAdvertising();}
void loop(){ch->setValue(String(analogRead(34)).c_str());ch->notify();delay(1000);}
```

## Part 16: ESP-NOW

```cpp
#include <WiFi.h>
#include <esp_now.h>
uint8_t peer[]={0x24,0x6F,0x28,0x00,0x00,0x00};   // receiver MAC (print WiFi.macAddress() on it)
void setup(){Serial.begin(115200);WiFi.mode(WIFI_STA);esp_now_init();
  esp_now_peer_info_t p={};memcpy(p.peer_addr,peer,6);esp_now_add_peer(&p);}
void loop(){int v=analogRead(34);esp_now_send(peer,(uint8_t*)&v,sizeof v);delay(1000);}
```

## Part 17: Deep Sleep

```cpp
RTC_DATA_ATTR int count=0;
void setup(){Serial.begin(115200);Serial.printf("Wake #%d, reading=%d\n",++count,analogRead(34));
  esp_sleep_enable_timer_wakeup(60ULL*1000000);   // 60 s
  esp_sleep_enable_ext0_wakeup(GPIO_NUM_33,0);     // or a button to GND
  esp_deep_sleep_start();}
void loop(){}
```

## Part 18: OTA Updates

```cpp
#include <WiFi.h>
#include <ArduinoOTA.h>
void setup(){WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  ArduinoOTA.setHostname("esp32-lab");ArduinoOTA.setPassword("change-me");ArduinoOTA.begin();pinMode(2,OUTPUT);}
void loop(){ArduinoOTA.handle();digitalWrite(2,millis()/500%2);}
```

## Part 19: FreeRTOS Tasks

```cpp
QueueHandle_t q;
void reader(void*){for(;;){int v=analogRead(34);xQueueSend(q,&v,0);vTaskDelay(pdMS_TO_TICKS(100));}}
void blinker(void*){pinMode(2,OUTPUT);for(;;){digitalWrite(2,!digitalRead(2));vTaskDelay(pdMS_TO_TICKS(500));}}
void setup(){Serial.begin(115200);q=xQueueCreate(10,sizeof(int));
  xTaskCreatePinnedToCore(reader,"reader",2048,NULL,1,NULL,1);
  xTaskCreatePinnedToCore(blinker,"blink",1024,NULL,1,NULL,0);}
void loop(){int v;if(xQueueReceive(q,&v,portMAX_DELAY))Serial.println(v);}
```

## Part 20: LittleFS File System

```cpp
#include <LittleFS.h>
void setup(){Serial.begin(115200);LittleFS.begin(true);
  File f=LittleFS.open("/log.txt","a");f.printf("%lu,%d\n",millis(),analogRead(34));f.close();
  f=LittleFS.open("/log.txt","r");while(f.available())Serial.write(f.read());f.close();}
void loop(){}
```

## Part 21: Preferences: Save Settings

```cpp
#include <Preferences.h>
Preferences p;
void setup(){Serial.begin(115200);p.begin("app",false);int n=p.getInt("boots",0)+1;p.putInt("boots",n);p.end();
  Serial.printf("This board has started %d times\n",n);}
void loop(){}
```

## Part 22: GPIO Interrupts

```cpp
volatile bool pressed=false; volatile int count=0;
void IRAM_ATTR isr(){pressed=true;count++;}
void setup(){Serial.begin(115200);pinMode(4,INPUT_PULLUP);attachInterrupt(4,isr,FALLING);}
void loop(){if(pressed){pressed=false;Serial.printf("Pressed %d times\n",count);}}
```

## Part 23: Hardware Timers

```cpp
hw_timer_t* t; volatile bool tick=false;
void IRAM_ATTR onTimer(){tick=true;}
void setup(){Serial.begin(115200);pinMode(2,OUTPUT);t=timerBegin(1000000);timerAttachInterrupt(t,&onTimer);timerAlarm(t,500000,true,0);}
void loop(){if(tick){tick=false;digitalWrite(2,!digitalRead(2));}}   // ESP32 core 3.x
```

## Part 24: Capacitive Touch

```cpp
const int TH=40;   // measure your own untouched/touched values first
void setup(){Serial.begin(115200);pinMode(2,OUTPUT);}
void loop(){int v=touchRead(4);digitalWrite(2,v<TH);Serial.println(v);delay(100);}
```

## Part 25: ESP32-CAM

```cpp
// ESP32-CAM (AI-Thinker): Tools > Board > "AI Thinker ESP32-CAM", PSRAM enabled.
// Open File > Examples > ESP32 > Camera > CameraWebServer,
// select #define CAMERA_MODEL_AI_THINKER, put your Wi-Fi name/password, upload with GPIO0 to GND,
// then remove the jumper, press reset, and open the IP address shown in the Serial Monitor.
```

## Part 26: HTTP Client and JSON

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
void setup(){Serial.begin(115200);WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  HTTPClient http;http.begin("http://worldtimeapi.org/api/timezone/Africa/Cairo");
  if(http.GET()==200){JsonDocument d;deserializeJson(d,http.getString());Serial.println((const char*)d["datetime"]);}http.end();}
void loop(){}
```

## Part 27: NTP Internet Time

```cpp
#include <WiFi.h>
#include <time.h>
void setup(){Serial.begin(115200);WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  configTime(2*3600,0,"pool.ntp.org");}   // Cairo = UTC+2
void loop(){struct tm t;if(getLocalTime(&t))Serial.println(&t,"%Y-%m-%d %H:%M:%S");delay(1000);}
```

## Part 28: Telegram Bot

```cpp
#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <UniversalTelegramBot.h>
WiFiClientSecure c; UniversalTelegramBot bot("YOUR_BOT_TOKEN",c); const String ME="YOUR_CHAT_ID";
void setup(){pinMode(2,OUTPUT);WiFi.begin("YOUR_WIFI","YOUR_PASSWORD");while(WiFi.status()!=WL_CONNECTED)delay(300);
  c.setCACert(TELEGRAM_CERTIFICATE_ROOT);bot.sendMessage(ME,"ESP32 online");}
void loop(){int n=bot.getUpdates(bot.last_message_received+1);for(int i=0;i<n;i++){auto&m=bot.messages[i];if(m.chat_id!=ME)continue;
  if(m.text=="/led_on"){digitalWrite(2,1);bot.sendMessage(ME,"LED on");}if(m.text=="/led_off"){digitalWrite(2,0);bot.sendMessage(ME,"LED off");}}delay(1000);}
```

## Part 29: ESP32-S3 and Native USB

```cpp
// ESP32-S3: Tools > USB Mode "USB-OTG (TinyUSB)". Acts as a USB keyboard.
#include "USB.h"
#include "USBHIDKeyboard.h"
USBHIDKeyboard kb;
void setup(){pinMode(0,INPUT_PULLUP);kb.begin();USB.begin();}
void loop(){if(digitalRead(0)==LOW){kb.print("Hello from ESP32-S3!");delay(500);}}   // press BOOT
```

## Part 30: I2S Digital Audio

```cpp
// MAX98357A: BCLK=26, LRC=25, DIN=22. Plays a 440 Hz tone (ESP32 core 3.x ESP_I2S).
#include <ESP_I2S.h>
I2SClass i2s;
void setup(){i2s.setPins(26,25,22);i2s.begin(I2S_MODE_STD,16000,I2S_DATA_BIT_WIDTH_16BIT,I2S_SLOT_MODE_MONO);}
void loop(){static float ph=0;int16_t b[256];for(int i=0;i<256;i++){b[i]=3000*sin(ph);ph+=2*PI*440/16000;}i2s.write((uint8_t*)b,sizeof b);}
```

## Part 31: Bluetooth Serial

```cpp
// Original ESP32 only (not S3/C3/C6). Pair from Android, use "Serial Bluetooth Terminal".
#include "BluetoothSerial.h"
BluetoothSerial SerialBT;
void setup(){Serial.begin(115200);SerialBT.begin("MyESP32");pinMode(2,OUTPUT);}
void loop(){if(SerialBT.available()){char c=SerialBT.read();if(c=='1')digitalWrite(2,HIGH);if(c=='0')digitalWrite(2,LOW);SerialBT.printf("LED %c\n",c);}}
```

## Part 32: WebSockets

```cpp
// Library: "WebSockets" by Markus Sattler. Browser: new WebSocket("ws://ESP_IP:81")
#include <WiFi.h>
#include <WebSocketsServer.h>
WebSocketsServer ws(81);
void setup(){WiFi.begin("SSID","PASS");while(WiFi.status()!=WL_CONNECTED)delay(300);ws.begin();}
void loop(){ws.loop();static uint32_t t=0;if(millis()-t>500){t=millis();String m=String(analogRead(34));ws.broadcastTXT(m);}}
```

## Part 33: Watchdog and Brownout

```cpp
// ESP32 Arduino core 3.x task watchdog: reset if loop() stops feeding it for 5 s
#include <esp_task_wdt.h>
void setup(){Serial.begin(115200);Serial.printf("Reset reason: %d\n",esp_reset_reason());   // 9 = brownout
  esp_task_wdt_config_t c={.timeout_ms=5000,.idle_core_mask=0,.trigger_panic=true};esp_task_wdt_reconfigure(&c);esp_task_wdt_add(NULL);}
void loop(){esp_task_wdt_reset();delay(100);}   // remove the reset call to see the watchdog fire
```

## Part 34: SD Card Data Logging

```cpp
// SD module: CS=5, SCK=18, MOSI=23, MISO=19. Card formatted FAT32.
#include <SD.h>
void setup(){Serial.begin(115200);if(!SD.begin(5)){Serial.println("SD failed");while(1);}}
void loop(){File f=SD.open("/log.csv",FILE_APPEND);f.printf("%lu,%d\n",millis(),analogRead(34));f.close();delay(1000);}
```

## Part 35: Addressable RGB LEDs

```cpp
// WS2812 data on GPIO 13, separate 5 V supply, common GND. Library: "Adafruit NeoPixel"
#include <Adafruit_NeoPixel.h>
Adafruit_NeoPixel s(30,13,NEO_GRB+NEO_KHZ800);
void setup(){s.begin();s.setBrightness(60);}
void loop(){static uint16_t h=0;for(int i=0;i<30;i++)s.setPixelColor(i,s.gamma32(s.ColorHSV(h+i*2000)));s.show();h+=256;delay(20);}
```

## License
MIT. Free to use in your classes and projects.