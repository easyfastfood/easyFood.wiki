# 👷 Em construção 🚧 

## Esquema relacional

![image](https://user-images.githubusercontent.com/17768405/106394962-5aab5700-63de-11eb-9363-66ae3aeb740d.png)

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

6. **dim_permutacao_dias**:
    * Salva em formato de string de bits, todas as combinações possíveis de dias da semana.

7. **dim_cidades**:
    * Salva as informações sobre todas as cidades do Brasil, com nome CEP e estado.
