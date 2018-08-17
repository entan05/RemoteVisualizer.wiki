[Java]TCP通信 - 送受信
====

このページではJavaでのTCP通信(Client側)送受信サンプルについて記載する。

# サンプルコード
```Java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.Socket;
import java.util.Scanner;

public class TcpClientSendAndReceive {
    private static Socket mSocket = null;

    private static InputStream mInputStream = null;
    private static OutputStream mOutputStream = null;

    public static void main(String[] args) {    
        if(args.length < 2) {
            println("引数不足のため終了します。");
            return;
        }

        String ipAddress = args[0];
        int port;
        try {
            port = Integer.parseInt(args[1]);
        } catch(NumberFormatException e) {
            e.printStackTrace();
            return;
        }
        println("IPAddress : " + ipAddress + " Port : " + port);

        try {
            mSocket = new Socket(ipAddress, port);
        } catch(Exception e) {
            e.printStackTrace();
            return;
        }

        new Thread(new Runnable(){
            @Override
            public void run() {
                try {
                    mInputStream = mSocket.getInputStream();

                    String message = "";
                    do {
                        byte[] buffer = new byte[1024];
                        int n = 0;
                        int c;
                        while(n < buffer.length && (c = mInputStream.read()) != -1) {
                            if(c == 0x0A) {
                                // LF改行
                                break;
                            }
                            buffer[n++] = (byte)c;
                        }
                        message = new String(buffer, 0, n, "Shift_JIS");
                        println(message);
                    } while(!message.equals("quit"));

                    mInputStream.close();
                    mInputStream = null;
                    if(mOutputStream == null) {
                        mSocket.close();
                    }
                } catch(IOException e) {
                    e.printStackTrace();
                }
            }
        }).start();

        new Thread(new Runnable(){
            @Override
            public void run() {
                try {
                    mOutputStream = mSocket.getOutputStream();

                    Scanner scanner = new Scanner(System.in);
                    String sendMessage = "";
                    do {
                        print("> ");
                        sendMessage = scanner.nextLine();
    
                        byte[] data = (sendMessage + "\n").getBytes();
                        mOutputStream.write(data, 0, data.length);
                        mOutputStream.flush();
                    } while(!sendMessage.equals("quit"));

                    mOutputStream.close();
                    mOutputStream = null;
                    if(mInputStream == null) {
                        mSocket.close();
                    }
                } catch(IOException e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }

    private static void print(Object o) {
        System.out.print(o);
    }

    private static void println(Object o) {
        System.out.println(o);
    }
}
```