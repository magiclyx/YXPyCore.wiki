# settings

## 配置文件

settings模块会维持3份配置文件

#### 默认配置
默认配置是模块中使用的配置文件，表示当前工具模块的默认配置。工具模块需要使用regist_default注册配置，其中category为配置的分类。
```python
regist_default(category, key, value)
```

#### 全局配置
向settings模块指定的全局配置文件设定的配置,会保存在sys.modules字典中。key为SETTING_KEY.CUSTOM_SETTING_MODUE_NAME，值为category制定的分类
```python
sys.modules[SETTING_KEY.CUSTOM_SETTING_MODUE_NAME]
```

可以在.bash_profile设置
```bash
YXCORE_SETTING_MODULE='CONFIG_FILE_PATH'
```

也可以使用setenv命令制定配置文件
```bash
setenv YXCORE_SETTING_MODULE 'CONFIG_FILE_PATH'
```

在python运行时设置
```python
os.environ.setdefault("YXCORE_SETTING_MODULE", 'CONFIG_FILE_PATH')
```

#### 动态配置
程序运行中，可以动态的设置、修改配置信息。使用regist注册配置。
```python
regist(category, key, value)
```

## 优先级
当存在相同key_path时，settings会根据配置的优先级来读取配置

** 动态配置 > 全局配置 > 默认配置 **

## 读取当前配置信息

#### KEY_PATH
settings 模块使用KEY_PATH来读取配置， KEY_PATH使用'.'来分隔。它会自动区分不同'category', 'module'，'字典'等信息。查询对应配置信息。

#### 读取配置信息
```python
val = setting_for_keypath(key_path)
```