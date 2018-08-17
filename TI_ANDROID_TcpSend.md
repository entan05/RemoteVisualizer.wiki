[Android]TCP通信 - 送信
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
    tools:context=".TcpSendActivity">

    <include
        layout="@layout/layout_header"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <Button
        android:id="@+id/btn_send"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        android:textAllCaps="false"
        android:text="Send"
        android:enabled="false"/>

    <EditText
        android:id="@+id/input_message"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toTopOf="@id/btn_send"
        android:hint="Message"
        android:enabled="false"/>

</android.support.constraint.ConstraintLayout>
```

</details>

![画像](./img/Android/TI_ANDROID_TcpSend_image01.png)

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

import java.io.IOException;
import java.io.OutputStream;
import java.net.Socket;

public class TcpSendActivity extends AppCompatActivity {

    private EditText mInputMessage;
    private Button mBtnSend;

    private Socket mSocket = null;

    private Handler mMainHandler = null;
    private Handler mNetworkHandler = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_tcp_send);

        mMainHandler = new Handler(getMainLooper());

        HandlerThread handlerThread = new HandlerThread("NetworkThread");
        handlerThread.start();
        mNetworkHandler = new Handler(handlerThread.getLooper());

        mInputMessage = findViewById(R.id.input_message);

        mBtnSend = findViewById(R.id.btn_send);
        mBtnSend.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if(null != mSocket) {
                    final String sendMessage = mInputMessage.getText().toString();
                    mNetworkHandler.post(new Runnable() {
                        @Override
                        public void run() {
                            try {
                                OutputStream outputStream = mSocket.getOutputStream();

                                byte[] data = (sendMessage + "\n").getBytes();
                                outputStream.write(data, 0, data.length);
                                outputStream.flush();

                                clearInputMessage();
                            } catch (IOException e) {
                                e.printStackTrace();
                            }
                        }
                    });
                }
            }
        });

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

                            setControll(true);
                        } catch (IOException e) {
                            e.printStackTrace();
                        }
                    }
                });
            }
        });
    }

    private void setControll(final boolean isEnable) {
        mMainHandler.post(new Runnable() {
            @Override
            public void run() {
                mInputMessage.setEnabled(isEnable);
                mBtnSend.setEnabled(isEnable);
            }
        });
    }

    private void clearInputMessage() {
        mMainHandler.post(new Runnable() {
            @Override
            public void run() {
                mInputMessage.setText("");
            }
        });
    }
}
```