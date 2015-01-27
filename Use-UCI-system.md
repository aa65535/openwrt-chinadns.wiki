项目从 [fb08b0b][0] 开始改为使用 UCI 配置各项功能，现将各个 UCI 选项做一下说明，方便在命令行下的配置。

**以下为常用的命令选项, 完整的选项可以参考 [官方Wiki][1]**  

 - 使用 `uci export chinadns` 查看当前的 UCI 配置文件  
 - 使用 `uci set chinadns.@chinadns[-1].option='value'` 修改/增加 `option`  
 - 使用 `uci delete chinadns.@chinadns[-1].option` 删除 `option`  
 - 使用 `uci commit chinadns` 提交对 UCI 配置文件的修改, 这样 UCI 配置才能生效  

**以下为有效的 option (可以使用 set 或者 delete 增删改)**  

 Option           | Description
 -----------------|-----------------------------------
 enable           | 总开关 `[0.关闭 1.开启]`
 port             | 本地端口
 server           | 上游服务器, 多个IP地址使用 <kbd>,</kbd> 隔开, 不能有空格
 iplist           | 虚假IP列表路径
 chnroute         | 国内路由表文件, 用于区分国内外IP
 result_delay     | 延迟时间(秒), 返回正确结果所需的时间，默认: 0.3
 compression      | 启用DNS压缩指针 `[0.关闭 1.开启]`
 bidirectional    | 启用双向过滤 `[0.关闭 1.开启]`

**命令示例**

 - 修改本地端口  
  >`uci set chinadns.@chinadns[-1].port='5354'`

 - 修改上游服务器  
  >`uci set chinadns.@chinadns[-1].server='114.114.114.114,127.0.0.1:5353'`

 - 提交修改  
  >`uci commit chinadns`


  [0]: https://github.com/aa65535/openwrt-chinadns/commit/fb08b0ba8a1afefae6eb1353e7d11bb759e6fcf0
  [1]: http://wiki.openwrt.org/doc/uci
