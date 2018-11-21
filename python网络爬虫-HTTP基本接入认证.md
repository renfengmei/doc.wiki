```python
import requests
from requests.auth import AuthBase
from requests.auth import HTTPBasicAuth
 
auth=HTTPBasicAuth('Peter','password')
r=requests.post(url="http://pythonscraping.com/pages/auth/login.php",auth=auth)

--------------------- 
作者：perfecttshoot 
来源：CSDN 
原文：https://blog.csdn.net/wanght89/article/details/78318289 
版权声明：本文为博主原创文章，转载请附上博文链接！
```