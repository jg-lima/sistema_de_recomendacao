# Sistema de Recomendacao

O projeto organiza o historico de compras, calcula a
distancia entre clientes e recomenda produtos.

## Compilacao

O projeto usa `g++` com as opcoes `-std=c++11 -Wall -Wextra -pedantic`.

```bash
make clean
make all
```

Os executaveis sao criados em `bin/`. Tambem e possivel compilar uma atividade
isoladamente:

```bash
make atividade1
make atividade2
make atividade3
make atividade4
```

## Atividade 1 - Lista de compras

O modulo `ListaCompras` aceita arquivos CSV separados por virgula ou ponto e
virgula, preserva codigos como texto, incluindo zeros iniciais, e remove compras
duplicadas de um mesmo produto pelo mesmo cliente.

```bash
./bin/atividade1 dados/dados_venda_cluster_1.csv 99DIQV01 67903101 9OBKC801
```

Os tres codigos desse exemplo existem no arquivo informado.

## Atividade 2 - Similaridade

O ultimo argumento e opcional e aceita `padrao` ou `adaptado`. Quando omitido,
o algoritmo adaptado e usado.

```bash
./bin/atividade2 dados/dados_venda_cluster_1.csv 0 1 padrao
./bin/atividade2 dados/dados_venda_cluster_1.csv 0 1 adaptado
./bin/atividade2 dados/dados_venda_cluster_1.csv 0 1
```

## Atividade 3 - Recomendacao

O parametro de selecao do algoritmo tambem e opcional no testador da Atividade
3 e deve ser colocado depois dos tres codigos de cliente.

```bash
./bin/atividade3 dados/dados_venda_cluster_1.csv 3 99DIQV01 67903101 9OBKC801 padrao
./bin/atividade3 dados/dados_venda_cluster_1.csv 3 99DIQV01 67903101 9OBKC801 adaptado
./bin/atividade3 dados/dados_venda_cluster_1.csv 3 99DIQV01 67903101 9OBKC801
```

## Atividade 4 - Multiplicacao eficiente

O testador compara os algoritmos padrao e adaptado para diferentes quantidades de clientes informadas depois do arquivo CSV.

./bin/atividade4 dados/dados_venda_cluster_1.csv 100 250 500

## Atividade 5 - Matrizes esparsas CSR

As quantidades de clientes sao opcionais. Quando omitidas, o testador usa automaticamente os recortes de 100, 250 e 500 clientes.

./bin/atividade5 dados/dados_venda_cluster_1.csv 100 250 500
./bin/atividade5 dados/dados_venda_cluster_1.csv


