\# 文件上传漏洞复现报告



\# 1. 实验简介



本实验基于 DVWA（Damn Vulnerable Web Application）搭建 Web 安全测试环境，针对 File Upload（文件上传）漏洞进行手工测试与漏洞复现。



本实验主要目标：



\- 理解文件上传漏洞原理

\- 学习正常文件上传流程

\- 学习 multipart/form-data 请求格式

\- 使用 Burp Suite 抓取并分析上传请求

\- 测试 Low 安全等级下 PHP 文件上传与执行

\- 测试 Medium 安全等级下文件上传拦截

\- 通过修改 Content-Type 绕过 MIME 类型检测

\- 总结文件上传漏洞危害与防御方式



\---



\# 2. 实验环境



| 组件 | 说明 |

|---|---|

| 操作系统 | Windows 11 |

| 容器环境 | Docker Desktop |

| 漏洞靶场 | DVWA |

| 抓包工具 | Burp Suite Community Edition |

| 浏览器 | Google Chrome / Burp 内置浏览器 |

| 测试语言 | PHP |



\---



\# 3. 文件上传漏洞原理



文件上传漏洞是指网站在处理用户上传文件时，没有对文件类型、文件后缀、文件内容、存储路径和执行权限进行严格限制，导致攻击者可以上传危险文件。



如果攻击者能够上传 PHP、JSP、ASP 等可执行脚本文件，并且上传目录可以被 Web 访问和执行，就可能导致服务器执行攻击者上传的代码。



文件上传漏洞可能进一步导致：



\- WebShell 上传

\- 服务器端代码执行

\- 网站页面篡改

\- 敏感信息泄露

\- 服务器被进一步控制



\---



\# 4. DVWA File Upload 页面测试



\## 4.1 设置安全等级



进入：



```text

DVWA Security

```



将安全等级设置为：



```text

Low

```



该等级下对上传文件限制较弱，适合观察文件上传漏洞基础原理。



\---



\## 4.2 进入文件上传页面



进入：



```text

File Upload

```



页面中存在文件选择框和上传按钮：



```text

Choose File

Upload

```



\---



\# 5. 正常图片上传测试



选择正常图片文件，例如：



```text

test.png

```



点击：



```text

Upload

```



上传成功后，页面会提示：



```text

../../hackable/uploads/test.png successfully uploaded!

```



访问：



```text

http://localhost:4280/hackable/uploads/test.png

```



如果图片可以正常显示，说明上传功能正常。



该步骤用于理解正常文件上传流程。



\---



\# 6. Burp Suite 抓包分析



开启 Burp Suite：



```text

Proxy -> Intercept

```



重新上传文件，Burp 抓到上传请求。



请求示例：



```http

POST /vulnerabilities/upload/ HTTP/1.1

Host: localhost:4280

Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryxxxx

Cookie: PHPSESSID=xxxx; security=low

```



文件部分示例：



```http

Content-Disposition: form-data; name="uploaded"; filename="test.png"

Content-Type: image/png

```



说明：



\- 请求方法为 POST；

\- Content-Type 为 multipart/form-data；

\- filename 表示上传文件名；

\- image/png 表示浏览器声明的文件类型。



\---



\# 7. multipart/form-data 分析



文件上传通常使用：



```text

multipart/form-data

```



该格式会把一次请求拆分为多个部分。



每个部分之间通过 boundary 分隔。



在文件上传请求中，常见字段包括：



| 字段 | 说明 |

|---|---|

| Content-Disposition | 表示表单字段信息 |

| name | 表示表单字段名 |

| filename | 表示上传文件名 |

| Content-Type | 表示文件 MIME 类型 |

| 文件内容 | 表示真实上传内容 |



multipart/form-data 是分析文件上传漏洞时必须关注的请求格式。



\---



\# 8. Low 等级下 PHP 文件上传测试



\## 8.1 准备 PHP 测试文件



新建文件：



```text

upload\_test.php

```



内容为：



```php

<?php

echo "File upload test success";

?>

```



该文件仅用于输出测试文本，不涉及命令执行。



\---



\## 8.2 上传 PHP 文件



在 DVWA File Upload 页面选择：



```text

upload\_test.php

```



点击：



```text

Upload

```



在 Low 等级下，文件可以成功上传。



\---



\## 8.3 访问上传文件



访问：



```text

http://localhost:4280/hackable/uploads/upload\_test.php

```



页面返回：



```text

File upload test success

```



说明 PHP 文件已经成功上传，并且服务器执行了该 PHP 文件。



这说明上传目录不仅可以被访问，而且可以执行 PHP 脚本，存在文件上传漏洞。



\---



\# 9. Medium 等级下上传限制测试



\## 9.1 修改安全等级



进入：



```text

DVWA Security

```



将安全等级设置为：



```text

Medium

```



\---



\## 9.2 直接上传 PHP 文件



再次上传：



```text

upload\_test.php

```



此时上传失败。



说明 Medium 等级下加入了文件类型检测，直接上传 PHP 文件会被拦截。



\---



\# 10. Medium 等级下 Content-Type 绕过



\## 10.1 抓取上传请求



开启 Burp Suite 拦截，重新上传：



```text

upload\_test.php

```



Burp 抓到的文件部分可能如下：



```http

Content-Disposition: form-data; name="uploaded"; filename="upload\_test.php"

Content-Type: application/octet-stream



<?php

echo "File upload test success";

?>

```



其中：



```http

Content-Type: application/octet-stream

```



表示浏览器声明该文件为二进制类型。



\---



\## 10.2 修改 Content-Type



将：



```http

Content-Type: application/octet-stream

```



修改为：



```http

Content-Type: image/jpeg

```



修改后：



```http

Content-Disposition: form-data; name="uploaded"; filename="upload\_test.php"

Content-Type: image/jpeg



<?php

echo "File upload test success";

?>

```



然后点击：



```text

Forward

```



\---



\## 10.3 绕过结果



修改 Content-Type 后，文件成功上传。



随后访问：



```text

http://localhost:4280/hackable/uploads/upload\_test.php

```



页面显示：



```text

File upload test success

```



说明 Medium 等级下的文件类型检测可以被绕过。



\---



\# 11. 绕过原理分析



Medium 等级下的核心问题在于：



```text

服务端主要依赖客户端传来的 Content-Type 判断文件类型。

```



但是：



```text

Content-Type 位于 HTTP 请求中，可以被 Burp Suite 修改。

```



因此攻击者可以将 PHP 文件伪装成图片类型：



```http

Content-Type: image/jpeg

```



如果服务端没有进一步检查文件后缀和真实内容，就会误以为该文件是图片，从而允许上传。



这说明：



```text

不能信任客户端传来的 Content-Type。

```



\---



\# 12. 文件上传漏洞危害



文件上传漏洞可能导致：



\- 上传恶意脚本文件；

\- 上传 WebShell；

\- 服务器端代码执行；

\- 网站页面被篡改；

\- 敏感数据泄露；

\- 配合其他漏洞扩大攻击范围；

\- 进一步获取服务器权限。



在真实环境中，文件上传漏洞通常属于高危漏洞。



\---



\# 13. 防御建议



\## 13.1 使用白名单限制文件类型



只允许上传明确安全的文件类型，例如：



```text

jpg

png

gif

pdf

```



不要使用黑名单方式简单禁止：



```text

php

jsp

asp

```



因为黑名单容易被绕过。



\---



\## 13.2 校验文件后缀



服务端应检查文件后缀，禁止上传可执行脚本文件。



\---



\## 13.3 校验文件真实内容



不能只依赖 Content-Type。



应检查文件头、文件魔数和真实内容。



\---



\## 13.4 上传文件重命名



上传后应使用随机文件名，避免保留用户原始文件名。



\---



\## 13.5 上传目录禁止脚本执行



上传目录应配置为不可执行脚本。



即使上传了 PHP 文件，也不能被服务器执行。



\---



\## 13.6 上传目录放到 Web 根目录之外



将上传文件存储到 Web 根目录之外，避免用户直接访问执行。



\---



\## 13.7 限制文件大小



限制上传文件大小，防止大文件攻击和资源消耗。



\---



\# 14. 实验总结



本实验完成了 DVWA File Upload 文件上传漏洞的基础复现与分析。



实验过程中完成了：



\- 正常图片上传测试；

\- Burp Suite 抓取上传请求；

\- multipart/form-data 请求结构分析；

\- Low 等级下 PHP 文件上传与执行；

\- Medium 等级下直接上传 PHP 被拦截；

\- 通过修改 Content-Type 绕过 MIME 类型检测；

\- 文件上传漏洞危害与防御方式总结。



通过本实验，理解了文件上传漏洞的核心成因：



```text

服务端未严格校验上传文件类型，并允许上传目录中的脚本文件被访问和执行。

```



同时也理解了：



```text

客户端传来的 Content-Type 不可信，必须在服务端进行严格校验。

```



本实验为后续学习命令执行漏洞、文件包含漏洞和真实漏洞复现打下基础。



