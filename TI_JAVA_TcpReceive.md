[Java]TCP通信 - 受信
====

このページではJavaでのTCP通信(Client側)受信サンプルについて記載する。

# サンプルコード

```Java
import java.io.InputStream;
import java.net.Socket;

public class TcpClientReceive {
    public static void main(String[] args) {
        
        if(args.length < 2) {
            println("引数不足のため終了します。");
            return;
        }

        String ipAddress = args[0];
        int port;
        try {
            port = Integer.parseInt(args[1]);
        } catch (NumberFormatException e) {
            e.printStackTrace();
            return;
        }
        println("IPAddress : " + ipAddress + " Port : " + port);

        try {
            Socket socket = new Socket(ipAddress, port);
            InputStream inputStream = socket.getInputStream();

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
                println(message);
            } while(!message.equals("quit"));

            socket.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static void println(Object o) {
        System.out.println(o);
    }
}
```