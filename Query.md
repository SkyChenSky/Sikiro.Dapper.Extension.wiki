GET
----
Get the first data by filtering condition
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com").Get()
```

TOLIST
----
You can also query qualified data list.
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com").OrderBy(b => b.Email).Top(10).Select(a => a.Email).ToList();
```

PAGELIST
--------
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com")
                 .OrderBy(a => a.CreateDatetime)
                 .Select(a => new SysUser { Email = a.Email, CreateDatetime = a.CreateDatetime, SysUserid = a.SysUserid })
                 .PageList(1, 10);
```

UPDATESELECT
------------
First update then select
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com")
                .OrderBy(a => a.CreateDatetime)
                .Select(a => new SysUser { Email = a.Email })
                .UpdateSelect(a => new SysUser { Email = "2530665632@qq.com" });
```

ExpressionBuilder
-----------------
```c#
var where = ExpressionBuilder.Init<SysUser>();

if (string.IsNullOrWhiteSpace(param.Email))
    where = where.And(a => a.Email == "287245177@qq.com");

if (string.IsNullOrWhiteSpace(param.Mobile))
    where = where.And(a => a.Mobile == "18988565556");

con.QuerySet<SysUser>().Where(where).OrderBy(b => b.Email).Top(10).Select(a => a.Email).ToList();
```

StartsWith
----------
```c#
con.QuerySet<SysUser>().Where(a => a.Mobile.StartsWith("59332")).ToList();
```

EndWith
----------
```c#
con.QuerySet<SysUser>().Where(a => a.Mobile.EndWith("59332")).ToList();
```

Contains
--------
```c#
con.QuerySet<SysUser>().Where(a => a.Mobile.Contains("59332")).ToList();
```

Count
--------
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com").Count();
```

Sum
--------
```c#
con.QuerySet<SysUser>().Sum(a => a.Age);
```

Exists
--------
```c#
con.QuerySet<SysUser>().Where(a => a.Email == "287245177@qq.com").Exists();
```