# rsa_java_c-

RSA 加解密在 Java 和 .NET 之间的互通示例：Java 端生成密钥对并加密，.NET 端解密。

An example of RSA interoperability between Java and .NET: the Java side generates a key pair and encrypts; the .NET side decrypts with the private key in XML format.

## 两端的代码

| 目录 | 内容 |
|---|---|
| `java/a2d.security.encryption-decryption/` | Java 工具类 `RsaHelper`：读取 PEM 密钥文件、生成密钥对（默认 1024 位）、加密、签名；`StringHelper`、`Base64Helper` 是辅助类 |
| `c#/A2D.Security.EncryptionDecryption/` | .NET 类库，`RSADecryptor`：加载 XML 格式的私钥并解密 |
| `c#/A2D.Security.EncryptionDecryption.Demo/` | .NET 控制台示例 |

## .NET 端解密

```csharp
var decryptor = new RSADecryptor();
decryptor.LoadXmlDefinationFromFile("rsa_private_key.xml");   // 也可以用 LoadXmlDefinationFromString
string plain = decryptor.Decrypt(base64密文);
```

`Decrypt` 对密文按 128 字节分段解密再拼接，所以超过一个分组的长文本也能处理（1024 位的密钥一个分组正好是 128 字节）。

## 怎么跑

.NET 端：用 Visual Studio 打开 `c#/A2D.Security.EncryptionDecryption.sln`，在示例程序所在目录放一个 `rsa_private_key.xml`，然后运行 `A2D.Security.EncryptionDecryption.Demo`。Java 端是普通的 Maven 工程，入口在 `RsaHelper` 的静态方法。

## 注意

- Java 生成的私钥需要转换成 .NET 的 XML 格式才能被 `RSACryptoServiceProvider` 读取。
- Java 代码用了 `sun.misc.BASE64Encoder`，它只在 JDK 8 及更早版本里可用。
- 示例默认使用 1024 位密钥，现在新项目至少应使用 2048 位。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
