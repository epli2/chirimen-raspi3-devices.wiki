## 受信
### Arduino
```c
#include <Wire.h>
#define ADDRESS 0x00 // 読み込むデバイスのアドレス

// 初期化
void setup()
{
  Wire.begin();
  Serial.begin(9600);
}

void loop()
{
  Wire.requestFrom(ADDRESS, 6); // デバイスから6byte受信バッファに読み込み

  while(Wire.available()) // 受信バッファの中身が存在する間
  {
    char c = Wire.read(); // 受信バッファから値を読み込み
    Serial.print(c); // 値を表示
  }

  delay(500);
}
```

### Javascript
```javascript
var i2cPort = null;
var slaveAddress = 0x00; // 読み込むスレーブデバイスのアドレス

// 初期化
navigator.requestI2CAccess().then((I2CAccess) => {
  i2cPort = I2CAccess.ports.get(1);
});

i2cPort.open(slaveAddress).then((i2cSlave) => {
  setInterval(() => {
    i2cSlave.readBytes(6).then((v) => { // スレーブデバイスから6byte読み込み
      console.log(v); // 値を表示
    }
  }, 500);
}
```

## 送信
### Arduino
```c
#include <Wire.h>
#define ADDRESS 0x00 // 書き込むスレーブデバイスのアドレス

byte val = 0; // 書き込む値

void setup()
{
  Wire.begin();
}

void loop()
{
  Wire.beginTransmission(ADDRESS); // スレーブデバイスに対して通信開始
  Wire.write(val); // 送信バッファに1byte書き込む
  Wire.endTransmission(); // 送信バッファからスレーブデバイスにデータを送信する

  delay(500);
}
```

### Javascript
```javascript
var i2cPort = null;
var slaveAddress = 0x00; // 書き込むスレーブデバイスのアドレス
var val = 0; // 書き込む値

// 初期化
navigator.requestI2CAccess().then((I2CAccess) => {
  i2cPort = I2CAccess.ports.get(1);
});

i2cPort.open(slaveAddress).then((i2cSlave) => {
  setInterval(() => {
    i2cSlave.writeByte(val); // 1byte書き込む
  }, 500);
}
```
Arduinoにある以下の関数での操作は現時点で対応なし
- SetClock()
  - クロックは固定
- onReceive(), onRequest()
  - ブラウザ側がスレーブとなるAPIは今のところない
