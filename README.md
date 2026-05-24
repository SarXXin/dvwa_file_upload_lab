\# DVWA File Upload Lab



\## 项目介绍



本项目基于 DVWA（Damn Vulnerable Web Application）搭建 Web 安全测试环境，针对 File Upload（文件上传）漏洞进行手工复现与分析。



本项目主要完成：



\- DVWA 文件上传环境测试

\- 正常图片上传流程分析

\- Burp Suite 抓取文件上传请求

\- multipart/form-data 请求格式分析

\- Low 安全等级下 PHP 文件上传与执行测试

\- Medium 安全等级下文件上传拦截测试

\- 通过修改 Content-Type 绕过 MIME 类型检测

\- 文件上传漏洞原理与防御方式总结

\- 整理 Payload、漏洞报告和实验截图



\---



\## 技术栈



\- Docker

\- DVWA

\- Burp Suite

\- HTTP

\- multipart/form-data

\- PHP

\- File Upload

\- MIME Type

\- Git / GitHub



\---



\## 项目环境



| 组件 | 说明 |

|---|---|

| 操作系统 | Windows 11 |

| 容器环境 | Docker Desktop |

| 漏洞靶场 | DVWA |

| 抓包工具 | Burp Suite Community Edition |

| 浏览器 | Google Chrome / Burp 内置浏览器 |

| 测试语言 | PHP |



\---



\## 项目结构



```text

dvwa\_file\_upload\_lab/

│

├── README.md

├── payloads/

│   └── upload\_payloads.txt

├── reports/

│   └── file\_upload\_report.md

└── screenshots/

&#x20;   ├── burp\_medium\_upload\_bypass.png

&#x20;   ├── burp\_upload\_request.png

&#x20;   ├── file\_upload\_page.png

&#x20;   ├── medium\_php\_execution.png

&#x20;   ├── medium\_php\_upload\_success.png

&#x20;   ├── medium\_upload\_block.png

&#x20;   ├── normal\_image\_upload.png

&#x20;   └── uploaded\_php\_execution.png

```



\---



\## DVWA 环境启动



进入 DVWA 项目目录后执行：



```bash

docker compose up -d

```



浏览器访问：



```text

http://localhost:4280

```



登录账号：



```text

admin

```



登录密码：



```text

password

```



如果之前实验中修改过密码，可以使用当前密码登录，或者通过 DVWA 的 Setup 页面重置数据库。



\---



\## 实验步骤



\### 1. 设置 DVWA 安全等级为 Low



进入：



```text

DVWA Security

```



将安全等级设置为：



```text

Low

```



点击 Submit 保存。



Low 等级下，DVWA 对上传文件限制较弱，适合观察文件上传漏洞的基础原理。



\---



\### 2. 进入 File Upload 页面



进入：



```text

File Upload

```



页面中包含文件选择框和上传按钮：



```text

Choose File

Upload

```



实验截图：



!\[File Upload Page](screenshots/file\_upload\_page.png)



\---



\### 3. 上传正常图片



选择一张正常图片，例如：



```text

test.png

```



点击 Upload。



上传成功后，页面会显示类似：



```text

../../hackable/uploads/test.png successfully uploaded!

```



说明文件被保存到了 DVWA 上传目录。



访问路径：



```text

http://localhost:4280/hackable/uploads/test.png

```



实验截图：



!\[Normal Image Upload](screenshots/normal\_image\_upload.png)



\---



\### 4. 使用 Burp Suite 抓取上传请求



打开 Burp Suite：



```text

Proxy -> Intercept

```



开启：



```text

Intercept on

```



重新上传图片，Burp 会抓到上传请求。



上传请求通常为：



```http

POST /vulnerabilities/upload/ HTTP/1.1

Host: localhost:4280

Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryxxxx

Cookie: PHPSESSID=xxxx; security=low

```



文件部分内容类似：



```http

Content-Disposition: form-data; name="uploaded"; filename="test.png"

Content-Type: image/png

```



实验截图：



!\[Burp Upload Request](screenshots/burp\_upload\_request.png)



\---



\### 5. 理解 multipart/form-data



文件上传一般使用：



```text

multipart/form-data

```



它会把一次请求拆成多个部分，每个部分可以是普通字段，也可以是文件内容。



在文件上传请求中，重点关注：



```text

filename

Content-Type

文件内容

```



例如：



```http

Content-Disposition: form-data; name="uploaded"; filename="upload\_test.php"

Content-Type: application/octet-stream

```



其中：



| 字段 | 含义 |

|---|---|

| filename | 上传文件名 |

| Content-Type | 浏览器声明的文件 MIME 类型 |

| uploaded | 表单中文件字段名 |



\---



\### 6. Low 等级下上传 PHP 测试文件



新建文件：



```text

upload\_test.php

```



文件内容：



```php

<?php

echo "File upload test success";

?>

```



在 Low 等级下上传该 PHP 文件。



上传成功后，访问：



```text

http://localhost:4280/hackable/uploads/upload\_test.php

```



如果页面显示：



```text

File upload test success

```



说明 PHP 文件被成功上传并执行。



实验截图：



!\[Uploaded PHP Execution](screenshots/uploaded\_php\_execution.png)



\---



\### 7. Medium 等级下直接上传 PHP 文件



进入：



```text

DVWA Security

```



将安全等级修改为：



```text

Medium

```



再次进入：



```text

File Upload

```



直接上传：



```text

upload\_test.php

```



此时通常会上传失败，说明 Medium 等级下开始对上传文件类型进行限制。



实验截图：



!\[Medium Upload Block](screenshots/medium\_upload\_block.png)



\---



\### 8. Medium 等级下通过 Burp 修改 Content-Type 绕过



开启 Burp Suite 拦截，重新上传：



```text

upload\_test.php

```



Burp 中可以看到类似内容：



```http

Content-Disposition: form-data; name="uploaded"; filename="upload\_test.php"

Content-Type: application/octet-stream



<?php

echo "File upload test success";

?>

```



将：



```http

Content-Type: application/octet-stream

```



修改为：



```http

Content-Type: image/jpeg

```



修改后类似：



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



如果上传成功，说明 Medium 等级主要依赖客户端传来的 Content-Type 进行判断，而该字段可以被 Burp 修改。



实验截图：



!\[Burp Medium Upload Bypass](screenshots/burp\_medium\_upload\_bypass.png)



\---



\### 9. Medium 绕过后访问 PHP 文件



上传成功后访问：



```text

http://localhost:4280/hackable/uploads/upload\_test.php

```



如果页面显示：



```text

File upload test success

```



说明绕过成功，PHP 文件仍然可以被服务器执行。



实验截图：



!\[Medium PHP Upload Success](screenshots/medium\_php\_upload\_success.png)



!\[Medium PHP Execution](screenshots/medium\_php\_execution.png)



\---



\## 漏洞原理



文件上传漏洞的核心在于：



```text

服务器允许用户上传文件，但没有严格校验文件类型、文件内容和执行权限。

```



如果攻击者能够上传可执行脚本文件，并且上传目录可以被 Web 访问和执行，就可能导致服务器执行攻击者上传的代码。



在本实验中：



```text

upload\_test.php

```



被上传到：



```text

/hackable/uploads/

```



访问该文件时，服务器执行 PHP 代码并返回结果。



\---



\## Medium 绕过原理



Medium 等级下，DVWA 对上传文件增加了简单限制。



但是该限制主要依赖：



```text

Content-Type

```



例如：



```http

Content-Type: image/jpeg

```



问题在于：



```text

Content-Type 是客户端请求中携带的字段，可以被 Burp Suite 修改。

```



因此，如果服务器只根据 Content-Type 判断文件类型，就可能被绕过。



\---



\## 漏洞危害



文件上传漏洞可能导致：



\- 上传恶意脚本文件

\- 上传 WebShell

\- 服务器端代码执行

\- 网站页面被篡改

\- 敏感文件泄露

\- 进一步控制服务器

\- 配合其他漏洞扩大攻击面



文件上传漏洞在真实场景中属于高危漏洞。



\---



\## 防御建议



为了防止文件上传漏洞，应采取以下措施：



1\. 使用文件类型白名单，只允许上传明确安全的类型；

2\. 不仅检查 Content-Type，还要检查文件后缀和文件真实内容；

3\. 对上传文件进行重命名，避免使用用户原始文件名；

4\. 上传目录禁止执行脚本文件；

5\. 将上传文件存储到 Web 根目录之外；

6\. 限制上传文件大小；

7\. 对文件内容进行安全检测；

8\. 对上传路径和访问权限进行严格控制。



\---



\## 项目总结



本项目完成了 DVWA File Upload 文件上传漏洞的基础复现与分析。



通过本实验，掌握了：



\- 文件上传功能的基本流程

\- multipart/form-data 请求结构

\- Burp Suite 抓取和修改上传请求

\- Low 等级下 PHP 文件上传与执行

\- Medium 等级下 Content-Type 绕过

\- MIME 类型检测的局限性

\- 文件上传漏洞的危害与防御方式



\---



\## 免责声明



本项目仅用于 Web 安全学习、漏洞复现和安全研究，禁止用于任何非法用途。

