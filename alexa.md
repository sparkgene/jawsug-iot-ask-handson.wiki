# Alexa Appとechosimを使う

Skillの動作がある程度確認できました。ここからは実際の利用者に近い形での動作確認をしていきます。

## Alexa Appの登録

http://alexa.amazon.com/spa/index.html
こちらのリンクをPC開くと、Alexa Appを利用することが出来ます。
Amazon.comのアカウントでログインしてください。
![alexa](images/alexa/alexa_01.png)

---
Amazon Echoのセットアップウィザードが始まりますが、
![alexa](images/alexa/alexa_02.png)
ここは無視して、http://alexa.amazon.com/spa/index.html#cards を開きます

![alexa](images/alexa/alexa_03.png)

---
`Settings` のメニューをクリックします。現状、Echoデバイスが何も登録されていないはずです。
![alexa](images/alexa/alexa_04.png)

---

次に、Alexa Voice Serviceを利用して作られた、Alexaのシミュレータを開きます。   
https://echosim.io/

![alexa](images/alexa/alexa_05.png)

`Login with Amazon` をクリックします。  

---

Amazonアカウントでechosimを利用するので、Amazon.comのアカウントでログインします。

![alexa](images/alexa/alexa_06.png)

---

`Okay` をクリックします。
![alexa](images/alexa/alexa_07.png)

---

echosim が使える状態になりました。

![alexa](images/alexa/alexa_08.png)

---

試しにAlexa Appに戻ってリロードしてみると、echosimがデバイスとして追加されているのがわかります。

![alexa](images/alexa/alexa_09.png)

## Skillを使う

メニューの `Skills`をクリックします。

![alexa](images/alexa/alexa_10.png)

---

利用できるSkillが表示されますが、右上の`your skills`をクリックして、自分のEchoに登録されているSkillの一覧を表示します。

![alexa](images/alexa/alexa_11.png)

---

開発版のSkillはココに表示されています。
インストールしたSkillもココに表示されます。

![alexa](images/alexa/alexa_12.png)

クリックして詳細を開くとinvocation nameなどが確認できます。

![alexa](images/alexa/alexa_13.png)

---

## echosimでskillを使ってみましょう

マイクのアイコンをクリックしている間に発話されている內容を聞き取ってくれます。
![alexa](images/alexa/alexa_14.png)

Invocation nameを `my forecast` で登録していた場合、クリックしながら、以下の発話を一つづつ試してみてください

- ask my forecast
  - new yorkの天気が帰ってきます
- ask my forecast what is tokyo forecast
  - 東京の天気が帰ってきます

## Alexa AppでCardを確認しましょう

http://alexa.amazon.com/spa/index.html#cards

Alexa Appのカードが表示されている画面に戻ると、さきほどechosimで試した発話が、表示されているはずです。

![alexa](images/alexa/alexa_15.png)

Alexaがどう聞き取ったかも表示されています。
この文章をクリックすると、自分の発話が聞こえます。
![alexa](images/alexa/alexa_16.png)

## 解説

Alexa Appに表示されているこの情報は、Skillが返すデータで指定します。

```
"card": {
    "type": "Standard",
    "title": title,
    "text": card_text,
    "image": {
        "smallImageUrl": image_url
    }
},
```

カードには以下の3タイプあります
- Simple
  - テキストのみの標準的なもの
- Standard
  - テキストと画像を含むもの
- LinkAccount
  - Account Linkingで利用するもの。既存のサービスとユーザーのヒモ付をOAuthを使ってやるときなど

[カードの解説](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/providing-home-cards-for-the-amazon-alexa-app)

**注意**

Alexa Appに表示させる画像ファイルをS3に置く場合、CORSの設定をしておく必要があります。

```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>http://ask-ifr-download.s3.amazonaws.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
    </CORSRule>
</CORSConfiguration>
```

---

[Home](Home)　　[付録](appendix)
