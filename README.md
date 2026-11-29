# Prueba
Prueba Tecnica

### Ejercicio 1 (Conteo de votos)
Escribe una función que reciba una lista de votos y regrese el ganador y su número de votos. Ejemplo de entrada:
["Ana", "luis", "ANA ", "", null, "Luis", "Pedro"]
Considera que los nombres pueden venir con distintas mayúsculas o espacios, y que puede haber votos vacíos o nulos

Explicacion:
- Para llevar acabo la recabacion  de votos, use una array dinamica ya que no esta definido el numero de votos
- Para llevar el conteo de votos use HashMap (Por cuestion de tiempo, se implemento una solucion  n^2, ya que estan anidados dos for)



Nota: Se uso IA para generar el siguiente codigo, para normalizar la string y eliminar espacios e ingresarla a la arrayList

```
.toLowerCase().replaceAll("\\s+", "");
```


```
import java.util.ArrayList;

import java.util.HashMap;
import java.util.Map;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<String> list = new ArrayList<>();
        Map<String, Integer> map = new HashMap<>();
        list = inputVotes(sc);

        for (int i = 0; i < list.size(); i++) {
            System.out.println(list.get(i));
        }

        map = countVotes(list);

        System.out.println(map);
    }


#   Esta funcion se usa para agregar los nombres a la array
    public static  ArrayList<String> inputVotes(Scanner sc ){
        String name;
        String name_normalized;
        ArrayList<String> votes = new ArrayList<>();

        while(true){
            System.out.println("Ingresa el nombre del candidato: ");
            name = sc.nextLine();
            name_normalized = name.toLowerCase().replaceAll("\\s+", ""); //Estos se busco en internet

            if(name_normalized.equals("")){
                votes.add("null");
            }else {
                votes.add(name_normalized);
            }

            System.out.println("Agregar mas votos? y/n: ");
            String option = sc.nextLine();

            if(option.equals("n")){
                break;
            }
        }
        return votes;
    }


#    En esta funcion se usa para contar los votos de la ArrayList
    public static Map<String, Integer> countVotes(ArrayList<String> list){
        Map<String, Integer> votes = new HashMap<>();

        for(int i = 0; i < list.size(); i++){

            String name="";
            int counts=0;

            name = list.get(i);
            for(int j=0; j< list.size(); j++){
                if(name.equals(list.get(j))){
                    counts++;
                }
            }
            votes.put(name, counts);
        }
        return votes;
    }

}

```

