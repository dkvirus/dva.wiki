# 一、`Sinopia` 使用教程 
收集了几篇教程，按要求一步步搭建还算简单，配置文件主要看第一篇，介绍的很详细。
- [Sinopia | 从零开始搭建npm仓库](http://mp.weixin.qq.com/s?__biz=MzA5Nzk5MzE3Ng==&mid=401510950&idx=1&sn=f775d53fa36e2a7284eb6399e0a0f6c1&scene=4#wechat_redirect)
- [企业私有 npm 服务器](http://www.jianshu.com/p/659fb418c9e3)
- [搭建NPM私有库](http://www.jianshu.com/p/1d0e85d14234)

# 二、配置文件说明

### 1. 查找配置文件路径

在命令行窗口中输入 `sinopia`，在下面打印的 `config file` 后面的路径就是配置文件的路径。

```
$ D:\code\test>sinopia
 warn  --- config file C:\Users\Administrator\AppData\Roaming\sinopia\config.
yaml
 warn  --- http address - http://localhost:4873/
```

打开配置文件的路径，可看到目录结构如下：

```
- sinopia
    - storage
    + config.yaml
    + htpasswd
```
- `storage` 第一次使用 npm 安装的包都会在该目录中备份一份，之后再安装时就会从该目录中获取，相当于缓存的作用；
- `config.yaml` 该文件是 `sinopia` 的主要配置文件；
- `htpasswd` 该文件记录 `sinopia` 的可登陆用户密码。

### 2. 配置文件
```
#
# This is the default config file. It allows all users to do anything,
# so don't use it on production systems.
#
# Look here for more config file examples:
# https://github.com/rlidwka/sinopia/tree/master/conf
#

# path to a directory with all packages
# npm 包存放的仓库位置
storage: ./storage

auth:
  htpasswd:
    file: ./htpasswd
    # Maximum amount of users allowed to register, defaults to "+inf".
    # You can set this to -1 to disable registration.
    # 允许注册用户的最大数，-1则不允许添加用户
    #max_users: 1000

# a list of other known repositories we can talk to
uplinks:
  npmjs:
    # 当资源本地不存在时，下载资源的地址，此处可以改为淘宝的镜像https://registry.npm.taobao.org
    url: https://registry.npm.taobao.org

packages:
    # 包通配符，这里匹配私有包
  '@*/*':
    # scoped packages
    # 下载权限，权限分为3种，分别是 $all 任何人，$anonymous 未登陆，$authenticated 登陆用户
    access: $all
    # 发布权限，登陆用户
    publish: $authenticated

  '*':
    # allow all users (including non-authenticated users) to read and
    # publish all packages
    #
    # you can specify usernames/groupnames (depending on your auth plugin)
    # and three keywords: "$all", "$anonymous", "$authenticated"
    access: $all

    # allow all known users to publish packages
    # (anyone can register by default, remember?)
    publish: $authenticated

    # if package is not available locally, proxy requests to 'npmjs' registry
    # 当资源本地不存在时，下载资源的地址，对应 uplinks 的配置
    proxy: npmjs

# log settings
logs:
  - {type: stdout, format: pretty, level: http}
  #- {type: file, path: sinopia.log, level: info}
```

可以看到，该配置文件中主要有五个字段：`storage`、`auth`、`uplinks`、`packages`、`logs`。

- `storage`
    
    第一次安装的 Npm 包存放的位置，相当于一个缓存的作用，可自定义存放路径。

- `auth` 

    验证相关，控制不是什么人都可以往私有仓库发布 Npm 包。

    ```
    auth:
      htpasswd:
        file: ./htpasswd
        # Maximum amount of users allowed to register, defaults to "+inf".
        # You can set this to -1 to disable registration.
        # 允许注册用户的最大数，-1则不允许添加用户
        #max_users: 1000
    ```

    最后一行特别重要，这里我们将最大用户数设置为－1，表示禁用 npm adduser 命令来创建用户，不过我们仍然可以通过当前目录下的 htpasswd 文件来初始化用户，这里我们可以将团队小伙伴的用户名密码都添加了进来，下面就是一个示例：

    - yorkie:{SHA}?????????????????=:autocreated 2016-02-05T15:33:46.238Z
    - weflex:{SHA}????????????????=:autocreated 2016-02-05T15:39:19.960Z
    - james:{SHA}????????????????=:autocreated 2016-02-05T17:59:05.041Z
    - scott:{SHA}????????????????=:autocreated 2016-02-05T17:59:05.041Z
    - naruto:{SHA}??????????????=:autocreated 2016-02-05T17:59:05.041Z
    
    上面的加密算法也很简单，就是简单的SHA1哈稀之后再转换成 Base64 输出就好，后面跟着的只是表示时间。

- `uplinks`

    配置上游的npm服务器，主要是用于请求的仓库不存在时去上游服务器拉取。

    ```
    uplinks:
      npmjs:
        # 当资源本地不存在时，下载资源的地址，此处可以改为淘宝的镜像https://registry.npm.taobao.org
        url: https://registry.npm.taobao.org
    ```

- `packages`

    ```
    packages:
        # 包通配符，这里匹配私有包
      '@*/*':
        # scoped packages
        # 下载权限，权限分为3种，分别是 $all 任何人，$anonymous 未登陆，$authenticated 登陆用户
        access: $all
        # 发布权限，登陆用户
        publish: $authenticated
    
      '*':
        # allow all users (including non-authenticated users) to read and
        # publish all packages
        #
        # you can specify usernames/groupnames (depending on your auth plugin)
        # and three keywords: "$all", "$anonymous", "$authenticated"
        access: $all
    
        # allow all known users to publish packages
        # (anyone can register by default, remember?)
        publish: $authenticated
    
        # if package is not available locally, proxy requests to 'npmjs' registry
        # 当资源本地不存在时，下载资源的地址，对应 uplinks 的配置
        proxy: npmjs
    ```

    可以看到上面的配置大致分为两个部分，一个是以 @weflex/* 为开头的，另一个则是通配符 *。

    这个当然就是对 package.json 中的 name 字段进行匹配，比如 @weflex/app 将匹配第一个配置，而 express 则匹配第二个。
    
    这里这么配置的意义在于：一般团队或者公司的私有项目，会采用不同的权限控制，于是这里借用了 NPM 的 scoped name 即 @company 的形式，例如 @weflex/app 即表示 WeFlex 下属的 app 项目了。
    
    接下来，每一个命名过滤器(filter)下都有三项基本设置：
    
    - access: 表示哪一类用户可以对匹配的项目进行安装(install)
    - publish: 表示哪一类用户可以对匹配的项目进行发布(publish)
    - proxy: 如其名，这里的值是对应于 uplinks 的
    
    对于1和2的值，我们通常有以下一些可选的配置：
    
    - $all 表示所有人都可以执行对应的操作
    - $authenticated 表示只有通过验证的人可以执行对应操作
    - $anonymous 表示只有匿名者可以进行对应操作（通常无用）
    或者也可以指定对应于之前我们配置的用户表 htpasswd 中的一个或多个用户，这样就明确地指定哪些用户可以执行匹配的操作
    
    所以，上面 packages 的配置文件可以解读为：
    
    验证过的用户可以安装 @weflex 下的包
    名为 admin 或 yorkie 的用户可以发布 @weflex 下的包
    所有人都可以获取到非 @weflex 下的包
    验证过的用户可以发布非 @weflex 下的包 
