# Lista de exercício 3

| Aluno | Matrícula |
|:-----:|:---------:|
| Arthur Temporim | 14/0016759 |
| Bruno Bragança | 09/0107853  |

## Respostas

As questões que exigirem implementação podem ser encontradas o seguinte repositório:

* [EDA](https://github.com/arthurTemporim/EDA)

### 4.

O exercío quer saber se em uma lista de eventos **S** os eventos a seguir ocorrem nesta ordem:

1. **buy Yahoo**

2. **buy eBay**

3. **buy Yahoo**

4. **buy Oracle**

**S'** é uma subsequencia de **S** em que é possível deletar certos eventos de **S**. Ou seja, se tiverem eventos repetidos consecutivos**S'** remove.

* Encontrar um Sn == S'1; Encontrar a partir de Sn, um Sm após Sn == S'2; E assim por diante.
* Caso S'n seja encontrado, S' está contido em S.

```
Enquanto tem S
  Se Sn == S'1
    marca S' encontrado
    incrementa contador de S e S'
  Senão
    incrementa contador de S
Se quantidadeEncontrados == tamanho S'
  S' está contido
Senão
  S' não está contido
```

### 5.

A solução deste problema é semelhante ao exemplo da "viagem de caminhão" apresentada em sala.

Primeiro se coloca uma base na casa *h* mais distante do Oeste de forma que não passe das *4 milhas*, e então repita este passo para a casa mais distante possível sem deixar nenhuma descoberta.

```
Enquanto não chegou no Leste
  Se casa mais distante possível antes de 4 milhas & casa descoberta
    Coloca Base
```

### 7.

A solução para este algoritmo é executar os processos pela ordem decrescente de tempo de execução do processo. De forma que o processo mais curto deverá ser o último.

```
ExecutaProcesso(Processos, processoASerExecutado)
  Enquanto tem processos
    Se processo == processoMaisDemorado
      TiraProcessDaLista
      Executa
    Se processo != processoMaisDemorado && processoMaisDemorado não foi executado
      processo = processoMaisDemorado
      ExecutaProcesso(Processos, processo)
```

### 13.

A melhor solução para este problema é ordenar os pedidos de forma decrescente.

```
Enquanto tem atividade
  Se clienteImportante == esperando & copiadora == livre
    Executa atividadeImportante
  Senão Se copiadora == livre
    Executa atividade
```

### 15.

Para solucionr o problema é necessário marcar alguns intervalos em que os marcados representam os alunos que tem que estar presentes na reunião.

Primeiro é escolhido o intervalo *L* que termine mais tarde e que seja intersecção de 2 intervalos. Os intervalos são marcados como **ok**. E assim por diante.

```
Enquanto temIntervalosDesmarcados
  Se intervalo == maisTarde & intervalo == intersecção
    PegaEstudante(intervalo)
    Marca(intervalo, intersecçãoSuperior, intersecçãoInferior)
```
