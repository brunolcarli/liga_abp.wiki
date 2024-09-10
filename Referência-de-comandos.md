
# Registro automático de membros

Ao enviar uma mensagem automática no chat do servidor, um membro automaticamente será registrado na tabela `Member` e tabela `Trainer`:



```sql

MariaDB [abp]> select * from Member;
Empty set (0.001 sec)

MariaDB [abp]> 
```


Exemplo:

- Usuário beelzebruno enviou mensagem no chat
    + A mensagem era um comando que retorna a mensagem de um bot no chat

O serviço regidtrará dois membros novos no banco de dados:

- beelzebruno 
- o bot que respondeu o comando do beelzebruno


![Captura de tela de 2024-09-09 10-08-05](https://github.com/user-attachments/assets/6dee0546-385a-4644-87b9-fac96efa6a2e)

NOTA: O membro apenas será cadastrado caso ainda não exista registrado

> log

```
INFO:bot.db_handler:Registered new member beelzebruno:269539802292944896
INFO:bot.db_handler:Registered new member Luci:720467344182345739
``` 

> DB

```sql
MariaDB [abp]> SELECT * FROM Member;
+---------------------+---------------------+-------------+-------+------+--------+--------+----------------+----------------------+-------------+
| discord_id          | member_id           | username    | games | wins | losses | badges | current_league | leagues_participated | leagues_win |
+---------------------+---------------------+-------------+-------+------+--------+--------+----------------+----------------------+-------------+
| 269539802292944896  | 269539802292944896  | beelzebruno |     0 |    0 |      0 | []     | NULL           | []                   |           0 |
| 720467344182345739  | 720467344182345739  | Luci        |     0 |    0 |      0 | []     | NULL           | []                   |           0 |
+---------------------+---------------------+-------------+-------+------+--------+--------+----------------+----------------------+-------------+
3 rows in set (0.001 sec)

MariaDB [abp]> SELECT * FROM Member;
+---------------------+---------------------+-------------+---------+
| discord_id          | member_id           | username    | role    |
+---------------------+---------------------+-------------+---------+
| 269539802292944896  | 269539802292944896  | beelzebruno | trainer |
| 720467344182345739  | 720467344182345739  | Luci        | trainer |
+---------------------+---------------------+-------------+---------+
3 rows in set (0.000 sec
``` 

-- 

# Prefixo

Para chamar os comandos do bot deve-se utilizar o prefixo `>>` seguido do nome do comando e se houverem, os parâmetros do comando:

```
>>command_name [params]
```


# Help

O comando `help` retornará uma lista de comandos disponíveis, seus alias, parâmetros e descrição da funcionalidade:

![Captura de tela de 2024-09-09 10-17-23](https://github.com/user-attachments/assets/d1a80130-95b0-4406-8054-183569645e96)
![Captura de tela de 2024-09-09 10-17-09](https://github.com/user-attachments/assets/2c924051-7254-44b1-9329-51602cfd75f7)

# Version

O comando `version` retorna a versão do serviço atualmente em execução:

![Captura de tela de 2024-09-09 10-19-54](https://github.com/user-attachments/assets/b5cfe2e9-e5db-4639-8688-e378f56d0999)


# Criar uma liga

O comando `create_league` registra uma nova temporada de Liga para que os membros possam participar.

- Parâmetros obrigatórios: `season`:
    + `season` refere-se ao nome de referência da liga, conforme a temporada ou ano em que a mesma é realizada, portanto este parÂmetro deve corresponder à um número de quatro digitos referente ao ano em que a liga será realizada.

Ex:



O princípio de tudo é a criação de uma liga


![Captura de tela de 2024-09-10 15-47-37](https://github.com/user-attachments/assets/90e3ae3a-0ad1-49a6-bce4-738959f6ead5)



No banco de dados:

```sql
MariaDB [abp]> SELECT * FROM Leagues;
+--------+--------+-------+--------------+
| season | winner | games | participants |
+--------+--------+-------+--------------+
| 2021   | NULL   |     0 |            0 |
+--------+--------+-------+--------------+
1 row in set (0.000 sec)
```


# Registrar um Líder

Líderes de ginásios devem ser registrados com o comando:

```
>>>mkleader @membro tipo season
```

Onde:
    - `@membro` é a menção À um usuário discord;
    - `tipo` é a tipagem de Pokémon utilizada pelo gym leader;
    - `season` é o nome(ID) da liga

![Captura de tela de 2024-09-10 15-50-07](https://github.com/user-attachments/assets/e00a11e9-3a4d-4914-b590-34b757df070f)


# Consultar líderes

Os lideres de ginásio podem ser consultados pelo comando

```
>>leaders
```

![Captura de tela de 2024-09-10 15-52-15](https://github.com/user-attachments/assets/cf0e8b23-5969-4e37-a7a8-eab54f407be5)

# Inscrever um participante em uma liga

Para inscrever um usuário em uma liga utiliza-se o comando:

```
>>join_league @membro season
```

Onde:
    - `@membro` é a menção À um usuário discord;
    - `season` é o nome(ID) da liga

![Captura de tela de 2024-09-10 15-53-36](https://github.com/user-attachments/assets/f3fe9b8c-dc0b-4628-b1a1-52acf1827088)

# Reporte de batalha

Quando um participante da liga batalhar contra um líder fica a cargo **exclusivo e unicamente do Lider** realizar o registro do reporte da partida.

O comando para registro pelo líder (que deve estar cadastrado) é

```
