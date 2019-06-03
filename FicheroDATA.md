```java
import java.io.*;

public class DataOutputStramDataInputStream{

    public static void main(String [] args){


        String [] amigos={"Juan","Maria","Pepe","Manuela","Antonio","Carmen"};
        long [] telefonos={600325689,656457812,64859652,636561245,646124578,654894523};

//ESCRITURA
        try{
            FileOutputStream fs=new FileOutputStream("amigos.dat");
            DataOutputStream d=new DataOutputStream(fs);

            for(int i=0;i<amigos.length;i++){
                d.writeUTF(amigos[i]);
                d.writeLong(telefonos[i]);
            }
            if(d!=null){
                d.close();
                fs.close();
            }
        }
        catch(IOException e){
            e.printStackTrace();
        }

        //Leer un fichero y cadenas long
        try{
            File f=null;
            FileInputStream fe=null;
            DataInputStream d=null;

            try{
                f=new File("amigos.dat");
                if(f.exists()){
                    fe=new FileInputStream(f);
                    d=new DataInputStream(fe);
                    String s;
                    long l;

                    while(true){
                        s=d.readUTF();
                        l=d.readLong();
                        System.out.println(s+ " -> "+l);
                    }
                }
            }
            catch(EOFException eof){
                System.out.println("-----------------------------------");
            }
            catch(FileNotFoundException fnf){
                System.err.println("Fichero no encontrado" +fnf);
            }
            catch(IOException e){
                System.err.println("Se ha producido una IOException");
                e.printStackTrace();
            }
            catch(Throwable e){
                System.err.println("Error de programa: "+e);
            }
            finally{
                if(d!= null){
                    d.close();
                    fe.close();
                }
            }
        }
        catch(IOException e){
            e.printStackTrace();

        }
        
    }
}