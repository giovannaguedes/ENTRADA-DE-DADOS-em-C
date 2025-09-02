# ENTRADA-DE-DADOS-em-C
O código abaixo mostra como criar um programa em C que recebe entrada do usuário e exibe informações no terminal.

⚠️ Uso exclusivo para fins educacionais • Desenvolvido por M!ss s3c

📝 Guia passo a passo: Criando e executando seu programa

1. Criar o arquivo do programa

No terminal, digite:

nano program.c


Adicione o seguinte código:

// Meu Primeiro programa em C com entrada de dados
#include <stdio.h>

int main(void) {

    int porta;
    char ip[16];

    printf("M!ss s3c\n");

    printf("Digite o IP: \n");
    scanf("%15s", ip);  // lê no máximo 15 caracteres

    printf("Digite a Porta: \n");
    scanf("%i", &porta);

    printf("Varrendo Host: %s na porta %i \n", ip, porta);

    return 0;
}

2. Compilar o programa

No terminal, digite:

gcc program.c -o program


gcc → compilador C.

-o program → nome do arquivo executável.

3. Executar o programa
./program

4. Exemplo de execução
M!ss s3c
Digite o IP:
192.168.0.1
Digite a Porta:
8080
Varrendo Host: 192.168.0.1 na porta 8080

 Observações importantes

scanf("%15s", ip) → limita a leitura para 15 bytes, evitando buffer overflow.

Se usar scanf("%s", ip) sem limite, o usuário pode digitar mais caracteres do que o permitido, criando vulnerabilidade de segurança.

Para maior segurança, pode-se usar fgets(ip, sizeof(ip), stdin).

Compilar programas em C é obrigatório antes de executar.

👉 O que você aprendeu aqui

scanf() → permite capturar dados do usuário durante a execução do programa.

Limitar bytes na entrada → usando %15s ou fgets(), evita que o usuário digite mais caracteres do que a variável pode armazenar, prevenindo buffer overflow.

Tipos de variáveis → int para números inteiros e char[] para texto.

printf() → imprime mensagens e variáveis na tela.

Compilar programas em C → é obrigatório antes de rodar o programa.

Boa prática de segurança → sempre validar e limitar entradas do usuário para prevenir vulnerabilidades.
