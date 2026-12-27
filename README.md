def ordenar_lista(lista):
    for i in range(len(lista)):
        for j in range(len(lista) - 1):
            if lista[j] > lista[j + 1]:
                auxiliar = lista[j]
                lista[j] = lista[j + 1]
                lista[j + 1] = auxiliar

    return lista


numeros = [8, 3, 5, 1, 9, 2]

print(ordenar_lista(numeros))
