[Android]TCP通信 - 受信
====

# 注意点

Androidでは``AndroidManifest.xml``に以下の記述を追記する必要がある。

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

また、通信処理はUIスレッドとは別のスレッドで行う必要がある。

# レイアウトコード

<details>

<summary>レイアウトコード</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".TcpReceiveActivity">

    <include
        layout="@layout/layout_header"
        android:id="@+id/header"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <TextView
        android:id="@+id/received_message"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toBottomOf="@id/header"/>

</android.support.constraint.ConstraintLayout>
```

</details>

![画像](./img/Android/TI_ANDROID_TcpReceive_image01.png)

# サンプルコード

```Java
package jp.team.e_works.tcpclientsample;

import android.os.Handler;
import android.os.HandlerThread;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.text.TextUtils;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import java.io.IOException;
import java.io.InputStream;
import java.net.Socket;

public class TcpReceiveActivity extends AppCompatActivity {

    private Socket mSocket = null;

    private Handler mMainHandler = null;
    private Handler mNetworkHandler = null;

    private TextView mReceiveMessage = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_tcp_receive);

        mMainHandler = new Handler(getMainLooper());

        HandlerThread handlerThread = new HandlerThread("NetworkThread");
        handlerThread.start();
        mNetworkHandler = new Handler(handlerThread.getLooper());

        mReceiveMessage = findViewById(R.id.received_message);

        final EditText inputIpAddress = findViewById(R.id.input_ipAddress);
        final EditText inputPort = findViewById(R.id.input_port);

        Button btnConnect = findViewById(R.id.btn_connect);
        btnConnect.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                final String ipAddress = inputIpAddress.getText().toString();
                final int port;
                try {
                    port = Integer.parseInt(inputPort.getText().toString());
                } catch (NumberFormatException e) {
                    e.printStackTrace();
                    return;
                }

                if(TextUtils.isEmpty(ipAddress) || port < 0) {
                    return;
                }

                mNetworkHandler.post(new Runnable() {
                    @Override
                    public void run() {
                        try {
                            mSocket = new Socket(ipAddress, port);

                            InputStream inputStream = mSocket.getInputStream();

                            String message = "";
                            do {
                                byte[] buffer = new byte[1024];
                                int n = 0;
                                int c;
                                while(n < buffer.length && (c = inputStream.read()) != -1) {
                                    if(c == 0x0A) {
                                        // LF改行
                                        break;
                                    }
                                    buffer[n++] = (byte)c;
                                }
                                message = new String(buffer, 0, n, "Shift_JIS");
                                updateMessage(message);
                            } while (!message.equals("quit"));

                            inputStream.close();
                            mSocket.close();
                        } catch (IOException e) {
                            e.printStackTrace();
                        }
                    }
                });
            }
        });
    }

    private void updateMessage(final String message) {
        mMainHandler.post(new Runnable() {
            @Override
            public void run() {
                String oldMessage = mReceiveMessage.getText().toString();
                mReceiveMessage.setText((oldMessage + "\n" + message));
            }
        });
    }
}
```