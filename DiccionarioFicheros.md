```java
import java.util.*;
import java.io.*;

public class DiccionarioConArrayList{
	static Scanner teclado = new Scanner (System.in);
	public static void main(String[] args) {
		
		ArrayList<Palabra> palabras = new ArrayList<Palabra>();
		int opt = 0,  pos;
		
		leerVocabulario(palabras);

		do {
			System.out.println("1. Introducir palabra");
			System.out.println("2. Diccionario de ingles");
			System.out.println("3. Diccionario de aleman");
			System.out.println("4. Diccionario de español");
			System.out.println("5. Terminar");
			
			System.out.println("\nEscriba opcion:");
			opt = teclado.nextInt();
			
			switch (opt) {
			case 1: 
				System.out.println("Palabra en ingles");
				String cad1 = teclado.next();				
				teclado.nextLine();
				System.out.println("Palabra en aleman");
				String cad2 = teclado.next();
				teclado.nextLine();
				System.out.println("Palabra en espaniol");
				String cad3 = teclado.next();
				teclado.nextLine();
				
				Palabra nueva = new Palabra (cad1, cad2, cad3);
				palabras.add(nueva);
				
				
			break;
			case 2: 
				boolean encontrado = false;
				System.out.println("Introduzca una palabra en ingles");
				String ing = teclado.next();
				
				/*
				for (int i=0; i<n && !encontrado; i++) 
					if (palabra[i].getPingles().equals(ing)) {
						System.out.println(palabra[i].toString());
						encontrado = true;
					} 
			   if (!buscar(palabra, n, ing, 1)) {
					System.out.println("No esta");
				}*/
				
				if ((pos=buscar2(palabras, ing, 1))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabras.get(pos));
				}
				
			break;
			case 3:
				System.out.println("Introduzca una palabra en aleman");
				String alm = teclado.next();
				/*
				if (!buscar(palabra, n, alm, 2)) {
					System.out.println("No esta");
				}*/
				if ((pos=buscar2(palabras, alm, 2))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabras.get(pos));
				}
			break;
			case 4:
				System.out.println("Introduzca una palabra en español");
				String esp = teclado.next();

				if ((pos=buscar2(palabras, esp, 3))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(palabras.get(pos));
				}
			break;
			case 5: 
			break;
			}
			
			
		} while (opt!=5);
		guardarVocabulario(palabras);

	}
	
	public static boolean buscar (Palabra [] palabra, int n, String pal, int idioma) {
		boolean encontrado = false;
		for (int i=0; i<n && !encontrado; i++)
			switch (idioma) {
			case 1:
				if (palabra[i].getPingles().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			case 2:
				if (palabra[i].getPaleman().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			case 3:
				if (palabra[i].getPespaniol().equals(pal)) {
					System.out.println(palabra[i].toString());
					encontrado = true;
				} 
			break;
			}
			
		
		return encontrado;
	}
	
	public static int buscar2 (ArrayList<Palabra> palabras,  String pal, int idioma) {
		int pos = -1;
		for (int i=0; i<palabras.size() && pos<0; i++)
			switch (idioma) {
			case 1:
				if (palabras.get(i).getPingles().equals(pal)) {
					pos = i;
				} 
			break;
			case 2:
				if (palabras.get(i).getPaleman().equals(pal)) {

					pos = i;
				} 
			break;
			case 3:
				if (palabras.get(i).getPespaniol().equals(pal)) {
					pos = i;
				} 
			break;
			}
			
		
		return pos;
	}


	public static void guardarVocabulario(ArrayList<Palabra> palabras){

		try{
		//	BufferedReader br=new BufferedReader(new FileReader(new File("palabras.txt")));
			FileWriter fw=new FileWriter(new File("palabras.txt"));

			for(int i=0;i<palabras.size();i++){
				String p1=palabras.get(i).getPingles()+"\r\n";
				String p2=palabras.get(i).getPespaniol()+"\r\n";
				String p3=palabras.get(i).getPaleman()+"\r\n";

				
				fw.write(p1);
				fw.write(p2);
				fw.write(p3);
			}
			

            
            
            fw.close();
         //   br.close();
            
		}
		catch(IOException e){
			e.printStackTrace();
		}
	}

	public static void leerVocabulario(ArrayList<Palabra> palabras){
		try{
            FileReader fr=new FileReader("palabras.txt");
            BufferedReader br=new BufferedReader(fr);

            String s1,s2,s3;
 
            while((s1=br.readLine())!=null ){
				s2=br.readLine();
				s3=br.readLine();
				palabras.add(new Palabra(s1,s2,s3));

            }
           

            fr.close();
           
            
        }
        catch(IOException e){
            e.printStackTrace();
        }


		
	}
	
}

public class Palabra {
	private String pingles;
	private String paleman;
	private String pespaniol;
	
	public Palabra () {
		
	}
	public Palabra(String pingles, String paleman, String pespaniol) {
		super();
		this.pingles = pingles;
		this.paleman = paleman;
		this.pespaniol = pespaniol;
	}
	
	public String getPingles() {
		return pingles;
	}
	public void setPingles(String pingles) {
		this.pingles = pingles;
	}
	public String getPaleman() {
		return paleman;
	}
	public void setPaleman(String paleman) {
		this.paleman = paleman;
	}
	public String getPespaniol() {
		return pespaniol;
	}
	public void setPespaniol(String pespaniol) {
		this.pespaniol = pespaniol;
	}
	
	public String toString() {
		return "Palabra [ingles=" + pingles + ", aleman=" + paleman + ", espaniol=" + pespaniol + "]";
	}
	
	
}