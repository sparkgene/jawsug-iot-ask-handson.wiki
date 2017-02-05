# OpenWeatherMapのキーを取得

[Sign Up](https://home.openweathermap.org/users/sign_up)

![sign up](images/openweathermap/owm_01.png)

ログイン情報を入力
![user info](images/openweathermap/owm_02.png)

アカウント作成後に表示される社名を聞いてくるダイアログは、`x` で閉じる。

## APIの動作確認

登録したメールアドレス宛にメールが届きます。

![mail](images/openweathermap/owm_03.png)

`Example of API call`に書かれているリンクをクリックすると、以下のような感じでJSONのデータが帰ってきます。

```
{"coord":{"lon":-0.13,"lat":51.51},"weather":[{"id":701,"main":"Mist","description":"mist","icon":"50n"}],"base":"stations","main":{"temp":275.65,"pressure":995,"humidity":93,"temp_min":273.15,"temp_max":278.15},"visibility":10000,"wind":{"speed":2.1,"deg":80},"clouds":{"all":12},"dt":1486189200,"sys":{"type":1,"id":5091,"message":0.0108,"country":"GB","sunrise":1486193602,"sunset":1486227377},"id":2643743,"name":"London","cod":200}
```

**注意**
APIキーが有効になるまで10分ほどかかります。
キーがまだ有効ではない場合は、以下のようなエラーが帰ってきます。

```
{
  "cod":401,
  "message": "Invalid API key. Please see http://openweathermap.org/faq#error401 for more info."
}
```

---

[Home](Home)　　[Lambdaの作成](lambda)
