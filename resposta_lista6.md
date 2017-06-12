# Lista de exercício 3

| Aluno | Matrícula |
|:-----:|:---------:|
| Arthur Temporim | 14/0016759 |
| Bruno Bragança | 09/0107853  |

## Respostas

As questões que exigirem implementação podem ser encontradas o seguinte repositório:

* [EDA](https://github.com/arthurTemporim/EDA)

### 1.

#### (a).

Para o algoritmo ganancioso "mais pesado primeiro", se utilizarmos o exemplo apresentado na figura 6.28, porém trocando o peso do primeio nó com o ultimo, obtendo o caminho 6-8-6-3-1. O algoritmo optaria primeiro pero nó de peso 8, eliminando os 2 nós adjacentes de peso 6, e em segundo lugar optaria pelo nó de peso 3, eliminando o nó de peso 1, e resultando em um peso total igual a 11. Porém o ideal seria pegar o primeino nó de peso 6, eliminando o nó de peso 8, depois pegando outro nó de peso 6, eliminando o nó de peso 3, e por ultimo pegando o nó de peso 1, obtendo no final um peso total igual a 13.

#### (b).

Aplicando o segundo algoritmo em um caminho de nós com pesos iguais a 8-2-1-6. O algoritmo escolheria o conjunto S1 com os nós de peso 8 e 1, resultando em um peso total igual a 9, porém o conjunto independent com maior peso seria a partir dos nós de peso 8 e 6, com peso total igual a 14.

#### (c).

Utilizando a programação dinâmica, podemos calcular o peso máximo a partir de cada iteração, a partir de um vetor W de n posições, onde W(0) = 0 e W(1) = w1 (peso do primeiro nó), assim, para os possíveis pesos totais seguintes, saberemos se o peso máximo possível através da função W(i) = max(W(i-1), wi + W(i-2)), para i > 1. Os nós escolhidos poderão ser encontrados realizando um backtracking das escolhidas a partir de W(n), sempre possível saber a decisão comparando com W(i-1). Este algoritmo tem a complexidade O(n).

```
onde:
w = vetor de pesos
n = nó que deseja otimizacao

maximo_peso(w, n):
  declare W[n+1]
  totalW[0] = 0
  totalW[1] = w[0]
  para i = 2, até i == n:
    totalW[i] = max(totalW[i-1], w[i-1] + totalW[i-2])
  fim para
  retorne W[n]
fim maximo_peso
```

### 2.

#### (a).

O algoritmo apresentando apenas compara o próximo possível pagamento de high-stress job com o atual low-stress mais o próximo low-stress job, tomando sua ação para o maior resultado obtido, Porém não compara as escolhas ao longo prazo.

no seguinte caso o algortimo não retorna o valor esperado.

| job | semana 1 | semana 2 | semana 3 |
|:---:|:--------:|:--------:|:--------:|
| l | 3 | 5 | 1 |
| h | 2 | 10 | 20 |

Neste caso, ele opta pelo highstress job de valor 10, depois obrigatoriamente precisa pegar o low stress job, obtendo o valor final igual a 11. Enquanto o melhor resultado seria na low stress job de valor 3, depois high stress job de valor 20, obtendo 23.

#### (b).

Adotando Plano(0) = 0, e Plano(1) = max(l1, h1). Para i > 1, Plano(i) = max(li + Plano(i-1), h1 + Plano(i-2)). Ao se obter o Plano(n), sendo n a ultima semana, é possível realizar um backtracing, identificando as ações tomadas.

lsj = vetor com valores low stress job
hsj = vetor com valores hsj
n = semana desejada para otimizacao

```
maximo_pagamento(lsj, hsj, n):
  declare Plano[n+1]
  Plano[0] = 0
  Plano[1] = max(lsj[0], hsj[0])
  para i = 2, até i == n:
    Plano[i] = max(lsj[i-1] + Plano[i-1], hsj[i-1] + Plano[i-2])
  fim para
  retorne Plano[n]
fim maximo_pagamento
```

### 3.

#### (a).

Para um gráfo com arestas (v1, v2), (v1, v3), (v2, v5), (v3,v4), (v4, v5), o caminho mais longo possível seria (v1,v3), (v3, v4), (v4, v5). Porém o algoritmo apresentado, por sempre pegar o nó com menor índice possível com quem possui aresta, faria o caminho (v1, v2), (v2, v5).

#### (b).
```
caminho_longo(n):
  Declare vetor Passos[n]
  para i = 2, até i == n:
    Passos[i] = -1
    para j = 1, até j == i:
      se aresta(j, i) existe:
        se Passos[i] < Passos[j]:
          Passos[i] = 1 + Passos[j]
        fimSe
      fimSe
    fimPara
  fimPara
  retorne Passos[n]
fim caminho_longo
```

### 7.

Para o preço das ações analisadas, de um dia i até n, lucro[j] determina o maior lucro que os investidores podem ter em uma ação para o dia j. O melhor investimento pode ser obtido pela função lucro[j] = max( 0, lucro[j-1] + preço(j) - preço(j-1)), para lucro[0] = 0 (comprar e vender no mesmo dia não da lucro). Assim, o melhor dia para vender as ações será o que possuir o maior lucro optido pela função, e o melhor dia para comprar será apartir do backtracking, a partir das escolhidas tomadas, aquela em que foi optado 0.

### 28.

#### (a).

Se J for a organização ótima, por definição todos os trabalhos em J podem ser organizados para encontrar seus deadlines. A soluçõa para o problema é ordenar os trabalhos em J de acordo com seus deadlines a organização praticável para os trabalhos.

#### (b).

O seguinte algoritmo resolve o problema:

Seleciona-Jobs(n,D)
  array[n][D]
  array[n][D]
  Para d = D
    M[d] = 0
    S[d] = x
  Para m = 1 ate n
    Para d = 0 ate D
      Se M[m-1][d] > M[m-1, d-t]+1 então
        M[m,d] = M[m-1,d]
        S[m,d] = S[m-1,d]
      Senão
        M[m,d] = M[m-1,d-t]+1
        S[m,d] = S[m-1,d-t]
  Retorne M[n,D] e S[n,D]
