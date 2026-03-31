import java.util.Scanner;

public class Atividade2 {

    private static final Scanner leitor = new Scanner(System.in);

    public static void main(String[] args) {
        int opcao = -1;

        while (opcao != 0) {
            System.out.println("--- MENU DE EXERCÍCIOS - Atividade2 ---");
            System.out.println("1. Exercício 01");
            System.out.println("2. Exercício 02");
            System.out.println("3. Exercício 03");
            System.out.println("4. Exercício 04");
            System.out.println("0. Sair");
            System.out.print("Escolha uma opção: ");

            opcao = leitor.nextInt();

            switch (opcao) {
                case 1 -> executarExercicio01();
                case 2 -> executarExercicio02();
                case 3 -> executarExercicio03();
                case 4 -> executarExercicio04();
                case 0 -> System.out.println("Encerrando o programa.");
                default -> System.out.println("Opção inválida! Tente novamente.");
            }
        }

        leitor.close();
    }

    public static void executarExercicio01() {
        System.out.println("Executando Exercício 01");
        System.out.println(" +\"\"\"\"\"+ ");
        System.out.println("[| o o |]");
        System.out.println(" |  ^  | ");
        System.out.println(" | '-' | ");
        System.out.println(" +-----+ ");
    }

    public static void executarExercicio02() {
        System.out.println("Executando Exercício 02");

        double lat1 = Math.toRadians(25);
        double lon1 = Math.toRadians(35);
        double lat2 = Math.toRadians(35.5);
        double lon2 = Math.toRadians(25.5);
        double raioTerra = 6371.01;

        double distancia = raioTerra * Math.acos(
            Math.sin(lat1) * Math.sin(lat2) +
            Math.cos(lat1) * Math.cos(lat2) * Math.cos(lon1 - lon2)
        );

        System.out.printf("A distância entre os pontos é: %.2f km%n", distancia);
    }

    public static void executarExercicio03() {
        System.out.println("Executando Exercício 03");
        leitor.nextLine(); // consumir quebra de linha pendente

        System.out.print("Digite uma frase ou texto: ");
        String texto = leitor.nextLine();

        int letras = 0, espacos = 0, numeros = 0, outros = 0;

        for (char c : texto.toCharArray()) {
            if (Character.isLetter(c))          letras++;
            else if (Character.isDigit(c))      numeros++;
            else if (Character.isSpaceChar(c))  espacos++;
            else                                outros++;
        }

        System.out.println("Letras: "  + letras);
        System.out.println("Espaços: " + espacos);
        System.out.println("Números: " + numeros);
        System.out.println("Outros: "  + outros);
    }

    public static void executarExercicio04() {
        System.out.println("Executando Exercício 04");

        int tentativas = 0;
        boolean acertou = false;

        do {
            tentativas++;
            System.out.println("\n--- FUNDAMENTOS DE IA ---");
            System.out.println("Na programação tradicional, o programador fornece as REGRAS e os DADOS para obter um RESULTADO.");
            System.out.println("No Aprendizado de Máquina (Machine Learning), o que fornecemos ao computador para que ele gere as REGRAS?");
            System.out.println("a) O Processador e a Memória RAM");
            System.out.println("b) Os Dados e os Resultados esperados");
            System.out.println("c) Apenas o Sistema Operacional");
            System.out.println("d) Um fluxograma detalhado de decisões");
            System.out.println("e) O código-fonte em Java");
            System.out.print("Sua resposta (tentativa " + tentativas + "/3): ");

            char resposta = leitor.next().toLowerCase().charAt(0);

            if (resposta == 'b') {
                System.out.println("Resposta correta!");
                acertou = true;
            } else if (tentativas < 3) {
                System.out.println("Resposta incorreta. Tente novamente!");
            } else {
                System.out.println("Resposta incorreta nas 3 tentativas. A resposta correta era a (b).");
            }

        } while (!acertou && tentativas < 3);
    }
}
