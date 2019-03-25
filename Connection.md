MsSql
-----
```c#
var con = new SqlConnection(" Data Source=192.168.13.1;Initial Catalog=SkyChen;Persist Security Info=True;User ID=sa;Password=123456789");
```

MySql
-----
```
PM> Install-Package MySql.Data
```
```c#
var con = new MySqlConnection("server = 192.168.13.86;User Id = root;password = 123456789;Database = SkyChen");
```

PostgreSql
-----
```
PM> Install-Package Npgsql
```
```c#
var con = new NpgsqlConnection("Host=127.0.0.1;Port=5432;Username=postgres;Password=123456789;Database=skychen");
```