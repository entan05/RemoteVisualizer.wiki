[Android]TCP通信 - 送受信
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
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".TcpSendAndReceiveActivity">

    <include
        android:id="@+id/header"
        layout="@layout/layout_header"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <LinearLayout
        android:id="@+id/sends"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:orientation="horizontal">

        <EditText
            android:id="@+id/input_message"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:hint="Message"
            android:enabled="false"/>

        <Button
            android:id="@+id/btn_send"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="3"
            android:textAllCaps="false"
            android:text="Send"
            android:enabled="false"/>
    </LinearLayout>

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_below="@id/header"
        android:layout_above="@id/sends">
        <TextView
            android:id="@+id/received_message"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
    </ScrollView>
</RelativeLayout>
```

</details>

![画像](./img/Android/TI_ANDROID_TcpSendAndReceive_image01.png)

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
import java.io.OutputStream;
import java.net.Socket;

public class TcpSendAndReceiveActivity extends AppCompatActivity {

    private Socket mSocket = null;

    private InputStream mInputStream = null;
    private OutputStream mOutputStream = null;

    private Handler mMainHandler = null;
    private Handler mSendHandler = null;
    private Handler mReceiveHandler = null;

    private TextView mReceiveMessage = null;

    private EditText mInputMessage = null;
    private Button mBtnSend = null;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_tcp_send_and_receive);

        mMainHandler = new Handler(this.getMainLooper());

        HandlerThread sendHandlerThread = new HandlerThread("SendHandlerThread");
        sendHandlerThread.start();
        mSendHandler = new Handler(sendHandlerThread.getLooper());

        HandlerThread receiveHandlerThread = new HandlerThread("ReceiveHandlerThread");
        receiveHandlerThread.start();
        mReceiveHandler = new Handler(receiveHandlerThread.getLooper());

        mReceiveMessage = findViewById(R.id.received_message);

        mInputMessage = findViewById(R.id.input_message);

        mBtnSend = findViewById(R.id.btn_send);
        mBtnSend.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                final String sendMessage = mInputMessage.getText().toString();
                mSendHandler.post(new Runnable() {
                    @Override
                    public void run() {
                        try {
                            if(mSocket == null) {
                                return;
                            } else if(!mSocket.isConnected()) {
                                setControll(false);
                                return;
                            }
                            mOutputStream = mSocket.getOutputStream();

                            byte[] data = (sendMessage + "\n").getBytes();
                            mOutputStream.write(data, 0, data.length);
                            mOutputStream.flush();

                            clearInputMessage();
                        } catch (IOException e) {
                            e.printStackTrace();
                        }
                    }
                });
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

                mReceiveHandler.post(new Runnable() {
                    @Override
                    public void run() {
                        try {
                            mSocket = new Socket(ipAddress, port);

                            setControll(true);

                            mInputStream = mSocket.getInputStream();

                            String message;
                            do {
                                byte[] buffer = new byte[1024];
                                int n = 0;
                                int c;
                                while (n < buffer.length && mSocket.isConnected() && (c = mInputStream.read()) != -1) {
                                    if(c == 0x0A) {
                                        // LF改行
                                        break;
                                    }
                                    buffer[n++] = (byte)c;
                                }
                                message = new String(buffer, 0, n, "Shift_JIS");
                                updateReceiveMessage(message);
                            } while (!message.equals("quit"));

                            mInputStream.close();
                        } catch (IOException e) {
                            e.printStackTrace();
                        }
                    }
                });
            }
        });
    }

    private void updateReceiveMessage(final String message) {
        mMainHandler.post(new Runnable() {
            @Override
            public void run() {
                String oldMessage = mReceiveMessage.getText().toString();
                mReceiveMessage.setText((oldMessage + "\n" + message));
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