```java

try{
    FileReader fr=new FileReader("fichero1.txt");
    BufferedReader br=new BufferedReader(fr);

    String linea="";

    while(linea!=null){
        linea=br.readLine();

        if(linea!=null){
            System.out.println(linea);
        }
    }

    fr.close();
}
catch(Exception e){
    e.printStackTrace();
}