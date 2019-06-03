```java
import java.io.*;

public class EscrituraYLecturaFileWriterAndRead{
    public static void main(String []args){
        //Escribir un fichero
        FileOutputStream f=null;
        String []amigos={"Juan","Maria","Pepe","Manuela","Antonio","Carmen"};

        try{
            File fs=new File("amigos.txt");
            FileWriter fw=new FileWriter(fs);

            int i=0;
            for(String s:amigos){
                s=i+" "+s;
                fw.write(s,0,s.length());
                fw.write("\r\n");
                i++;
            }
            if(fw!=null)
                {fw.close();}
        }
        catch(IOException e){
            e.printStackTrace();
        }


        //Leer de un fichero
        File fe=new File("amigos.txt");
        if(fe.exists()){
            try{
                FileReader fr=new FileReader(fe);

                BufferedReader br=new BufferedReader(fr);
                String cadena;
                while((cadena =br.readLine())!=null){
                    System.out.println(cadena);
                }
                if(fr!=null)
                    {fr.close();}
            }catch(IOException e){
                e.printStackTrace();
            }
        }
    }
}