Welcome to the Lsploit wiki!
### 更新于2023.3.10
# API
## 主文件夹
### order.py
```python
cve_info() '''打印漏洞播报，无返回值'''
```
### lp.py
```python
ip_position(ip) #查询并打印ip归属地，传入目标ip字符串，无返回值
```
## libs文件夹
### sniff.py
```python
whois_sniff(URL)->None #查询并打印url的whois，传入目标url字符串，无返回值

shodan_search(str)->None #查询并打印shodan关键字搜索结果，传入关键字字符串，无返回值

start_dirscan(URL,Dict,thread=60) #启动目录扫描并打印结果，传入URL网址字符串、字典相对目录字符串、线程数，无返回值

Dirscan(object) #[已弃用]多线程扫描目录类，由start_dirscan(URL,Dict,thread=60)启动，无返回值

isIP(ip)->bool #检查IP地址格式是否正确，传入ip字符串，bool型返回值

isurl(url)->bool #判断网址是否可正常访问，传入url网址字符串，bool型返回值

ScanPort(ip,maxport:int=65535) #[已弃用]多线程扫描端口类并打印结果，传入ip地址字符串、最大端口数，无返回值

ScanPort_(ip) #模块化多线程扫描端口类并打印结果，传入ip地址字符串，返回一个所有开放端口的列表

httpx_dirscan(Scan_URL, Scan_DICT,Asyncio_Num=60,Scan_OUTPUT=0)#[启用]携程扫描目录并打印结果，传入url地址字符串、字典相对目录字符串、协程程数，输出文件相对目录字符串，无返回值

asyncio_ScanPort(ip,maxport:int=65535,Asyncio_Num:int=40) #[启用]携程扫描端口并打印结果，传入ip地址字符串、最大端口数、协程程数，无返回值
```
### dosattack.py
```python
exp(host:str,port:str,thread=40) #dos攻击类，传入ip地址字符串、端口字符串、线程数，无返回值
```
### ssh.py
```python
force_ssh(host,pwddict,users='root',port=22) #ssh密码爆破并生成报告，传入ip地址，字典相对目录字符串，用户名字符串、端口数，无返回值
```
### webshell.py
```python
base64(tstr)#base64编码，传入明文字符串，返回编码结果字符串

exp(url,passwd)#连接PHP webshell，传入url字符串、密码字符串，无返回值
```
### subdomain.py
```python
subdomain(domain, dictonary)#子域名扫描并打印，传入url地址字符串、字典相对目录字符串，无返回值
```
