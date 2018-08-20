base64→画像への変換方法
====

# サンプルコード

```Java
import java.awt.image.BufferedImage;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.util.Base64;

import javax.imageio.ImageIO;

public class Base64toImage {

    public static void main(String[] args) {
        
        if(args.length < 2) {
            println("引数が足りません。");
            return;
        }

        String inputFilePath = args[0];
        File inputFile = new File(inputFilePath);
        if(!inputFile.exists()) {
            println("対象ファイルが存在しません。");
            return;
        }

        try {
            FileInputStream inputStream = new FileInputStream(inputFile);

            ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();

            byte[] b = new byte[1024];
            int len;
            while((len = inputStream.read(b, 0, b.length)) > 0) {
                byteArrayOutputStream.write(b, 0, b.length);
            }
            BufferedImage bImage = toBufferedImage(Base64.getDecoder().decode(byteArrayOutputStream.toString()));

            OutputStream outputStream = new FileOutputStream(args[1]);
            ImageIO.write(bImage, "png", outputStream);

            outputStream.close();
            byteArrayOutputStream.close();
            inputStream.close();
        } catch(Exception e) {
            e.printStackTrace();
        }
    }

    public static BufferedImage toBufferedImage(byte[] imageBinary) throws IOException {
        BufferedImage img = ImageIO.read(new ByteArrayInputStream(imageBinary));
        int width = img.getWidth();
        int height = img.getHeight();
        BufferedImage bufImage = new BufferedImage(img.getWidth(), height, BufferedImage.TYPE_INT_RGB);
        for(int y = 0; y < height; y++){
            for(int x = 0 ; x < width; x++){
                int c = img.getRGB(x, y);
                int r = c >> 16 & 0xff;
                int g = c >> 8 & 0xff;
                int b = c & 0xff;
                int rgb = 0xff000000 | r << 16 | g << 8 | b;
                bufImage.setRGB(x, y, rgb);
            }
        }
        return bufImage;
    }

    private static void println(Object o) {
        System.out.println(o);
    }
}
```