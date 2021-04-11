= GO语言微服务开发 =

__TOC__



== 1. 微服务 ==

=== 1.1 单体式架构服务器 ===

服务器模式

特性：

# 复杂性随着开发越来越高，遇到问题解决困难。
# 技术债务逐渐上升。人员的流动性
# 耦合度高，维护陈本大！
## 出现bug，不容易排查
## 解决旧bug，会带来新bug
# 持续交付时间较长
# 技术选型成本高，风险大。
# 扩展性较大
## 垂直扩展：通过增加单个系统程的负荷来实现扩展
## 水平扩展：通过增加更多的系统成员来实现扩展

=== 1.2 微服务 ===

* 优点：
*# 职责单一
*# 轻量级通信（RPC协议）
*# 独立性
*# 迭代开发（面对对象，可以实现添加功能）
* 缺点：
*# 运维成本高
*# 分布式复杂度
*# 接口成本高
*# 重复性劳动
*# 业务分离困难。调用关系复杂--》中台开发，集中调度

=== 1.3 微服务和单体式架构区别 ===

{|
! '''新功能开发'''
! '''需要时间'''
! '''容易开发和实现'''
|-
| 
| '''传统单体架构'''
| '''分布式微服务化架构'''
|-
| '''部署'''
| 不经常而且容易部署
| 经常发布，部署复杂
|-
| 隔离性
| 故障影响范围大
| 故障影响范围小
|-
| 架构设计
| 初期技术选型难度大
| 设计逻辑难度大
|-
| 系统性能
| 相对时间快，吞吐量小
| 相对时间慢，吞吐量大
|-
| 系统运维
| 运维难度简单
| 运维难度复杂
|-
| 新人上手
| 学习曲线大（应用逻辑）
| 学习曲线大（架构逻辑）
|-
| 技术
| 技术单一而且封闭
| 技术多样而且容易开发
|-
| 测试
| 简单
| 复杂（每个服务都要单独测试，还需要集群测试）
|-
| 系统扩展性
| 扩展性差
| 扩展性好
|-
| 系统管理
| 重点在于开发成本
| 重点在于服务治理和调度
|}


-----

== 2.Rpc 协议 ==

=== 2.1Rpc 定义 ===


-----

Remote Procedure Call Protocol ——远程过程调用！

IPC：进程间通信

RPC：远程通信——应用层协议(http协议同层)。底层使用TCP实现。


-----

* 理解RPC：
** 像调用本地函数一样，调用远程函数
*** 通过rpc协议，传递：函数名，函数参数。达到在本地，调用远端函数，得返回值到本地的目标。
* 为什么微服务使用RPC：
*# 每个服务都被封装成进程。彼此&quot;独立&quot;。
*# 进程和进程之间，可以使用不同的语言实现。


-----

=== 2.2Rpc 入门使用 ===


-----

远程——网络！！

<pre class="">server端：
	net.Listen()——listener	创建监听器
	listener.Accept()——conn	建立链接
	conn.read()
	conn.write()
	defer conn.close / listener.Close()
	
client端：
	net.Dial()——conn
	conn.Write()
	conn.Read()
	defer conn.Close()</pre>

-----

=== 2.3Rpc 使用的步骤 ===

服务端：

<ol style="list-style-type: decimal;">
<li><p>主程rpc服务对象。给对象绑定访问（1.定义类，2.绑定类方法）</p>
<syntaxhighlight lang="go">rpc.Register

rpc.RegisterName("服务名",回调对象)</syntaxhighlight>
<p></p></li>
<li><p>创建监听器</p>
<pre class="">listener, err := net.Listen()</pre>
<p></p></li>
<li><p>建立连接</p>
<syntaxhighlight lang="go">conn, err := listener.Accept()</syntaxhighlight>
<p></p></li>
<li><p>将链接绑定Rpc服务</p>
<pre class="">rpc.ServeConn(conn)</pre>
<p></p></li></ol>


-----

客户端：

<ol style="list-style-type: decimal;">
<li><p>用rpc链接服务器。rpc.Dail()</p>
<syntaxhighlight lang="go">conn, err := rpc.Dail()</syntaxhighlight>
<p></p></li>
<li><p>调用远程函数。</p>
<syntaxhighlight lang="go">conn.Call("服务名.方法名", 传入参数， 传出参数)</syntaxhighlight></li></ol>


-----

=== 2.4Rpc 相关函数 ===

==== 服务端 ====


-----

<ol style="list-style-type: decimal;">
<li><p>注册rpc服务</p>
<syntaxhighlight lang="go">func (server *Server) RegisterName(name string, rcvr interface{}) error
	参1：服务名。字符串类型
	参2：空接口类型。对于的rpc对象，该对象的绑定方法满足如下条件：
		1）方法必须是到处的 ——首字母大写。
		2）方法必须有两个参数， 都是导出类型、内建类型
		3）方法的第二个参数必须是"指针"（传出参数）
		4）方法只有一个error 接口类型的返回值。

举例
type world stuct{
    
}

func (this *world) HelloWorld(name string, resp *string) error{
    
}

rpc.RegisterName("服务名", new(world))</syntaxhighlight>
<p></p></li>
<li><p>绑定rpc服务</p>
<syntaxhighlight lang="go">func (server *Server) ServeConn(conn io.ReadWriteCloser)
	参数 conn：成功建立好的conn的socket——conn</syntaxhighlight></li></ol>


-----

==== 客户端 ====


-----

<ol style="list-style-type: decimal;">
<li><p>调用远程函数</p>
<syntaxhighlight lang="go">func (client *Client) Call(serviceMethod string, args interface{}, reply interface{}) error

serviceMethod:"服务名，方法名"
args： 传入参数。 方法需要的数据
reply：传出参数。 定义个var变量，&变量名 完成传参。</syntaxhighlight></li></ol>


-----

=== 2.5Rpc编码实现 ===


-----

<ol style="list-style-type: decimal;">
<li><p>服务端代码</p>
<syntaxhighlight lang="go">package main

import (
	"fmt"
	"net"
	"net/rpc"
)

type World struct {
}

func (this *World) HelloWorld(name string, resp *string) error {
	*resp = name + "你好！"
	return nil
}

func main() {

	// 1. 注册RPC服务
	err := rpc.RegisterName("helloDoge", new(World))
	if err != nil {
		fmt.Println("注册 rpc 服务失败！", err)
		return
	}
	// 2. 设置监听
	listener, err := net.Listen("tcp", "127.0.0.1:8800")
	if err != nil {
		fmt.Println("设置监听失败！", err)
		return
	}
	defer listener.Close()
	fmt.Printf("开始监听...")
	for  {
		// 3. 建立链接
		conn, err := listener.Accept()
		if err != nil {
			fmt.Println("net.Accept err:", err)
			return
		}
		defer conn.Close()
		fmt.Println("链接成功...")
		// 4. 绑定服务
		rpc.ServeConn(conn)
		fmt.Println("绑定成功...")
	}
}</syntaxhighlight>
<p></p></li>
<li><p>客户端代码</p>
<syntaxhighlight lang="go">package main

import (
	"fmt"
	"net/rpc"
)

func main() {
	// 1. 用rpc链接服务器
	conn, err := rpc.Dial("tcp", "127.0.0.1:8800")
	if err != nil {
		fmt.Println("Dial err:", err)
		return
	}
	defer conn.Close()
	fmt.Println("rpc链接服务器")
	// 2. 调用远程函数
	var reply string // 接受返回值 ， ——传出参数
	err = conn.Call("helloDoge.HelloWorld", "傻东", &reply)
	if err != nil {
		fmt.Println("Call() err:", err)
		return
	}

	fmt.Println("远程参数返回：", reply)
}</syntaxhighlight></li></ol>


-----

=== 2.6Json版Rpc ===


-----

* 使用 nc -l 127.0.0.1 880 充当服务器
* 02-client.go 充当客户端，发起通信。——乱码。
** 因为RPC使用go语言的特有的数据序列化gob，其他编程语言不能解析
* 使用 通用的 序列化和反序列化。 ——json、protobuf

修改客户端，使用jsonrpc：

<syntaxhighlight lang="go">//json版本的cli
conn, err := jsonrpc.Dial("tcp", "127.0.0.1:8800")</syntaxhighlight>
修改服务端，使用jsonrpc：

<syntaxhighlight lang="go">//jsonrpc绑定服务
jsonrpc.ServeConn(conn)</syntaxhighlight>

-----

=== 2.7 Rpc封装 ===


-----

==== 服务端： ====

需要自己写接口

<ol style="list-style-type: decimal;">
<li><pre class="">// 定义接口
type xxx interface{
    方法名（传入参数，传出参数） error
}
例子：
type MyInterface interface {
    HelloWorld(string, *string) error
}</pre></li>
<li><syntaxhighlight lang="go">// 封装接口的注册方法

func RegisterService(i MyInterface) {
    rpc.RegisterName("hello", i)
}</syntaxhighlight></li></ol>

==== 客户端 ====

客户端已经有接口了，查看rpc.Call

<ol style="list-style-type: decimal;">
<li><syntaxhighlight lang="go">//定义类
type MyClient struct {
	c *rpc.client
}</syntaxhighlight></li>
<li><syntaxhighlight lang="go">//绑定类方法
func (this *MyClient)HelloWorld(a string, b *string) error{
    this.c.Call("hello.HelloWorld",a,b)
}</syntaxhighlight></li>
<li><syntaxhighlight lang="go">//初始客户端
func InitClient(addr string) MyClient {
	conn, _ := jsonrpc.Dial("tcp",addr)
	return MyClient{c:conn}
}</syntaxhighlight></li></ol>


-----

== 3. ProtoBuf ==

==== 3.1 Protobuf的介绍 ====


-----

Protobuf是Protocol Buffers的简称，提示Google公司开发的一种数据描述语言，是一种轻便高效的结构化数据存储格式，可以用于结构化数据串行化，或者说序列化。它很适合做'''数据存储'''或'''RPC数据交换格式'''。可用于通讯协议、数据存储等领域的语言无关，平台无关、可拓展的序列化数据结构格式目前提供了C、JAVA、PYTHON三张语言的API。


-----

==== 3.2 Protobuf的优劣势 ====

优势：

# 序列化的体积比json和XML小，适合网络传输
# 支持跨平台多语言
# 消息格式升级和兼容性还不错
# 序列化反序列化速度很快，快与json的处理速度

劣势：

# 应用不够广（相对xml和json）
# 二进制格式导致可读性差
# 缺乏自描述


-----

==== 3.3 Protobuf的安装（windows） ====


-----

<syntaxhighlight lang="shell">//下载
https://github.com/protocolbuffers/protobuf/releases

//解压zip
unzip protoc-3.15.7-linux-x86_64.zip

//系统环境变量-path-新建
./bin

//编译记得加
option go_package = "./";

//环境变量开启 GO111MODULE=auto
</syntaxhighlight>

-----

==== 3.4 Protobuf的注意事项 ====

# message，可以不从1开始，但是不能重复，不能使用19000-19999
# 可以使用message嵌套
# 定义数组、切片使用repeated关键字
# 可以使用枚举enum
# 可以使用联合体。oneof关键字。成员编号，不能重复

<syntaxhighlight lang="protobuf">//  默认是proto2
syntax = "proto3";

// 指定包名
package pb;

//定义枚举类型
enum Week{
  Monday = 0; //枚举值必须从零开始
  Turesday = 1;
}

//定义消息体
message Student {
  int32 age = 1; //可以不从1开始， 但是不能重复——不能使用10000-19999
  string name = 2;
  People p = 3;
  repeated int32 score = 4; //数组
  Week w = 5 ; //枚举

  //联合体
  oneof data{
    string teacher = 6 ;
    string class = 7 ;
  }

}

// 消息体可以嵌套
message People{
  int32 weight = 1;
}</syntaxhighlight>

-----

编译事项

<ol style="list-style-type: decimal;">
<li><p>首先pb文件夹建立在src下面</p>
[[File:C:\Users\8858hui\Documents\学习\GO语言微服务开发.assets\image-20210411105505766.png|thumb|none]]

<p>pb下的package 要设置成pb</p>
[[File:C:\Users\8858hui\Documents\学习\GO语言微服务开发.assets\image-20210411105722647.png|thumb|none]]
</li>
<li><p>goland开启模块代理</p>
[[File:C:\Users\8858hui\Documents\学习\GO语言微服务开发.assets\image-20210411105430411.png|thumb|none]]
</li>
<li><p>下载依赖</p>
<pre class="">go mod init
go mod tidy</pre>
[[File:C:\Users\8858hui\Documents\学习\GO语言微服务开发.assets\image-20210411105617167.png|thumb|none]]
</li></ol>


-----

==== 3.5 Protobuf的编译 ====

<ul>
<li><p>go中编译命令</p>
<p><code>protoc --go_out=./ *proto</code></p></li>
<li><p>添加rpc服务</p>
<syntaxhighlight lang="protobuf">service 服务名{
    rpc 函数名（参数，消息体） returns （返回值，消息体）
}

message People{
	string name =1;
}
message Student{
	int32 age=2;
}
例：
service hello{
	rpc HelloWorld(People) returns (Student)
}</syntaxhighlight>
<p><code>默认，protobuf，编译期间，需要使用grpc</code></p></li>
<li><p>使用grpc的编译指令是'''todo''':</p></li>
<li><p><code>protoc --go_out=plugins=grpc:./ *.proto</code></p></li>
<li><p>生成的....pb.go 文件与我们呢自己的封装的rpc对比</p>
<syntaxhighlight lang="go">//客户端：
type bj38client struct{} //---- type Myclient struct{} 类

func bj38client() //---initClient（） 函数

func (c *bj38client) Say()  //---- HelloWorld（）方法

//服务端：
type BJ38Server interface {
    Say(context.Context, *People) (*Student, error)
}

func RegisterBj38Service(s, *grpc.Server)
</syntaxhighlight></li></ul>


-----

== 4. gRPC 协议 ==


-----

=== 4.1 gRPC 介绍 ===


-----

gRPC 是一个高性能，开源和通用的RPC框架，面向移动和HTTP2的设计，目前提供C、Java和GO 语言版本，分布式grpc,grpc-java,grpc-go,其中C版本支持C,C++,Node JS,Python,Ruby,obj-C,PHP和C#支持.


-----

=== 4.2 gRPC 安装 ===


-----

<ol style="list-style-type: decimal;">
<li><p>官网推荐安装</p>
<syntaxhighlight lang="go">go get -u -v google.golang.org/grpc</syntaxhighlight></li></ol>


-----

=== 4.3 gRPC 使用 ===


-----

<ul>
<li><p>服务端grpc</p>
<ol style="list-style-type: decimal;">
<li><p>初始化一个grpc对象</p></li>
<li><p>注册服务</p></li>
<li><p>设置监听，指定IP，port</p></li>
<li><p>启动服务。 --server()</p></li></ol>

<syntaxhighlight lang="go">package main

import (
	"context" //上下文 goroutine
	"day01/pb"
	"google.golang.org/grpc"
	"net"
)

//定义类
type Children struct {
}
//从pb下的proto.go绑定方法
func (this *Children) SayHello(ctx context.Context, t *pb.Teacher) (*pb.Teacher, error) {
	t.Name += "is Sleeping"
	t.Age += 2
	return t,nil
}

func main() {
	//1. 初始化一个grpc对象
	grpcServer := grpc.NewServer()
	//2. 注册服务
	pb.RegisterSayNameServer(grpcServer,new(Children))
	//3. 设置监听，指定IP，port
	listener, _ := net.Listen("tpc", "127.0.0.1:8800")
	defer listener.Close()
	//4. 启动服务。 --server()
	grpcServer.Serve(listener)
}
</syntaxhighlight>
<p></p></li>
<li><p>客户端grpc</p>
<ol style="list-style-type: decimal;">
<li><p>连接grpc服务</p></li>
<li><p>初始化grpc的客户端</p></li>
<li><p>调用远程服务</p></li></ol>

<syntaxhighlight lang="go">package main

import (
	"context"
	"day01/pb"
	"fmt"
	"google.golang.org/grpc"
)

func main() {
	//1. 连接grpc服务,参数选择安全的
	grpcConn, _ := grpc.Dial("127.0.0.1:8800", grpc.WithInsecure())
	defer grpcConn.Close()
	//2. 初始化grpc的客户端
	grpcClient := pb.NewSayNameClient(grpcConn)

	//创建一个Techer对象
	var teacher pb.Teacher
	teacher.Name = "doge"
	teacher.Age = 18

	//3. 调用远程服务
	//context.TODO是一个空对象
	t, _ := grpcClient.SayHello(context.TODO(), &teacher)

	fmt.Println(t)
}</syntaxhighlight></li></ul>


-----

== 5. go-micro框架 ==

什么是micro。

Micro是一个专职于简化分布式系统开发的微服务生态系统。由开源库和工具组成。主要包含以下几种库：

* go-micro:用于编写微服务的Go-RPC框架；服务发现,客户端/服务端rpc，pub/sub

等，是整个Micro的核心

<code>默认使用mdns做服务方向，开源在插件中替换成consul,etcd,k8s等</code><br />
<code>组播和广播</code>

* go-plugins：go-micro的插件，包括etcd,k8s,nats,rbbitmq,grpc等
* micro: 一个包含传统入口点的微服务工具包;API网关，Cli，Slack，Bot，Sidecar和Web UI。

其他各种库和服务开源在'''github.com/micro'''找到


-----

=== 5.1 服务发现 ===


-----

=== 5.2 GitHub微服务介绍 ===


-----

[[File:C:\Users\8858hui\Documents\学习\GO语言微服务开发.assets\image-20210411124825452.png|thumb|none]]
