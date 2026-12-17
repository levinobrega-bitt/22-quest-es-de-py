nome: Levi da silva Nóbrega
turma: 01 DS

Lista de exercícios - lógica de programação em Python
Seleção de 2 questões por tópico e 2 desafios


01 - Tipos no cotidiano
-----------------------
idade = 18
altura = 1.75
nome = "Python"
estudando = True

print("Idade:", idade, type(idade))
print("Altura:", altura, type(altura))
print("Nome:", nome, type(nome))
print("Estudando:", estudando, type(estudando))


03 - Apresentação pessoal
-------------------------
nome = input("Qual é seu nome? ")
curso = input("Qual curso você faz? ")
semestre = int(input("Em qual semestre você está? "))

print("Olá,", nome)
print("Você faz", curso)
print("Semestre atual:", semestre)
print("Próximo semestre:", semestre + 1)


10 - Quociente e resto
----------------------
print("Divisão:", 17 / 5)
print("Divisão inteira:", 17 // 5)
print("Resto:", 17 % 5)
print("Potência:", 2 ** 4)


12 - Tempo em segundos
----------------------
segundos_total = int(input("Digite o tempo em segundos: "))

horas = segundos_total // 3600
minutos = (segundos_total % 3600) // 60
segundos = segundos_total % 60

print(horas, "hora(s)")
print(minutos, "minuto(s)")
print(segundos, "segundo(s)")


19 - Positivo, negativo ou zero
-------------------------------
numero = int(input("Digite um número: "))

if numero > 0:
    print("O número é positivo")
elif numero < 0:
    print("O número é negativo")
else:
    print("O número é zero")


22 - Resultado escolar
----------------------
media = float(input("Digite sua média: "))

if media < 0 or media > 10:
    print("Média inválida")
elif media >= 7:
    print("Aprovado")
elif media >= 4:
    print("Recuperação")
else:
    print("Reprovado")


28 - Contador crescente
-----------------------
contador = 1

while contador <= 10:
    print(contador)
    contador = contador + 1


31 - Soma com sentinela
-----------------------
soma = 0
quantidade = 0

numero = int(input("Digite um número (0 para parar): "))

while numero != 0:
    soma = soma + numero
    quantidade = quantidade + 1
    numero = int(input("Digite outro número (0 para parar): "))

print("Soma dos números:", soma)
print("Quantidade digitada:", quantidade)


37 - Entendendo range
---------------------
for numero in range(5):
    print(numero)

print("Outro exemplo:")
for numero in range(2, 8):
    print(numero)

print("Contagem de 10 até 2:")
for numero in range(10, 0, -2):
    print(numero)


39 - Tabuada
-------------
numero = int(input("Digite um número: "))

for i in range(1, 11):
    print(numero, "x", i, "=", numero * i)


46 - Índices e fatias
---------------------
texto = "Programar"

print("Primeira letra:", texto[0])
print("Última letra:", texto[-1])
print("Quatro primeiras letras:", texto[:4])
print("Quantidade de letras:", len(texto))


48 - Normalização de nome
-------------------------
nome = input("Digite seu nome: ")
nome = " ".join(nome.split())

if nome == "":
    print("Você não digitou um nome")
else:
    print("Nome organizado:", nome)
    partes = nome.split()
    print("Quantidade de palavras:", len(partes))


55 - Operações na lista
-----------------------
numeros = [4, 8, 12, 16, 20]
print("Lista:", numeros)

numeros.append(25)
print("Adicionando 25:", numeros)

numeros.insert(0, 2)
print("Colocando 2 no início:", numeros)

valor = numeros.pop()
print("Removendo o último:", numeros)
print("Valor removido:", valor)
print("Quantidade de elementos:", len(numeros))


58 - Filtragem de números pares
-------------------------------
numeros = []

for contador in range(10):
    numero = int(input("Digite um número: "))
    numeros.append(numero)

pares = []

for numero in numeros:
    if numero % 2 == 0:
        pares.append(numero)

print("Todos os números:", numeros)
print("Números pares:", pares)


64 - Registro em tupla
----------------------
produto = ("Caderno", 12.50, 3)

nome = produto[0]
preco = produto[1]
quantidade = produto[2]

total = preco * quantidade

print("Produto:", nome)
print("Preço:", preco)
print("Quantidade:", quantidade)
print("Total: R$", total)


67 - Participação em oficinas
-----------------------------
oficina_python = {"Levi", "Ana", "João", "Maria"}
oficina_robotica = {"Ana", "Maria", "Pedro", "Carlos"}

duas_oficinas = oficina_python & oficina_robotica
alguma_oficina = oficina_python | oficina_robotica
so_python = oficina_python - oficina_robotica

print("Participantes das duas:", duas_oficinas)
print("Participantes de alguma:", alguma_oficina)
print("Somente Python:", so_python)
print("Total de participantes:", len(alguma_oficina))


73 - Função dobro
-----------------
def dobro(numero):
    resultado = numero * 2
    return resultado

print(dobro(5))
print(dobro(12))
print(dobro(7))


75 - Conversor reutilizável
---------------------------
def celsius_para_fahrenheit(celsius):
    return celsius * 9 / 5 + 32

def fahrenheit_para_celsius(fahrenheit):
    return (fahrenheit - 32) * 5 / 9

print("1 - Celsius para Fahrenheit")
print("2 - Fahrenheit para Celsius")
opcao = input("Escolha uma opção: ")

if opcao == "1":
    temperatura = float(input("Temperatura em Celsius: "))
    print("Resultado:", celsius_para_fahrenheit(temperatura), "F")
elif opcao == "2":
    temperatura = float(input("Temperatura em Fahrenheit: "))
    print("Resultado:", fahrenheit_para_celsius(temperatura), "C")
else:
    print("Opção não encontrada")


82 - Modos de arquivo
---------------------
nomes = ["Levi", "Ana", "João"]

arquivo = open("nomes.txt", "w", encoding="utf-8")
for nome in nomes:
    arquivo.write(nome + "\\n")
arquivo.close()

print("Os nomes foram salvos.")


83 - Conversão segura
---------------------
while True:
    texto = input("Digite um número inteiro: ")

    try:
        numero = int(texto)
        print("Número:", numero)
        break
    except ValueError:
        print("Isso não é um número inteiro. Tente novamente.")


91 - Desafio: escalonador de estudos
------------------------------------
capacidade = int(input("Quantos minutos você pode estudar por dia? "))

materias = [
    ("Python", 60, 2),
    ("Matemática", 90, 3),
    ("Biologia", 45, 5),
    ("História", 60, 7)
]

agenda = [[] for dia in range(7)]
tempo_dia = [0] * 7

def organizar(indice):
    if indice == len(materias):
        return True

    nome, minutos, prazo = materias[indice]

    for dia in range(prazo):
        if tempo_dia[dia] + minutos <= capacidade:
            agenda[dia].append(nome)
            tempo_dia[dia] += minutos

            if organizar(indice + 1):
                return True

            agenda[dia].pop()
            tempo_dia[dia] -= minutos

    return False

if organizar(0):
    for dia in range(7):
        print("Dia", dia + 1, ":", agenda[dia], "-", tempo_dia[dia], "minutos")
else:
    print("Não foi possível montar a agenda com esse limite.")


99 - Desafio: mochila de projetos
--------------------------------
orcamento = int(input("Qual é o orçamento disponível? "))

projetos = [
    ("Projeto A", 4, 7),
    ("Projeto B", 5, 8),
    ("Projeto C", 3, 5),
    ("Projeto D", 6, 10)
]

melhor_projeto = []
melhor_custo = 0
melhor_pontos = 0

for numero in range(2 ** len(projetos)):
    escolhidos = []
    custo = 0
    pontos = 0

    for i in range(len(projetos)):
        if numero & (1 << i):
            nome, valor, beneficio = projetos[i]
            escolhidos.append(nome)
            custo = custo + valor
            pontos = pontos + beneficio

    if custo <= orcamento and pontos > melhor_pontos:
        melhor_projeto = escolhidos
        melhor_custo = custo
        melhor_pontos = pontos

print("Projetos:", melhor_projeto)
print("Custo:", melhor_custo)
print("Benefício:", melhor_pontos)
print("Dinheiro que sobrou:", orcamento - melhor_custo)
