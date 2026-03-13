# AtividadeDiamante ALG 1 DP
Gustavo Rocha de Sousa
Vitorio Augusto Dias dos Santos


import java.util.Scanner;
 
public class projeto {
 
    public static void main(String[] args) {
 
        Scanner sc = new Scanner(System.in);
 
        int preco = 0;
        String nome;
 
        System.out.println("Código 1 – Hambúrguer – preço: 18.00");
        System.out.println("Código 2 – Pizza – preço: 25.00");
        System.out.println("Código 3 – Batata frita – preço: 12.00");
        System.out.println("Código 4 – Refrigerante – preço: 8.00");
        System.out.println("Código 5 – Milkshake – preço: 15.00");
 
        System.out.println("Escolha o código do produto:");
        int opcao = sc.nextInt();
 
        switch (opcao) {
            case 1:
                preco = 18;
                nome = "Hambúrguer";
                break;
            case 2:
                preco = 25;
                nome = "Pizza";
                break;
            case 3:
                preco = 12;
                nome = "Batata frita";
                break;
            case 4:
                preco = 8;
                nome = "Refrigerante";
                break;
            case 5:
                preco = 15;
                nome = "Milkshake";
                break;
            default:
                System.out.println("Código inválido");
                return;
        }
 
        System.out.println("Informe a quantidade:");
        int quantidade = sc.nextInt();
 
        System.out.println("Forma de pagamento:");
        System.out.println("1 – Dinheiro");
        System.out.println("2 – Cartão");
        System.out.println("3 – Pix");
 
        int pagamento = sc.nextInt();
 
        double total = calcularTotal(preco, quantidade);
        double comDesconto = calcularDesconto(total, pagamento);
        double taxa = taxaEntrega(total);
        double finalValor = valorFinal(comDesconto, taxa);
 
        System.out.println("Nome: " + nome);
        System.out.println("Quantidade: " + quantidade);
        System.out.println("Preço: " + preco);
        System.out.println("Valor total: " + total);
        System.out.println("Valor com desconto: " + comDesconto);
        System.out.println("Taxa de entrega: " + taxa);
        System.out.println("Valor final: " + finalValor);
    }
 
    public static double calcularTotal(double preco, int quantidade) {
        return preco * quantidade;
    }
 
    public static double calcularDesconto(double total, int formaPagamento) {
 
        if (formaPagamento == 1) {
            return total * 0.9;
        } else if (formaPagamento == 3) {
            return total * 0.95;
        }
 
        return total;
    }
 
    public static double taxaEntrega(double total) {
 
        if (total < 40) {
            return 8;
        }
 
        return 0;
    }
 
    public static double valorFinal(double valorComDesconto, double taxa) {
        return valorComDesconto + taxa;
    }
}
