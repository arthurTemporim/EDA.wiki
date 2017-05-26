# Lista de exercício 3

| Aluno | Matrícula |
|:-----:|:---------:|
| Arthur Temporim | 14/0016759 |
| Bruno Bragança | 09/0107853  |

## Respostas

As questões que exigirem implementação podem ser encontradas o seguinte repositório:

* [EDA](https://github.com/arthurTemporim/EDA)

### 1.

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
