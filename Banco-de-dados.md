# 👷 Em construção 🚧 

## Esquema relacional

![image](https://user-images.githubusercontent.com/17768405/106396963-dbbc1b80-63e9-11eb-8478-90f89bab36cf.png)

***

## Descrição das tabelas

1. **Restaurantes**:
    * Salva todas as informações relativas aos restaurantes como nome, horários de abertura e fechamento, telefone e categoria do restaurante.

2. **Categorias**:
    * Dimensão de categoria relativa tanto aos pratos e aos restaurantes.

3. **Pratos**:
    * Salva todas as informações relativas aos pratos. Também cria a relação de prato a restaurante.

4. **Usuários**:
    * Salva todas as informações de usuários. Para questões de privacidade, o campo senha é do tipo binary e será usado para salvar apenas a hash da senha.

5. **dim_horas**:
    * Salva todas as horas, com um intervalo de 1 minuto a 1 minuto.

6. **dim_cidades**:
    * Salva as informações sobre todas as cidades do Brasil, com nome CEP e estado.
