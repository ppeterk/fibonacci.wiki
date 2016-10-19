import java.util.*;
public class Nota {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		//scanner

		Scanner leia = new Scanner(System.in);

		//variaveis


		int contador = 1,
				nota = 0;


		//while e peça a nota


		
		
		while (contador <= 7 ){

			
			while (nota <= 0 || nota >= 100) {
				System.out.println("Aluno" + contador + "\nDigite sua nota: ");
				nota = leia.nextInt();

			
               
			if (nota >= 60){
				System.out.println("Aprovado");
			} else { System.out.println("Reprovado");
			}
			
			}
		
		}
		leia.close();
	}

}
