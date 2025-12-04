#include <stdio.h>
#include <windows.h>
#include <string.h>

// Estrutura da conta:
struct conta {
        int numero_conta;
        int senha;
        char nome_titular[30];
        float saldo_conta;
    };

// Função para chamar o Menu:
int menu (){
    int opcao;
    while (1) {
        printf ("\n\n      MENU\n");
        printf ("1 - Cadastrar nova conta");
        printf ("\n2 - Depositar valor");
        printf ("\n3 - Sacar valor");
        printf ("\n4 - Finalizar acesso");
        printf ("\nDigite uma opção: ");
        scanf ("%d", &opcao);
        if (opcao < 1 || opcao > 4) {
            printf ("\nEscolha uma opção válida!");
        }       
            else
            break;
    }
    return opcao;
}    

// Função para cadastro de contas:
void cadastrar_conta (struct conta *conta_principal) {

    printf ("Digite o número da conta: ");
    scanf ("%d", &conta_principal->numero_conta);

    printf ("Digite a senha da conta: ");
    scanf ("%d", &conta_principal->senha);
    
    printf ("Digite o nome do titular da conta: ");
    scanf ("%s", conta_principal->nome_titular);


    printf ("\n# Cadastro finalizado com sucesso:");
    printf ("\nO número da conta é: %d", conta_principal->numero_conta);
    printf ("\nO titular da conta é: %s", conta_principal->nome_titular);
    printf ("\nA senha da conta é: %d", conta_principal->senha);
    conta_principal->saldo_conta = 0;
    printf ("\nO saldo da conta é: R$%.2f", conta_principal->saldo_conta);
}

// Função para depósito:
void depositar_valor (struct conta *conta_principal) {
    float valor_depositado;
    printf ("\nDigite o valor para depósito: ");
    scanf ("%f", &valor_depositado);

    conta_principal->saldo_conta += valor_depositado;

    printf ("\nO saldo da conta é: R$%.2f", conta_principal->saldo_conta);

}
// Função para saque:
float sacar_valor (struct conta *conta_principal) {
    float valor_saque;

    while (1) {
        printf ("\nDigite o valor para saque: ");
        scanf ("%f", &valor_saque);
        if (valor_saque > conta_principal->saldo_conta) {
            printf ("\nValor inválido.");
            break;
        }    
            else
                conta_principal->saldo_conta -= valor_saque;
                printf ("\nO valor do saque foi de: R$%.2f", valor_saque);
                printf ("\nO seu saldo agora é de: R$%.2f", conta_principal->saldo_conta);
            break;
    }
}


int main() {
    SetConsoleOutputCP(CP_UTF8);

    struct conta conta_principal;
    int opcao;
    

    while (1) {
        opcao = menu();

        if (opcao == 1) {
            cadastrar_conta (&conta_principal);
        }
        if (opcao == 2) {
            depositar_valor (&conta_principal);
        }
        if (opcao == 3) {
            sacar_valor (&conta_principal);
        }
        if (opcao == 4) {
            printf ("# Acesso finalizado!");
            break;
        }
    }
    

    return 0;

}
