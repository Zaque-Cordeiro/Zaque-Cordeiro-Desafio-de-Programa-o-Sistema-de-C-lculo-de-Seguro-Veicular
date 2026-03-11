#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <math.h>

int main()
{
    int tipoVeiculo, tipoSeguro, idade, eixos;
    float valorBase = 0, adicionalCat = 0;
    float adicionalIdade = 0;
    float  custoCobertura = 0, valorTotal;

    printf(".--- Sistema de calculo de seguro ----------------------------------------------------------.\n");
    //1. Escolha do Veiculo
    do{
        printf("| Selecione o tipo do veiculo:\n");
        printf("| 1. Passeio\n| 2. Carga Pesada\n| 3. Caminhonete\n| 4. Motocicleta (<1000cc)\n| 5. Motocicleta (1000cc+)\n| ");
        printf("Veiculo: ");
        if(scanf("%d",&tipoVeiculo)!=1){
            while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
        }
        if(tipoVeiculo < 1 || tipoVeiculo > 5){
            printf("| \n| [ERRO] Opcao invalida! Tente novamente.\n| \n");
        }
    }while(tipoVeiculo < 1 || tipoVeiculo > 5);


    //Definir valor base e adicional categoria
    if(tipoVeiculo >=4){
        valorBase = 1200.00; //motos
        if (tipoVeiculo ==4) adicionalCat = valorBase * 0.80; //80%
        else adicionalCat = valorBase * 0.90;//90%
    }else{
        valorBase = 1000.00; //Demais
        if(tipoVeiculo == 1) adicionalCat = valorBase * 0.10; //10%
        else if (tipoVeiculo == 2) adicionalCat = valorBase * 0.20; //20%
        else  adicionalCat = valorBase * 0.33; //33%

    }


    //2. Perfil do condutor
do{
    printf("| Insira a sua idade:\n");
    printf("| De 18 a 25 anos\n| De 26 a 29 anos\n| 30 anos ou mais\n| ");
    printf("Idade: ");
    if(scanf("%d",&idade)!=1){
        while(getchar()!= '\n');//limpar o erro se o usuario digitar letra
    }
    if(idade < 18){
        printf("| \n| [ERRO] Idade muito nova! Tente novamente.\n| \n");
    }

}while(idade < 18);

        if(idade <= 25) adicionalIdade = valorBase * 0.15; //15%
        else if(idade < 30) adicionalIdade = valorBase * 0.10; //10%
        else adicionalIdade = valorBase * 0.05; //5%

    //3. Tipo de seguro
    printf("| Selecione o seguro:\n| 1.Basico\n| 2.Parcial\n| 3.Completo\n| Seguro escolhido: ");
    scanf("%d",&tipoSeguro);
    //Lógica para carga;Caminhonete (Precisa de eixos)
        if(tipoVeiculo == 2 || tipoVeiculo == 3){
            printf("| Quantidade de eixos: ");
            scanf("%d",&eixos);
            if(tipoSeguro == 1) custoCobertura = (valorBase * 0.03) * eixos;
            else if (tipoSeguro == 2) custoCobertura = (valorBase * 0.05) * eixos;
            else custoCobertura = (valorBase * 0.10) * eixos;
    }else{
    //Lógica para Passeio
        if(tipoVeiculo == 1){
            if(tipoSeguro ==1) custoCobertura = valorBase - (valorBase * 0.02);
            else if(tipoSeguro ==2) custoCobertura = (valorBase * 0.02);
            else custoCobertura = 10.00;
        }//Lógica para Motos
    else{
    //Lógica Moto <1000cc
            if(tipoVeiculo == 4){
                if (tipoSeguro == 1) custoCobertura = valorBase - (valorBase * 0.05);
                else if (tipoSeguro == 2) custoCobertura = (valorBase * 0.15);
                else custoCobertura = (valorBase * 0.80);
            }
        //Lógica Moto >=1000cc
    else{
                if(tipoVeiculo== 5);
                if (tipoSeguro == 1) custoCobertura = (valorBase * 0.10);
                else if (tipoSeguro == 2) custoCobertura = (valorBase * 0.20);
                else custoCobertura = (valorBase * 1);
            }
        }
    }
    valorTotal = adicionalCat + custoCobertura + adicionalIdade;

    printf("| Relatorio do contendo:\n| Valor Base: %.2f\n| Valor do Adicional de Categoria: %.2f\n| Valor do Adicional de Idade: %.2f\n| Valor da Cobertura do Plano: %.2f\n| Valor Total Final da Apolice: %.2f", valorBase, adicionalCat, adicionalIdade, custoCobertura, valorTotal);
    printf("\n'-------------------------------------------------------------------------------------------'\n");
           }
