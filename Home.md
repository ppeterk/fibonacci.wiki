import java.util.*;
public class FibonacciWhile {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner leia = new Scanner (System.in);

		//variáveis
		int 	menu,
		contador,
		anterior,
		atual,
		resultado,
		numero;

		//Loop
		while (true){ //Loop eterno
			//Menu
			System.out.println("1 - Fibonacci "
					+ "\n2 - Fatorial"
					+ "\n3 - Finalizar");

			menu = leia.nextInt();

			switch(menu){
			case 1:
				System.out.println("Cálculo do Fibonacci - com While");

				System.out.println("Digite a quantidade de termos (inteiro e positivo): ");
				numero = leia.nextInt();

				while (numero <= 0){
					System.out.println("Inválido. Digite novamente: ");
					numero = leia.nextInt();
				}

				anterior = 0;
				atual = 1;
				contador = 1;

				System.out.println(anterior);
				if (numero >= 2){
					System.out.println(atual);
					
					while (contador <= numero - 2){
						resultado = anterior + atual;
						System.out.println(resultado);
						
						anterior = atual;
						atual = resultado;
						contador++;
					}

				}

			case 2:
				System.out.println("Digite um número (inteiro e não negativo): ");
				numero = leia.nextInt();

				while (numero < 0){
					System.out.println("Inválido. Digite novamente: ");
					numero = leia.nextInt();
				}
				
				resultado = 1;
				contador = 2;
				
				while (contador <= numero) {
					resultado *= contador; //resultado = resultado * contador;
					contador++;
				}
				
				System.out.println("O fatorial de " + numero + " é " + resultado);

			case 3:
			default:
			}
		}
	}

}
