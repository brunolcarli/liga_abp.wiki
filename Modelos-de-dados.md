# Banco de dados

As tabelas cujas devem ser existentes em um banco SQL devem ser as seguintes:

```sql
MariaDB [abp]> show tables;
+---------------+
| Tables_in_abp |
+---------------+
| Leader        |
| Leagues       |
| Member        |
| Trainer       |
+---------------+
4 rows in set (0.000 sec)

```

## Descrição das tabelas (modelo de dados)

### Member

```sql
+------------+--------------+------+-----+---------+-------+
| Field      | Type         | Null | Key | Default | Extra |
+------------+--------------+------+-----+---------+-------+
| discord_id | varchar(255) | YES  |     | NULL    |       |
| member_id  | varchar(255) | YES  |     | NULL    |       |
| username   | varchar(255) | YES  |     | NULL    |       |
| role       | varchar(155) | YES  |     | NULL    |       |
+------------+--------------+------+-----+---------+-------+
```

### Trainer

```sql
+----------------------+--------------+------+-----+---------+-------+
| Field                | Type         | Null | Key | Default | Extra |
+----------------------+--------------+------+-----+---------+-------+
| discord_id           | varchar(255) | YES  |     | NULL    |       |
| member_id            | varchar(255) | YES  |     | NULL    |       |
| username             | varchar(255) | YES  |     | NULL    |       |
| games                | int(11)      | YES  |     | 0       |       |
| wins                 | int(11)      | YES  |     | 0       |       |
| losses               | int(11)      | YES  |     | 0       |       |
| badges               | blob         | YES  |     | NULL    |       |
| current_league       | varchar(4)   | YES  |     | NULL    |       |
| leagues_participated | blob         | YES  |     | 'W10='  |       |
| leagues_win          | int(11)      | YES  |     | 0       |       |
+----------------------+--------------+------+-----+---------+-------+
```

### Leader

```sql
+------------+--------------+------+-----+---------+-------+
| Field      | Type         | Null | Key | Default | Extra |
+------------+--------------+------+-----+---------+-------+
| discord_id | varchar(255) | YES  |     | NULL    |       |
| member_id  | varchar(255) | YES  |     | NULL    |       |
| username   | varchar(255) | YES  |     | NULL    |       |
| games      | int(11)      | YES  |     | 0       |       |
| wins       | int(11)      | YES  |     | 0       |       |
| losses     | int(11)      | YES  |     | 0       |       |
| type       | varchar(255) | YES  |     | NULL    |       |
| league     | varchar(4)   | YES  |     | NULL    |       |
+------------+--------------+------+-----+---------+-------+
```

### Leagues

```sql
+--------------+--------------+------+-----+---------+-------+
| Field        | Type         | Null | Key | Default | Extra |
+--------------+--------------+------+-----+---------+-------+
| season       | varchar(4)   | NO   | PRI | NULL    |       |
| winner       | varchar(255) | YES  |     | NULL    |       |
| games        | int(11)      | YES  |     | 0       |       |
| participants | int(11)      | YES  |     | 0       |       |
+--------------+--------------+------+-----+---------+-------+

```




# Registro automático de membros

Ao enviar uma mensagem automática no chat do servidor, um membro automaticamente será registrado na tabela `Member`:



```sql

MariaDB [abp]> select * from Member;
Empty set (0.001 sec)

MariaDB [abp]> 
```


