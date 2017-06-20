## logger 模块
logger模块用于定义模块的日志系统， 它使用python的logging模块实现。

## 日志级别
日志级别，在logger.level中，实际上，这些level都是一些整数

```python
from yxcore.logger import levels

levels.CRITICAL  #临界警报
levels.FATAL     #致命错误
levels.ERROR     #错误
levels.WARNING   #警告
levels.INFO      #信息
levels.DEBUG     #调试
levels.NOTICE    #注意
levels.TRACE     #程序路由
levels.NOTSET    #未设置
```

日志级别优先级为:
`CRITICAL > ERROR > WARNING > INFO > DEBUG > NOTICE > TRACE >NOTSET`

级别相关的函数
```python
get_level_name(level) #返回一个level的名称
add_level_name(level, level_name) #添加一个级别， level是一个整数.
```

## 基本使用

#### 获得日志实例
通过identifier获取一个指定的日志实例, 日志的行为在配置文件中定义。

1. 如果identifier为None, 则返回default_log_identifier指定的默认日志实例
2. 如果传入一个未定义的identifier, 则根据日志模块默认设置，返回日志实例
3. 使用相同identifier多次获取的是同一个日志实例

```python
logger = get_logger('identifier')
```

日志类同level相关的函数
```python
logger.set_level(level)  # 设置当前日志的级别
logger.is_enable_for(level) # 当前日志是否允许某级别
```

#### 记录日志
```python
logger.log(level, msg, *args, **kwargs)
```

便捷方法
```python
logger.trace(msg, *args, **kwargs)
logger.notice(msg, *args, **kwargs)
logger.debug(msg, *args, **kwargs)
logger.info(msg, *args, **kwargs)
logger.warning(msg, *args, **kwargs)
logger.exception(msg, *args, **kwargs)
logger.error(msg, *args, **kwargs)
logger.critical(msg, *args, **kwargs)
```

#### 默认日志实例
在配置文件中，使用default_log_identifier来标记一个默认日志配置，则程序中可以直接使用函数来记录日志, 而不用预先获得实例

记录日志:
```python
log(level, msg, *args, **kwargs)
```

便捷方法：
```python
trace(level, msg, *args, **kwargs)
notice(level, msg, *args, **kwargs)
debug(level, msg, *args, **kwargs)
info(level, msg, *args, **kwargs)
warning(level, msg, *args, **kwargs)
exception(level, msg, *args, **kwargs)
error(level, msg, *args, **kwargs)
critical(level, msg, *args, **kwargs)
```

两个特殊的函数
```python
# 用于跳过日志系统，直接输出到标准输出
Std.output(*args, **kwargs)
Std.error(*args, **kwargs)
```


## 配置
由于日志是机遇python的logging模块实现，因此配置中很多内容可以直接查询python文档。

#### formatters
formatters 字段，用于配置日志格式。这里包含输出格式和时间格式。对于每一种格式，要给予一个名字。
下面定义一种非常简单的格式，并命名为'raw'：

```python
    'formatters': {
        'format_name': {
            'format': '%(message)s',
            'datefmt': '%Y-%m-%d %H:%M:%S',
        }
    },
```

一个更加复杂的日志格式，使用'%#'来输出额外信息:
```python
    'formatters': {
        'full': {
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s',
            'datefmt': '%Y-%m-%d %H:%M:%S',
        }
    },
```

#### filters
定义日志过滤器，它来决定，哪些日志可以输出，哪些不可以. **[TODO]**

#### handlers
handlers 是定义实际处理日志的模块，不同的handlers有不同的参数

###### NullHandlerLoader
指向一个空的处理器， 它不做任何事

###### StreamHandlerLoader
一个流处理器，常用作向console输出
TODO 添加额外参数，支持stdin, stderr, stdout

###### FileHandlerLoader
一个文件处理器，用于向文件中输出日志
file:文件路径.

###### WatchedFilHandlerLoader
监控文件处理器，当文件被外部改变时，创建一个新文件.(windows下正在被打开的文件无法被改变)
file:文件路径

###### RotatingFileHandlerLoader
循环日志文件处理器，当日志达到maxBytes时，创建一个新日志文件。（日志文件后缀.0到.n）
file:文件路径
maxBytes:文件最大值
buckupCount:最多纪录多少文件


###### TimedRotatingFileHandlerLoader
定时循环日志文件处理器, 定时创建新日志文件。
file:文件路径
when:时间间隔的类型('S'->秒, 'M'->分, 'H'->时, 'D'->天, 'W0'-'W6'->周一至周日, 'midnight'->每天的凌晨)
interval:时间间隔
buckupCount:最多纪录多少文件
utc:是否utc时间(True或False)
atTime:如果atTime不是None，则必须是datetime.time实例，其指定发生翻转的时间，被设置为在“午夜”或“在特定的工作日”(支持python3.4)

**下面定义了一个文件handler, 名字叫'file':**
```python
    'handlers': {
        'file': {
            'loader': 'yxcore.logger.loaders.handler_loader.FileHandlerLoader',
            'level': 'ERROR',
            'formatter': 'simple',
            'filters': [],
            'file': None,
        },
    }
```

#### logger
用于定义一组日志，当使用get_logger时，返回对应的日志配置。注意，在loggers中的同名配置会覆盖handlers中的配置
```python
    'loggers': {
        'console_logger': {
            'handlers': ['console'],
            'propagate': False,
            'level': 'INFO',
        }
    },
```

#### default_log_identifier
用于指定默认日志

#### 一个完整的日志配置
```python
YXLOGGER = {

    # format
    'formatters': {
        'full': {
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s',
            'datefmt': '%Y-%m-%d %H:%M:%S',
        },
        'raw': {
            'format': '%(message)s',
            'datefmt': '%Y-%m-%d %H:%M:%S',
        }
    },

    # handler
    'handlers': {
        'console': {
            'loader': 'yxcore.logger.loaders.handler_loader.StreamHandlerLoader',
            'level': 'WARNING',
            'formatters': 'full',
            'filters': [],
        },
        'file_recorder': {
            'loader': 'yxcore.logger.loaders.handler_loader.FileHandlerLoader',
            'level': 'INFO',
            'formatter': 'raw',
            'filters': [],
            'file': '/Users/yuxi/python/YXProjectAnalysis/log/build.log',
        },
    },

    # logger
    'loggers': {
        'default_logger': {
            'handlers': ['console', file_recorder],
            'propagate': False,
            'level': 'INFO',
        },
        'file_logger': {
            'handlers': ['file_recorder'],
            'propagate': False,
            'level': 'INFO',
        },
    },

    # default setting name
    'default_log_identifier': 'default_logger',

}
```
