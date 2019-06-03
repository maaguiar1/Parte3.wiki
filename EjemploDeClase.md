```java
import java.util.*;
import java.io.*;

public class Articulos implements java.io.Serializable{

    private int codigoArticulo;
    private int seccion;
    private String descripcion;
    private double precio;
    private int existencias;

    public Articulos(int codigoArticulo,int seccion,String descripcion,double precio,int existencias){
        
        this.codigoArticulo=codigoArticulo;
        this.seccion=seccion;
        this.descripcion=descripcion;
        this.precio=precio;
        this.existencias=existencias;

    }

    public void setCodigoArticulo(int codigoArticulo){
        this.codigoArticulo=codigoArticulo;

    }
    public int getCodigoArticulo(){
        return codigoArticulo;
    }


    public void setSeccion(int seccion){
        this.seccion=seccion;
    }
    public int getSeccion(){
        return seccion;
    }

    public void setDescripcion(String descripcion){
        this.descripcion=descripcion;
    }
    public String getDescripcion(){
        return descripcion;
    }

    public void setPrecio(double precio){
        this.precio=precio;
    }
    public double getPrecio(){
        return precio;
    }

    public void setExistencias(int existencias){
        this.existencias=existencias;
    }
    public int getExistencias(){
        return existencias;
    }
    public String toString(){

        return codigoArticulo+" "+seccion+" "+descripcion+" "+precio+" "+existencias;
    }
}