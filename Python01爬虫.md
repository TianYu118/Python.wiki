# 一、 基础知识
## 1.静态爬取
```python
import requests<br>
r = requests.get('http://www.lwxstxt.com/')
print("文本编码：",r.encoding)
print("响应状态：",r.status_code)
print("字符串方式的响应体：",r.text)
```
说明：
<br>（1）r.text是服务器响应的内容，会自动根据响应头部的字符编码进行解码。
<br>（2）r.encoding是服务器内容使用的文本编码。
<br>（3）r.status_code用于检测响应的状态码，如果返回200，就表示请求成功了；如果返回的是404，就表示客户端错误；返回5xx则表示服务器错误响应。我们可以用r.status_code来检测请求是否正 确响应。
<br>（4）r.content是字节方式的响应体，会自动解码gzip和deflate编码的响应数据。
<br>（5）r.json()是Requests中内置的JSON解码器。
## 2.请求头
```python
import requests
headers = {'User-Agent':'Mozilla.5.0'}
r = requests.get('http://www.lwxstxt.com/',headers=headers)
print("文本编码：",r.encoding)
print("响应状态：",r.status_code)
'''

