## event模块

#### 一个事件实例的属性
```python
class Event(object):
    """
    事件。 发送给事件回掉函数的参数
    """

    def __init__(self, name, sender, user_info):
        self.name = name
        self.sender = sender
        self.userInfo = user_info
```

#### 监听一个事件
```python
from yxcore import event
@event.event_handle(消息名称)
def event_handle(event, sender=None, **kwargs):
    pass
````


#### 停止监听一个事件
```python
from yxcore import event

event.remove(消息名称，消息响应函数)

```

#### 发送一个事件
```python
from yxcore import event
event.send(消息名称, sender, **kwargs)
```

#### 异步发送一个事件 [TODO]
```python
from yxcore import event
event.post(消息名称, sender, **kwargs)
```
