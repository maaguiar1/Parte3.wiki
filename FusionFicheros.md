```java
import java.util.*;
import java.io.*;

public class Fusion{

    public static void main(String [] args){

        FileOutputStream f=null;
        fusionTxt("fichero1.txt","fichero2.txt","fichero3.txt");
        

        

  
        

        

    }

    public static void fusionTxt(String fi1,String fi2, String f3){
        File f1=new File(fi1);
        File f2=new File(fi2);
        File fs=new File(f3);

        try{
            FileReader fr1=new FileReader(f1);
            BufferedReader br1=new BufferedReader(fr1);

            FileReader fr2=new FileReader(f2);
            BufferedReader br2=new BufferedReader(fr2);


            FileWriter fw=new FileWriter(fs);

            String s1,s2;
            int n1,n2;

            s1=br1.readLine();
            s2=br2.readLine();
            
            while(s1!=null && s2!=null){
                n1=Integer.parseInt(s1);
                n2=Integer.parseInt(s2);

                if(n1 < n2){
                    fw.write(s1);
                    fw.write("\r\n");
                    s1=br1.readLine();
                }
                else{
                    fw.write(s2);
                    fw.write("\r\n");
                    s2=br2.readLine();
                }

            }
            while(s1!=null){
                fw.write(s1);
                fw.write("\r\n");
                s1=br1.readLine();
            }
            while(s2!=null){
                fw.write(s2);
                fw.write("\r\n");
                s2=br2.readLine();
            }

            fr1.close();
            fr2.close();
            fw.close();
            
        }
        catch(IOException e){
            e.printStackTrace();
        }


    }
    


}