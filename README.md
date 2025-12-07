import os   

pessoas = {'nome': 'Kauan', 'idade': 29, 'cidade': 'Floripa'}

def mostrar_menu():
  print('Menu\n'
        '1 - Mostrar informações\n' \
        '2 - Alterar - informações\n' \
        '3 - Remover infomrações\n'
        '4 - Adicionar Informações\n'
        '5 - Sair\n')

def apresentar_lista():
        for chave, valor in pessoas.items():
            print(f'{chave}: {valor}')

def alterar_dados():
        campo = input('Qual campo deseja ajustar?\n ').lower()
        if campo in pessoas:
            novo_valor = input('Informe a nova informação: ')
            pessoas[campo] = novo_valor
            for chave, valor in pessoas.items():
                print(f'{chave}: {valor}')
        
        else:
            print('Campo Inválido!')
            
def remover_dados():
     campo = input('Qual campo deseja remover? ').lower()
     if campo in pessoas:
          del pessoas[campo]
          apresentar_lista()

     else:
          print('Campo inválido! ') 

def adicionar_dados():
     novo_campo = input('Qual Campo você deseja adicionar? :').lower()
     novo_valor = input('Informe o valor do novo campo :')
     pessoas[novo_campo] = novo_valor
     apresentar_lista()
    

while True:
    os.system('cls')
    mostrar_menu()

    opcao = input('Selecione a opção desejada: ')
    if opcao == '1':
        apresentar_lista()
        input('\nPrecione enter para voltar ao menu!')

    elif opcao =="2":
        alterar_dados()
        input('\nPrecione enter para voltar ao menu!')
    elif opcao == "3":
         remover_dados()
         input('\nPrecione enter para voltar ao menu!')

    elif opcao == "4":
         adicionar_dados()
         input('\nPrecione enter para voltar ao menu!')

    elif opcao == "5":
        break
