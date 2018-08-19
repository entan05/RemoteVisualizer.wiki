画像→base64への変換方法
====

# 変換方法

``Bitmap``オブジェクトに画像データが既に入っているとする。

```cs
// 画像データが入ったBitmapオブジェクト
Bitmap bitmap;

MemoryStream memoryStream = new MemoryStream();
bitmap.Save(memoryStream, ImageFormat.Bmp);
byte[] imageBytes = memoryStream.ToArray();

// byte配列をbase64文字列に変換
string base64String = Convert.ToBase64String(imageBytes);
```

# 確認方法

以下サイトで確認を行える。

* [Base64コード変換（デコード）](http://tomari.org/main/java/base64d.html)

出力されたままではなく、``data:image/bmp;base64,``という風に頭につける必要がある。

例）

**出力文字列**

```
Qk02MUcAAAAAADYAAAAoAAAAoAUAACoDAAABACAAAAAAAAAAAADEDgAAxA4AAAAAAAAAAAAA/Pv5//z7+f/8+/r//Pv5//...
```

**入力例**

```
data:image/bmp;base64,Qk02MUcAAAAAADYAAAAoAAAAoAUAACoDAAABACAAAAAAAAAAAADEDgAAxA4AAAAAAAAAAAAA/Pv5//z7+f/8+/r//Pv5//...
```

# 参考

* [How to convert Bitmap to a Base64 string?](https://stackoverflow.com/questions/10889764/how-to-convert-bitmap-to-a-base64-string)
* [ブラウザでBase64エンコードされた画像をデコードして閲覧する](http://blue-ham-cake1024.hatenablog.com/entry/2013/02/09/Base64%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%81%95%E3%82%8C%E3%81%9F%E7%94%BB%E5%83%8F%E3%82%92%E3%83%87%E3%82%B3%E3%83%BC%E3%83%89%E3%81%97%E3%81%A6%E9%96%B2%E8%A6%A7%E3%81%99)