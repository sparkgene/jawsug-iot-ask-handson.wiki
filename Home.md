# Alexa Skills Kit初級ハンズオン

![Alexa Voice Service](wiki/images/home/home_01.png)

このハンズオンでは、四角の部分を体験してもらいます。

## Skillの種類
- Custom Skills
    - Skillを作ると言ったら、だいたいこれのこと。全部自分でやる代わりに、自由度は高い。
- Smart Home Skills
    - Philips Hueなどスマート家電の操作を決められた発話で操作できるようにするためのAPI。このSkillから呼ばれるもの（skill adapter）を開発する。
- Flash Briefing Skills
    - Alexa Flash Briefing向けSkill。AlexaにはRSSなどの読み上げ機能が備わっており、`Alexa, what's new` と話しかけると、登録されているRSSを拾って来て読み上げてくれます。

このハンズオンでは、`Custom Skills` を使います。

## ハンズオンで作るSkill

Alexaには元々天気を教えてくれる機能がありますが、これを自作してみようと思います。

天気の情報は[OpenWeatherMap](https://openweathermap.org/api)というサービスを利用します。

## まず最初に

Alexa Skills Kitのサンプルソースをダウンロードしてください。

https://github.com/sparkgene/jawsug-iot-ask-handson/archive/master.zip



## 注意事項
- Amazon.comのアカウントは作成済みですか？
- AWSマネージメントコンソールでRoleの作成など行いますので、その権限を持ったアカウントで作業してください。
- PCのマイクとスピーカーを利用します。利用可能な状態ですか？


---

[OpenWeatherMapの登録](OpenWeatherMap)
