# 👷 Em construção 🚧 

## Esquema relacional

![image](https://user-images.githubusercontent.com/17768405/106388207-3d659100-63bc-11eb-9dfa-b764e3807f16.png)

***

## Descrição das tabelas

1. **Restaurantes**:
    * Salva todas as informações relativas aos restaurantes como nome, horários de abertura e fechamento, telefone e categoria do restaurante.

2. **Categorias**:
    * Dimensão de categoria relativa tanto aos pratos e aos restaurantes.

3. **Pratos**:
    * Salva todas as informações relativas ao pratos. Também cria a relação de prato a restaurante.

4. **Usuários**:
    * Salva todas as informações de usuários. Para questões de privacidade, o campo senha é do tipo binary e será usado para salvar apenas a hash da senha.

