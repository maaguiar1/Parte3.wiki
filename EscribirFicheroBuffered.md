```java
String frase="Hola que tal";

try{
    File f1=new File("Fichero.txt");

    FileWriter fw=new FileWriter(f1);
    BufferedWriter bw=new BufferedWriter(fw);

    br.write(frase);

    fw.close;
}
catch(Exception e){
    e.printStackTrace();
}