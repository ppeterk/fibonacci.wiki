import java.util.Scanner;
public class ComparativoDoEWhile {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner leia = new Scanner (System.in);
		
		double 	numero;
		int		contador = 0;
		
		//Executando com o comando "Do"
		System.out.println("Execução com Do while");
		do{
			do {
				System.out.print("Digite o número: ");
				numero = leia.nextDouble();
				
				if (numero <= 0) {
					System.out.println("Inválido");
				}
			} while (numero <= 0);
			
			if (numero % 2 == 0) {
				System.out.println("O número é " + numero);
			}
			contador++;
		} while (contador < 3);

	
		//Executando com o comando "While"
		contador = 0;
		System.out.println("Execução com While");

		while (contador < 3) {
			
			//1ª forma de validar
			System.out.print("Digite o número: ");
			numero = leia.nextDouble();
			
			while (numero <= 0) {
				System.out.print("Inválido. Digite o número: ");
				numero = leia.nextDouble();
			}
			
			//2ª forma de validar 
			numero = -1;
			while (numero <=0){
				System.out.print("Digite o número: ");
				numero = leia.nextDouble();
				
				if (numero < 0 || numero > 100) {
					System.out.println("Inválido.");
				}
			}
			
			if (numero % 2 == 0) {
				System.out.println("O número é " + numero);
			}
			contador++;
		}
		
		leia.close();
	}

}
