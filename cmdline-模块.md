
## cmdline模块
cmdline 模块用于定义模块的命令行参数，它使用python的argparse实现，大部分字段也直接使用了argparse中的定义。 仅仅以下字段是cmdline模块特有的:

### commandline_entry
用于定义程序入口，如:

```python
'commandline_entry': 'yx_xcode_build.yx_xcodebuild.execute_from_upstream_module'
```

函数入口。 参数是xxx，在配置文件argument()中配置的参数，会成为cmdline的属性
```python
#入口函数定义
def execute_from_upstream_module(cmdline):
    print(cmdline.参数A)
    print(codline.参数B)
```

### commandline_define
用于定义程序所支持的命令列表，其中argument()函数用于包装参数，如:

```python
    'commandline_define': [
        argument('--workspace', help='指定workspace', type=str, required=True),
        argument('--scheme', help='指定scheme', type=str, required=True),
    ],
```


很多时候，希望支持子命令模式，像 git pull --rebase 这样。如果commandline_define后面跟的是一个字典而不是参数列表，则表明程序是一些自命令的集合, 如:

```python
    'commandline_define': {
        'build': {
            'commandline_define': [
                argument('--workspace', help='指定workspace', type=str, required=True),
                argument('--scheme', help='指定scheme', type=str, required=True),
            ],
        },
    },
```

当然，更好的实现方式是将子命令实现为单独的app，通过YXINSTALLED_LIBS安装，然后在command_define中指向这个app的配置文件, 如:

```python
    'commandline_define': {
        'build': xcodebuild_config.build,
    }
```



## 在配置文件中定义一个简单的命令行

在配置文件中，使用YXCOMMANDLINE来定义命令行参数。

```python
YXCOMMANDLINE = {
    'description': '描述信息, 使用 %(prog)s command --help 获得指定子命令的信息',
    'formatter_class': argparse.RawDescriptionHelpFormatter,
    'commandline_define': [
        argument('--workspace', help='指定workspace', type=str, required=True),
        argument('--scheme', help='指定scheme', type=str, required=True),
    ],
}
```

一个实现了子命令的配置文件，其中build和clean两个子命令是现在xcodebuild模块中, config是其配置文件。

```python
from yx_xcode_build import config as xcodebuild_config

YXCOMMANDLINE = {
    'description': '描述信息, 使用 %(prog)s command --help 获得指定子命令的信息',
    'formatter_class': argparse.RawDescriptionHelpFormatter,
    'commandline_define': {
        'build': xcodebuild_config.build,
        'clean': xcodebuild_config.clean,
    },
}
```

## cmdline模块的默认配置

以下是cmdline模块使用的默认配置:

```python
# help信息中程序的名字(默认值None,等同于sys.argv[0])
prog = None

# help信息中的使用方法(一般不需要定义，默认是自动生成)
usage = None

# help信息中的描述
description = None

# commandline 最后的文字
epilog = ''

# 帮助信息格式(使用默认的HelpFormatter)
formatter_class = argparse.HelpFormatter

# 前缀可选参数集合
prefix_chars = '-'

# 应读取附加参数的文件前缀的字符集， 例如，设置为'@'， 则参数中任何以'@'开头的内容会被视为文件。会从这个文件中读取参数与命令行参数合并
fromfile_prefix_chars = None

# 参数的全局默认值（默认值：None）
argument_default = None

# 解决冲突可选项的策略（通常不必要. error 会抛出异常， 如果是resolve, 则新的参数会覆盖旧的参数)
conflict_handler = 'error'

# 是否自动添加 -h/--help 选项
add_help = True

# 如果缩写是明确的，则允许缩短长选项。（默认值：True）
allow_abbrev = True
```

## 其他配置项
参考 python 的argparse库
https://docs.python.org/3/library/argparse.html