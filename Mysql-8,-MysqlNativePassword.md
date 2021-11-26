membuat user dengan native password
```
CREATE USER 'nativeuser'@'localhost'IDENTIFIED WITH mysql_native_password BY 'password';
```
update password
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'xxxx';
```

set low security
```
SET GLOBAL validate_password.policy=LOW;
```