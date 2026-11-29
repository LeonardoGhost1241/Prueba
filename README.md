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



### Ejercicio 2 ()
EJERCICIO 2 – Folios faltantes y duplicados
Escribe una función que reciba una lista de folios que deberían ir del 1 al N y regrese cuáles faltan y cuáles están duplicados. Ejemplo: lista [1, 2, 4, 4, 7, 5] con N = 8.
En el README comenta brevemente: ¿tu solución funcionaría bien con 10 millones de folios? ¿Por qué?


Explicacion:

- El primer for recorre toda la lista y se registra cada folio si no existe
- El segundo for pregunta si cada numero existe como llave, si no esta, lo agrega a la lista de faltantes 
- El ultimo for itera sobre los valores duplicados que sean mayores a uno y los agrega a duplicados 


```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> folios = List.of(1, 2, 4, 4, 7, 5);
        Map<String, List<Integer>> map = analizar(folios, 8);

        System.out.println("faltantes:  " + map.get("faltantes"));
        System.out.println("Duplicados: " + map.get("duplicados"));
    }

    public static Map<String, List<Integer>> analizar(List<Integer> folios, int n) {
        //veces que aparece cada folio
        Map<Integer, Integer> conteo = new HashMap<>();
        for (int folio : folios) {
            if (conteo.containsKey(folio)) {
                int actual = conteo.get(folio);
                conteo.put(folio, actual + 1);
            } else {
                conteo.put(folio, 1);
            }
        }

        //numeros de 1..n que no estan en el mapa
        ArrayList<Integer> faltantes = new ArrayList<>();
        for (int i = 1; i <= n; i++) {
            if (!conteo.containsKey(i)) {
                faltantes.add(i);
            }
        }

        //contar duplicados
        List<Integer> duplicados = new ArrayList<>();
        for (Map.Entry<Integer, Integer> e : conteo.entrySet()) {
            if (e.getValue() > 1) {
                duplicados.add(e.getKey());
            }
        }

 
        Map<String, List<Integer>> resultado = new HashMap<>();
        resultado.put("faltantes", faltantes);
        resultado.put("duplicados", duplicados);
        return resultado;
    }
}

```

¿tu solución funcionaría bien con 10 millones de folios? ¿Por qué?

Si, funcionaria, por que la complejidad del codio es de O(M+N+L) 




