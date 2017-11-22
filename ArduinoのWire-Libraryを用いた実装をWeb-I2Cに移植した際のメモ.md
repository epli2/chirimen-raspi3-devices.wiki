個人的に[Grove I2C ADC](https://www.switch-science.com/catalog/1445/)のドライバを実装する際つまづいたところがあったため記述。  
[I2C ADCの公式Wiki](http://wiki.seeed.cc/Grove-I2C_ADC/)のArduinoのサンプルコードを見ると、`Wire.requestFrom(ADDR_ADC121, 2)`とした後`Wire.read()`で値を取得しているのがわかる。  
しかし[Web I2C APIのスペック](https://rawgit.com/browserobo/WebI2C/master/index.html)を確認するとArduinoの[Wire Library](https://www.arduino.cc/en/Reference/Wire)におけるメソッドrequestFromに対応するものは見当たらない。  
そのため、現在のWeb I2C APIを用いてこのArduinoの実装を移植する際、メソッド[write16](https://rawgit.com/browserobo/WebI2C/master/index.html#read16)を用いた。
```javascript
this.i2cSlave.read16(GROVE_ADC_REGS.ADDR_RESULT).then((v) => {
  var a = ((v & 0x0f) << 8) & 0xfff;
  var b = v >> 8;
  var value = (a | b);
  resolve(value);
}
```

現在Chirimen Open Hardwareコミュニティのissueにおいて、追加のWeb I2C APIについて[議論されている](https://github.com/chirimen-oh/any-issues/issues/156)ここで提案されているAPIのうち、`readBytes(octet readLength)`を用いると  
[データシート](http://www.tij.co.jp/jp/lit/ds/snas415f/snas415f.pdf)のP.24 `A read operation can take place either of two ways:`以下での読み取り動作の記述を参考にして
```javascript
this.i2cSlave.writeByte(GROVE_ADC_REGS.ADDR_RESULT);
```
初期化時に以上の処理を追加した上で
```javascript
this.i2cSlave.readBytes(2).then((v) => {
  var a = ((v[0] & 0x0f) << 8) & 0xfff;
  var b = v[1];
  var value = (a | b);
  resolve(value);
}
```
とできる。  
issueにもあるように、議論中の追加APIはChirimen for Raspberry PI 3ですでに実装されているため、上記のコードは実際に使うことができます。