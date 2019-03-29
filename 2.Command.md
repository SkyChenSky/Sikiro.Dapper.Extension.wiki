Insert
------
```c#
con.CommandSet<SysUser>().Insert(new SysUser
{
    CreateDatetime = DateTime.Now,
    Email = "287245177@qq.com",
    SysUserid = Guid.NewGuid().ToString("N"),
    UserName = "chengong",
});
```
If not exists...insert...
```c#
con.CommandSet<SysUser>().IfNotExists(a => a.Email == "287245177@qq.com").Insert(new SysUser
{
    CreateDatetime = DateTime.Now,
    Email = "287245177@qq.com",
    SysUserid = Guid.NewGuid().ToString("N"),
    UserName = "chengong",
});
```

UPDATE
------
Update according to the condition part field
```c#
con.CommandSet<SysUser>().Where(a => a.Email == "287245177@qq.com").Update(a => new SysUser { Email = "123456789@qq.com" });
```

You can also update the entity field information based on the primary key 
```c#
User.Email = "123456789@qq.com";
condb.CommandSet<SysUser>().Update(User);
```

DELETE
------
Delete according to the condition

```c#
con.CommandSet<SysUser>().Where(a => a.Email == "287245177@qq.com").Delete()
```