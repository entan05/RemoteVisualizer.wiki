[Java]TCP通信 - 送信
====

このページではJavaでのTCP通信(Client側)送信サンプルについて記載する。

# サンプルコード

```Java
import java.io.IOException;
import java.io.OutputStream;
import java.net.Socket;
import java.net.UnknownHostException;
import java.util.Scanner;

public class TcpClientSend {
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
            Socket socket = new Socket(ipAddress, port);
            OutputStream outputStream = socket.getOutputStream();

            Scanner scanner = new Scanner(System.in);
            String sendMessage = "";
            do {
                print("> ");
                sendMessage = scanner.nextLine();

                byte[] data = (sendMessage + "\n").getBytes();
                outputStream.write(data, 0, data.length);
                outputStream.flush();
            } while(!sendMessage.equals("quit"));

            scanner.close();
            outputStream.close();
            socket.close();
        } catch(UnknownHostException e) {
            e.printStackTrace();
        } catch(IOException e) {
            e.printStackTrace();
        }
    }

    private static void print(Object o) {
        System.out.print(o);
    }

    private static void println(Object o) {
        System.out.println(o);
    }
}
```