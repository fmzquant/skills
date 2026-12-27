# 优宽平台使用指南

由 https://www.youquant.com/user-guide 生成，只适用于优宽（youquant.com）：平台如何运作（托管者、实盘、策略、模板、回测、商品期货、模拟交易、扩展 API），面向人写的说明；agent 用它理解概念与限制。

## 欢迎使用优宽量化交易平台

[优宽量化交易平台](https://www.youquant.com)是量化交易领域最专业的量化社区，在这里您可以学习、编写、分享、买卖量化策略；进行在线回测和使用模拟盘进行模拟交易；运行、公开、围观实盘。支持商品期货CTP/易盛API/中泰证券XTP/腾讯富途证券（美股港股）。
如果遇到问题，可以随时到论坛发帖提问、讨论，或在平台提交工单。问题通常会得到快速解答。
在优宽量化交易平台，您可以通过注册和登录开始您的量化交易之旅。登录后，访问[主页面](https://www.youquant.com/m)，您将看到以下内容：

![控制中心概览](https://www.youquant.com/upload/asset/1776db94120e02e88a408.png)

- 左侧导航栏：主要包含用户控制台的功能跳转选项。
- 顶端导航栏：提供平台公共资源的跳转选项。
- 页面中部：展示账户设置、调试工具、开发文档、平台功能快捷跳转等内容。

用户控制台主要功能：
- [控制中心](https://www.youquant.com/m/dashboard)
  跳转至『控制中心』页面。在优宽量化交易平台运行量化交易程序（即实盘）需要满足三个条件：1、部署一个可用的托管者；2、拥有一个可用的策略；3、配置交易所账户供策略程序操作。
- [实盘](https://www.youquant.com/m/robots)
  跳转至『实盘』页面，实盘即量化交易策略程序实例。实盘页面主要用于管理、创建、控制策略实盘。
- [策略库](https://www.youquant.com/m/strategies)
  跳转至『策略库』页面，策略库可以分类保存、管理、设计编写各种编程语言的策略。
- [托管者](https://www.youquant.com/m/nodes)
  跳转至『托管者』页面，托管者页面可以管理、部署当前账户关联的托管者程序。
- [交易所](https://www.youquant.com/m/platforms)
  跳转至『交易所』页面，交易所页面可以管理、配置需要进行量化交易的交易所账户。

平台公共资源：
- [策略](https://www.youquant.com/square)
  在策略广场，您可以找到各种编程语言编写的公开或上架出租的策略，适合学习和参考。
- [围观](https://www.youquant.com/live)
  实盘围观页面展示用户公开的策略实盘。
- [文库](https://www.youquant.com/digest)
  平台文库保存了平台原创文章等资料，方便您入门学习。
- [社区](https://www.youquant.com/bbs)
  社区论坛为您提供交流、讨论量化交易领域的平台。
- [众包](https://www.youquant.com/markets)
  众包版块为策略设计者和需求者搭建高效的沟通渠道。
- [公开课](https://www.youquant.com/class)
  新增的公开课页面记录了平台的视频教程。
- [API文档](https://www.youquant.com/api)
  API文档页面为您编写和设计策略提供技术资料支持。

电子书PDF：
|书名|优宽量化交易入门|商品期货量化交易实战|纸版书籍|
|-|-|-|-|
|封面| /upload/asset/170273a325477e5bc8d3.png | /upload/asset/17118c7d918c1ff4f5c9.png | /upload/asset/23702a1d5ef1135cca7bb.png |
|链接| https://q.youquant.com/chart/doc/fmzquantbook.pdf | https://q.youquant.com/chart/doc/fmzcfquant.pdf | [京东自营购买](https://item.jd.com/13624374.html) |

## 编程语言

在优宽量化交易平台上，可以使用哪些编程语言来编写我的交易策略？

优宽量化交易平台支持使用```JavaScript```、```Python```、```Rust```、[```PINE```](https://www.youquant.com/bbs-topic/9326)、[```My语言```](https://www.youquant.com/bbs-topic/8232)以及```Workflow```工作流来编写和设计交易策略。

### JavaScript

平台支持用```JavaScript```编写策略，可以直接使用内置的```TA```指标库和```talib```指标库，见「内置库」一节。也可以用 TypeScript 编写，见本页末尾「用 TypeScript 编写」。

程序异常报错、接口业务报错
在```JavaScript```语言策略中，发生程序异常报错或接口业务报错时，错误日志将显示策略代码中发生错误的具体行号，便于策略调试与问题排查。

支持```JavaScript```异步编程特性：
- setTimeout / clearTimeout
  ```javascript
  function main() {
      let symbol = "rb888"
      let delay = 10
      let depth = exchange.GetDepth(symbol)
      let callback = function(e, id, msg) {
          Log(msg + "，撤销订单。")
          e.CancelOrder(id)
      }

      let ordersLen = 3
      let arrTimerId = []
      for (let i = 1 ; i <= ordersLen ; i++) {
          let orderId = exchange.CreateOrder(symbol, "buy", depth.Bids[i * 3].Price, i * 0.1)
          let timerId = setTimeout(callback, delay * 1000, exchange, orderId, `延迟${delay}秒`)
          Log("i:", i, ", timerId:", timerId)
          arrTimerId.push(timerId)
      }

      // clearTimeout
      let clearTimeoutIdx = 1
      Log("clearTimeoutIdx:", clearTimeoutIdx, `, arrTimerId[clearTimeoutIdx]:`, arrTimerId[clearTimeoutIdx])
      clearTimeout(arrTimerId[clearTimeoutIdx])

      Sleep(60 * 1000)
  }
  ```
- fetch
  ```fetch```函数是```HttpQuery```函数的异步版本重载。

  使用```await```关键字以同步语法处理异步操作：
  ```javascript
  function main() {
      let url = "https://httpbin.org/get?test=123"
      const promiseBooks = new Promise(async function(resolve, reject) {
          Log("开始执行")
          let data = await fetch(url)
          Log("data.ok:", data.ok, ", data.text():", data.text())
          if (data.ok) {
              Log("成功获取 data:", data)
              return resolve(data.text())
          } else {
              return reject(new Error("data 无效"))
          }
      })

      promiseBooks.then(function(ret) {
          Log("ret:", ret)
      }).catch(function(err) {
          Log("err.name:", err.name, "err.stack:", err.stack, "err.message:", err.message)
      })
  }
  ```
- 使用```Promise.all```并发执行多个异步网络请求：
  ```javascript
  async function main() {
      let symbols = ["test1", "test2", "test3"]  // 等待请求耗时： 99 毫秒
      let arr = []

      let beginTs1 = new Date().getTime()
      for (let symbol of symbols) {
          let url = `https://httpbin.org/get?test=${symbol}`
          arr.push(fetch(url).then(function(resp) {
              if (resp.ok) {
                  return {"symbol": symbol, "json": resp.json()}
              } else {
                  throw "req failed"
              }
          }))
      }
      let endTs1 = new Date().getTime()

      let beginTs2 = new Date().getTime()
      const ret = await Promise.all(arr)
      for (let data of ret) {
          Log(data)
      }
      let endTs2 = new Date().getTime()

      Log("创建请求耗时：", endTs1 - beginTs1, "毫秒")
      Log("等待请求耗时：", endTs2 - beginTs2, "毫秒")

      LogStatus(_D(), ret)
  }
  ```
- 使用```Promise.race```获取多个异步请求中最先```resolved```或```rejected```的结果：
  ```javascript
  async function getTicker(e) {
      return Promise.resolve().then(function() {
          let ret = e.GetTicker("rb888")
          return {"name": e.GetLabel(), "ret": ret}
      })
  }

  async function main() {
      Log("begin")
      let arrPromise = []
      for (let e of exchanges) {
          arrPromise.push(getTicker(e))
      }

      let ret = await Promise.race(arrPromise)
      Log(ret)
  }
  ```
- 在```threading.Thread```中使用```setTimeout()```函数：
  ```javascript
  function test() {
      Log("Test function started")                           // step 3. Test function started
      let timerId1 = setTimeout(function() {
          Log("Timeout callback executed after 5 seconds")   // step 5. Timeout callback executed after 5 seconds
      }, 5000)
      Log("Test function completed")                         // step 4. Test function completed
  }

  function main() {
      Log("Main function started")                           // step 1. Main function started
      let t1 = threading.Thread(test)
      Log("Worker thread created successfully")              // step 2. Worker thread created successfully
      t1.join()
      Log("Main function completed")                         // step 6. Main function completed
  }
  ```
- 多线程并发获取```ticker```数据的异步处理示例：
  由于```exchange.GetTicker()```是同步阻塞操作，即使包装在Promise中，内部执行仍是同步的；JavaScript是单线程的，同步操作会阻塞事件循环；微任务队列中的回调函数仍然是串行执行的。
  ```javascript
  async function getTicker(symbol) {
      Log("getTicker symbol:", symbol)
      return Promise.resolve().then(function() {
          // 注意与fetch请求数据时的区别
          let ret = exchange.GetTicker(symbol)
          Log(ret)
          return ret
      })
  }

  async function main() {
      let symbols = ["rb888", "MA888", "i888"]
      let t1 = threading.Thread(async function(symbols, func) {
          let arrPromise = []
          for (let symbol of symbols) {
              arrPromise.push(func(symbol))
          }
          let ret = await Promise.all(arrPromise)
          Log("ret:", ret)
      }, symbols, getTicker)

      t1.join()
  }
  ```

#### 用 TypeScript 编写

TypeScript 不是单独的语言选项：创建策略时选择```JavaScript```，在代码中（通常是首行）写一行```//@ts-check```注释（或点击策略编辑区右上角的「TypeScript」按钮），平台就按 TypeScript 处理，在回测和实盘运行前先编译为 JavaScript。通过 MCP 服务保存策略时，语言可以写```typescript```，平台按 JavaScript 策略保存，并在代码开头自动加上```//@ts-check```。

平台 API 的类型声明由策略编辑器内置提供，不需要在代码中引用：全局函数、```exchange```对象、```ITicker```、```IRecord```、```IOrder```、```IPosition```等数据结构接口，以及```TA```、```talib```等。静态类型检查能在编写时发现参数个数、属性名、类型用错之类的问题。运行时的语言特性、API 和库与 JavaScript 相同。

```typescript
//@ts-check
function getSignal(ticker: ITicker, ma: number): "buy" | "sell" | null {
    if (ticker.Last > ma) {
        return "buy"
    }
    return ticker.Last < ma ? "sell" : null
}

function main() {
    exchange.SetContractType("rb888")
    const records = exchange.GetRecords()
    const ticker = exchange.GetTicker()
    if (records && ticker && records.length > 20) {
        const ma = TA.MA(records, 20)
        Log(getSignal(ticker, ma[ma.length - 1]))
    }
}
```

### Python

平台支持用```Python 3```编写策略，不支持 Python 2。实盘以及在托管者上进行的回测，使用托管者所在机器上安装的 Python 解释器运行策略。

#### 解释器

实盘按以下顺序查找解释器，使用第一个能启动、并且版本为 Python 3 的程序：
1. 策略代码首行```#!```指定的解释器，例如```#!/opt/venv/bin/python3```；写成```#!/usr/bin/env python3.11```时取```python3.11```；
2. 环境变量```PYTHON_BIN```指定的解释器；
3. ```python3```；
4. ```python```。

首行指定的解释器不可用时，托管者退回后面的候选，并在实盘目录的```stderr.log```中留一行说明。不想改策略代码时，也可以在启动托管者之前设置环境变量来指定解释器（例如虚拟环境中的 Python）：

```bash
export PYTHON_BIN=/opt/venv/bin/python3
```

在托管者上进行的回测不读```PYTHON_BIN```：按首行```#!```指定的解释器、```python3```、```python```的顺序，在```PATH```中查找第一个存在的程序。

#### 策略结构与参数

策略入口为```def main()```，可选的```init()```、```onexit()```由托管者自动调用（Python 不支持```onerror()```），见「策略入口函数」一节。界面参数是同名的全局变量；在函数中给参数重新赋值时，需要先用```global```声明。

#### 错误与返回值

API 函数调用失败时返回```None```，并在日志中输出错误信息。使用返回值之前先判断，或者用```_C()```重试。策略中未捕获的异常会结束运行，错误信息记录在日志中。

#### 输出

```print()```的输出写入托管者目录下的```logs/storage/<实盘ID>/stdout.log```（错误输出写入同目录的```stderr.log```），不会出现在实盘日志里。需要显示在日志中的内容请用 `Log`。

#### 第三方库

策略可以导入解释器中已经安装的任何库。安装时要使用托管者运行策略的那个解释器，例如：

```bash
python3 -m pip install numpy
# 首行用 #! 指定了解释器时，用该解释器安装，例如
/opt/venv/bin/python3 -m pip install numpy
# 设置了 PYTHON_BIN 时
$PYTHON_BIN -m pip install numpy
```

使用```talib```需要在托管者所在机器上安装 TA-Lib（```talib```包）和```numpy```。

#### 自定义模块

策略运行时的当前目录是实盘目录```logs/storage/<实盘ID>/```（用相对路径打开的文件落在这里，随实盘保留）；```PYTHONPATH```是托管者为本次运行创建的临时目录，运行结束后会被删除。当前目录不在模块搜索路径中，放在实盘目录下的```.py```文件不会被自动找到。导入自己编写的模块有两种方式：
- 把模块安装到解释器的```site-packages```中（例如做成包用```pip install```安装，或者直接复制到```site-packages```目录）；
- 在策略中先把模块所在目录的绝对路径加入```sys.path```，再导入。

例如模块文件```/home/user/my_modules/mymath.py```：

```python
# mymath.py
def add(a, b):
    return a + b
```

策略代码：

```python
import sys
sys.path.append("/home/user/my_modules")   # 模块所在目录的绝对路径

import mymath

def main():
    Log("mymath.add(1, 2):", mymath.add(1, 2))
```

把核心代码做成模块放在自己的托管者上，策略代码中只保留调用部分，也是一种不把核心代码上传到平台的做法。

### Rust

平台支持使用```Rust```编程语言编写策略。Rust 语言的策略采用预先编译后执行的模式：回测时，策略代码由平台服务器编译，并在浏览器端的回测系统中运行；实盘环境中，Rust 语言的策略在编译通过后基于托管者运行。

借助 Rust 的所有权模型与静态类型系统，您可以在优宽量化交易平台上编写内存安全、高性能的交易策略。

- 平台API自动注入
  策略代码只需一个```fn main()```入口即可。全部平台 API（```exchange```、```exchanges```、```TA```、```Log!```/```LogStatus!```、```_G!```/```_C!```等）均通过 prelude 自动注入，无需任何```use```/```mod```声明即可直接调用。可能失败的 API 调用会返回```Result<T>```类型，可配合```_C!```宏实现自动重试。
  ```rust
  fn main() {
      // GetTicker返回Result<Ticker>，用_C!宏重试直到调用成功
      let ticker = _C!(exchange.GetTicker(None));
      Log!("Last:", ticker.Last);
  }
  ```
- 策略参数注入为全局常量
  界面上配置的策略参数将以全局常量的形式注入策略，其 Rust 类型由参数的实际值决定（数字对应```f64```、布尔值对应```bool```、字符串/密码对应```&str```等），可直接通过参数名引用。
- 支持第三方crate
  策略源码是唯一的代码文件（没有单独的 Cargo.toml），需在源码最顶部使用 cargo-script 风格的 frontmatter 声明依赖，构建时会自动合并进 Cargo.toml：
  ```rust
  ---
  [dependencies]
  serde_json = "1"
  ---
  fn main() {
      let v: serde_json::Value = serde_json::from_str(r#"{"symbol":"BTC_USDT","qty":0.01}"#).unwrap();
      Log!("解析结果:", v.to_string());
  }
  ```
  注意：编译沙盒中没有系统 OpenSSL，因此需要 TLS 的 crate（HTTP/WebSocket 客户端等）请选择基于纯 Rust 实现的```rustls```（例如为```tokio-tungstenite```开启```rustls-tls-webpki-roots```特性），避免依赖```native-tls```/```openssl-sys```；WebSocket 连接建议优先使用内置的```Dial()```函数，无需引入第三方 crate。
- 编辑器支持
  策略编辑器为 Rust 策略集成了```rust-analyzer```，可提供代码补全与实时诊断。

### My语言（麦语言）

平台支持My语言（麦语言）编写和设计策略，兼容文华麦语言的大部分语法、指令和函数。My语言鼓励积木式编程，将复杂算法拆解为函数模块。通过简洁的语法、专用数据结构和强大的金融函数库，支持复杂金融逻辑的实现。以模块化方式构建应用，有效提升开发效率和代码可维护性。

My语言策略示例：基于平移布林通道的交易系统

```My
M := 12;        // 参数范围 1, 20
N := 3;         // 参数范围 1, 10
SDEV := 2;      // 参数范围 1, 10
P := 16;        // 参数范围 1, 20

// 该策略为趋势跟踪交易策略，适用较大周期，如日线。
// 该模型仅用作模型开发案例，依此入市，风险自负。

////////////////////////////////////////////////////////

// 平移BOLL通道计算
MID:=MA(C,N);               // 计算中轨
TMP:=STD(C,M)*SDEV;         // 计算标准差
DISPTOP:=REF(MID,P)+TMP;    // 平移BOLL通道上轨
DISPBOTTOM:=REF(MID,P)-TMP; // 平移BOLL通道下轨

// 系统入场
H>=DISPTOP,BPK;
L<=DISPBOTTOM,SPK;
AUTOFILTER;
```

#### 支持范围

- 编辑时会检查语法，没有定义的名字和写错的语句直接标出来，一次列出全部错误和所在的行。
- 画线、填充、柱线、文字和图标（例如```DRAWLINE```、```FILLRGN```、```STICKLINE```、```DRAWTEXT```、```DRAWICON```）会画在回测和实盘的K线图上。
- 需要用到以后的K线的函数（例如```REFX```、```BACKSET```、```ZIGZAG```）不支持，因为交易时还没有这些数据；使用时会报错并说明原因。

- [优宽量化My语言文档](https://www.youquant.com/bbs-topic/8232)
- [优宽量化My语言--My语言交易类库参数](https://www.youquant.com/digest-topic/8529)

### PINE语言

平台支持并兼容```Trading View```的PINE语言脚本。PINE语言是一种轻量级但功能强大的策略编程语言，用于创建可进行回测和实盘交易的技术指标与策略。活跃的社区已创作了超过10万个PINE脚本。
用户可以轻松获取并应用各种技术分析工具和交易策略；能够借助社区脚本快速实现交易想法，无需从零开始编写代码，从而大幅缩短开发周期；帮助新手和资深交易员学习并理解不同的技术指标、策略和编程概念。

PINE语言策略示例：超级趋势策略
```pine
strategy("supertrend", overlay=true)

[supertrend, direction] = ta.supertrend(input(5, "factor"), input.int(10, "atrPeriod"))
plot(direction < 0 ? supertrend : na, "Up direction", color = color.green, style=plot.style_linebr)
plot(direction > 0 ? supertrend : na, "Down direction", color = color.red, style=plot.style_linebr)

if direction < 0
    if supertrend > supertrend[2]
        strategy.entry("entry long", strategy.long)
    else if strategy.position_size < 0
        strategy.close_all()
else if direction > 0
    if supertrend < supertrend[3]
        strategy.entry("entry short", strategy.short)
    else if strategy.position_size > 0
        strategy.close_all()
```

#### 支持范围

- 按第5版语法运行，也可以写```//@version=6```按第6版的规则运行。
- 支持自定义类型（type）、枚举（enum）、方法（method）、map、matrix，以及```request.security```、```request.security_lower_tf```。
- ```line```、```label```、```box```、```linefill```、```polyline```、```table```会画在回测和实盘的K线图上。
- 不支持```import```库，需要把用到的函数复制到脚本里。
- 编辑时会检查语法，没有定义的名字和写错的语句直接标出来。

- [PINE Script 文档](https://www.youquant.com/bbs-topic/9326)

### Workflow工作流

平台支持以 Workflow 工作流方式编写策略。工作流是一种可视化的策略设计方式，通过节点连接和配置来构建交易逻辑，无需编写代码即可实现策略。

#### 工作流特点
- 可视化拖拽设计，所见即所得
- 预置丰富的功能节点（数据获取、指标计算、条件判断、交易执行等）
- 降低编程门槛，适合快速搭建和验证策略
- 支持回测功能，可视化查看节点执行状态

## 支持的协议

- 商品期货：支持CTP协议、易盛协议，支持穿透式监管。
- 股票证券：支持[富途证券](https://www.youquant.com/bbs-topic/6270)、[中泰证券(XTP)](https://xtp.zts.com.cn/)。

## 密钥安全性

在优宽量化交易平台上配置的账户信息、策略参数中的加密字符串等敏感数据均在浏览器端进行加密处理。平台存储的所有信息均为加密数据（非明文形式），仅用户的私有设备能够解密使用，从而极大地提升了敏感数据的安全性。如果策略代码、参数设置、策略描述等信息中包含其他敏感信息，请勿公开或出售该策略。

- 修改优宽量化交易平台账号密码后，所有交易所配置将失效，需按以下步骤处理：
  1、重新在[「交易所」管理页面](https://www.youquant.com/m/platforms)配置交易所账户的相关密钥、密码等信息。
  2、停止所有托管者，使用修改后的优宽量化交易平台账户密码重新部署并运行托管者。

## 实盘

优宽量化交易平台所称的「实盘」有别于「回测」，指与交易所交互（获取行情，查询持仓，下单撤单等）的策略程序实例。与交易所生产环境交互的策略程序实例属于实盘，与交易所模拟环境（许多交易所提供的测试环境）交互的策略程序实例也属于实盘。将交易所账户的交易模式设为「模拟交易」后，实盘使用柜台提供的真实行情、在托管者本地模拟成交，不动用账户资金，详见`模拟交易`。
在优宽量化交易平台上[创建一个实盘](https://www.youquant.com/m/add-robot)需满足以下三个条件：

### 创建实盘的条件
- 一个可用的策略
  在平台的[策略库页面](https://www.youquant.com/m/strategies)中，点击「新建策略」按钮，创建策略。编写并保存策略后，即可在策略库中查看该策略。创建实盘时可在[实盘创建页面](https://www.youquant.com/m/add-robot)的「实盘配置」栏目中通过「运行策略」下拉框选择策略库中的策略。
- 至少部署一个可用的托管者
  在平台的[托管者页面](https://www.youquant.com/m/nodes)中，点击「部署托管者」按钮，按提示完成部署。托管者部署成功后，可在[实盘创建页面](https://www.youquant.com/m/add-robot)的「实盘配置」栏目中通过「托管主机」下拉框选择已部署的托管者。
- 至少配置一个可用的交易所
  在平台的[交易所页面](https://www.youquant.com/m/platforms)中，点击「添加交易所」按钮，添加交易所，配置该交易所的账户信息。配置完成后，可在[实盘创建页面](https://www.youquant.com/m/add-robot)的「交易配置」栏目中通过「交易平台」下拉框选择已配置的交易所。

完成上述配置后在实盘创建页面点击「创建实盘」按钮即可创建、启动一个量化交易策略程序实例（即优宽量化交易平台的实盘）。

### 实盘分组
可对已创建的实盘进行分组管理，并自定义分组名称。

### 实盘围观
可公开展示实盘，也可创建私有围观链接并发送给指定人员查看。

### 实盘计费
实盘按小时计费，费用按实盘分别计算，费率为每小时 0.125 CNY, 不足一小时按一小时计费。创建新实盘后立即开始计费，对实盘执行「停止」/「重启」操作不会重复计费。
可在[充值页面](https://www.youquant.com/m/billing)的「账单明细」中查询所有计费记录。

### 实盘监控
在[实盘管理页面](https://www.youquant.com/m/robots)的实盘列表中，点击运行中实盘右侧**操作栏**里的「监控」按钮即可启用监控。启用监控后，如果实盘在未经手动停止的情况下退出，
平台将向当前绑定的邮箱发送通知。

### 实盘数据库
以实盘Id```123456```为例，该实盘的数据库文件在所属托管者目录下的路径为：```/logs/storage/123456/123456.db3```，文件名为```123456.db3```。
数据库包含以下表：
- chart : 记录图表数据。
- kvdb : 存储```_G()```函数写入的持久化数据。
- log : 记录实盘日志。
- profit : 记录实盘收益数据。

## 策略库

[策略库](https://www.youquant.com/m/strategies)页面保存当前账号下的所有策略，策略可以使用多种编程语言和方式进行设计。

### 策略分组
策略支持分组管理功能，可以自定义分组名称。

### 策略公开、出租
可以生成策略的「复制码」，用于公开分享策略。
可以生成策略的「注册码」，用于策略出租服务。

### 策略导出、导入
在策略库页面中，点击策略名称即可跳转至该策略的编辑页面，编辑页面提供「导入」、「导出」功能。

一个完整的策略包含：
- 策略源码
- 策略描述
- 策略笔记
- 策略说明书
- 策略参数配置
- 策略交互配置

因此，导出策略时会生成一个包含上述所有信息的XML文件。新建空白策略后，导入该XML文件即可完整还原策略。策略迁移不能仅复制源码，必须导入完整的策略文件（或手动配置策略参数和交互设计）。

## 托管者

优宽量化交易平台的托管者软件是整个量化交易系统的核心组件。[托管者](https://www.youquant.com/m/add-node)可以理解为您交易策略的执行引擎，负责处理复杂的数据请求、数据接收、网络连接、日志回传等任务。实盘策略程序运行在托管者软件上，而非运行在优宽量化交易平台网站上。

托管者运行在您的服务器上，即使**优宽量化交易平台**网站出现网络故障也不会影响托管者的正常运行。托管者支持在```Linux```、```Windows```、```Mac OS```、```android```、```树莓派 ARM Linux```等系统上运行。托管者管理的实盘日志均保存在托管者程序所在目录的```./logs/storage```路径下，以```db3```格式的```Sqlite```数据库文件存储。您可以使用```Sqlite```管理软件直接编辑这些文件。对于这些扩展名为```db3```的实盘数据库文件，文件名即为实盘的```Id```。

### 部署托管者

在[托管者管理页面](https://www.youquant.com/m/nodes)可以查看当前优宽量化交易平台账号部署关联的托管者，支持列表展示或详细信息展示两种模式。在此页面可以查询托管者的IP地址、版本、编译发布时间等相关信息。点击**部署托管者**按钮可跳转至[托管者部署页面](https://www.youquant.com/m/add-node)。托管者部署分为两种模式：1、一键租用托管者；2、手动部署托管者。

![托管者部署页面](https://www.youquant.com/upload/asset/17807fc8f0ecd4a2ea65f.png)

#### 一键租用托管者

在[托管者部署页面](https://www.youquant.com/m/add-node)点击**一键租用托管者**标签，根据配置、服务器机房地区等需求选择需要部署的服务器。

点击「立即购买」并输入当前优宽量化交易平台的账号密码进行验证，验证通过后将自动进行托管者程序部署。整个部署过程需要几分钟时间，系统会自动安装常用的Python库。

点击「立即购买」后租用的服务器由于是通过平台代为租用，仅具有有限的系统权限，不支持远程登录。如需使用未预装的第三方Python库，建议使用私有服务器进行手动部署。

通过**一键租用托管者**功能租用的服务器采用独立计费方式，与实盘计费相互独立。

「重新部署」同样需要验证账号密码，并会停止该服务器上正在运行的实盘；它不会删除托管者目录下logs目录中的实盘日志和数据文件。

#### 手动部署托管者

您可以将托管者部署到各种设备上，例如：个人电脑、服务器、树莓派等，支持多种主流操作系统。
- Linux 命令行版本：Linux AMD64 / Linux 386 / Linux ARM64 / Linux ARMv7
- Mac 命令行版本：Mac Intel64 / Apple Silicon
- Windows 命令行版本、界面版本：64位 / 32位
- Docker 镜像

登录需要部署托管者程序的设备后，根据设备的操作系统下载对应的托管者程序。下载链接可以在[托管者部署页面](https://www.youquant.com/m/add-node)点击**手动部署托管者**标签后显示的内容中找到。
部署托管者程序需要设置2个参数：

![手动部署托管者页面](https://www.youquant.com/upload/asset/17802f8375b2994284b5e.png)

1、包含优宽量化交易平台UID的通信地址。
2、UID对应的优宽量化交易平台账号的密码。

##### 部署托管者时配置「通信地址」和「优宽量化交易平台账号密码」
- Windows界面版托管者
  Windows界面版托管者可以直接将这两个参数填写到托管者界面上对应的输入框控件中。

- 命令行版托管者
  对于其他命令行版托管者程序，不同的操作系统有不同的指令。以Linux & Mac为例，使用命令：```./robot -s node.youquant.com/123456 -p 654321```，以下说明命令中的各个部分：

  ```./robot```表示运行robot这个可执行程序（即托管者程序），其中```123456```为UID，```654321```为UID对应的优宽量化交易平台账户的密码。
  ```-s```参数表示「优宽量化交易平台UID的通信地址」，参数值可以填写例如：```node.youquant.com/123456```。
  ```-p```参数表示「UID对应的优宽量化交易平台账号的密码」，参数值可以填写例如：```654321```。

  请注意这里的参数仅为示例，实际参数可以登录```https://www.youquant.com```后，在[托管者部署页面](https://www.youquant.com/m/add-node)点击**手动部署托管者**标签后查看。
  ```-p```参数并非必须明文写在部署托管者的命令中，可以使用```./robot -s node.youquant.com/123456```命令运行，然后会提示输入密码，再手动输入密码即可。
  另外请注意执行程序的权限等问题，需要给予托管者程序足够的权限，解除运行限制。

#### 托管者操作注意事项

重要操作提示
- 错误操作：
  请勿直接在服务器等设备上强制停止托管者进程（如直接终止进程或重启服务器）。此类操作可能导致托管者与优宽平台失联，引发以下问题：
  - 实盘无法正常停止
  - 实盘持续运行并计费
  出现此类情况，需要先删除已离线的托管者，才能停止实盘。

- 正确操作流程：
  - 确认托管者上没有任何运行中的实盘
  - 再执行删除托管者或停止托管者进程的操作
  操作原则：先停实盘，再停托管者。

### 全局指定IP地址

- ```Windows```系统的界面版托管者可以直接在托管者软件界面上设置IP地址，托管者软件默认为自动设置IP。
- 命令行环境下运行的托管者使用```-I```参数指定IP地址。
  ```text
  -I string
      custom local ip address
  -c string
      config file
  -d string
      custom dns resolve server
  -e string
      docker node executable path
  -f string
      docker settings json
  -i string
      docker image name
  -n string
      node name
  -p string
      password
  -s string
      server address
  -u string
      run as system user
  -v  version info
  -vv
      show verbose log
  -w string
      working directory
  ```

### 命令行版本托管者程序的参数

下载托管者软件后，解压缩得到的可执行文件```robot```即为托管者程序，在部署托管者时可以为托管者程序指定参数。
- ```-v```：
  查看当前托管者程序的版本、编译时间等信息。完整的执行命令以```苹果电脑Mac系统```为例：```./robot -v```。
- ```-vv```：
  托管者程序的运行详细日志和交互消息，默认不显示且不写入托管者日志文件。这样可以防止频繁的交互指令导致日志记录膨胀并占用硬盘空间。如果您需要记录托管者的详细日志并在托管者运行时显示出来，可以通过使用```-vv```参数来设置详细日志和交互消息写入托管者日志文件。
- ```-s```：
  运行托管者程序时指定与优宽量化交易平台通信的地址。完整的执行命令以```苹果电脑Mac系统```为例：```./robot -s node.youquant.com/xxxxxxx```，```xxxxxxx```部分为每个优宽量化交易平台账号的唯一识别ID，命令执行后会提示要求输入对应的优宽量化交易平台账号密码。
- ```-p```：
  可以直接在运行命令中通过参数指定密码，不建议这样做，因为会在当前系统记录中留下密码参数。假设地址```node.youquant.com/xxxxxxx```对应的账号密码为：```abc123456```。完整的执行命令以```苹果电脑Mac系统```为例：```./robot -s node.youquant.com/xxxxxxx -p abc123456```。
- ```-n```：
  为运行的托管者程序添加标签信息。完整的执行命令以```苹果电脑Mac系统```为例：```./robot -n macTest -s node.youquant.com/xxxxxxx```。在平台托管者管理页面的托管者信息中会显示```macTest```文本标记。
- ```-l```：
  打印当前托管者支持的交易所列表。完整的执行命令以```苹果电脑Mac系统```为例：```./robot -l```。即可输出所支持的交易所名称。

### 实盘数据迁移

当需要将实盘数据迁移到其他设备（服务器）上的托管者时，可以将实盘的数据库文件（扩展名为db3的数据库文件）移动到目标设备（服务器）上托管者目录中的对应路径位置。将文件名设置为平台上对应的实盘ID，这样之前实盘的所有日志信息就不会因为迁移到新设备而丢失。

### 托管者监控

[托管者管理页面](https://www.youquant.com/m/nodes)，在**托管者列表操作项**或**托管者详情操作项**中可以开启**托管者监控**功能。开启监控后，如果托管者异常离线，绑定的邮箱将收到告警通知。

## 交易所

[交易所](https://www.youquant.com/m/platforms)页面用于管理和查看已配置的交易所。在优宽量化交易平台中，「交易所」是策略程序访问资金账户的对象，封装了账户密钥配置、通信协议和操作接口。
在交易所管理页面，点击「添加交易所」按钮进入[添加交易所页面](https://www.youquant.com/m/add-platform)，按需选择配置项并填写相关信息。所有配置信息均在本地加密后保存至优宽量化交易平台，所以平台不会保存明文数据。

### 交易模式
商品期货CTP交易所的配置提供两种「交易模式」：「实盘交易」将订单提交至期货公司柜台；「模拟交易」使用柜台提供的实时行情在托管者本地模拟成交，不动用账户资金，但仍需填写有效的前置机配置并成功登录。参见`模拟交易`。

### 风控设置
可在添加交易所页面开启「风控设置」，为每日下单和撤单次数设定上限：
- 「每天最大下单次数」：默认为500次
- 「每天最大撤单次数」：默认为500次
- 超过任一上限后将禁止报单

### 交易所对象
对于已配置的交易所，策略代码通过```exchange```对象（交易所对象）访问。参见「语法手册」中的`exchange`。
配置回测/实盘任务时，可以添加多个交易所。策略代码通过```exchanges```对象数组（交易所对象数组）访问这些交易所。参见「语法手册」中的`exchanges`。

### 使用交易所对象
策略代码可通过交易所对象查询账户信息、获取行情、下单、撤单等，以下以```JavaScript```为例：

```javascript
function main(){
    while(true){
        // 需要在判断exchange.IO("status")函数返回1（真值）时才可调用行情、交易等函数
        if(exchange.IO("status")){
            exchange.SetContractType("rb888")       // 设置当前操作合约为rb主力连续合约，即螺纹钢主力连续合约
            var account = exchange.GetAccount()     // 获取账户信息
            var ticker = exchange.GetTicker()       // 获取ticker行情
            exchange.SetDirection("buy")            // 设置交易方向为开多仓
            var id = exchange.Buy(ticker.Last, 1)   // 下单
            exchange.CancelOrder(id)                // 撤单
            LogStatus(_D(), "已经连接CTP ！")
        } else {
            LogStatus(_D(), "未连接CTP ！")
        }
        Sleep(1000)
    }
}
```

### 模拟交易

添加商品期货CTP交易所时，可将「交易模式」设为「实盘交易」或「模拟交易」。模拟交易账户使用期货公司柜台的真实行情，下单、撤单、订单查询、资金查询和持仓查询均由托管者在本地模拟，订单不会报送至柜台，也不会动用真实账户资金。可在投入资金前使用真实行情验证策略的下单逻辑和资金管理逻辑。

模拟交易账户仅支持在新版托管者上运行，使用旧版托管者启动实盘会报错。

#### 需要真实的前置机配置
模拟交易仍需登录期货公司柜台：行情、合约信息、保证金率和手续费率均在登录后向柜台查询。因此须按实盘交易的要求填写前置机地址、期货公司代码、账号、密码等配置项，并确保可以正常登录；订单仅在本地处理。策略须等到```exchange.IO("status")```返回真值后，再调用行情、交易函数，详见`商品期货`。

模拟交易与期货公司提供的仿真账户（如SimNow）有所不同：仿真账户连接仿真柜台，订单由仿真柜台撮合，```IsVirtual()```返回假值；模拟交易使用真实行情，订单由托管者在本地撮合，实盘中的所有交易所账户均采用模拟交易时```IsVirtual()```返回真值。

#### 初始资金
「初始资金」是模拟账户启用时的资金余额，币种仅支持人民币（CNY）。手续费按从柜台查询的费率计算，无需配置手续费。

#### 模拟账户
- 每个实盘均有独立的模拟账户。即使多个实盘使用同一交易所配置，各自的模拟账户也相互独立。
- 实盘重启后仍保留资金余额、持仓和挂单。
- 修改初始资金不会影响已运行过的实盘。如需使用新的初始资金重置账户，请在策略中调用```exchange.IO("paper.reset")```：撤销所有挂单、清空持仓，并将资金余额重置为初始值。
- 实盘停止期间暂停撮合，恢复运行后也不会根据停机期间的行情补做撮合。
- 订单回报、成交回报、资金和持仓的推送与实盘格式相同，内容由模拟账户产生：订阅后先推送资金和持仓快照，再报告就绪；每一笔成交先推送成交回报、再推送反映它的订单回报。
- 模拟交易账户可以用```ctx.submit```异步下单、撤单（支持批量）：和实盘一样请求号立即返回，不等撮合；请求随后在模拟账户中按发出顺序撮合，规则与普通下单相同；每一笔都有应答事件，结果只有成功或失败；订单回报、成交回报的```clientId```就是请求号。```exchange.IO("wsTrade", "connect")```、```exchange.IO("wsTrade", "status")```始终返回就绪状态。实盘交易账户不支持```ctx.submit```，调用时返回错误。

#### 撮合规则
- 盘口以柜台推送的最新一条行情为准。尚未订阅合约行情时，模拟账户会自动订阅该合约。
- **吃单**：市价单和价格越过对手价的限价单，在下单时按当时的盘口逐档撮合，每档按该档价格成交，允许部分成交，各档成交量以该档挂单量为限。
- **挂单**：对手价达到挂单价格时按挂单价格成交，可成交量以盘口中价格等于或优于该挂单价格的对手方挂单量为限。不模拟排队：对手价一到达挂单价格就按上述数量成交，不用等同价位上排在前面的其他挂单先成交。
- 非交易时段（```exchange.IO("isMarketOpen", ...)```返回假值）不撮合成交，持仓按最新价估值。
- 委托价格须符合合约的最小变动价位要求且委托数量须符合下单手数规则，资金不足时下单失败。

#### 持仓与开平仓
- 支持双向持仓，多头和空头持仓分别计算。开平仓方向由```exchange.SetDirection()```设置。
- 持仓分为今仓和昨仓（交易日以行情为准）。上期所、上海国际能源交易中心的合约平仓时须指定平今或平昨：```closebuy_today```、```closesell_today```用于平今，```closebuy```、```closesell```用于平昨。其他交易所的合约平仓时先平昨仓再平今仓。
- 保证金按从柜台查询的保证金率计算。
- 手续费按从柜台查询的费率分别计算开仓、平昨和平今的费用；无法查到费率时按默认比例计算。
- 逐日盯市：各合约进入新交易日时，按行情中的上一交易日结算价结算一次，将盈亏计入资金余额，将持仓价更新为该结算价，并将今仓转为昨仓。

#### 期权
- 买方须全额支付权利金。
- 卖方每手保证金取「标的保证金 − 虚值额的一半」与「标的保证金的一半」中的较大值，计算以标的上一交易日结算价为基础。
- 与期货相同，期权权利金的变动计入浮动盈亏并逐日结算，因此模拟账户权益相当于按市价平掉全部期权持仓后的资金余额；真实柜台的账户权益不计入期权市值，两者的计算口径不同。
- 期权到期后按内在价值进行现金结算，不转换为期货持仓。

#### 可用与不可用的指令
- 柜台的只读查询指令仍可使用：```exchange.IO("status")```、```instruments```、```snapshot```、```isMarketOpen```、```margin```、```commission```等。
- 涉及真实交易账户的指令均会被拒绝，例如直接发送CTP请求的```exchange.IO("api", ...)```、查询结算单的```settlement```、查询最大可下单量的```maxOrderVolume```。

## 策略编辑器

在[新建策略页面](https://www.youquant.com/m/add-strategy)或者在[策略库](https://www.youquant.com/m/strategies)中打开一个现有策略进入**编辑页面**（例如策略Id为123456的地址为：```https://www.youquant.com/m/edit-strategy/123456```）即可编写、设计策略。

优宽量化交易平台的在线策略编辑器提供了强大的策略编辑辅助功能。

![线上策略编辑器界面](https://www.youquant.com/upload/asset/177a14afb58f40f5c4aab.png)

### AI助手

策略编辑器内置AI助手，可以根据描述生成策略代码，解释、修改选中的代码，调整策略参数和交互控件，并自动回测、分析回测结果。

- AI助手面板
  代码编辑区右侧是AI助手面板，可以收起和展开。在输入框中描述需求即可对话；先在编辑器中选中代码，选中的代码会作为对话的上下文。
  AI给出的代码、参数和交互控件修改以差异形式显示，可以逐处「接受」或「拒绝」，也可以全部接受；修改策略或自动回测前会先询问是否允许。
- 选中代码的快捷操作
  选中代码后点击鼠标右键，菜单中有AI操作（例如解释这段代码、优化代码），也可以用```⌘1```、```⌘2```……（Windows为```Ctrl+1```、```Ctrl+2```……）触发。

  ![策略编辑器中的AI助手解释代码](https://www.youquant.com/upload/asset/177b46daa80540718669b.png)
- 智能补全
  在右键菜单中选择开启或关闭智能补全，快捷键为```⌘J```（Windows为```Ctrl+J```）。

AI助手按使用量从账户余额扣费，对话中会显示本次费用。

除了编辑器内的AI助手，也可以把自己使用的外部AI助手接入平台，通过对话管理策略、回测和实盘，见`MCP服务`。

### 命令面板

在策略代码编辑区域点击鼠标右键，选择弹出菜单中的「命令面板」选项，可查看各种功能的快捷键组合和编辑器命令。

![策略编辑器中菜单的命令面板显示](https://www.youquant.com/upload/asset/176d81c8d3f43ba3d9510.png)

### 语法手册速查

在**策略编辑页面**的「代码」编辑区内，可以快速查询「语法手册」。根据操作系统不同，使用不同的快捷键：

![策略编辑器中语法手册速查](https://www.youquant.com/upload/asset/177ef4e13792f0f0ecdf5.png)

- Mac系统（苹果电脑）的浏览器中：按住```⌘```键不放。
- Windows系统的浏览器中：按住```Ctrl```键不放。

然后将鼠标移动到需要查询的**变量名**或**函数名**上时，会出现跳转链接。点击该链接即可弹出「语法手册」，并自动定位到查询的内容。

### 定义与引用跳转

选中需要查询的内容，点击鼠标右键弹出菜单。
- 转到定义：跳转至所查询内容的定义位置。
- 转到引用：跳转至所查询内容的引用位置。
- 快速查看-速览定义：在不离开当前代码行的情况下查看所选代码的定义。
- 快速查看-查看引用：在不离开当前代码行的情况下查看其他代码行中对当前代码的引用情况，支持快速跳转，便于更好地理解代码逻辑和结构。

### 策略文档

线上策略编辑页面提供了完善的文档记录功能，可将策略代码、策略描述、使用说明、开发日志等信息分类记录。

![策略文档选项说明](https://www.youquant.com/upload/asset/176da0c4d57962ab4b622.png)

- 代码：策略程序的源代码。优宽量化交易平台上的完整策略包含：策略源码、`策略参数设计`、`策略交互设计`、`策略模板引用`。
- 笔记：用于记录策略开发过程中的相关内容。
- 描述：用于记录策略公开展示时的描述信息。
- 手册：用于记录仅在策略租用后才可查看的详细信息。

### 历史版本管理

平台支持策略开发过程中的版本迭代功能，在**策略编辑页面**「代码」编辑区内，点击「历史版本」按钮可以打开策略历史版本管理页面。

- 当前策略没有任何历史版本快照时，点击「立即创建」按钮创建当前策略的快照。快照内容包括：策略代码、笔记、描述、手册、参数设计、交互设计等。

- 创建历史快照后，历史版本管理页面右侧会显示已保存的历史快照列表。点击该列表上方的「创建历史版本」按钮可以继续保存新的历史快照。

- 编辑、使用历史快照：可以对已记录的策略历史快照进行**修改历史快照名称**、**删除历史快照**、**恢复到历史快照的策略版本**等操作。

- 预览当前选定的历史快照：点击历史版本管理页面左下角的「预览」按钮，可以预览当前历史快照中的策略代码、笔记、描述、手册、参数设计、交互设计等内容。

- 对比当前选定的历史快照与当前策略的差异：点击历史版本管理页面左下角的「对比」按钮，可以对比当前历史快照与当前策略之间的差异。

#### 实盘运行历史版本

策略的历史版本不仅可以用于代码管理和版本回滚，还可以直接在实盘中运行：

- **设置默认运行版本**：在策略编辑器页面点击「历史版本」按钮，选中某个历史版本后，点击菜单中的「修改」按钮，在弹框中可以勾选「设置为默认版本」选项。如果不设置，默认运行最新版本。

- **在实盘中使用历史版本**：创建实盘或修改实盘参数时，策略所有者可以选择策略的某个历史版本来运行。此功能仅对策略所有者有效。

- **出租策略的版本控制**：当策略出租给其他用户时，租用方只能运行策略所有者设置的「默认运行版本」，无法选择其他历史版本。策略所有者可以通过设置默认运行版本来控制出租策略使用的版本。

### 其它功能

- `远程编辑`
  ![远程编辑截图](https://www.youquant.com/upload/asset/177e04005e5a0eb1cfdf4.png)
- `保存回测设置`
  ![保存回测设置截图](https://www.youquant.com/upload/asset/177cfe6b5abe80311a33d.png)
- `策略导入、导出`
  ![策略导入导出截图](https://www.youquant.com/upload/asset/177bdc0aee73d5ef7e351.png)

## 回测系统

当您完成量化交易策略的设计后，如何验证策略的逻辑正确性、收益预期等关键指标？显然不能直接使用真实资金在市场中测试。正确的做法是使用历史数据对策略进行回测，通过分析策略在历史行情中的表现来评估其盈利能力和风险特征。

### 回测系统模式

优宽量化交易平台将回测模式分为**实盘级 Tick**回测和**模拟级 Tick**回测。**实盘级 Tick**回测完全基于完整的历史数据进行回测；**模拟级 Tick**回测则根据真实K线数据生成**tick数据**来进行回测。两者都是基于真实历史数据进行回测的，但**实盘级 Tick**回测的数据更精准，结果更加可信。[优宽量化回测机制说明](https://www.youquant.com/bbs-topic/8291)。需要注意的是，回测仅反映策略在历史数据下的表现，历史数据并不能完全代表未来的行情，因此对待回测结果应保持理性、客观的态度。

**模拟级 Tick**回测根据底层K线周期生成模拟的**tick数据**，每个底层K线周期上最多生成12个回测时间点。而**实盘级 Tick**回测使用的是真实收集的逐秒tick数据，数据量大，回测速度较慢，因此不适合回测特别长的时间范围。优宽量化的回测机制允许策略在一根K线上进行多次交易，避免了仅能在收盘价成交的局限性，在保证精准度的同时兼顾了回测速度。

- 模拟级 Tick
  **模拟级 Tick**回测是根据回测系统的底层K线数据，按照特定算法在给定的底层K线Bar的最高价、最低价、开盘价、收盘价构成的价格框架内模拟出tick数据进行回测，作为回测时间序列上的实时tick数据，在策略程序调用接口时返回。具体可参考：[优宽量化模拟级别回测机制说明](https://www.youquant.com/bbs-topic/8292)。

- 实盘级 Tick
  实盘级别回测使用真实的tick级别数据在Bar的时间序列中进行。对于基于tick级别数据的策略而言，使用实盘级别回测更贴近真实交易环境。实盘级别回测的tick是真实记录的数据，并非模拟生成。支持深度数据、市场成交记录数据回放，支持自定义深度，支持分笔数据。实盘级别回测数据最大支持50MB，在数据上限内不限制回测时间范围。如需尽可能增大回测时间范围，可以降低深度档位数值设置，不使用分笔数据以扩展回测时间范围。调用```GetDepth```、```GetTrades```函数获取回放行情数据。在时间轴上某个行情数据时刻，调用```GetTicker```、```GetTrades```、```GetDepth```、```GetRecords```，不会多次推动时间在回测时间轴上移动（不会触发跳转到下一个行情数据时刻）。对于以上某个函数的重复调用，将推动回测时间在回测时间轴上移动（跳转到下一个行情数据时刻）。回测时使用实盘级别回测不宜选择过早的时间段，因为过早的时间段可能没有实盘级别数据。

**实盘级Tick**和**模拟级Tick**模式的回测系统成交撮合机制：订单成交撮合按照见价成交、全量成交的原则进行。因此回测系统中无法测试部分成交的场景。

### 回测系统支持多种编程语言

回测系统支持对以下语言编写的策略进行回测：```JavaScript```、```Python```、```Rust```、[```PINE```](https://www.youquant.com/bbs-topic/9326)、[```My语言```](https://www.youquant.com/bbs-topic/8232)，以及```Workflow```工作流。

  **JavaScript**策略的回测在浏览器端进行，其策略在实盘和回测运行时无需安装任何额外的软件、库或模块。

  **Python**语言的策略回测在托管者上进行，既可以在优宽量化的公共服务器上回测，也可以在用户自己的托管者上回测。实盘和回测均依赖托管者所在系统上安装的Python环境，如需使用第三方库，请自行安装；优宽量化的公共服务器仅支持常用的**Python**库。

  **Rust**语言的策略在回测时由平台服务器编译，编译后的模块在浏览器端的回测系统中运行；策略中通过frontmatter声明的第三方crate依赖会在编译时自动获取，无需在本地安装任何工具链。

  **Workflow**工作流策略支持回测，可视化查看节点执行状态与数据流转。

### 回测系统支持的交易所

- 商品期货：支持大连商品交易所、郑州商品交易所、上海期货交易所、中国金融期货交易所等国内主要期货交易所的全品种期货数据，暂不支持商品期权数据。
- 股票证券：目前仅支持有限的数据，股票数据仅限于日线级别的K线回测数据。

### 回测系统参数调优

让回测系统替你试多组参数，找出一组稳定的，并检查它是不是碰巧。

#### 步骤

1. 在「模拟回测」分页设置回测时间、交易对等，先正常回测一次，确认策略能跑、有成交。
2. 在策略参数部分，点击参数左边的图标选中要调优的参数，参数下方会出现范围设置。可以调优数字、布尔和下拉框类型的参数，引用的模板的参数也可以。
   - 数字：填最小值、最大值和步长。步长可以是小数；自动模式下可以不填。
   - 布尔：是和否都试。
   - 下拉框：至少选两个选项。
3. 选择模式（自动或参数遍历），点击「开始调优」。

建议一次只调少数几个参数。超过5个时很容易凑出只在这段历史上好看的结果，页面会提醒。

#### 两种模式

| | 自动 | 参数遍历 |
| - | - | - |
| 怎么试 | 在范围里挑选组合，逐步集中到成绩好的区域 | 每种组合都回测一次 |
| 结果 | 推荐参数、稳定范围和检验结论 | 按所选指标排名，不做检验 |
| 限制 | 回测时间至少30天，建议一年以上 | 最多100000种组合 |

参数遍历的第一名只是在这段历史上成绩最好，不代表以后也好。要判断参数能不能用，请用自动模式。

#### 自动模式的设置

- 看重什么：按什么比较好坏，可选收益稳（夏普）、亏得少（索提诺）、回撤小（卡玛）、收益回撤兼顾。各段历史都不错的参数，排在只有一段特别好的前面。
- 最多试几组：一组参数回测一次。不填时每个参数100组，总数在200到400组之间。试得越多，越容易挑中碰巧的。
- 参数关系：两个数字参数之间的大小关系，例如快线小于慢线，还可以要求至少差多少。不满足的组合会跳过。参数遍历也可以设置。
- 高级：
  - 回撤不超过、至少平仓几次：不满足的参数会淘汰。平仓次数太少时，成绩多半是碰巧。
  - 留多少历史做检验：留出最后一段历史，不参与找参数，只用来检验，默认25%。
  - 更严格的检验：分段重新找参数，再到下一段检验，最接近实盘，但慢几倍。
  - 搜索方法：默认自动，也可以指定均匀取样、贝叶斯或遗传算法。

运行中可以点「跳到检验」，不再试新的参数，直接检验已经跑完的；也可以停止，保留停止前的结果。

#### 看结果

自动模式的结论有三种：

- 检验通过：各项检验都通过了，但不代表实盘一定赚钱。
- 谨慎使用：有几项没有完全通过，建议先用模拟盘观察。
- 不建议使用：有检验没通过，成绩多半不能延续。

结论下面列出各项检验：

| 检验 | 看什么 |
| - | - |
| 赚钱稳定 | 收益和稳健得分是否都大于0。稳健得分综合各段历史的表现，起伏越小越高 |
| 没见过的历史也赚钱 | 在留作检验的那段历史上，成绩还在不在 |
| 往后一段也赚钱 | 用前面的历史选参数，下一段赚不赚钱 |
| 不像是运气 | 有多大把握是真能赚钱，而不是碰巧 |
| 参数稍变也行 | 参数稍微改一点，成绩还在不在 |
| 成本变高也赚钱 | 手续费加倍、滑点加大、成交变慢，还赚不赚钱 |

「仅供参考」的几项（例如PBO、DSR）和历史长度、参数个数的提示用来帮助判断，PBO和DSR不影响结论。

结果里还有推荐参数的稳定范围、累计收益、参数地形图、哪个参数影响最大，以及全部组合的表格（可以下载）。参数地形图上成片的高地比单独的尖峰可靠。

点击「填进策略参数」把推荐参数填回上面的策略参数，点击「用它完整回测」用这组参数正常回测一次，查看完整结果。

#### 在哪里运行

JavaScript、PINE、My语言和Workflow策略在浏览器里运行；Python、Rust策略按「回测节点」的选择，在浏览器（本地）、云端或自己的托管者上运行。源码不可见的策略只能在云端运行。

- 在浏览器里：需要一直开着页面。可以设置同时跑几组，最多到CPU核心数，电脑卡就调小。
- 在云端或托管者上：可以关掉页面，一小时内回来接着看。云端能试的组数有上限，超过时请减少组数，或改在浏览器里跑。

AI助手也可以调优：接入平台后用```tune_parameters```工具发起，见`MCP服务`。

### 保存回测设置

当配置好这些参数后，即可按照设定运行回测策略。那么，如何保存这些配置信息呢？

- 1、可以使用[策略编辑页面](https://www.youquant.com/m/add-strategy)的「保存回测设置」按钮，将所有回测配置信息（包含回测设置、策略参数设置）以代码形式记录在策略源码中。

- 2、在策略编辑页面点击「保存策略」按钮保存策略时，平台会自动记录当前的回测设置、策略参数配置等信息。

回测系统如何载入回测配置呢？

- 1、刷新或重新打开策略编辑页面时，系统会优先自动载入「保存回测设置」按钮所记录的回测配置信息。

- 2、如果当前策略代码中没有以```backtest```注释形式记录的回测配置信息（即未通过「保存回测设置」按钮保存到策略代码中），回测系统会自动将回测设置配置为该策略最后一次点击「保存策略」按钮时的回测配置信息。

- 3、如果在策略编辑页面中修改了策略代码开头以注释形式记录的回测配置信息，需要将更新后的回测配置信息同步到策略回测界面的选项时，可以点击策略编辑区域```backtest```上方的「回测设置」按钮。

点击「保存回测设置」时，```JavaScript```/```Python```/```Rust```/```My语言```/```PINE```语言的策略将回测设置保存到策略代码中，其格式略有差别：

```javascript
/*backtest
start: 2022-09-13 09:00:00
end: 2023-09-19 15:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","depthDeep":20}]
*/
```

```python
'''backtest
start: 2022-09-13 09:00:00
end: 2023-09-19 15:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","depthDeep":20}]
'''
```

```rust
/*backtest
start: 2022-09-13 09:00:00
end: 2023-09-19 15:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","depthDeep":20}]
*/
```

My语言：
```My
(*backtest
start: 2022-09-13 09:00:00
end: 2023-09-19 15:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","depthDeep":20}]
args: [["ContractType","rb888",325065]]
*)
```

PINE语言：
```pine
/*backtest
start: 2022-09-13 09:00:00
end: 2023-09-19 15:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","depthDeep":20}]
args: [["ContractType","rb888",360008]]
*/
```

### 自定义数据源

优宽量化交易平台的回测系统支持自定义数据源。回测系统使用 ```GET``` 方法请求自定义的 URL（可公开访问的网址）来获取外部数据源进行回测，附加的请求参数如下：

| 参数 | 意义 | 说明 |
| ------ | ------ | ------ |
| symbol | 品种名称 | 如：FUTURES_CNY.MA501 |
| eid | 交易所标识 | 如：Futures_CTP |
| round | 数据精度 | 为 true 时，表示由自定义数据源返回的数据中定义具体精度。优宽量化交易平台回测系统向自定义数据源发送的请求固定为：```round=true``` |
| period | K线数据周期（毫秒） | 例如：```60000``` 表示1分钟周期 |
| depth | 深度档位数 | 1-20 |
| trades | 是否需要逐笔成交数据 | 真（1）/假（0） |
| from | 开始时间 | Unix 时间戳 |
| to | 结束时间 | Unix 时间戳 |
| detail | 请求品种详细信息 | 为 true 时，表示需要由自定义数据源提供。优宽量化交易平台回测系统向自定义数据源发送的请求固定为：```detail=true``` |
| custom | -- | 可忽略此参数 |

当交易所对象的数据源设置为自定义数据源（feeder）时，回测系统向自定义数据源服务发送请求的示例：

```url
// 模拟级Tick
http://customserver:9090/data?custom=0&depth=20&detail=true&eid=Futures_CTP&from=1719745260&period=60000&round=true&symbol=FUTURES_CNY.MA501&to=1720281600&trades=0

// 实盘级Tick
http://customserver:9090/data?custom=0&depth=20&detail=true&eid=Futures_CTP&from=1719763200&period=1000&round=true&symbol=FUTURES_CNY.MA501&to=1720281600&trades=0
```

#### 数据格式

返回的格式必须为以下两种格式之一（系统自动识别）：
- 模拟级 Tick，以下是JSON数据示例：
  普通的Bar级别回测，以下是数据示例：
  ```json
  {
      "detail": {
          "alias": "MA501",
          "baseCurrency": "FUTURES",
          "basePrecision": 1,
          "contractType": "MA501",
          "eid": "Futures_CTP",
          "info": {
              "CombinationType": 48,
              "CreateDate": 20240116,
              "DeliveryMonth": 1,
              "DeliveryYear": 1501,
              "EndDelivDate": 20250114,
              "ExchangeID": "CZCE",
              "ExchangeInstID": "MA501",
              "ExpireDate": 20250114,
              "InstLifePhase": 49,
              "InstrumentID": "MA501",
              "InstrumentName": "甲醇1月",
              "IsTrading": 1,
              "LongMarginRatio": 0.08,
              "MaxLimitOrderVolume": 1000,
              "MaxMarginSideAlgorithm": 48,
              "MaxMarketOrderVolume": 200,
              "MinLimitOrderVolume": 1,
              "MinMarketOrderVolume": 1,
              "OpenDate": 20240116,
              "OptionsType": 0,
              "PositionDateType": 50,
              "PositionType": 50,
              "PriceTick": 1,
              "ProductClass": 49,
              "ProductID": "MA",
              "ShortMarginRatio": 0.08,
              "StartDelivDate": 0,
              "StrikePrice": 0,
              "UnderlyingInstrID": "",
              "UnderlyingMultiple": 1,
              "VolumeMultiple": 10
          },
          "marginCurrency": "CNY",
          "marginLevel": 12,
          "maxNotional": 10000000,
          "maxQty": 1000,
          "minNotional": 1,
          "minQty": 1,
          "priceTick": 1,
          "quoteCurrency": "CNY",
          "quotePrecision": 0,
          "symbol": "MA501",
          "volumeTick": 1
      },
      "schema": ["time", "open", "high", "low", "close", "vol", "position"],
      "data": [
          [1719795600000, 2632, 2633, 2621, 2625, 13070, 1720510],   // 2024-07-01 09:00:00
          [1719795660000, 2625, 2625, 2621, 2623, 4280, 1720940],    // 2024-07-01 09:01:00
          [1719795720000, 2623, 2626, 2622, 2622, 5320, 1722310],    // 2024-07-01 09:02:00
          [1719795780000, 2622, 2625, 2620, 2625, 3480, 1722160],
          [1719795840000, 2624, 2624, 2622, 2623, 2220, 1723150],
          [1719795900000, 2623, 2624, 2620, 2620, 3080, 1722840],
          [1719795960000, 2621, 2622, 2620, 2620, 3090, 1723850]
      ]
  }
  ```

- 实盘级 Tick，以下是JSON数据示例：
  Tick级回测的数据（包含盘口深度信息，深度格式为```[价格, 量]```的数组。可有多级深度，```asks```为价格升序，```bids```为价格降序）。

  ```json
  // 不含分笔数据
  {
      "detail": {
          "alias": "MA501",
          "baseCurrency": "FUTURES",
          "basePrecision": 1,
          "contractType": "MA501",
          "eid": "Futures_CTP",
          "info": {
              "CombinationType": 48,
              "CreateDate": 20240116,
              "DeliveryMonth": 1,
              "DeliveryYear": 1501,
              "EndDelivDate": 20250114,
              "ExchangeID": "CZCE",
              "ExchangeInstID": "MA501",
              "ExpireDate": 20250114,
              "InstLifePhase": 49,
              "InstrumentID": "MA501",
              "InstrumentName": "甲醇1月",
              "IsTrading": 1,
              "LongMarginRatio": 0.08,
              "MaxLimitOrderVolume": 1000,
              "MaxMarginSideAlgorithm": 48,
              "MaxMarketOrderVolume": 200,
              "MinLimitOrderVolume": 1,
              "MinMarketOrderVolume": 1,
              "OpenDate": 20240116,
              "OptionsType": 0,
              "PositionDateType": 50,
              "PositionType": 50,
              "PriceTick": 1,
              "ProductClass": 49,
              "ProductID": "MA",
              "ShortMarginRatio": 0.08,
              "StartDelivDate": 0,
              "StrikePrice": 0,
              "UnderlyingInstrID": "",
              "UnderlyingMultiple": 1,
              "VolumeMultiple": 10
          },
          "marginCurrency": "CNY",
          "marginLevel": 12,
          "maxNotional": 10000000,
          "maxQty": 1000,
          "minNotional": 1,
          "minQty": 1,
          "priceTick": 1,
          "quoteCurrency": "CNY",
          "quotePrecision": 0,
          "symbol": "MA501",
          "volumeTick": 1
      },
      "schema": ["time", "asks", "bids", "close", "vol", "position"],
      "data": [
          [1719795601778, [[2633, 50]],  [[2631, 50]],  2632, 110410, 1718490],
          [1719795602192, [[2632, 120]], [[2631, 50]],  2632, 110410, 1718490],
          [1719795603873, [[2631, 20]],  [[2630, 600]], 2631, 110780, 1718790],
          [1719795604769, [[2633, 120]], [[2630, 490]], 2631, 111300, 1718860],
          [1719795605661, [[2632, 200]], [[2631, 30]],  2632, 111750, 1718880]
      ]
  }
  ```

| 字段 | 说明 |
| ------ | ------ |
| schema | 指定data数组中各列的属性，区分大小写，仅限于 time, open, high, low, close, vol, asks, bids, trades |
| data | 按schema指定的列顺序保存数据的数组 |
| detail | 商品期货品种需要提供的属性信息 |

##### detail字段
| 字段 | 说明 | 例子 |
| ------ | ------ | ------ |
| alias | 合约代码 | rb2501 |
| baseCurrency | 交易品种 | FUTURES |
| basePrecision | 交易品种精度 | 1 |
| contractType | 合约代码 | rb2501 |
| eid | 交易所对象Id | Futures_CTP |
| info | 合约详细信息 | 其中记录了合约的上市日期、交割日期、合约乘数、价格跳动单位等信息。 |
| marginCurrency | 保证金币种 | CNY |
| marginLevel | 杠杆倍数 | 该数据与合约具体的保证金率相关，一般不可修改 |
| maxNotional | 单笔最大下单金额 | 10000000 |
| maxQty | 单笔最大下单数量 | 1000 |
| minNotional | 单笔最小下单金额 | 1 |
| minQty | 单笔最小下单数量 | 1 |
| priceTick | 价格跳动单位 | -- |
| quoteCurrency | 计价货币 | CNY |
| quotePrecision | 计价货币精度 | 0 |
| symbol | 合约代码 | rb2501 |
| volumeTick | 下单量最小变动单位 | 1 |

特殊的列属性```asks```、```bids```、```trades```：

| 字段 | 说明 | 备注 |
| - | - | - |
| asks / bids | ```[[价格, 数量], ...]``` | 例如```实盘级 Tick```数据示例中的数据：```[[9531300, 10]]``` |
| trades | ```[[时间, 方向(0:买,1:卖), 价格, 数量], ...]```| 例如```实盘级 Tick```数据示例中的数据：```[[1564315200000, 0, 9531300, 10]]``` |

detail字段中```info```字段值内容与`exchange.SetContractType()`函数返回的数据Info字段一致。

detail字段中```timeLine```字段说明：
当策略代码中设置的合约代码为主力连续合约（例如：```MA888```）或指数合约（例如：```MA000```）时，自定义数据源响应的数据的detail中还需要增加一个timeLine字段。

```json
// timeLine字段值
[
    {
        "begin": 1451836800000,
        "end": 1460013300000,
        "symbol": "MA605"
    }, {
        "begin": 1460034000000,
        "end": 1470640500000,
        "symbol": "MA609"
    }
    // ...
]
```

#### 自定义数据源范例

指定数据源地址，例如：```http://120.24.2.20:9090/data```。自定义数据源服务程序使用```Golang```编写：

```go
package main

import (
    "fmt"
    "net/http"
    "encoding/json"
)

func Handle (w http.ResponseWriter, r *http.Request) {
    // e.g. set on backtest DataSourse: http://xxx.xx.x.xx:9090/data
    // r.URL: /data?custom=0&depth=20&detail=true&eid=Futures_CTP&from=1719745260&period=60000&round=true&symbol=FUTURES_CNY.MA501&to=1720281600&trades=0

    fmt.Println("request:", r)

    // response
    defer func() {
        // response data
        /* e.g. data
        {
            "detail": {
                "alias": "MA501",
                "baseCurrency": "FUTURES",
                "basePrecision": 1,
                "contractType": "MA501",
                "eid": "Futures_CTP",
                "info": {
                    "CombinationType": 48,
                    "CreateDate": 20240116,
                    "DeliveryMonth": 1,
                    "DeliveryYear": 1501,
                    "EndDelivDate": 20250114,
                    "ExchangeID": "CZCE",
                    "ExchangeInstID": "MA501",
                    "ExpireDate": 20250114,
                    "InstLifePhase": 49,
                    "InstrumentID": "MA501",
                    "InstrumentName": "甲醇1月",
                    "IsTrading": 1,
                    "LongMarginRatio": 0.08,
                    "MaxLimitOrderVolume": 1000,
                    "MaxMarginSideAlgorithm": 48,
                    "MaxMarketOrderVolume": 200,
                    "MinLimitOrderVolume": 1,
                    "MinMarketOrderVolume": 1,
                    "OpenDate": 20240116,
                    "OptionsType": 0,
                    "PositionDateType": 50,
                    "PositionType": 50,
                    "PriceTick": 1,
                    "ProductClass": 49,
                    "ProductID": "MA",
                    "ShortMarginRatio": 0.08,
                    "StartDelivDate": 0,
                    "StrikePrice": 0,
                    "UnderlyingInstrID": "",
                    "UnderlyingMultiple": 1,
                    "VolumeMultiple": 10
                },
                "marginCurrency": "CNY",
                "marginLevel": 12,
                "maxNotional": 10000000,
                "maxQty": 1000,
                "minNotional": 1,
                "minQty": 1,
                "priceTick": 1,
                "quoteCurrency": "CNY",
                "quotePrecision": 0,
                "symbol": "MA501",
                "volumeTick": 1
            },
            "schema": ["time", "open", "high", "low", "close", "vol", "position"],
            "data": [
                [1719795600000, 2632, 2633, 2621, 2625, 13070, 1720510],   // 2024-07-01 09:00:00
                [1719795660000, 2625, 2625, 2621, 2623, 4280, 1720940],    // 2024-07-01 09:01:00
                [1719795720000, 2623, 2626, 2622, 2622, 5320, 1722310],    // 2024-07-01 09:02:00
                [1719795780000, 2622, 2625, 2620, 2625, 3480, 1722160],
                [1719795840000, 2624, 2624, 2622, 2623, 2220, 1723150],
                [1719795900000, 2623, 2624, 2620, 2620, 3080, 1722840],
                [1719795960000, 2621, 2622, 2620, 2620, 3090, 1723850]
            ]
        }
        */

        // /* 模拟级Tick
        ret := map[string]interface{}{
            "detail": map[string]interface{}{
                "alias": "MA501",
                "baseCurrency": "FUTURES",
                "basePrecision": 1,
                "contractType": "MA501",
                "eid": "Futures_CTP",
                "info": map[string]interface{}{
                    "CombinationType": 48,
                    "CreateDate": 20240116,
                    "DeliveryMonth": 1,
                    "DeliveryYear": 1501,
                    "EndDelivDate": 20250114,
                    "ExchangeID": "CZCE",
                    "ExchangeInstID": "MA501",
                    "ExpireDate": 20250114,
                    "InstLifePhase": 49,
                    "InstrumentID": "MA501",
                    "InstrumentName": "甲醇1月",
                    "IsTrading": 1,
                    "LongMarginRatio": 0.08,
                    "MaxLimitOrderVolume": 1000,
                    "MaxMarginSideAlgorithm": 48,
                    "MaxMarketOrderVolume": 200,
                    "MinLimitOrderVolume": 1,
                    "MinMarketOrderVolume": 1,
                    "OpenDate": 20240116,
                    "OptionsType": 0,
                    "PositionDateType": 50,
                    "PositionType": 50,
                    "PriceTick": 1,
                    "ProductClass": 49,
                    "ProductID": "MA",
                    "ShortMarginRatio": 0.08,
                    "StartDelivDate": 0,
                    "StrikePrice": 0,
                    "UnderlyingInstrID": "",
                    "UnderlyingMultiple": 1,
                    "VolumeMultiple": 10,
                },
                "marginCurrency": "CNY",
                "marginLevel": 12,
                "maxNotional": 10000000,
                "maxQty": 1000,
                "minNotional": 1,
                "minQty": 1,
                "priceTick": 1,
                "quoteCurrency": "CNY",
                "quotePrecision": 0,
                "symbol": "MA501",
                "volumeTick": 1,
            },
            "schema": []string{"time", "open", "high", "low", "close", "vol", "position"},
            "data": []interface{}{
                []int64{1719795600000, 2632, 2633, 2621, 2625, 13070, 1720510},
                []int64{1719795660000, 2625, 2625, 2621, 2623, 4280, 1720940},
                []int64{1719795720000, 2623, 2626, 2622, 2622, 5320, 1722310},
                []int64{1719795780000, 2622, 2625, 2620, 2625, 3480, 1722160},
                []int64{1719795840000, 2624, 2624, 2622, 2623, 2220, 1723150},
                []int64{1719795900000, 2623, 2624, 2620, 2620, 3080, 1722840},
                []int64{1719795960000, 2621, 2622, 2620, 2620, 3090, 1723850},
            },
        }
        // */

        /* 实盘级Tick
        ret := map[string]interface{}{
            "detail": map[string]interface{}{
                "alias": "MA501",
                "baseCurrency": "FUTURES",
                "basePrecision": 1,
                "contractType": "MA501",
                "eid": "Futures_CTP",
                "info": map[string]interface{}{
                    "CombinationType": 48,
                    "CreateDate": 20240116,
                    "DeliveryMonth": 1,
                    "DeliveryYear": 1501,
                    "EndDelivDate": 20250114,
                    "ExchangeID": "CZCE",
                    "ExchangeInstID": "MA501",
                    "ExpireDate": 20250114,
                    "InstLifePhase": 49,
                    "InstrumentID": "MA501",
                    "InstrumentName": "甲醇1月",
                    "IsTrading": 1,
                    "LongMarginRatio": 0.08,
                    "MaxLimitOrderVolume": 1000,
                    "MaxMarginSideAlgorithm": 48,
                    "MaxMarketOrderVolume": 200,
                    "MinLimitOrderVolume": 1,
                    "MinMarketOrderVolume": 1,
                    "OpenDate": 20240116,
                    "OptionsType": 0,
                    "PositionDateType": 50,
                    "PositionType": 50,
                    "PriceTick": 1,
                    "ProductClass": 49,
                    "ProductID": "MA",
                    "ShortMarginRatio": 0.08,
                    "StartDelivDate": 0,
                    "StrikePrice": 0,
                    "UnderlyingInstrID": "",
                    "UnderlyingMultiple": 1,
                    "VolumeMultiple": 10,
                },
                "marginCurrency": "CNY",
                "marginLevel": 12,
                "maxNotional": 10000000,
                "maxQty": 1000,
                "minNotional": 1,
                "minQty": 1,
                "priceTick": 1,
                "quoteCurrency": "CNY",
                "quotePrecision": 0,
                "symbol": "MA501",
                "volumeTick": 1,
            },
            "schema": []string{"time", "asks", "bids", "close", "vol", "position"},
            "data": []interface{}{
                []interface{}{1719795601778, []interface{}{[]int64{2633, 50}},  []interface{}{[]int64{2631, 50}}, 2632, 110410, 1718490},
                []interface{}{1719795602192, []interface{}{[]int64{2632, 120}}, []interface{}{[]int64{2631, 50}}, 2632, 110410, 1718490},
                []interface{}{1719795603873, []interface{}{[]int64{2631, 20}},  []interface{}{[]int64{2630, 600}}, 2631, 110780, 1718790},
                []interface{}{1719795604769, []interface{}{[]int64{2633, 120}}, []interface{}{[]int64{2630, 490}}, 2631, 111300, 1718860},
                []interface{}{1719795605661, []interface{}{[]int64{2632, 200}}, []interface{}{[]int64{2631, 30}}, 2632, 111750, 1718880},
            },
        }
        */

        b, _ := json.Marshal(ret)
        w.Write(b)
    }()
}

func main () {
    fmt.Println("listen http://localhost:9090")
    http.HandleFunc("/data", Handle)
    http.ListenAndServe(":9090", nil)
}
```

测试策略，```JavaScript```示例：

```javascript
/*backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","feeder":"http://120.24.2.20:9090/data"}]
*/

function main() {
    // 对于测试代码，我们通过判断exchange.IO("status")函数，连接成功后执行测试代码，区别于商品期货策略的一般架构
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约为MA501
    exchange.SetContractType("MA501")
    // 获取ticker数据
    var ticker = exchange.GetTicker()
    // 获取records数据，即K线数据
    var records = exchange.GetRecords()
    // 打印数据
    Log(ticker)
    Log(records)
}
```

### 本地回测引擎

优宽量化交易平台开源了```JavaScript```语言和```Python```语言的本地回测引擎，支持在回测时设置底层K线周期。
- [JavaScript语言回测引擎](https://github.com/fmzquant/backtest_javascript)
- [Python语言回测引擎](https://github.com/fmzquant/backtest_python)

以Python语言为例，简述本地回测引擎的使用方法：
```python
'''backtest
start: 2024-10-17 09:00:00
end: 2025-10-16 15:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES","balance":30000000}]
'''

# Part 1 -----------------------------------
# 初始化回测引擎，backtest 为回测引擎配置信息，与优宽平台线上回测系统配置一致
# 通过 __doc__ 读取上方的配置字符串并初始化回测环境
from fmz import *
task = VCtx(__doc__) # initialize backtest engine from __doc__
# End    -----------------------------------

# Part 2 -----------------------------------
# 以下为待测试的策略代码示例（可以从优宽平台复制完整的策略代码）
# 注意：仅复制策略代码时不包含参数设计、交互设计等其他配置内容
def onTick():
	ticker = _C(exchange.GetTicker)
	LogStatus(_D(), ticker.Last)

def main():
	exchange.SetContractType("rb888")
	Log(exchange.GetAccount())
	while True:
		onTick()
		Sleep(1000)
# End    -----------------------------------

# Part 3 -----------------------------------
# 执行回测并捕获结束信号，回测结束时会触发 EOF 异常
# 捕获异常后可以输出回测结果数据或展示回测图表
try:
	main()
except:
	print("Strategy testing completed.")
	print(task.Join(False)) # print backtest result
	# task.Show() # or show backtest chart
# End    -----------------------------------
```

### 回测页面快捷键

- 策略编辑页面和策略回测页面切换的快捷键
  使用```Ctrl + ,```键切换回测页面和策略编辑页面，按住```Ctrl```键后，单按```,```键。
- 策略保存的快捷键
  使用```Ctrl + s```键保存策略。
- 启动回测的快捷键
  使用```Ctrl + b```键启动回测。

### 回测数据下载

- 回测系统日志数据下载
  打开具体策略，切换到「回测页面」进行策略回测。回测结束后，在显示的「状态信息」栏右上角有「下载表格」按钮，点击即可下载回测结束时状态栏数据的CSV格式文件。
- 回测系统状态栏数据下载
  打开具体策略，切换到「回测页面」进行策略回测。回测结束后，在显示的「日志信息」栏右上角有「下载表格」按钮，点击即可下载回测日志数据的CSV格式文件。

### 回测统计指标

回测结束后，「收益概览」显示下面的统计指标和收益图（累计收益、回撤和仓位），由回测引擎按模拟账户的权益计算，不需要策略调用```LogProfit()```。使用多个交易所账户时，统计指标按所有账户的合计计算。

| 指标 | 含义 |
| - | - |
| 回测收益 | 期末权益比初始资金多出的比例。 |
| 年化 | 按复利折算成一年的收益；回测不到30天不给。 |
| 年化波动率 | 每天收益率的标准差，折算到一年。 |
| 夏普 | 年化超额收益 ÷ 年化波动率，越高越好。 |
| 索提诺 | 和夏普类似，但只算下跌的波动。 |
| 卡玛 | 年化收益 ÷ 最大回撤。 |
| 最大回撤 | 权益从最高点往下跌得最多的一次。 |
| 最长回撤 | 权益低于前一个高点最长持续了多少天。 |
| 胜率 | 赚钱的平仓次数 ÷ 全部平仓次数。 |
| 盈亏比 | 赚钱的平仓和亏钱的平仓相比，算法见下表。 |
| 成交次数 | 成交的订单数，开仓和平仓都算。 |
| 平仓次数 | 平掉仓位的成交次数。 |

胜率和盈亏比都已扣除手续费和资金费。算不出来的指标（例如没有平仓时的胜率）显示为“—”。

#### 指标的算法

全部账户都是国内期货或股票时按交易日计算，其它情况按自然日计算，两种算法如下：

| | 期货、股票 | 加密货币 |
| - | - | - |
| 一年的天数 | 250个交易日，夜盘算下一个交易日，节假日不算 | 365个自然日 |
| 无风险利率 | 4% | 3% |
| 日收益率 | 当天收盘权益 ÷ 前一个交易日收盘权益 − 1 | 当天盈亏 ÷ 前一天收盘的权益 |
| 年化 | (1 + 总收益率)^(250 ÷ 交易日数) − 1 | (1 + 总收益率)^(365 ÷ 天数) − 1 |
| 年化波动率 | 日收益率的样本标准差 × √250 | 日收益率的样本标准差 × √365 |
| 夏普 | (年化收益 − 4%) ÷ 年化波动率 | (日收益率均值 × 365 − 3%) ÷ 年化波动率 |
| 索提诺 | 分子同夏普，分母只计低于平均收益率的日子 | 分子同夏普，分母只计低于无风险利率的日子 |
| 盈亏比 | 总盈利 ÷ 总亏损 | 平均每次盈利 ÷ 平均每次亏损 |

回撤按回测过程中的权益取样计算，两次取样之间的短暂波动不会计入。

## 策略入口函数

对于```JavaScript```、```Python```、```Rust```语言的策略，优宽量化交易平台已预先定义了以下入口函数。

| 函数名 | 说明 |
| - | - |
|```main()```| 入口函数，即策略的主函数。 |
|```onexit()```| 正常退出时的扫尾函数，最长执行时间为5分钟，可以不声明；若执行超时，将报**interrupt**错误。在实盘中，若已先触发```onerror()```函数，则不会再触发```onexit()```函数。
|```onerror()```| 异常退出时触发执行的函数，最长执行时间为5分钟，可以不声明。使用```Python```语言编写的策略不支持该函数，回测系统亦不支持该函数。
|```init()```| 初始化函数，策略程序在开始运行时会首先自动调用该函数，可以不声明。 |

### 注意事项

- 当```main()```函数执行结束时，所有已创建的子线程都会被自动终止。

- 在```Rust```语言策略中，直接定义```fn main()```、```fn init()```、```fn onexit()```即可（由引导层自动调用）；也可以在策略代码中调用```OnExit()```注册额外的退出钩子，详见「Rust策略编写说明」。

### onexit()

用户实现的退出处理函数，用于处理程序退出前的扫尾工作，最长执行时间为 5 分钟。

测试```onexit()```函数：

```javascript
function main(){
    Log("开始运行, 5秒后停止，并执行扫尾函数！")
    Sleep(1000 * 5)
}

// 扫尾函数实现
function onexit(){
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    var beginTime = new Date().getTime()
    while(true){
        var nowTime = new Date().getTime()
        Log("程序停止倒计时..扫尾开始，已经过去：", (nowTime - beginTime) / 1000, "秒！")
        Sleep(1000)
    }
}
```

```python
import time
def main():
    Log("开始运行, 5秒后停止，并执行扫尾函数！")
    Sleep(1000 * 5)

def onexit():
    beginTime = time.time() * 1000
    while True:
        ts = time.time() * 1000
        Log("程序停止倒计时..扫尾开始，已经过去：", (ts - beginTime) / 1000, "秒！")
        Sleep(1000)
```

```rust
fn main() {
    Log!("开始运行, 5秒后停止，并执行扫尾函数！");
    Sleep(1000 * 5);
}

// 扫尾函数实现
fn onexit() {
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    let beginTime = Unix() * 1000;
    loop {
        let nowTime = Unix() * 1000;
        Log!("程序停止倒计时..扫尾开始，已经过去：", (nowTime - beginTime) / 1000, "秒！");
        Sleep(1000);
    }
}
```

在回测系统中，策略通常被设计为一个死循环持续轮询执行，这会导致策略中实现的```onexit()```函数无法被触发。此时可以通过检测回测系统的结束标记（EOF 异常）来触发```onexit()```函数的执行。

```javascript
function main() {
    exchange.SetContractType("rb888")

    if (IsVirtual()) {
        try {
            onTick()
        } catch (e) {
            Log("error:", e)
        }
    } else {
        onTick()
    }
}

function onTick() {
    while (true) {
        var ticker = exchange.GetTicker()
        LogStatus(_D(), ticker ? ticker.Last : "--")
        Sleep(500)
    }
}

function onexit() {
    Log("执行扫尾函数")
}
```

```python
def main():
    exchange.SetContractType("rb888")

    if IsVirtual():
        try:
            onTick()
        except Exception as e:
            Log(e)
    else:
        onTick()

def onTick():
    while True:
        ticker = exchange.GetTicker()
        LogStatus(_D(), ticker["Last"] if ticker else "--")
        Sleep(500)

def onexit():
    Log("执行扫尾函数")
```

```rust
fn onTick() {
    loop {
        match exchange.GetTicker(None) {
            Ok(ticker) => LogStatus!(_D(None), ticker.Last),
            Err(e) => {
                // 回测结束时接口调用返回 Err，无需像 JavaScript 那样用 try/catch 捕获回测结束异常
                Log!("error:", e);
                return;
            }
        }
        Sleep(500);
    }
}

fn main() {
    let _ = exchange.SetContractType("rb888");

    onTick();
}

fn onexit() {
    Log!("执行扫尾函数");
}
```

### init()

用户自行实现的初始化函数。策略开始运行时会首先自动执行 ```init()``` 函数，以完成策略中设计的各项初始化任务。

```init()```在```main()```之前执行。

```javascript
function main(){
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    Log("程序第一行代码执行！", "#FF0000")
    Log("退出！")
}

// 初始化函数
function init(){
    Log("初始化！")
}
```

```python
def main():
    Log("程序第一行代码执行！", "#FF0000")
    Log("退出！")

def init():
    Log("初始化！")
```

```rust
fn main() {
    Log!("程序第一行代码执行！", "#FF0000");
    Log!("退出！");
}

// 初始化函数
fn init() {
    Log!("初始化！");
}
```

### onerror()

发生异常时触发执行的函数。该函数不支持```Python```语言的策略。

```onerror()```函数可以接收一个```msg```参数，该参数包含异常触发时的错误信息。

程序出现异常时由```onerror()```处理。

```javascript
function main() {
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    var arr = []
    Log(arr[6].Close)  // 这里故意引发一个程序异常
}

function onerror(msg) {
    Log("错误：", msg)
}
```

```python
# python不支持
```

## 策略框架与API函数

在使用```JavaScript```、```Python```、```Rust```语言编写的策略中，需要在策略主循环中调用```Sleep()```函数。回测时，该函数用于控制回测的运行速度；实盘时，则用于控制策略的轮询时间间隔，从而控制访问交易所API接口的请求频率。

### 全局函数

| 函数名称 | 简介 |
| - | - |
| `Version`               | 返回系统当前版本号 |
| `Sleep`                   | 休眠函数，参数为暂停的毫秒数 |
| `IsVirtual`           | 判断执行环境，返回真值表示当前为回测环境 |
| `Mail`                     | 发送邮件 |
| `Mail_Go`               | ```Mail```函数的异步版本 |
| `SetErrorFilter` | 过滤错误日志，参数为正则表达式字符串，匹配该正则表达式的错误日志将不会上传到日志系统 |
| `GetPid`                 | 获取实盘进程ID |
| `GetLastError`     | 获取最近一次错误信息 |
| `GetCommand`         | 获取策略交互命令，策略交互控件设置请参阅：`交互控件` |
| `GetMeta`               | 获取生成策略注册码时写入的Meta值 |
| `Dial`                     | 用于原始Socket访问 |
| `HttpQuery`           | 发送HTTP请求 |
| `HttpQuery_Go`     | ```HttpQuery```函数的异步版本 |
| `Encode`                 | 数据编码函数 |
| `UnixNano`             | 获取纳秒级时间戳 |
| `Unix`                     | 获取秒级时间戳 |
| `GetOS`                   | 获取系统信息 |
| `MD5`                       | 计算MD5值 |
| `DBExec`                 | 数据库函数，用于执行SQL语句进行数据库操作 |
| `UUID`                     | 生成UUID |
| `EventLoop`           | 监听事件 |
| `_G`                         | 持久化保存数据，该函数实现可保存的全局字典功能。数据结构为KV表，永久保存在托管者本地数据库文件中 |
| `_D`                         | 时间戳处理函数，将毫秒时间戳或Date对象转换为时间字符串 |
| `_N`                         | 格式化浮点数，例如```_N(3.1415, 2)```将截取3.1415小数点后两位，函数返回3.14 |
| `_C`                         | 重试函数，用于接口容错。注意：例如对```exchange.GetTicker```函数进行容错，应使用```_C(exchange.GetTicker)```而非```_C(exchange.GetTicker())``` |
| `_Cross`                 | 交叉判断函数，```_Cross()```函数返回正数表示上穿周期数，负数表示下穿周期数，0表示当前价格相同 |
| `JSON.parse` | 解析JSON，```safeStr```参数为真值时把较大的数值解析为字符串，避免丢失精度；回测系统不支持```safeStr```参数 |
| `SetChannelData` | 在频道上发布最新状态数据，用于实盘间通信 |
| `GetChannelData` | 订阅指定实盘的频道数据，用于实盘间通信 |

### 日志函数

| 函数名称 | 简介 |
| - | - |
| `Log`                       | 输出日志，支持设置日志文本颜色、推送功能，以及打印base64编码的图片 |
| `LogProfit`           | 输出盈亏数据，打印盈亏数值并根据数值绘制收益曲线 |
| `LogProfitReset` | 清空```LogProfit```函数输出的所有收益日志和收益图表 |
| `LogStatus`           | 在状态栏输出信息，支持输出表格、按钮控件和展示组件 |
| `EnableLog`           | 开启或关闭订单信息的日志记录功能 |
| `Chart`                   | 图表绘制函数，基于Highcharts/Highstocks图表库 |
| `KLineChart`         | Pine语言风格的图表绘制函数，用于在策略运行时以类似Pine语言的方式进行自定义绘图 |
| `LogReset`             | 清除日志，支持通过参数设置保留最近指定数量的日志记录 |
| `LogVacuum`           | 回收SQLite资源，在调用```LogReset()```函数清除日志后，回收SQLite删除数据时占用的存储空间 |
| `console.log`       | 在实盘页面的「调试信息」栏中输出调试信息 |
| `console.error`   | 在实盘页面的「调试信息」栏中输出错误信息 |

### 行情函数

| 函数名称 | 简介 |
| - | - |
| `exchange.GetTicker`       | 获取Tick行情数据 |
| `exchange.GetDepth`         | 获取订单簿深度数据 |
| `exchange.GetTrades`       | 获取市场成交记录（基于Tick数据计算） |
| `exchange.GetRecords`     | 获取K线数据 |
| `exchange.GetPeriod`       | 获取当前K线周期 |
| `exchange.SetMaxBarLen` | 设置K线最大长度 |
| `exchange.GetRate`           | 获取当前设置的汇率 |
| `exchange.SetData`           | 设置策略运行时加载的数据 |
| `exchange.GetData`           | 获取已加载的数据或外部链接提供的数据 |
| `exchange.GetMarkets`     | 获取已订阅的交易品种信息 |
| `exchange.GetTickers`     | 获取已订阅交易品种的聚合行情数据 |

### 交易函数

| 函数名称 | 简介 |
| - | - |
| `exchange.Buy`                          | 提交买单，期货合约下单时必须注意交易方向是否设置正确，如果交易方向与交易函数不匹配将报错 |
| `exchange.Sell`                        | 提交卖单，期货合约下单时必须注意交易方向是否设置正确，如果交易方向与交易函数不匹配将报错 |
| `exchange.CreateOrder`          | 提交订单，通过参数指定交易品种、交易方向、价格和数量 |
| `exchange.CancelOrder`          | 取消订单 |
| `exchange.GetOrder`                | 获取订单信息，数据结构为`Order`结构 |
| `exchange.GetOrders`              | 获取未完成的订单，数据结构为`Order`结构数组（列表） |
| `exchange.GetHistoryOrders`| 获取当前交易日所有合约的历史订单；支持获取指定合约的当前交易日历史订单 |
| `exchange.SetPrecision`        | 设置exchange交易所对象的价格与下单量精度，设置后系统将自动忽略超出精度的部分 |
| `exchange.SetRate`                  | 设置汇率 |
| `exchange.IO`                            | 用于交易所对象相关的其他接口调用 |
| `exchange.Log`                          | 输出、记录交易日志，不执行实际下单 |
| `exchange.GetName`                  | 获取交易所对象的名称 |
| `exchange.GetLabel`                | 获取交易所对象的标签 |
| `exchange.GetCurrency`          | 获取当前交易对 |
| `exchange.GetAccount`            | 获取账户信息 |
| `exchange.GetQuoteCurrency`| 获取当前交易对的计价币名称 |

### 期货函数

| 函数名称 | 简介 |
| - | - |
| `exchange.GetPositions`      | 获取期货持仓信息，返回`Position`结构数组（列表） |
| `exchange.SetMarginLevel`  | 设置杠杆倍数 |
| `exchange.SetDirection`      | 设置`exchange.Buy`函数、`exchange.Sell`函数在期货合约下单时的交易方向 |
| `exchange.SetContractType`| 设置合约代码，例如切换当前操作的合约为螺纹钢主力连续合约：```exchange.SetContractType("rb888")``` |
| `exchange.GetContractType`| 获取当前设置的合约代码 |
| `StrDecode`                              | GBK编码解码 |

### API限流控制

#### 功能概述

优宽量化平台支持对商品期货交易所的 API 调用进行频率限制，以防止触发交易所的频率限制。通过合理配置 API 限流，可以有效避免因频繁调用而导致的接口限制问题，从而保障策略稳定运行。

API 限流功能支持两种限流模式：

- **rate 模式（平滑限流）**：不严格对齐时间窗口，适用于一般的限流需求。例如设置为每秒 10 次时，系统会平滑地控制调用频率。

- **quota 模式（额度限流）**：严格对齐时间窗口，例如 1m 对齐到整分钟，1s 对齐到整秒。适用于需要严格控制时间窗口的场景。

#### 基础用法

##### 函数签名

```javascript

exchange.IO("rate", functionNames, maxCalls, period, [behavior])

exchange.IO("quota", functionNames, maxCalls, period, [behavior])

```

##### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| - | - | - | - |
| mode | string | 是 | 限流模式："rate"（平滑限流）或 "quota"（额度限流） |
| functionNames | string | 是 | 需要限制的函数名，支持单个函数、多个函数（以逗号分隔）以及通配符（```*```为兜底规则，作用于没有单独设置规则的函数） |
| maxCalls | number | 是 | 时间周期内允许的最大调用次数 |
| period | string | 是 | 时间周期或重置时间点。支持的时间单位：ns, us, µs, ms, s, m, h, d（例如："1s"、"1m"、"1h"）。支持的重置时间点：@HHMM 或 @HHMMSS（例如："@0815" 表示每天 08:15 重置） |
| behavior | string | 否 | 超限行为。默认为空（超限时返回 null 并报错）；设置为 "delay" 时，超限则等待 |

#### 支持的函数列表

优宽量化平台的 API 限流功能支持以下函数：

##### 交易类（2 个）

- ```CreateOrder``` - 创建订单

- ```CancelOrder``` - 撤销订单

##### 账户类（2 个）

- ```GetAccount``` - 获取账户信息

- ```GetPositions``` - 获取持仓信息

##### 订单类（3 个）

- ```GetOrder``` - 获取订单信息

- ```GetOrders``` - 获取订单列表

- ```GetHistoryOrders``` - 获取历史订单

##### 行情类（3 个）

- ```GetTicker``` - 获取行情 Tick 数据

- ```GetDepth``` - 获取深度数据

- ```GetRecords``` - 获取 K 线数据

##### 其它（1 个）

- ```IO/api``` - 仅对 ```exchange.IO("api", ...)``` 调用生效

#### 函数名称配置

##### 单个函数限流

限制单个函数的调用频率：

限制```GetTicker```每秒最多调用3次，超限时报错、返回空值。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 限制 GetTicker 每秒最多调用 3 次
    exchange.IO("rate", "GetTicker", 3, "1s")

    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("rb888")
        if (ticker) {
            Log("Success:", ticker.Last)
        } else {
            Log("Rate limit exceeded", "#FF0000")
        }
        Sleep(100)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 限制 GetTicker 每秒最多调用 3 次
    exchange.IO("rate", "GetTicker", 3, "1s")

    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("rb888")
        if ticker:
            Log("Success:", ticker["Last"])
        else:
            Log("Rate limit exceeded", "#FF0000")
        Sleep(100)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 限制 GetTicker 每秒最多调用 3 次
    let _ = exchange.IO(("rate", "GetTicker", 3, "1s"));

    for _i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        match exchange.GetTicker("rb888") {
            Ok(ticker) => Log!("Success:", ticker.Last),
            Err(_) => Log!("Rate limit exceeded", "#FF0000"),
        }
        Sleep(100);
    }
}
```

##### 多个函数联合限流

多个函数共享同一限流配额：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // GetTicker 和 GetDepth 共享同一限流配额，合计每秒最多 5 次
    exchange.IO("rate", "GetTicker,GetDepth", 5, "1s")

    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        if (i % 2 == 0) {
            var ticker = exchange.GetTicker("m888")
            Log("GetTicker:", ticker ? "Success" : "Failed")
        } else {
            var depth = exchange.GetDepth("m888")
            Log("GetDepth:", depth ? "Success" : "Failed")
        }
        Sleep(100)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # GetTicker 和 GetDepth 共享同一限流配额，合计每秒最多 5 次
    exchange.IO("rate", "GetTicker,GetDepth", 5, "1s")

    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        if i % 2 == 0:
            ticker = exchange.GetTicker("m888")
            Log("GetTicker:", "Success" if ticker else "Failed")
        else:
            depth = exchange.GetDepth("m888")
            Log("GetDepth:", "Success" if depth else "Failed")
        Sleep(100)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // GetTicker 和 GetDepth 共享同一限流配额，合计每秒最多 5 次
    let _ = exchange.IO(("rate", "GetTicker,GetDepth", 5, "1s"));

    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        if i % 2 == 0 {
            let ticker = exchange.GetTicker("m888");
            Log!("GetTicker:", if ticker.is_ok() { "Success" } else { "Failed" });
        } else {
            let depth = exchange.GetDepth("m888");
            Log!("GetDepth:", if depth.is_ok() { "Success" } else { "Failed" });
        }
        Sleep(100);
    }
}
```

##### 通配符限流

    使用通配符```*```限制所有没有单独设置规则的 API 调用（```*```只是兜底，有单独规则的函数不再计入```*```）：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 限制所有 API 调用每秒最多 10 次
    exchange.IO("mode", 0)  // 建议配合立即返回模式使用
    exchange.IO("rate", "*", 10, "1s")

    var symbols = ["rb888", "m888", "i888"]
    for (var i = 0; i < 5; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var symbol = symbols[i % symbols.length]
        var ticker = exchange.GetTicker(symbol)
        var account = exchange.GetAccount()

        Log("Round", i+1, "Ticker:", ticker ? "✓" : "✗",
            "Account:", account ? "✓" : "✗")
        Sleep(500)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 限制所有 API 调用每秒最多 10 次
    exchange.IO("mode", 0)  # 建议配合立即返回模式使用
    exchange.IO("rate", "*", 10, "1s")

    symbols = ["rb888", "m888", "i888"]
    for i in range(5):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        symbol = symbols[i % len(symbols)]
        ticker = exchange.GetTicker(symbol)
        account = exchange.GetAccount()

        Log("Round", i+1, "Ticker:", "✓" if ticker else "✗",
            "Account:", "✓" if account else "✗")
        Sleep(500)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 限制所有 API 调用每秒最多 10 次
    let _ = exchange.IO(("mode", 0));  // 建议配合立即返回模式使用
    let _ = exchange.IO(("rate", "*", 10, "1s"));

    let symbols = ["rb888", "m888", "i888"];
    for i in 0..5 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let symbol = symbols[i % symbols.len()];
        let ticker = exchange.GetTicker(symbol);
        let account = exchange.GetAccount();

        Log!("Round", i + 1, "Ticker:", if ticker.is_ok() { "✓" } else { "✗" },
            "Account:", if account.is_ok() { "✓" } else { "✗" });
        Sleep(500);
    }
}
```

#### 时间周期配置

##### 固定时间周期

支持多种时间单位：```ns```（纳秒）、```us/µs```（微秒）、```ms```（毫秒）、```s```（秒）、```m```（分钟）、```h```（小时）、```d```（天）。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 不同时间周期的限流配置
    exchange.IO("rate", "GetTicker", 10, "1s")    // 每秒 10 次
    exchange.IO("rate", "GetDepth", 60, "1m")     // 每分钟 60 次
    exchange.IO("rate", "GetAccount", 100, "1h")  // 每小时 100 次

    Log("Rate limits configured")
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 不同时间周期的限流配置
    exchange.IO("rate", "GetTicker", 10, "1s")    # 每秒 10 次
    exchange.IO("rate", "GetDepth", 60, "1m")     # 每分钟 60 次
    exchange.IO("rate", "GetAccount", 100, "1h")  # 每小时 100 次

    Log("Rate limits configured")
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 不同时间周期的限流配置
    let _ = exchange.IO(("rate", "GetTicker", 10, "1s"));    // 每秒 10 次
    let _ = exchange.IO(("rate", "GetDepth", 60, "1m"));     // 每分钟 60 次
    let _ = exchange.IO(("rate", "GetAccount", 100, "1h"));  // 每小时 100 次

    Log!("Rate limits configured");
}
```

##### 日内重置时间点

使用```@HHMM```或```@HHMMSS```格式指定每天的重置时间：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 每天 08:15 重置配额，上限 1000 次
    exchange.IO("quota", "GetTicker", 1000, "@0815")

    Log("Daily quota configured: 1000 calls, reset at 08:15")
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 每天 08:15 重置配额，上限 1000 次
    exchange.IO("quota", "GetTicker", 1000, "@0815")

    Log("Daily quota configured: 1000 calls, reset at 08:15")
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 每天 08:15 重置配额，上限 1000 次
    let _ = exchange.IO(("quota", "GetTicker", 1000, "@0815"));

    Log!("Daily quota configured: 1000 calls, reset at 08:15");
}
```

#### 行为模式配置

##### 默认模式（返回null）

当超过频率限制时，API 调用将立即返回 null，而不会等待：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 默认模式：超过频率限制时返回 null
    exchange.IO("rate", "GetTicker", 3, "1s")

    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("rb888")
        if (ticker) {
            Log("Call", i+1, "Success")
        } else {
            Log("Call", i+1, "Rate limit exceeded, returned null", "#FF0000")
        }
        Sleep(100)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 默认模式：超过频率限制时返回 null
    exchange.IO("rate", "GetTicker", 3, "1s")

    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("rb888")
        if ticker:
            Log("Call", i+1, "Success")
        else:
            Log("Call", i+1, "Rate limit exceeded, returned null", "#FF0000")
        Sleep(100)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 默认模式：超过频率限制时返回错误
    let _ = exchange.IO(("rate", "GetTicker", 3, "1s"));

    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        match exchange.GetTicker("rb888") {
            Ok(_) => Log!("Call", i + 1, "Success"),
            Err(_) => Log!("Call", i + 1, "Rate limit exceeded, returned error", "#FF0000"),
        }
        Sleep(100);
    }
}
```

##### delay模式（自动等待）

当调用频率超出限制时自动等待，直到可以再次调用：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // delay模式：超限后自动等待
    exchange.IO("rate", "GetTicker", 3, "1s", "delay")

    Log("Testing delay mode", "#00FF00")
    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var startTime = new Date().getTime()
        var ticker = exchange.GetTicker("m888")
        var endTime = new Date().getTime()

        Log("Call", i+1, "Time cost:", endTime - startTime, "ms")
    }
}
```

```python
import time
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # delay模式：超限后自动等待
    exchange.IO("rate", "GetTicker", 3, "1s", "delay")

    Log("Testing delay mode", "#00FF00")
    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        startTime = time.time() * 1000
        ticker = exchange.GetTicker("m888")
        endTime = time.time() * 1000

        Log("Call", i+1, "Time cost:", endTime - startTime, "ms")
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // delay模式：超限后自动等待
    let _ = exchange.IO(("rate", "GetTicker", 3, "1s", "delay"));

    Log!("Testing delay mode", "#00FF00");
    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let startTime = UnixNano() / 1000000;
        let _ticker = exchange.GetTicker("m888");
        let endTime = UnixNano() / 1000000;

        Log!("Call", i + 1, "Time cost:", endTime - startTime, "ms");
    }
}
```

#### 限流模式对比

##### rate模式 vs quota模式

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    exchange.IO("mode", 0)

    // rate 模式：平滑限流，不严格对齐时间窗口
    // exchange.IO("rate", "GetTicker", 3, "1s")

    // quota 模式：严格对齐时间窗口，例如将 1s 对齐到整秒
    exchange.IO("quota", "GetTicker", 3, "1s")

    for (var i = 0; i < 8; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("c888")
        Log(_D(), "Call", i+1, ticker ? "Success" : "Quota exceeded")
        Sleep(150)  // 每 150ms 调用一次
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.IO("mode", 0)

    # rate 模式：平滑限流，不严格对齐时间窗口
    # exchange.IO("rate", "GetTicker", 3, "1s")

    # quota 模式：严格对齐时间窗口，例如将 1s 对齐到整秒
    exchange.IO("quota", "GetTicker", 3, "1s")

    for i in range(8):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("c888")
        Log(_D(), "Call", i+1, "Success" if ticker else "Quota exceeded")
        Sleep(150)  # 每 150ms 调用一次
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    let _ = exchange.IO(("mode", 0));

    // rate 模式：平滑限流，不严格对齐时间窗口
    // let _ = exchange.IO(("rate", "GetTicker", 3, "1s"));

    // quota 模式：严格对齐时间窗口，例如将 1s 对齐到整秒
    let _ = exchange.IO(("quota", "GetTicker", 3, "1s"));

    for i in 0..8 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let ticker = exchange.GetTicker("c888");
        Log!(_D(None), "Call", i + 1, if ticker.is_ok() { "Success" } else { "Quota exceeded" });
        Sleep(150);  // 每 150ms 调用一次
    }
}
```

#### 实际应用场景

##### 场景1：单品种行情监控

监控单个合约的行情，同时避免频繁调用接口：

```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("Waiting for connection...")
        Sleep(1000)
    }

    // 设置行情获取频率限制
    exchange.IO("rate", "GetTicker", 5, "1s", "delay")

    Log("Monitoring rb888 (rebar) price")
    while (true) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("rb888")
        LogStatus(_D(), "rb888 Price:", ticker.Last,
                 "Buy:", ticker.Buy, "Sell:", ticker.Sell)
        Sleep(200)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("Waiting for connection...")
        Sleep(1000)

    # 设置行情获取频率限制
    exchange.IO("rate", "GetTicker", 5, "1s", "delay")

    Log("Monitoring rb888 (rebar) price")
    while True:
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("rb888")
        LogStatus(_D(), "rb888 Price:", ticker["Last"],
                 "Buy:", ticker["Buy"], "Sell:", ticker["Sell"])
        Sleep(200)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("Waiting for connection...");
        Sleep(1000);
    }

    // 设置行情获取频率限制
    let _ = exchange.IO(("rate", "GetTicker", 5, "1s", "delay"));

    Log!("Monitoring rb888 (rebar) price");
    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        if let Ok(ticker) = exchange.GetTicker("rb888") {
            LogStatus!(_D(None), "rb888 Price:", ticker.Last,
                     "Buy:", ticker.Buy, "Sell:", ticker.Sell);
        }
        Sleep(200);
    }
}
```

##### 场景2：多品种轮询策略

    轮询多个合约的行情，并控制整体的调用频率：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    exchange.IO("mode", 0)
    // 所有行情函数共享配额
    exchange.IO("rate", "GetTicker,GetDepth", 10, "1s")

    var symbols = ["rb888", "m888", "i888", "c888"]
    Log("Monitoring multiple symbols:", symbols.join(", "))

    while (true) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        for (var i = 0; i < symbols.length; i++) {
            var ticker = exchange.GetTicker(symbols[i])
            if (ticker) {
                Log(symbols[i], "Price:", ticker.Last)
            }
        }
        Sleep(1000)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.IO("mode", 0)
    # 所有行情函数共享配额
    exchange.IO("rate", "GetTicker,GetDepth", 10, "1s")

    symbols = ["rb888", "m888", "i888", "c888"]
    Log("Monitoring multiple symbols:", ", ".join(symbols))

    while True:
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        for symbol in symbols:
            ticker = exchange.GetTicker(symbol)
            if ticker:
                Log(symbol, "Price:", ticker["Last"])
        Sleep(1000)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    let _ = exchange.IO(("mode", 0));
    // 所有行情函数共享配额
    let _ = exchange.IO(("rate", "GetTicker,GetDepth", 10, "1s"));

    let symbols = ["rb888", "m888", "i888", "c888"];
    Log!("Monitoring multiple symbols:", symbols.join(", "));

    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        for symbol in &symbols {
            if let Ok(ticker) = exchange.GetTicker(*symbol) {
                Log!(*symbol, "Price:", ticker.Last);
            }
        }
        Sleep(1000);
    }
}
```

##### 场景3：高频交易策略

对交易相关接口实施严格的限流控制：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 分别为不同函数设置限流
    exchange.IO("rate", "GetTicker", 10, "1s", "delay")
    exchange.IO("rate", "CreateOrder", 2, "1s", "delay")
    exchange.IO("rate", "CancelOrder", 5, "1s", "delay")
    exchange.IO("rate", "GetAccount", 1, "1s", "delay")

    Log("Rate limits configured for high-frequency trading")

    // 策略逻辑
    while (true) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("rb888")
        var account = exchange.GetAccount()

        // 交易逻辑（示例）
        LogStatus(_D(), "Price:", ticker.Last, "Balance:", account.Balance)
        Sleep(500)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 分别为不同函数设置限流
    exchange.IO("rate", "GetTicker", 10, "1s", "delay")
    exchange.IO("rate", "CreateOrder", 2, "1s", "delay")
    exchange.IO("rate", "CancelOrder", 5, "1s", "delay")
    exchange.IO("rate", "GetAccount", 1, "1s", "delay")

    Log("Rate limits configured for high-frequency trading")

    # 策略逻辑
    while True:
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("rb888")
        account = exchange.GetAccount()

        # 交易逻辑（示例）
        LogStatus(_D(), "Price:", ticker["Last"], "Balance:", account["Balance"])
        Sleep(500)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 分别为不同函数设置限流
    let _ = exchange.IO(("rate", "GetTicker", 10, "1s", "delay"));
    let _ = exchange.IO(("rate", "CreateOrder", 2, "1s", "delay"));
    let _ = exchange.IO(("rate", "CancelOrder", 5, "1s", "delay"));
    let _ = exchange.IO(("rate", "GetAccount", 1, "1s", "delay"));

    Log!("Rate limits configured for high-frequency trading");

    // 策略逻辑
    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let ticker = exchange.GetTicker("rb888");
        let account = exchange.GetAccount();

        // 交易逻辑（示例）
        if let (Ok(ticker), Ok(account)) = (ticker, account) {
            LogStatus!(_D(None), "Price:", ticker.Last, "Balance:", account.Balance);
        }
        Sleep(500);
    }
}
```

##### 场景4：日内交易次数控制

使用 quota 模式控制每日的总交易次数：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 每天09:00重置，限制每日开仓100次
    exchange.IO("quota", "CreateOrder", 100, "@0900")

    Log("Daily order limit: 100 orders, reset at 09:00")

    var orderCount = 0
    while (true) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("m888")

        // 交易逻辑（示例）
        // var orderId = exchange.CreateOrder(...)
        // if (orderId) {
        //     orderCount++
        //     Log("Order created, daily count:", orderCount)
        // } else {
        //     Log("Daily order quota exceeded", "#FF0000")
        // }

        Sleep(1000)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 每天09:00重置，限制每日开仓100次
    exchange.IO("quota", "CreateOrder", 100, "@0900")

    Log("Daily order limit: 100 orders, reset at 09:00")

    orderCount = 0
    while True:
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("m888")

        # 交易逻辑（示例）
        # orderId = exchange.CreateOrder(...)
        # if orderId:
        #     orderCount += 1
        #     Log("Order created, daily count:", orderCount)
        # else:
        #     Log("Daily order quota exceeded", "#FF0000")

        Sleep(1000)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 每天09:00重置，限制每日开仓100次
    let _ = exchange.IO(("quota", "CreateOrder", 100, "@0900"));

    Log!("Daily order limit: 100 orders, reset at 09:00");

    let mut orderCount = 0;
    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let _ticker = exchange.GetTicker("m888");

        // 交易逻辑（示例）
        // match exchange.CreateOrder(None, "buy", -1, 1) {
        //     Ok(_orderId) => {
        //         orderCount += 1;
        //         Log!("Order created, daily count:", orderCount);
        //     }
        //     Err(_) => Log!("Daily order quota exceeded", "#FF0000"),
        // }

        Sleep(1000);
    }
}
```

#### 注意事项

- **必须检查连接状态**
  - 使用 API 限流功能前，必须先通过```exchange.IO("status")```检查与交易服务器的连接状态
  - 在循环中持续检查连接状态，以确保策略稳定运行

- **配合立即返回模式**
  - 建议配合```exchange.IO("mode", 0)```立即返回模式一起使用
  - 避免行情获取函数的等待影响限流效果

- **商品期货市场**
  - 优宽量化支持的市场为商品期货
  - 合约代码格式示例：rb888（螺纹钢）、m888（豆粕）、i888（铁矿石）、c888（玉米）

- **限流配置时机**
  - 建议在策略初始化阶段配置限流规则
  - 限流配置即时生效，无需重启策略

- **quota 模式时间对齐**
  - quota 模式严格对齐时间窗口
  - 例如：设置为 "1s" 时，时间窗口对齐到整秒；设置为 "1m" 时，时间窗口对齐到整分钟

- **delay 模式的时间差异**
  - 使用 "delay" 参数时，API 调用时间与日志记录时间可能存在差异
  - 这是由于函数正在等待限流窗口所致，属于正常现象

- **合理设置限流参数**
  - 应根据交易所的实际限制设置参数
  - 预留一定余量，以避免触及交易所的硬性限制

#### 最佳实践

- **分级限流策略**
  - 针对不同类型的 API 设置不同的限流参数
  - 对重要的交易接口（CreateOrder、CancelOrder）设置更严格的限制
  - 对行情接口可适当放宽

- **结合实际业务**
  - 根据策略的实际调用频率设置限流参数
  - 监控实际调用情况，并动态调整限流参数

- **异常处理**
  - 妥善处理返回 null 的情况
  - 记录超限日志，以便后续分析与优化

- **测试验证**
  - 在模拟环境中充分测试限流配置
  - 验证在各种极端情况下的表现

- **持续监控**
  - 监控 API 调用频率及限流触发情况
  - 定期检查并优化限流配置

### 策略实盘间通信

#### 功能概述

策略实盘间通信功能允许不同的实盘策略之间进行数据共享与状态同步。通过频道机制，一个实盘可以将自身的状态数据广播给其他实盘，从而实现跨实盘、跨托管者、跨服务器的数据通信。

##### 核心概念

- **频道（Channel）**：每个实盘都拥有一个独立的频道，频道ID即为实盘ID

- **广播端**：使用```SetChannelData()```函数在频道上发布数据的实盘

- **订阅端**：使用```GetChannelData()```函数订阅其他实盘频道数据的实盘

- **状态覆盖**：频道上仅保存最新状态，新数据会覆盖旧数据，而非采用消息队列机制

##### 主要特性

- **非阻塞通信**：所有函数调用均为非阻塞式，不会影响策略主流程

- **跨平台支持**：可跨实盘、跨托管者、跨服务器进行数据传输

- **多频道订阅**：一个实盘可同时订阅多个不同实盘的频道

- **灵活的数据格式**：支持任何可JSON序列化的数据结构

##### 应用场景

- **主从策略协同**：主策略分析市场并广播交易信号，从策略接收信号并执行交易

- **多账户同步**：在多个交易账户之间同步交易信号与持仓信息

- **策略监控**：广播策略运行状态，由监控实盘订阅并进行展示或告警

- **数据共享**：共享行情分析、指标计算等结果，避免重复计算

#### 基本用法

##### 广播端示例 - 发布市场数据

```javascript
function main() {
    var updateId = 0
    var robotId = _G()  // 获取当前实盘 ID

    while(true) {
        if (!exchange.IO("status")) {
            Sleep(1000)
            continue
        }

        // 获取市场行情数据
        var ticker = exchange.GetTicker("rb888")
        if (!ticker) {
            Sleep(5000)
            continue
        }

        // 构造频道状态数据
        var channelState = {
            robotId: robotId,
            updateId: ++updateId,
            timestamp: Date.now(),
            symbol: "rb888",
            lastPrice: ticker.Last,
            volume: ticker.Volume,
            high: ticker.High,
            low: ticker.Low
        }

        // 向频道发布最新状态(覆盖旧状态)
        SetChannelData(channelState)

        // 显示当前频道状态
        LogStatus("频道广播端 [实盘 ID: " + robotId + "]\n" +
                  "更新 ID: #" + channelState.updateId + "\n" +
                  "时间: " + _D(channelState.timestamp) + "\n" +
                  "交易对: " + channelState.symbol + "\n" +
                  "最新价: $" + channelState.lastPrice.toFixed(2))

        Sleep(60000)  // 每分钟更新一次频道状态
    }
}
```

```python
def main():
    updateId = 0
    robotId = _G()  # 获取当前实盘 ID

    while True:
        if not exchange.IO("status"):
            Sleep(1000)
            continue

        # 获取市场行情数据
        ticker = exchange.GetTicker("rb888")
        if not ticker:
            Sleep(5000)
            continue

        # 构造频道状态数据
        channelState = {
            "robotId": robotId,
            "updateId": updateId + 1,
            "timestamp": time.time() * 1000,
            "symbol": "rb888",
            "lastPrice": ticker["Last"],
            "volume": ticker["Volume"],
            "high": ticker["High"],
            "low": ticker["Low"]
        }
        updateId += 1

        # 向频道发布最新状态(覆盖旧状态)
        SetChannelData(channelState)

        # 显示当前频道状态
        LogStatus("频道广播端 [实盘 ID: {}]\n".format(robotId) +
                  "更新 ID: #{}\n".format(channelState["updateId"]) +
                  "时间: {}\n".format(_D(channelState["timestamp"])) +
                  "最新价: ${:.2f}".format(channelState["lastPrice"]))

        Sleep(60000)  # 每分钟更新一次频道状态
```

```rust
fn main() {
    let mut updateId = 0;
    let robotId = _G!();  // 获取当前实盘 ID

    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(1000);
            continue;
        }

        // 获取市场行情数据
        let ticker = match exchange.GetTicker("rb888") {
            Ok(t) => t,
            Err(_) => {
                Sleep(5000);
                continue;
            }
        };

        // 构造频道状态数据
        updateId += 1;
        let timestamp = Unix() * 1000;
        let channelState = format!(
            r#"{{"robotId": {}, "updateId": {}, "timestamp": {}, "symbol": "rb888", "lastPrice": {}, "volume": {}, "high": {}, "low": {}}}"#,
            robotId, updateId, timestamp, ticker.Last, ticker.Volume, ticker.High, ticker.Low
        );

        // 向频道发布最新状态(覆盖旧状态)
        SetChannelData(&channelState);

        // 显示当前频道状态
        LogStatus!(format!(
            "频道广播端 [实盘 ID: {}]\n更新 ID: #{}\n时间: {}\n交易对: rb888\n最新价: ${:.2}",
            robotId, updateId, _D(timestamp), ticker.Last
        ));

        Sleep(60000);  // 每分钟更新一次频道状态
    }
}
```

##### 订阅端示例 - 订阅多个频道

```javascript
function main() {
    // 需要订阅的两个频道ID(根据实际情况修改)
    var channelId1 = "632799"  // 频道1的实盘ID
    var channelId2 = "632800"  // 频道2的实盘ID

    while(true) {
        // 订阅频道1的当前状态
        var state1 = GetChannelData(channelId1)

        // 订阅频道2的当前状态
        var state2 = GetChannelData(channelId2)

        // 构建状态显示
        var statusMsg = "频道订阅端 - 当前订阅状态\n\n"

        // 显示频道1状态
        statusMsg += "═══ 频道1 [" + channelId1 + "] ═══\n"
        if (state1 !== null) {
            statusMsg += "更新ID: #" + state1.updateId + "\n"
            statusMsg += "时间: " + _D(state1.timestamp) + "\n"
            statusMsg += "交易对: " + state1.symbol + "\n"
            statusMsg += "最新价: $" + state1.lastPrice.toFixed(2) + "\n"
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n"
        }

        statusMsg += "\n"

        // 显示频道2状态
        statusMsg += "═══ 频道2 [" + channelId2 + "] ═══\n"
        if (state2 !== null) {
            statusMsg += "更新ID: #" + state2.updateId + "\n"
            statusMsg += "时间: " + _D(state2.timestamp) + "\n"
            statusMsg += "最新价: $" + state2.lastPrice.toFixed(2) + "\n"
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n"
        }

        LogStatus(statusMsg)

        Sleep(5000)  // 每5秒订阅一次频道
    }
}
```

```python
def main():
    # 需要订阅的两个频道ID(根据实际情况修改)
    channelId1 = "632799"  # 频道1的实盘ID
    channelId2 = "632800"  # 频道2的实盘ID

    while True:
        # 订阅频道1的当前状态
        state1 = GetChannelData(channelId1)

        # 订阅频道2的当前状态
        state2 = GetChannelData(channelId2)

        # 构建状态显示
        statusMsg = "频道订阅端 - 当前订阅状态\n\n"

        # 显示频道1状态
        statusMsg += "═══ 频道1 [{}] ═══\n".format(channelId1)
        if state1 is not None:
            statusMsg += "更新ID: #{}\n".format(state1["updateId"])
            statusMsg += "时间: {}\n".format(_D(state1["timestamp"]))
            statusMsg += "最新价: ${:.2f}\n".format(state1["lastPrice"])
        else:
            statusMsg += "状态: 等待中... (首次调用返回 None)\n"

        statusMsg += "\n"

        # 显示频道2状态
        statusMsg += "═══ 频道2 [{}] ═══\n".format(channelId2)
        if state2 is not None:
            statusMsg += "更新ID: #{}\n".format(state2["updateId"])
            statusMsg += "时间: {}\n".format(_D(state2["timestamp"]))
            statusMsg += "最新价: ${:.2f}\n".format(state2["lastPrice"])
        else:
            statusMsg += "状态: 等待中... (首次调用返回 None)\n"

        LogStatus(statusMsg)

        Sleep(5000)  # 每5秒订阅一次频道
```

```rust
fn main() {
    // Rust 的 GetChannelData() 函数不接受频道 ID 参数，只能读取当前实盘自身频道
    // （即本实盘通过 SetChannelData() 发布）的最新数据，无法订阅其它实盘的频道
    loop {
        // 订阅频道的当前状态
        let state = GetChannelData();

        // 构建状态显示
        let mut statusMsg = String::from("频道订阅端 - 当前订阅状态\n\n");

        if !state.is_null() {
            statusMsg += &format!("更新ID: #{}\n", state["updateId"].as_i64().unwrap_or(0));
            statusMsg += &format!("时间: {}\n", _D(state["timestamp"].as_i64().unwrap_or(0)));
            statusMsg += &format!("交易对: {}\n", state["symbol"].as_str().unwrap_or(""));
            statusMsg += &format!("最新价: ${:.2}\n", state["lastPrice"].as_f64().unwrap_or(0.0));
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n";
        }

        LogStatus!(statusMsg);

        Sleep(5000);  // 每5秒订阅一次频道
    }
}
```

#### 实际应用场景

##### 场景1：主从策略协同交易

###### 主策略（信号广播端）

```javascript
function main() {
    var robotId = _G()
    Log("主策略启动，实盘ID:", robotId)

    while(true) {
        if (!exchange.IO("status")) {
            Sleep(1000)
            continue
        }

        // 分析市场行情，生成交易信号
        var records = exchange.GetRecords("rb888")
        if (!records || records.length < 20) {
            Sleep(5000)
            continue
        }

        // 简单的均线交叉策略
        var ma5 = TA.MA(records, 5)
        var ma20 = TA.MA(records, 20)
        var signal = "HOLD"

        if (ma5[ma5.length-1] > ma20[ma20.length-1] &&
            ma5[ma5.length-2] <= ma20[ma20.length-2]) {
            signal = "BUY"
        } else if (ma5[ma5.length-1] < ma20[ma20.length-1] &&
                   ma5[ma5.length-2] >= ma20[ma20.length-2]) {
            signal = "SELL"
        }

        // 广播交易信号
        var signalData = {
            timestamp: Date.now(),
            symbol: "rb888",
            signal: signal,
            price: records[records.length-1].Close,
            ma5: ma5[ma5.length-1],
            ma20: ma20[ma20.length-1]
        }

        SetChannelData(signalData)
        LogStatus("主策略 - 信号广播\n" +
                  "信号: " + signal + "\n" +
                  "价格: $" + signalData.price.toFixed(2) + "\n" +
                  "MA5: " + signalData.ma5.toFixed(2) + "\n" +
                  "MA20: " + signalData.ma20.toFixed(2))

        Sleep(60000)
    }
}
```

```python
def main():
    robotId = _G()
    Log("主策略启动，实盘ID:", robotId)

    while True:
        if not exchange.IO("status"):
            Sleep(1000)
            continue

        # 分析市场行情，生成交易信号
        records = exchange.GetRecords("rb888")
        if not records or len(records) < 20:
            Sleep(5000)
            continue

        # 简单的均线交叉策略
        ma5 = TA.MA(records, 5)
        ma20 = TA.MA(records, 20)
        signal = "HOLD"

        if ma5[-1] > ma20[-1] and ma5[-2] <= ma20[-2]:
            signal = "BUY"
        elif ma5[-1] < ma20[-1] and ma5[-2] >= ma20[-2]:
            signal = "SELL"

        # 广播交易信号
        signalData = {
            "timestamp": time.time() * 1000,
            "symbol": "rb888",
            "signal": signal,
            "price": records[-1]["Close"],
            "ma5": ma5[-1],
            "ma20": ma20[-1]
        }

        SetChannelData(signalData)
        LogStatus("主策略 - 信号广播\n" +
                  "信号: {}\n".format(signal) +
                  "价格: ${:.2f}\n".format(signalData["price"]) +
                  "MA5: {:.2f}\n".format(signalData["ma5"]) +
                  "MA20: {:.2f}".format(signalData["ma20"]))

        Sleep(60000)
```

```rust
fn main() {
    let robotId = _G!();
    Log!("主策略启动，实盘ID:", robotId);

    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(1000);
            continue;
        }

        // 分析市场行情，生成交易信号
        let records = match exchange.GetRecords("rb888", None, None) {
            Ok(r) => r,
            Err(_) => {
                Sleep(5000);
                continue;
            }
        };
        if records.len() < 20 {
            Sleep(5000);
            continue;
        }

        // 简单的均线交叉策略
        let ma5 = TA.MA(&records, 5);
        let ma20 = TA.MA(&records, 20);
        let mut signal = "HOLD";

        if ma5[ma5.len() - 1] > ma20[ma20.len() - 1] && ma5[ma5.len() - 2] <= ma20[ma20.len() - 2] {
            signal = "BUY";
        } else if ma5[ma5.len() - 1] < ma20[ma20.len() - 1] && ma5[ma5.len() - 2] >= ma20[ma20.len() - 2] {
            signal = "SELL";
        }

        // 广播交易信号
        let price = records[records.len() - 1].Close;
        let signalData = format!(
            r#"{{"timestamp": {}, "symbol": "rb888", "signal": "{}", "price": {}, "ma5": {}, "ma20": {}}}"#,
            Unix() * 1000, signal, price, ma5[ma5.len() - 1], ma20[ma20.len() - 1]
        );

        SetChannelData(&signalData);
        LogStatus!(format!(
            "主策略 - 信号广播\n信号: {}\n价格: ${:.2}\nMA5: {:.2}\nMA20: {:.2}",
            signal, price, ma5[ma5.len() - 1], ma20[ma20.len() - 1]
        ));

        Sleep(60000);
    }
}
```

#### 实际应用场景

##### 场景1：主从策略协同交易

###### 从策略（信号接收执行端）

```javascript
function main() {
    var masterRobotId = "632799"  // 主策略的实盘ID
    var lastSignal = null

    Log("从策略启动，订阅主策略:", masterRobotId)

    while(true) {
        // 获取主策略的信号
        var signalData = GetChannelData(masterRobotId)

        if (signalData === null) {
            LogStatus("等待主策略信号...")
            Sleep(5000)
            continue
        }

        // 检查是否有新信号
        if (lastSignal !== signalData.signal) {
            Log("收到新信号:", signalData.signal, "价格:", signalData.price)

            // 执行交易
            if (signalData.signal === "BUY") {
                var ticker = exchange.GetTicker(signalData.symbol)
                if (ticker) {
                    exchange.Buy(ticker.Last, 0.01)
                    Log("执行买入，价格:", ticker.Last)
                }
            } else if (signalData.signal === "SELL") {
                var ticker = exchange.GetTicker(signalData.symbol)
                if (ticker) {
                    exchange.Sell(ticker.Last, 0.01)
                    Log("执行卖出，价格:", ticker.Last)
                }
            }

            lastSignal = signalData.signal
        }

        LogStatus("从策略 - 跟随主策略\n" +
                  "当前信号: " + signalData.signal + "\n" +
                  "信号价格: $" + signalData.price.toFixed(2) + "\n" +
                  "信号时间: " + _D(signalData.timestamp))

        Sleep(5000)
    }
}
```

```python
def main():
    masterRobotId = "632799"  # 主策略的实盘ID
    lastSignal = None

    Log("从策略启动，订阅主策略:", masterRobotId)

    while True:
        # 获取主策略的信号
        signalData = GetChannelData(masterRobotId)

        if signalData is None:
            LogStatus("等待主策略信号...")
            Sleep(5000)
            continue

        # 检查是否有新信号
        if lastSignal != signalData["signal"]:
            Log("收到新信号:", signalData["signal"], "价格:", signalData["price"])

            # 执行交易
            if signalData["signal"] == "BUY":
                ticker = exchange.GetTicker(signalData["symbol"])
                if ticker:
                    exchange.Buy(ticker["Last"], 0.01)
                    Log("执行买入，价格:", ticker["Last"])
            elif signalData["signal"] == "SELL":
                ticker = exchange.GetTicker(signalData["symbol"])
                if ticker:
                    exchange.Sell(ticker["Last"], 0.01)
                    Log("执行卖出，价格:", ticker["Last"])

            lastSignal = signalData["signal"]

        LogStatus("从策略 - 跟随主策略\n" +
                  "当前信号: {}\n".format(signalData["signal"]) +
                  "信号价格: ${:.2f}\n".format(signalData["price"]) +
                  "信号时间: {}".format(_D(signalData["timestamp"])))

        Sleep(5000)
```

```rust
fn main() {
    // Rust 的 GetChannelData() 函数不接受频道 ID 参数，只能读取当前实盘自身频道
    // （即本实盘通过 SetChannelData() 发布）的最新数据，无法订阅其他实盘的频道
    // 这里以读取本实盘频道上的信号数据为例，演示信号接收执行逻辑
    let mut lastSignal = String::new();

    Log!("从策略启动，订阅频道信号");

    loop {
        // 获取频道上的信号
        let signalData = GetChannelData();

        if signalData.is_null() {
            LogStatus!("等待信号...");
            Sleep(5000);
            continue;
        }

        let signal = signalData["signal"].as_str().unwrap_or("").to_string();
        let symbol = signalData["symbol"].as_str().unwrap_or("").to_string();
        let price = signalData["price"].as_f64().unwrap_or(0.0);

        // 检查是否有新信号
        if lastSignal != signal {
            Log!("收到新信号:", signal, "价格:", price);

            // 执行交易
            if signal == "BUY" {
                if let Ok(ticker) = exchange.GetTicker(symbol.as_str()) {
                    let _ = exchange.Buy(ticker.Last, 0.01);
                    Log!("执行买入，价格:", ticker.Last);
                }
            } else if signal == "SELL" {
                if let Ok(ticker) = exchange.GetTicker(symbol.as_str()) {
                    let _ = exchange.Sell(ticker.Last, 0.01);
                    Log!("执行卖出，价格:", ticker.Last);
                }
            }

            lastSignal = signal.clone();
        }

        LogStatus!(format!(
            "从策略 - 跟随信号\n当前信号: {}\n信号价格: ${:.2}\n信号时间: {}",
            signal, price, _D(signalData["timestamp"].as_i64().unwrap_or(0))
        ));

        Sleep(5000);
    }
}
```

##### 场景2：多策略状态监控

###### 监控策略

```javascript
function main() {
    // 需要监控的策略实盘ID列表
    var monitorList = ["632799", "632800", "632801"]

    while(true) {
        var table = {
            type: "table",
            title: "策略运行状态监控",
            cols: ["实盘ID", "状态", "最后更新", "交易对", "当前价格", "盈亏"],
            rows: []
        }

        for (var i = 0; i < monitorList.length; i++) {
            var robotId = monitorList[i]
            var data = GetChannelData(robotId)

            if (data !== null) {
                var updateTime = _D(data.timestamp)
                var timeDiff = Date.now() - data.timestamp
                var status = timeDiff < 120000 ? "运行中" : "异常"

                table.rows.push([
                    robotId,
                    status,
                    updateTime,
                    data.symbol || "-",
                    data.lastPrice ? "$" + data.lastPrice.toFixed(2) : "-",
                    data.profit ? data.profit.toFixed(2) + "%" : "-"
                ])
            } else {
                table.rows.push([
                    robotId,
                    "等待数据",
                    "-",
                    "-",
                    "-",
                    "-"
                ])
            }
        }

        LogStatus("`" + JSON.stringify(table) + "`")
        Sleep(10000)
    }
}
```

```python
def main():
    # 需要监控的策略实盘ID列表
    monitorList = ["632799", "632800", "632801"]

    while True:
        table = {
            "type": "table",
            "title": "策略运行状态监控",
            "cols": ["实盘ID", "状态", "最后更新", "交易对", "当前价格", "盈亏"],
            "rows": []
        }

        for robotId in monitorList:
            data = GetChannelData(robotId)

            if data is not None:
                updateTime = _D(data["timestamp"])
                timeDiff = time.time() * 1000 - data["timestamp"]
                status = "运行中" if timeDiff < 120000 else "异常"

                table["rows"].append([
                    robotId,
                    status,
                    updateTime,
                    data.get("symbol", "-"),
                    "${:.2f}".format(data["lastPrice"]) if "lastPrice" in data else "-",
                    "{:.2f}%".format(data["profit"]) if "profit" in data else "-"
                ])
            else:
                table["rows"].append([
                    robotId,
                    "等待数据",
                    "-",
                    "-",
                    "-",
                    "-"
                ])

        LogStatus("`" + json.dumps(table) + "`")
        Sleep(10000)
```

```rust
fn main() {
    // Rust 的 GetChannelData() 不接受频道 ID 参数，只能读取本实盘自身频道的最新数据，
    // 无法像 JavaScript/Python 那样传入实盘ID列表监控多个其它实盘，这里以监控本实盘自身频道状态为例
    let robotId = _G!();

    loop {
        let data = GetChannelData();

        let row = if !data.is_null() {
            let timestamp = data["timestamp"].as_i64().unwrap_or(0);
            let updateTime = _D(timestamp);
            let timeDiff = Unix() * 1000 - timestamp;
            let status = if timeDiff < 120000 { "运行中" } else { "异常" };

            format!(
                r#"["{}", "{}", "{}", "{}", "${:.2}", "-"]"#,
                robotId, status, updateTime,
                data["symbol"].as_str().unwrap_or("-"),
                data["lastPrice"].as_f64().unwrap_or(0.0)
            )
        } else {
            format!(r#"["{}", "等待数据", "-", "-", "-", "-"]"#, robotId)
        };

        let table = format!(
            r#"{{"type": "table", "title": "策略运行状态监控", "cols": ["实盘ID", "状态", "最后更新", "交易对", "当前价格", "盈亏"], "rows": [{}]}}"#,
            row
        );

        LogStatus!(format!("`{}`", table));
        Sleep(10000);
    }
}
```

#### API函数说明

##### SetChannelData(data)

**功能**：在频道上发布最新的状态数据

###### 参数

- data：需要发布的数据，可以是任何支持JSON序列化的数据结构

**返回值**：无

###### 特性

- 非阻塞调用

- 覆盖上一次发布的数据，不累积历史记录

- 自动使用当前实盘ID作为频道ID

###### 数据长度限制

- JSON序列化后不得超过1024字节

- 建议仅传输必要的状态信息

**详细文档**：`SetChannelData`

##### GetChannelData(robotId)

**功能**：订阅指定实盘的频道数据

###### 参数

- robotId：要订阅的实盘ID（字符串或数字）

###### 返回值

- 首次调用返回null，需要重试

- 订阅成功后返回该频道的最新数据

###### 特性

- 非阻塞调用

- 支持同时订阅多个频道

- 支持订阅自身的频道

**详细文档**：`GetChannelData`

#### 注意事项

- **首次调用返回null**：```GetChannelData()```函数首次调用时会返回```null```，这是正常现象，表示数据尚未同步完成，需要重试等待。建议在代码中对返回值进行null判断。

- **数据覆盖机制**：频道上仅保存最新的状态数据，调用```SetChannelData()```会覆盖之前发布的数据。若需要保存历史数据，应在订阅端自行记录。

- **非阻塞特性**：所有频道通信函数均为非阻塞调用，不会影响策略主流程的执行。但这也意味着无法保证数据的实时性。

- **数据大小限制**：传入SetChannelData的数据在JSON序列化后不得超过1024字节。应仅传输必要的状态信息，如交易信号、价格、持仓等关键数据，避免传输完整的K线数组或大量历史数据。

- **实盘环境限制**：频道通信功能主要适用于实盘环境，在回测系统中可能受限或不可用。

- **实盘ID获取**：可以通过```_G()```函数获取当前实盘ID，也可以在平台界面中查看实盘ID。

- **安全性考虑**：频道数据可能被其他具有权限的实盘订阅，请勿在频道中传输敏感信息（如API密钥等）。

#### 最佳实践

- **合理的更新频率**：根据实际需求设置数据更新频率，避免过于频繁的更新造成资源浪费。

- **数据结构设计**：设计清晰的数据结构，并包含必要的元数据（如时间戳、版本号等），便于订阅端处理。

- **错误处理**：订阅端应处理null返回值，发布端应确保数据格式正确。

- **状态版本控制**：在数据中包含版本号或更新ID，帮助订阅端判断是否存在新数据。

- **监控与告警**：对于关键的通信链路，建议实现超时监控和告警机制。

- **测试验证**：在正式使用前，先在测试环境中验证频道通信的稳定性和延迟。

- **文档记录**：记录频道数据格式与通信协议，便于后续维护和多人协作。

See also: `SetChannelData`; `GetChannelData`; `_G`

### JavaScript多线程

优宽量化交易平台从系统底层真正支持```JavaScript```语言策略的多线程功能，实现了以下对象：

| 对象 | 说明 | 备注 |
| - | - | - |
| threading | 多线程全局对象 | 成员函数：```Thread```、```getThread```、```mainThread```等。 |
| Thread | 线程对象 | 成员函数：```peekMessage```、```postMessage```、```join```等。 |
| ThreadLock | 线程锁对象 | 成员函数：```acquire```、```release```。可作为线程执行函数的参数传入线程环境。 |
| ThreadEvent | 事件对象 | 成员函数：```set```、```clear```、```wait```、```isSet```。可作为线程执行函数的参数传入线程环境。 |
| ThreadCondition | 条件对象 | 成员函数：```notify```、```notifyAll```、```wait```、```acquire```、```release```。可作为线程执行函数的参数传入线程环境。 |
| ThreadDict | 字典对象 | 成员函数：```get```、```set```。可作为线程执行函数的参数传入线程环境。 |

优宽量化交易平台语法手册：`JavaScript多线程`

### TA指标函数

| 函数名称 | 简介 |
| - | - |
| `TA.MACD`           | 计算指数平滑异同移动平均线指标 |
| `TA.KDJ`             | 计算随机指标 |
| `TA.RSI`             | 计算相对强弱指标 |
| `TA.ATR`             | 计算真实波动幅度均值指标 |
| `TA.OBV`             | 计算能量潮指标 |
| `TA.MA`               | 计算移动平均线指标 |
| `TA.EMA`             | 计算指数移动平均线指标 |
| `TA.BOLL`           | 计算布林带指标 |
| `TA.Alligator` | 计算鳄鱼线指标 |
| `TA.CMF`             | 计算蔡金资金流量指标 |
| `TA.Highest`     | 计算指定周期内的最高价 |
| `TA.Lowest`       | 计算指定周期内的最低价 |
| `TA.SMA`             | 计算简单移动平均线指标 |

### talib指标函数

talib指标库包含众多技术分析指标，例如：`talib.CDL2CROWS`。详细信息请参阅语法手册。

## 模板类库

优宽量化交易平台中可复用的代码模块，属于策略代码的一种类别。优宽量化交易平台支持模板类库功能的编程语言包括：```JavaScript```、```Python```、```Rust```。创建策略时，如果将类别设置为模板类库，系统会在当前登录账号的策略库中创建一个模板类库。创建完成后，该类别无法再修改为普通策略。

![创建模板类库页面](https://www.youquant.com/upload/asset/17705260976fb49af4a33.png)

### 模板类库的导出函数

导出函数是模板类库的接口函数，可被引用该模板类库的策略调用。

不同编程语言的模板类库编写格式有所不同，以下是导出函数在模板类库中声明和实现的示例代码：

```javascript
/*
-- 策略引用该模板以后直接用 $.Test() 调用此方法
-- main 函数在策略中不会触发, 只做为模板调试的入口
*/
$.Test = function() {
    Log('Test')
}

function main() {
    $.Test()
}
```

```python
def Test():
    Log("template call")

# 导出Test函数, 主策略可以通过ext.Test()调用
ext.Test = Test
```

```rust
// 策略引用该模板以后直接用 ext::Test() 调用此函数
// 供策略调用的函数必须声明为 pub
pub fn Test() {
    Log!("template call");
}
```

### 模板类库的参数

模板类库可以设置自己的界面参数，这些参数在模板类库代码中以全局变量的形式使用。

例如，我们设置了一个模板类库的参数：

![模板参数](https://www.youquant.com/upload/asset/1778f550b85e6a1cac08e.png)

| 策略代码中参数的变量名 | 策略界面上显示的参数名称 | 类型 | 默认值 |
| - | - | - | - |
| param1 | 模板参数1 | 数字型（number） | 99 |

用于测试```param1```参数的模板类库代码：

```javascript
$.SetParam1 = function(p1) {
    param1 = p1
}

$.GetParam1 = function() {
    Log("param1:", param1)
    return param1
}
```

```python
def SetParam1(p1):
    global param1
    param1 = p1

def GetParam1():
    Log("param1:", param1)
    return param1

ext.SetParam1 = SetParam1
ext.GetParam1 = GetParam1
```

引用上述模板类库示例的策略代码，使用模板类库的导出函数获取参数```param1```并修改参数```param1```。

```javascript
function main () {
    Log("调用$.GetParam1:", $.GetParam1())
    Log("调用$.SetParam1:", "#FF0000")
    $.SetParam1(20)
    Log("调用$.GetParam1:", $.GetParam1())
}
```

```python
def main():
    Log("调用ext.GetParam1:", ext.GetParam1())
    Log("调用ext.SetParam1:", "#FF0000")
    ext.SetParam1(20)
    Log("调用ext.GetParam1:", ext.GetParam1())
```

### 引用模板类库

策略引用模板类库时，需要当前登录的优宽量化交易平台账号的策略库中有可用的模板类库。在[策略编辑页面](https://www.youquant.com/m/add-strategy)的模板栏中勾选需要引用的模板，保存策略后即可完成引用。

![模板引用截图](https://www.youquant.com/upload/asset/177aae7afb670c730ea17.png)

## 策略参数

策略界面上设置的策略参数在策略代码中以全局变量形式体现。```JavaScript```语言、```My语言```策略代码中可以直接访问策略界面上设置的参数数值或修改参数。```Python```策略的函数中修改全局变量、策略界面参数时需要使用```global```关键字。```PINE```语言使用```input()```函数创建界面参数。

![策略参数设置界面](https://www.youquant.com/upload/asset/17865cf1878f57595ddea.png)

### 界面参数种类

| 变量（命名举例） | 描述 | 类型 | 默认值（说明） | 组件配置（说明） | 备注 |
| - | - | - | - | - | - |
| pNum | 参数pNum的描述 | 数字型（number） | 举例：设置默认值为100 | 用于设置当前参数绑定的界面控件：组件类型、最小值、最大值、分组、过滤器等 | 参数pNum的备注，pNum的值为数值类型 |
| pBool | 参数pBool的描述 | 布尔型（true/false） | 使用开关控件设置默认值，不具备选填控件 | 同上 | 参数pBool的备注，pBool的值为布尔类型 |
| pStr | 参数pStr的描述 | 字符串（string） | 举例：设置默认值为abc | 同上 | 参数pStr的备注，pStr的值为字符串类型 |
| pCombox | 参数pCombox的描述 | 下拉框（selected） | 设置选项中的某一个或多个选项 | 同上 | 参数pCombox的备注，pCombox的值可能有多种形式 |
| pSecretStr | 参数pSecretStr的描述 | 加密串（string） | 举例：设置默认值为xyz | 同上 | 参数pSecretStr的备注，pSecretStr的值为字符串类型 |

界面参数在策略编辑页面代码编辑区下方的策略参数区进行设置，需要注意以下几点：
1、参数设置的默认值选项中，「选填」控件默认为选填状态，可以更改该控件的状态，将当前参数设置为必填。设置参数默认值为必填后，如果策略在回测或实盘时未设置该参数，则无法进行回测或启动实盘。
2、界面参数在策略代码中的变量名不应设置为当前编程语言的保留字（关键字）。
3、在回测或实盘界面，将鼠标悬停在参数绑定的控件上时，会显示设置的参数备注信息。
4、参数的「描述」即为参数绑定控件的显示名称。
5、参数的「变量」即上表中的：```pNum```、```pBool```、```pStr```、```pCombox```、```pSecretStr```。在策略代码中以全局变量形式存在，因此可以在代码中修改策略参数。
6、对于「加密串」和「字符串」类型的参数，输入默认值时无需添加引号，所有输入均作为字符串处理。「加密串」参数的使用方式与「字符串」参数相同，加密字符串会被加密传输，不会以明文形式发送。
7、「字符串」类型的参数如果设置为「选填」，当参数绑定的控件中未填写参数时，参数变量的值为**空字符串**；
  同理，「数字型」参数的值为**空值**；
  同理，「下拉框」参数的值为**空值**；
  同理，「加密串」参数的值为**空值**。
8、对于下拉框类型的界面参数，例如变量名为```pCombox```。在「组件配置」中未开启「支持多选」时，pCombox的值为当前选中选项的索引或具体数据（给选项绑定数据时）。
  如果开启了「支持多选」，pCombox的值为一个数组，包含所有当前选中选项的索引或具体数据（给选项绑定数据时）。

### 参数组件配置

策略界面参数的「组件配置」选项用于设置平台上5种参数类型对应的控件，增强功能并简化设计。

5种界面参数支持的组件类型：
- 数字型（number）参数
  支持的组件类型：输入框控件（默认）、时间选择器控件、滑动输入条控件。
- 布尔型（true/false）参数
  仅支持开关控件（默认）。
- 字符串（string）参数
  支持的组件类型：输入框控件（默认）、文本框控件、时间选择器控件、颜色选择器控件、交易代码。
- 下拉框（selected）参数
  支持的组件类型：下拉框控件（默认）、分段控制器控件、交易代码。
- 加密串（string）参数
  仅支持加密输入框控件（默认）。

除了设置界面参数对应的控件类型外，还可以设置界面参数的分组和过滤。
- 分组
  在组件配置的「分组」输入框中，可以输入一个标签名称，将若干个策略界面参数划分到同一个分组标签中（替代平台旧功能「策略分组」）。
- 过滤器
  在组件配置的「过滤器」输入框中，可以输入过滤判定的表达式，控制界面参数是否生效（替代平台旧功能「参数依赖」）。
  过滤器默认为空，不进行任何参数条件过滤；可以设置：```a > b```、```a == 1```、```a```、```!a```、```a >= 1 && a <= 10```、```a > b```等。当过滤器条件为真时，当前参数可用。
  - 当某个参数设置了过滤器：```a == 1```时，该参数的可用性依赖于参数```a```的取值。当参数```a```等于1时该参数可用，否则该参数不可用。
  - 当某个参数设置了过滤器：```a >= 1 && a <= 10```时，表示过滤条件为：a大于等于1且a小于等于10。符合此条件时参数可用，否则参数不可用。
  - 当某个参数设置了过滤器：```!a```时，表示过滤条件为：非a；a可以是布尔值，也可以是数值（!0表示真值）。

### 保存参数设置

- 回测系统中的参数保存
  在回测时，如果希望保存策略参数，可以在修改策略参数后点击「保存回测设置」按钮，具体可参考回测系统`「保存回测设置」`。

  | 变量 | 描述 | 类型 | 默认值 |
  | - | - | - | - |
  |number |数值类型 |数字型（number） |1 |
  |string |字符串 |字符串（string） |Hello youquant |
  |combox |下拉框 |下拉框（selected） |1\|2\|3|
  |bool |布尔值 |布尔型（true/false） |true |
  |numberA@isShowA |数值A |数字型（number） |2 |
  |isShowA |是否显示 numberA 参数 |布尔型（true/false） |false |

  设置完成后，策略参数将以代码形式保存在策略中，例如：

  ```javascript
  /*backtest
  start: 2020-02-29 00:00:00
  end: 2020-03-29 00:00:00
  period: 1d
  args: [["number",2],["string","Hello youquant"],["combox",2],["bool",false],["numberA@isShowA",666],["isShowA",true]]
  */
  ```

  ```python
  '''backtest
  start: 2020-02-29 00:00:00
  end: 2020-03-29 00:00:00
  period: 1d
  args: [["number",2],["string","Hello youquant"],["combox",2],["bool",false],["numberA@isShowA",666],["isShowA",true]]
  '''
  ```

  ```rust
  /*backtest
  start: 2020-02-29 00:00:00
  end: 2020-03-29 00:00:00
  period: 1d
  args: [["number",2],["string","Hello youquant"],["combox",2],["bool",false],["numberA@isShowA",666],["isShowA",true]]
  */
  ```
- 实盘参数导入导出
  运行实盘时，如需保存实盘配置的参数数据，可以在策略实盘页面点击「参数设置」选项，再点击「导出参数」按钮，导出的策略参数将以```json```文件保存。
  导出的策略参数配置也可以再次导入实盘，点击「导入参数」按钮即可将已保存的策略实盘参数导入到当前实盘，导入后点击「更新参数」按钮即可保存生效。

## 交互控件

```JavaScript```、```Python```、```Rust```、My语言策略均可设计交互控件。策略的交互控件用于在策略实盘运行时向运行中的策略程序发送交互指令。对于```JavaScript```、```Python```、```Rust```语言类型的策略，可在策略代码中使用`GetCommand()`函数获取交互控件产生的消息。

![交互控件](https://www.youquant.com/upload/asset/177160d0cc33c15eb935d.png)

在策略中编写好处理交互控件消息的代码后，实盘运行时即可通过交互控件实现（不限于）以下功能：

- 手动平掉策略持仓。

- 动态修改策略参数，无需重启策略实盘。

- 切换策略逻辑。

- 触发打印调试信息或数据，用于测试特定功能。

### 交互控件种类

| 变量（命名举例） | 描述 | 类型 | 默认值（说明） | 组件配置（说明） | 备注 |
| - | - | - | - | - | - |
| cmdNum | 交互控件cmdNum的描述 | 数字型（number） | 默认值选填，可留空 | 用于设置当前交互项绑定的界面控件：组件类型、最小值、最大值、分组等 | 交互控件cmdNum的备注 |
| cmdBool | 交互控件cmdBool的描述 | 布尔型（true/false） | 默认值必填，开启或关闭 | 同上 | 交互控件cmdBool的备注 |
| cmdStr | 交互控件cmdStr的描述 | 字符串（string） | 默认值选填，可留空 | 同上 | 交互控件cmdStr的备注 |
| cmdCombox | 交互控件cmdCombox的描述 | 下拉框（selected） | 默认值选填，可留空 | 同上 | 交互控件cmdCombox的备注 |
| cmdBtn | 交互控件cmdBtn的描述 | 按钮（button） | 按钮控件不绑定输入项 | 同上 | 交互控件cmdBtn的备注 |

交互控件触发后发送给策略的消息（字符串）：
- 数字型
  在交互控件```cmdNum```的输入框中输入交互数据：```123```后，点击交互控件cmdNum的按钮。策略程序中的```GetCommand()```函数将收到消息：```cmdNum:123```。
- 布尔型
  在交互控件```cmdBool```的开关控件上设置为打开，点击交互控件cmdBool的按钮。策略程序中的```GetCommand()```函数将收到消息：```cmdBool:true```。
- 字符串
  在交互控件```cmdStr```的输入框中输入交互数据：```abc```后，点击交互控件cmdStr的按钮。策略程序中的```GetCommand()```函数将收到消息：```cmdStr:abc```。
- 下拉框
  在交互控件```cmdCombox```的下拉框中选中第二个选项后，点击交互控件cmdCombox的按钮。策略程序中的```GetCommand()```函数将收到消息：```cmdCombox:1```，其中1表示选中选项的索引，第一个选项索引为0，第二个选项索引为1。
- 按钮
  点击交互控件```cmdBtn```的按钮。策略程序中的```GetCommand()```函数将收到消息：```cmdBtn```。

交互控件的应用：动态修改策略参数
例如，策略有一个参数为symbol，在策略界面上添加的策略参数也是全局变量，因此这里使用代码中的全局变量作为演示。

```javascript
// 策略参数
var symbol = "rb888"

function main() {
    while (true) {
        var cmd = GetCommand()
        if (cmd) {
            var arr = cmd.split(":")
            if (arr.length == 2 && arr[0] == "changeSymbol") {
                // 检测到 changeSymbol 控件触发，就会执行参数更新操作
                Log("修改symbol参数为：", arr[1])
                symbol = arr[1]
            }
        }

        LogStatus(_D(), "，当前的symbol参数值为：", symbol)
        Sleep(3000)
    }
}
```

设置交互控件：

/upload/asset/1779c77f3bf7059d3c179.png

### 交互控件组件配置

策略交互控件的「组件配置」选项用于设置平台上5种交互控件类型对应的控件，增强功能并简化设计。

5种交互控件支持的组件类型：
- 数字型（number）交互控件
  支持的组件类型：输入框控件（默认）、时间选择器控件、滑动输入条控件。
- 布尔型（true/false）交互控件
  仅支持开关控件（默认）。
- 字符串（string）交互控件
  支持的组件类型：输入框控件（默认）、文本框控件、时间选择器控件、颜色选择器控件、交易代码选择器。
- 下拉框（selected）交互控件
  支持的组件类型：下拉框控件（默认）、分段控制器控件、交易代码选择器。
- 按钮（button）交互控件
  仅支持按钮控件（默认），无输入项控件。

交互控件与界面参数设置相同，均可进行分组。组件配置中提供了分组设置功能。
- 分组
  在组件配置的「分组」输入框中，可以输入标签名称，将多个策略交互控件划分到同一分组标签下（此功能替代平台原有的「交互控件分组」功能）。

### 状态栏中的交互控件

除了在「策略交互」栏中设计交互控件，还可以在策略状态栏中设计交互控件。目前支持的交互控件类型仅有按钮，可以参考`「语法手册」中LogStatus函数章节`。

状态栏中的按钮控件可以分为：
- 普通按钮控件
  数据结构示例：
  ```json
  {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
  ```
- 带单个输入数据的按钮控件
  使用```input```属性设置输入控件选项，数据结构示例：

  ```json
  {"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}
  ```

  ```json
  {
      "type": "button",
      "cmd": "test1",
      "name": "test1",
      "input": {
          "type": "selected",
          "name": "selected",
          "label": "下拉框",
          "description": "description",
          "default": 100,
          "settings": {
              "multiple": true,
              "customizable": true,
              "options":[{"name": "A", "value": 100}, {"name": "B", "value": 200}]
          }
      },
  }
  ```
- 带一组输入数据的按钮控件
  使用```group```属性设置一组输入控件的选项，数据结构示例：
  ```json
  {
      "type": "button",
      "cmd": "open",
      "name": "开仓",
      "group": [
          {"name": "orderType", "description": "下单方式|order type", "type": "selected", "defValue": "市价单|挂单"},
          {"name": "tradePrice@orderType==1", "description": "交易价格|trade price", "type": "number", "defValue": 100},
          {"name": "orderAmount", "description": "委托数量|order amount", "type": "string", "defValue": 100},
          {"name": "boolean", "description": "是/否|boolean", "type": "boolean", "defValue": true}
      ]
  }
  ```

  ```json
  {
      "type": "button",
      "cmd": "test2",
      "name": "test2",
      "group": [{
          "type": "selected",
          "name": "selected",
          "label": "下拉框",
          "description": "description",
          "default": 200,
          "group": "group1",
          "settings": {
              "multiple": true,
              "options":[{"name": "A", "value": 100}, {"name": "B", "value": 200}]
          }
      }, {
          "type": "string",
          "name": "string",
          "label": "输入框",
          "description": "description",
          "default": "ABC",
          "group": "group1"
      }],
  }
  ```

将这些按钮控件JSON数据编码为JSON字符串，然后使用``` ` ```字符包裹，在状态栏输出。以JavaScript语言为例：

```javascript
function main() {
    var btn = {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
    LogStatus("`" + JSON.stringify(btn) + "`")
}
```

这些按钮控件也可以写入状态栏表格中，详细示例请查看`语法手册`。

```input```字段结构与```group```字段中单个控件结构一致，以下为详细说明：

```desc
{
    "type": "selected",     // 控件类型（必需字段），支持设置为：number, string, selected, boolean
    "name": "test",         // 名称（在group中使用时为必需字段）
    "label": "topic",       // 标题（必需字段）
    "description": "desc",  // 组件的提示信息
    "default": 1,           // 默认值；当前JSON结构中如果不设置settings字段，兼容defValue，可以用defValue代替default
    "filter": "a>1",        // 选择器，不设置该字段表示不过滤（显示控件）；设置该字段时，当表达式为真时不过滤（显示控件），当表达式为假时过滤（不显示控件）
                            // 对于选择器，以当前示例中表达式a>1为例，a指的是type=button的结构中group字段下name为a的控件值，根据此数值判断是否过滤
    "group": "group1",      // 分组
    "settings": { ... },    // 组件配置
}
```

组件配置```settings```各字段详细说明：
- ```settings.required```：是否必填。
- ```settings.disabled```：是否禁用。
- ```settings.min```：```type=number```时有效，表示最小值或字符串最小长度。
- ```settings.max```：```type=number```时有效，表示最大值或字符串最大长度。
- ```settings.step```：```type=number```，```render=slider```时有效，表示步长。
- ```settings.multiple```：```type=selected```时有效，表示支持多选。
- ```settings.customizable```：```type=selected```时有效，表示支持自定义；用户可以直接在下拉框控件中编辑添加新选项，如果选中新编辑的选项，在触发交互时使用该选项的名称而不是选项代表的值。
- ```settings.options```：```type=selected```时有效，表示选择器的选项数据格式：```["选项1"，"选项2"]```、```[{'name':'xxx','value':0}, {'name':'xxx','value':1}]```。
- ```settings.render```：渲染组件类型。
  ```type=number```时，```settings.render```不设置（默认数字输入框），可选：```slider```（滑动条）、```date```（时间选择器返回时间戳）。
  ```type=string```时，```settings.render```不设置（默认单行输入框），可选：```textarea```（多行输入）、```date```（时间选择器返回yyyy-MM-dd hh:mm:ss）、```color```（颜色选择器返回#FF00FF）。
  ```type=selected```时，```settings.render```不设置（默认下拉框），可选：```segment```（分段选择器）。
  ```type=boolean```时，目前只有默认复选框。

支持双语设置，例如：```'选项｜options'```文本内容会根据当前语言环境适配；以```group```字段中单个控件为例，完整示例：

```json
{
    type:'selected',
    name:'test',
    label:'选项｜options',
    description:'描述｜description',
    default:0,                            // 这里default默认值设置为0，表示{name:'xxx|yyy',value:0}选项中的value值
    filter:'a>1&&a<10',
    group:'分组|group',
    settings:{
        multiple:true,
        customizable:true,
        options:[{name:'xxx|yyy',value:0}]
    }
}
```

#### 状态栏展示组件

除了文字、表格和按钮，`LogStatus`还可以直接传带 `type` 的对象，状态栏按类型显示成组件：`grid`、`tabs` 负责布局，`kpi`（指标卡）、`stat`（键值列表）、`chart`（折线、柱状、面积图）、`sparkline`、`gauge`、`progress`、`pie`、`histogram`、`heatmap`、`calendar`、`timeline`、`markdown`、`alert`、`badge` 负责展示。组件只用于展示，可以和按钮、表格放进同一个 `grid`：

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var btn = {type: "button", name: "平仓|Close", cmd: "close"}
    while (true) {
        var ticker = exchange.GetTicker()
        if (ticker) {
            LogStatus({type: "grid", cols: 2, items: [
                {type: "kpi", title: "最新价", value: ticker.Last},
                btn   // 按钮放进 grid 时不用加反引号
            ]})
        }
        var cmd = GetCommand()
        if (cmd) {
            Log("收到命令：", cmd)
        }
        Sleep(1000)
    }
}
```

各组件的字段与三种语言的示例见`状态栏组件`，直接传对象、反引号、多个参数的输入写法见`LogStatus`。

## 商品期货

使用传统商品期货API时，策略启动后须先与期货公司前置服务器建立连接并通过账户登录验证（可根据```exchange.IO("status")```函数的返回值判断登录状态），再调用行情、交易等接口与期货公司前置服务器通信。

参见：`exchange.IO(...)函数`。交易模式为「模拟交易」的账户也须登录柜台，详见`模拟交易`。
```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }

    exchange.GetAccount()
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)

    exchange.GetAccount()
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }

    exchange.GetAccount().unwrap();
}
```

- 商品期货交易中```exchange.Buy(Price, Amount)```，```exchange.Sell(Price, Amount)```，```exchange.CancelOrder(Id)```的用法与现货交易的区别：
  调用```exchange.Buy(Price, Amount)```或```exchange.Sell(Price, Amount)```前须先调用```exchange.SetDirection(Direction)```设置下单方向。

  ```javascript
  function main() {
      while (!exchange.IO("status")) {
          LogStatus("正在等待与交易服务器连接, " + new Date())
          Sleep(1000)
      }

      // 设置合约
      exchange.SetContractType("MA888")
      // 设置为开空头仓位，调用exchange.Sell(...)函数下单开空头仓位
      exchange.SetDirection("sell")
      var id = exchange.Sell(1000, 2)
      exchange.CancelOrder(id)
  }
  ```

  ```python
  def main():
      while not exchange.IO("status"):
          LogStatus("正在等待与交易服务器连接, " + _D())
          Sleep(1000)
      exchange.SetContractType("MA888")
      exchange.SetDirection("sell")
      id = exchange.Sell(1000, 2)
      exchange.CancelOrder(id)
  ```

  ```rust
  fn main() {
      while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
          LogStatus!("正在等待与交易服务器连接,", _D(None));
          Sleep(1000);
      }

      // 设置合约
      exchange.SetContractType("MA888").unwrap();
      // 设置为开空头仓位，调用exchange.Sell(...)函数下单开空头仓位
      exchange.SetDirection("sell").unwrap();
      let id = exchange.Sell(1000, 2).unwrap();
      exchange.CancelOrder(&id).unwrap();
  }
  ```

- 商品期货支持指定订单类型（适用于实盘，暂不支持回测）。
  通过后缀指定订单类型，以下示例中的后缀位于`_`之后：

  CTP协议：
  ```exchange.SetDirection("buy_ioc")```
  交易所暂不支持以下订单类型：```exchange.SetDirection("sell_gtd-20170111")```。

  CTP协议：
  |后缀|含义|对应的CTP常量|
  |-|-|-|
  |ioc|立即尝试成交，撤销未成交部分|THOST_FTDC_TC_IOC|
  |gfs|当前交易小节内有效|THOST_FTDC_TC_GFS|
  |gfd|当日有效|THOST_FTDC_TC_GFD|
  |gtd|指定日期前有效|THOST_FTDC_TC_GTD|
  |gtc|撤销前有效|THOST_FTDC_TC_GTC|
  |gfa|集合竞价期间有效|THOST_FTDC_TC_GFA|
  |fak|允许部分成交，撤销未成交部分|THOST_FTDC_TC_IOC|
  |fok|如无法立即全部成交，则撤销整笔订单|THOST_FTDC_TC_IOC|

  易盛协议：
  |后缀|含义|对应的易盛协议常量|
  |-|-|-|
  |gfd|当日有效|TAPI_ORDER_TIMEINFORCE_GFD|
  |gtc|撤销前有效|TAPI_ORDER_TIMEINFORCE_GTC|
  |gtd|指定日期前有效|TAPI_ORDER_TIMEINFORCE_GTD|
  |fak|允许部分成交，撤销未成交部分|TAPI_ORDER_TIMEINFORCE_FAK|
  |ioc|立即尝试成交，撤销未成交部分|TAPI_ORDER_TIMEINFORCE_FAK|
  |fok|如无法立即全部成交，则撤销整笔订单|TAPI_ORDER_TIMEINFORCE_FOK|

- 易盛协议
  - 部分接口立即返回
    调用```exchange.GetOrder(id)```、```exchange.GetOrders()```、```exchange.GetPositions()```、```exchange.GetAccount()```时均立即返回。交易所对象使用易盛协议时，这些接口读取本地维护的数据，由期货公司前置服务器推送更新，调用不会阻塞。

- Futures_OP错误
  期货交易所对象的错误信息如下：

  |错误码|错误标识|触发函数|说明|
  |-|-|-|-|
  |0|Futures_OP 0|exchange.SetMarginLevel|调用杠杆设置函数时的错误，商品期货不支持SetMarginLevel函数，因此不会返回Futures_OP 0错误|
  |1|Futures_OP 1|exchange.SetDirection|设置期货下单方向时出错|
  |2|Futures_OP 2|exchange.SetContractType|设置期货合约时出错|
  |3|Futures_OP 3|exchange.GetPositions|获取期货持仓时出错|
  |4|Futures_OP 4|exchange.IO|调用IO函数时出错|

## 期权交易

优宽量化交易平台支持商品期货期权交易。

### 商品期货期权

需要期货公司开通相关权限。期权合约的代码形式，例如铁矿石期权：```i2106-P-760```。

商品期货期权合约基本格式：
> 标的期货合约 + 看涨/看跌 + 行权价

由于交易所的标准合约命名规则各不相同，且对大小写敏感，各交易所合约格式可能存在差异，以下是各交易所对应的具体合约格式：
> 上期所：小写 + 四位数字 + C（或P） + 行权价
> 郑商所：大写 + 三位数字 + C（或P） + 行权价
> 中金所：大写 + 四位数字 + -C-（或-P-） + 行权价
> 大商所：小写 + 四位数字 + -C-（或-P-） + 行权价

交易所期权合约代码示例：

|交易所|合约名称|看涨期权|看跌期权|看涨期权示例|看跌期权示例|
|-|-|-|-|-|-|
| 中金所  | 沪深300 | IO合约月份-C-行权价格 | IO合约月份-P-行权价格 | IO2105-C-6400 | IO2105-P-6400 |
| 上期所  | 铜 | cu合约月份C行权价格 | cu合约月份P行权价格 | cu2106C69000 | cu2106P69000 |
| 上期所  | 黄金 | au合约月份C行权价格 | au合约月份P行权价格 | au2106C400 | au2106P400 |
| 上期所  | 铝 | al合约月份C行权价格 | al合约月份P行权价格 | al2106C20000 | al2106P20000 |
| 上期所  | 锌 | zn合约月份C行权价格 | zn合约月份P行权价格 | zn2106C23600 | zn2106P23600 |
| 上期所  | 橡胶 | ru合约月份C行权价格 | ru合约月份P行权价格 | ru2109C16000 | ru2109P16000 |
| 大商所  | 豆粕 | m合约月份-C-行权价格 | m合约月份-P-行权价格 | m2109-C-4000 | m2109-P-4000 |
| 大商所  | 玉米 | c合约月份-C-行权价格 | c合约月份-P-行权价格 | c2109-C-3000 | c2109-P-3000 |
| 大商所  | 铁矿 | i合约月份-C-行权价格 | i合约月份-P-行权价格 | i2109-C-1000 | i2109-P-1000 |
| 大商所  | 液化石油气 | pg合约月份-C-行权价格 | pg合约月份-P-行权价格 | pg2106-C-4000 | pg2106-P-4000 |
| 大商所  | PP | pp合约月份-C-行权价格 | pp合约月份-P-行权价格 | pp2109-C-9000 | pp2109-P-9000 |
| 大商所  | PVC | v合约月份-C-行权价格 | v合约月份-P-行权价格 | v2109-C-9000 | v2109-P-9000 |
| 大商所  | 塑料 | l合约月份-C-行权价格 | l合约月份-P-行权价格 | l2109-C-9000 | l2109-P-9000 |
| 郑商所  | 白糖 | SR合约月份C行权价格 | SR合约月份P行权价格 | SR109C5000 | SR109P5000 |
| 郑商所  | 棉花 | CF合约月份C行权价格 | CF合约月份P行权价格 | CF109C15000 | CF109P15000 |
| 郑商所  | PTA | TA合约月份C行权价格 | TA合约月份P行权价格 | TA109C5000 | TA109P5000 |
| 郑商所  | 甲醇 | MA合约月份C行权价格 | MA合约月份P行权价格 | MA109C2500 | MA109P2500 |
| 郑商所  | 菜粕 | RM合约月份C行权价格 | RM合约月份P行权价格 | RM109C3000 | RM109P3000 |
| 郑商所  | 动力煤 | ZC合约月份C行权价格 | ZC合约月份P行权价格 | ZC109C800 | ZC109P800 |

查询期权合约代码的示例：

```javascript
function main(){
    var productsForFind = null
    while(true){
        if(exchange.IO("status")){
            LogStatus(_D(), "已连接CTP！")
            var ret = exchange.IO("instruments")
            ret.forEach(function(product) {
                // Log(product)
                // 这里设置要查询的名称，i为铁矿石合约
                if (product.InstrumentName.indexOf("i") != -1 && (product.InstrumentName.indexOf("P") != -1 || product.InstrumentName.indexOf("C") != -1)) {
                    Log(product, "#FF0000")
                    productsForFind = product
                }
            })
            break
        } else {
            LogStatus(_D(), "未连接CTP！")
        }
        Sleep(1000)
    }

    Log(productsForFind, "#FF0000")
}
```

## 股票证券

支持中泰证券、富途证券。

### 中泰证券

[支持中泰证券(XTP)](https://xtp.zts.com.cn/)。

### 富途证券

支持富途牛牛的实盘交易与模拟交易，需下载```FutuOpenD```软件。使用```FutuOpenD```接入模拟交易时，部分股票代码不受支持，因此无法交易；但富途牛牛手机APP可以进行模拟交易。在优宽量化上配置交易所对象、运行```FutuOpenD```软件等操作，请参阅[富途证券配置说明文档](https://www.youquant.com/bbs-topic/6270)。

- 接口调用频率
  ```GetOrder```、```GetOrders```、```GetPositions```、```GetAccount```等函数默认使用缓存数据，因此不限制调用频率。当有新数据时，```FutuOpenD```会自动更新数据，缓存数据也会同步更新。
  调用```exchange.IO("refresh", true)```函数可禁用缓存；禁用缓存后，调用频率限制为每30秒内最多请求10次查询，超过该频率限制将会报错。
- 股票代码
  例如：```600519.SH```。
  - HK 港股
  - US 美股
  - SH 沪股
  - SZ 深股

  在策略代码中使用```exchange.SetContractType()```函数设置股票代码，例如：

  ```javascript
  function main() {
      var info = exchange.SetContractType("600519.SH")    // 设置为股票600519.SH即贵州茅台，账户即切换到大陆市场
      Log(info)
      Log(exchange.GetAccount())                          // 当前设置的股票为贵州茅台，此时调用GetAccount函数获取账户资产，获取的为大陆市场账户资产
      Log(exchange.GetTicker())                           // 获取股票贵州茅台当前的价格信息
  }
  ```

  ```python
  def main():
      info = exchange.SetContractType("600519.SH")
      Log(info)
      Log(exchange.GetAccount())
      Log(exchange.GetTicker())
  ```

  ```rust
  fn main() {
      let info = exchange.SetContractType("600519.SH");    // 设置为股票600519.SH即贵州茅台，账户即切换到大陆市场
      Log!(info);
      Log!(exchange.GetAccount());                          // 当前设置的股票为贵州茅台，此时调用GetAccount函数获取账户资产，获取的为大陆市场账户资产
      Log!(exchange.GetTicker(None));                       // 获取股票贵州茅台当前的价格信息
  }
  ```

  设置交易方向的函数```exchange.SetDirection```、下单函数```exchange.Buy```/```exchange.Sell```、撤单函数```exchange.CancelOrder```、查询订单函数```exchange.GetOrder```等，其使用方法均与商品期货市场相同。

- 账户信息数据格式
  使用```TrdMarket```定义市场，用以区分香港市场、美国市场与大陆市场。
  以下内容摘录自```Futu API```[文档](https://openapi.futunn.com/futu-api-doc/)：

  ```javascript
  const (
      TrdMarket_TrdMarket_Unknown TrdMarket = 0 //未知市场
      TrdMarket_TrdMarket_HK      TrdMarket = 1 //香港市场
      TrdMarket_TrdMarket_US      TrdMarket = 2 //美国市场
      TrdMarket_TrdMarket_CN      TrdMarket = 3 //大陆市场
      TrdMarket_TrdMarket_HKCC    TrdMarket = 4 //香港A股通市场
      TrdMarket_TrdMarket_Futures TrdMarket = 5 //期货市场
  )
  ```

  调用```exchange.GetAccount()```函数获取账户信息数据，返回：

  ```javascript
  {
      "Info": [{
          "Header": {
              ...                 // 省略
              "TrdMarket": 1      // Info原始信息中，市场ID，表示该账户资产用于香港市场交易
          },
          "Funds": {              // 账户在该市场的资产信息
              ...
          }
      }, ...],
      "Balance": 1000000,         // 当前市场的资产数值
      "FrozenBalance": 0
  }
  ```

- FutuOpenD根据登录的IP地址区分所属地区
  使用非大陆IP地址登录的账户在获取行情数据时会受到一定限制，具体请查阅FutuOpenD（富途）官方文档。

## Rust策略编写说明

1、使用```Rust```编写策略与使用```JavaScript```编写策略的区别，主要体现在平台API函数返回数据的形式上，例如```exchange.GetTicker()```函数：
- JavaScript
  ```exchange.GetTicker()```调用成功时返回一个对象；若调用失败（如期货公司前置机故障、网络问题等），则返回```null```。

  ```javascript
  function main() {
      var ticker = exchange.GetTicker()
      // 判断exchange.GetTicker函数是否调用失败（返回null）
      if (ticker) {
          Log(ticker)
      }
  }
  ```
- Rust
  可能失败的API调用统一返回```Result<T>```类型，可采用Rust惯用的方式处理错误：

  ```rust
  fn main() {
      // 方式一：使用模式匹配，判断exchange.GetTicker函数是否调用成功
      if let Ok(ticker) = exchange.GetTicker(None) {
          Log!(ticker);
      }

      // 方式二：使用_C!宏自动重试，直至调用成功返回
      let ticker = _C!(exchange.GetTicker(None));
      Log!(ticker);
  }
  ```
  可选参数（例如```GetTicker```的```symbol```参数）在不传时使用```None```占位，需要传值时直接传入即可，例如```exchange.GetTicker("rb888")```。

2、策略入口与生命周期：Rust策略的入口为```fn main()```（与标准Rust程序的入口同名，但由平台调用，且无返回值）。与JavaScript一样，可以选择性地定义```fn init()```（在策略开始运行时首先自动执行）和```fn onexit()```（在策略退出时执行扫尾操作），引导层会自动调用；也可以在策略代码中调用```OnExit()```注册额外的退出钩子：

```rust
fn main() {
    // 策略逻辑...
}

fn init() {
    Log!("初始化");
}

fn onexit() {
    Log!("策略退出，执行扫尾处理");
}
```

3、日志与全局功能以宏的形式提供：```Log!()```、```LogStatus!()```、```Panic!()```、```_G!()```、```_C!()```等均为Rust宏（注意末尾的感叹号）；而```LogProfit()```、```Sleep()```、```_D()```、```_N()```、```HttpQuery()```等则为普通函数。

4、策略参数注入为全局常量：界面上配置的策略参数会按其值类型注入策略代码（number对应```f64```、boolean对应```bool```、string/密码对应```&str```、下拉框则按选项的值类型），可直接以参数名引用。若需用作整数，需自行转换，例如```let n = Period as usize;```。

5、JSON数据处理：平台API返回的原始JSON文本（例如```exchange.IO()```的返回值、各结构体的```Info```字段）可使用内置的```JSONParse()```函数解析为```JsonValue```，并以```v["key"]```、```v[0]```的形式进行索引导航，再通过```as_f64()```、```as_str()```、```as_bool()```等方法获取标量值。SDK未内置JSON序列化功能，如需构造JSON文本，可使用```format!```宏拼接，或引入第三方crate（如```serde_json```）。

6、第三方crate与TLS注意事项：策略源码是唯一的代码文件，需在源码最顶部用```---```包裹的```[dependencies]``` frontmatter中声明依赖（详见「编程语言 - Rust」一节）。由于编译沙盒中没有系统OpenSSL，对于需要TLS的crate，请选择纯Rust实现的```rustls```，避免依赖```native-tls```/```openssl-sys```；WebSocket连接则优先使用内置的```Dial()```函数。

## JavaScript策略编写说明

由于```JavaScript```语言自身的限制（JavaScript语言内置字符串仅支持ASCII与UTF-16编码，为避免数据丢失），当遇到无法编码的字符串时将返回```ArrayBuffer```类型。优宽量化平台的所有API接口中，可以传入字符串参数的地方均支持传入```ArrayBuffer```类型。

以下示例说明了这一特性：
```javascript
function stringToHex(str) {
    let hex = '';
    for (let i = 0; i < str.length; i++) {
        const charCode = str.charCodeAt(i).toString(16);
        hex += charCode.length === 1 ? '0' + charCode : charCode;
    }
    return hex;
}

function main() {
    const inputString = "abc\uD842\uDFB7123";  // 该"\uD842\uDFB7"字符的Unicode码点超出了16位范围
    // const inputString = "abcG123"; // 如果使用abcG123字符串测试，则变量outputD不会被赋值为ArrayBuffer

    // 使用Encode函数将inputString编码为十六进制格式
    const encodedHex = Encode("raw", "string", "hex", inputString);
    Log(encodedHex);  // 内容为：61 62 63 f0a0aeb7 31 32 33

    // 使用自定义的stringToHex函数编码，由于无法正确处理"\uD842\uDFB7"字符，导致十六进制编码错误
    const manuallyEncodedHex = stringToHex(inputString);
    Log(manuallyEncodedHex);  // 内容为：61 62 63 d842dfb7 31 32 33

    // 成功从十六进制编码还原为字符串（变量inputString）
    const decodedString = Encode("raw", "hex", "string", encodedHex);
    Log(decodedString);

    // 无法正确解码，返回ArrayBuffer类型，即变量outputD为ArrayBuffer
    const outputD = Encode("raw", "hex", "string", manuallyEncodedHex);
    Log(outputD);

    // 验证返回的ArrayBuffer类型变量outputD
    const bufferD = new Uint8Array(outputD);
    let hexBufferD = '';
    for (let i = 0; i < bufferD.length; i++) {
        hexBufferD += bufferD[i].toString(16).padStart(2, '0');
    }
    Log(hexBufferD);    // 61 62 63 d842dfb7 31 32 33
}
```

## 内置库

优宽量化交易平台已内置集成了常用的第三方库。

### TA指标库

优宽量化的```TA```指标库优化了常用指标算法，支持```JavaScript```、```Python```、```Rust```语言的策略调用。

[开源TA库代码](https://www.youquant.com/bbs-topic/8293)、语法手册的`TA`分类。

```javascript
function main(){
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票、证券无需使用 exchange.IO("status") 判断连接状态
    while(true) {
        if (exchange.IO("status")) {
            exchange.SetContractType("rb888")
            var records = exchange.GetRecords()
            // K线需要有足够的长度才能计算指标数据
            if (records && records.length > 100) {
                break
            }
        }
        Sleep(1000)
    }

    var r = exchange.GetRecords()
    var macd = TA.MACD(r)
    var atr = TA.ATR(r, 14)

    // 打印最后一组指标值
    Log(macd[0][r.length-1], macd[1][r.length-1], macd[2][r.length-1])
    Log(atr[atr.length-1])
}
```

```python
# Python 需要单独安装 talib 库

import talib

def main():
    while True:
        if exchange.IO("status"):
            exchange.SetContractType("rb888")
            records = exchange.GetRecords()
            # records 为 None 或空数组 [] 时，判断结果均为假
            if records and len(records) > 100:
                break
        Sleep(1000)

    r = exchange.GetRecords()
    macd = TA.MACD(r)
    atr = TA.ATR(r, 14)
    Log(macd[0][-1], macd[1][-1], macd[2][-1])
    Log(atr[-1])
```

```rust
fn main() {
    loop {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            let _ = exchange.SetContractType("rb888");
            if let Ok(records) = exchange.GetRecords(None, None, None) {
                // K线需要有足够的长度才能计算指标数据
                if records.len() > 100 {
                    break;
                }
            }
        }
        Sleep(1000);
    }

    let r = exchange.GetRecords(None, None, None).unwrap();
    let macd = TA.MACD(&r, None, None, None);
    let atr = TA.ATR(&r, 14);

    // 打印最后一组指标值
    Log!(macd[0][r.len() - 1], macd[1][r.len() - 1], macd[2][r.len() - 1]);
    Log!(atr[atr.len() - 1]);
}
```

### talib指标库

以下是```CCI```指标调用示例代码，更多talib指标函数请参阅语法手册的`talib`分类。

```javascript
function main() {
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    exchange.SetContractType("rb888")

    var records = exchange.GetRecords()
    var cci = talib.CCI(records, 14)
    Log(cci)
}
```

```python
import talib

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")

    records = exchange.GetRecords()
    # 14这个参数可以省略
    cci = talib.CCI(records.High, records.Low, records.Close, 14)
    Log(cci)
```

### JavaScript库

- http://ta-lib.org/
  ```javascript
  function main() {
      // 由于是测试代码，未使用商品期货策略的通用架构，此处仅判断exchange.IO("status")函数，确认连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
      while (true) {
          if (exchange.IO("status")) {
              exchange.SetContractType("rb888")
              var records = exchange.GetRecords()
              // K线数据需要足够的长度才能计算指标
              if (records && records.length > 100) {
                  break
              }
          }
          Sleep(1000)
      }

      var r = exchange.GetRecords()

      // 打印所有指标数据，在优宽量化交易平台上，JavaScript语言策略已集成talib库
      Log(talib.MACD(r))
      Log(talib.MACD(r, 12, 26, 9))
  }
  ```
- 动态加载JavaScript库
  如需使用其他第三方JavaScript库，可通过以下方式动态加载：
  ```javascript
  function main() {
      // via. https://cdnjs.com/libraries
      eval(HttpQuery("https://cdnjs.cloudflare.com/ajax/libs/mathjs/13.2.0/math.min.js"))

      Log(math.round(math.e, 3))                // 2.718
      Log(math.atan2(3, -3) / math.pi)          // 0.75
      Log(math.log(10000, 10))                  // 4
      Log(math.sqrt(-4))                        // {"mathjs":"Complex","re":0,"im":2}
  }
  ```

## 扩展API接口

优宽量化开放了平台的扩展API接口，支持通过程序化方式调用优宽量化交易平台的各项功能。

### 创建ApiKey

优宽量化交易平台支持扩展API接口的权限管理，可以设置```API KEY```的权限。在平台[账号设置](https://www.youquant.com/m/account)页面的「API接口」选项中，点击「创建新的ApiKey」按钮即可创建扩展```API KEY```。

在创建```API KEY```时，可以编辑「API权限」输入框，输入```*```符号以开启所有**扩展API接口**权限。如需指定具体接口权限，请输入对应的扩展API函数名，使用英文逗号分隔，例如：```GetRobotDetail,DeleteRobot```。这将赋予该```API KEY```调用**获取实盘详细信息**接口和**删除实盘**接口的权限。在```API KEY```管理页面，您还可以对已创建的```API KEY```进行**修改**、**禁用**、**删除**等操作。

### 扩展API接口返回码

扩展API接口返回的数据结构示例如下：
```json
{
    "code":0,
    "data":{
        // 省略 ...
    }
}
```

其中 ```code``` 字段表示扩展API接口的返回状态码。

| 描述 | 代码 |
| - | - |
| 执行成功 | 0 |
| 错误的API KEY | 1 |
| 错误的签名 | 2 |
| Nonce错误 | 3 |
| 方法不正确 | 4 |
| 参数不正确 | 5 |
| 内部未知错误 | 6 |

### 实盘状态码

```GetRobotList```接口、```GetRobotDetail```接口、```GetRobotLogs```接口返回的数据中```status```字段为：实盘状态码。

- 正常启动
  | 状态 | 代码 |
  | - | - |
  | 空闲中 | 0 |
  | 运行中 | 1 |
  | 停止中 | 2 |
  | 已退出 | 3 |
  | 被停止 | 4 |
  | 策略有错误 | 5 |
- 异常
  | 状态 | 代码 |
  | - | - |
  | 策略已过期，请联系作者重新购买 | -1 |
  | 未找到托管者 | -2 |
  | 策略编译错误 | -3 |
  | 实盘已处于运行状态 | -4 |
  | 余额不足 | -5 |
  | 策略并发数超限 | -6 |

### 验证方式

调用扩展API接口时支持两种验证方式：```token```验证和直接验证。

#### token验证

使用```md5```加密方式进行验证，以下是```Python```、```Golang```语言的调用示例：

```python
#!/usr/bin/python
# -*- coding: utf-8 -*-
import time
import json
import ssl
ssl._create_default_https_context = ssl._create_unverified_context

try:
    import md5
    import urllib2
    from urllib import urlencode
except:
    import hashlib as md5
    import urllib.request as urllib2
    from urllib.parse import urlencode

accessKey = 'f27bfcXXXXXXXX013c62e98XXXXX817a'
secretKey = 'ffeXXXXXXXX085ff7269XXXXXXXX6f82'

def api(method, *args):
    d = {
        'version': '1.0',
        'access_key': accessKey,
        'method': method,
        'args': json.dumps(list(args)),
        'nonce': int(time.time() * 1000),
        }

    d['sign'] = md5.md5(('%s|%s|%s|%d|%s' % (d['version'], d['method'], d['args'], d['nonce'], secretKey)).encode('utf-8')).hexdigest()
    # 注意：urllib2.urlopen 函数可能存在超时问题，可以设置超时时间，例如：urllib2.urlopen('https://www.youquant.com/api/v1', urlencode(d).encode('utf-8'), timeout=10) 设置超时时间为10秒
    return json.loads(urllib2.urlopen('https://www.youquant.com/api/v1', urlencode(d).encode('utf-8')).read().decode('utf-8'))

# 返回托管者列表
print(api('GetNodeList'))
# 返回交易所列表
print(api('GetPlatformList'))
# GetRobotList(offset, length, robotStatus, label)，传入-1表示获取全部
print(api('GetRobotList', 0, 5, -1, 'member2'))
# CommandRobot(robotId, cmd)向实盘发送命令
print(api('CommandRobot', 123, 'ok'))
# StopRobot(robotId)返回实盘状态码
print(api('StopRobot', 123))
# RestartRobot(robotId)返回实盘状态码
print(api('RestartRobot', 123))
# GetRobotDetail(robotId)返回实盘详细信息
print(api('GetRobotDetail', 123))
```

```go
package main

import (
    "fmt"
    "time"
    "encoding/json"
    "crypto/md5"
    "encoding/hex"
    "net/http"
    "io/ioutil"
    "strconv"
    "net/url"
)

// 填写您的优宽量化交易平台账号的API密钥
var apiKey string = ""
// 填写您的优宽量化交易平台账号的密钥
var secretKey string = ""
var baseApi string = "https://www.youquant.com/api/v1"

func api(method string, args ... interface{}) (ret interface{}) {
    // 处理参数
    jsonStr, err := json.Marshal(args)
    if err != nil {
        panic(err)
    }

    params := map[string]string{
        "version" : "1.0",
        "access_key" : apiKey,
        "method" : method,
        "args" : string(jsonStr),
        "nonce" : strconv.FormatInt(time.Now().UnixNano() / 1e6, 10),
    }

    data := fmt.Sprintf("%s|%s|%s|%v|%s", params["version"], params["method"], params["args"], params["nonce"], secretKey)
    h := md5.New()
    h.Write([]byte(data))
    sign := h.Sum(nil)

    params["sign"] = hex.EncodeToString(sign)

    // http request
    client := &http.Client{}

    // request
    urlValue := url.Values{}
    for k, v := range params {
        urlValue.Add(k, v)
    }
    urlStr := urlValue.Encode()
    request, err := http.NewRequest("GET", baseApi + "?" + urlStr, nil)
    if err != nil {
        panic(err)
    }

    resp, err := client.Do(request)
    if err != nil {
        panic(err)
    }

    defer resp.Body.Close()

    b, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    ret = string(b)
    return
}

func main() {
    settings := map[string]interface{}{
        "name": "hedge test",
        "strategy": 1234,
        // K线周期参数，60表示60秒
        "period": 60,
        "node" : 1234,
        "appid": "member2",
        "exchanges": []interface{}{
            map[string]interface{}{
                "pid": "1234",
                "pair": "FUTURES",
            },
        },
    }

    method := "NewRobot"
    fmt.Println("调用接口：", method)
    ret := api(method, settings)
    fmt.Println("main ret:", ret)
}
```

#### 直接验证

支持不使用```token```验证（直接传递```secret_key```验证），可以生成一个用于直接访问的URL。例如直接向实盘发送交互指令的URL，可用于```Trading View```或其他场景的```WebHook```回调。对于扩展API接口```CommandRobot()```函数，不进行```nonce```校验，不限制该接口的访问频率和访问次数。

例如，创建的扩展```API KEY```中的```AccessKey```为：```xxx```，```SecretKey```为：```yyy```，访问以下链接即可向ID为```186515```的实盘发送交互指令消息，消息内容为字符串：```ok12345```。

```plaintext
https://www.youquant.com/api/v1?access_key=xxx&secret_key=yyy&method=CommandRobot&args=%5B186515%2C%22ok12345%22%5D
```

在支持直接验证方式下，可获取请求中的```Body```数据，仅支持```CommandRobot```接口。例如在```Trading View```的```WebHook URL```中设置：

```plaintext
https://www.youquant.com/api/v1?access_key=xxx&secret_key=yyy&method=CommandRobot&args=%5B186515%2C+%22%22%5D
```

注意需要按照此格式设置：```%5B186515%2C+%22%22%5D```（编码前为：```[186515, ""]```），其中```186515```是优宽量化交易平台的实盘ID。

模拟```Trading View```发送```WebHook URL```警报：
```javascript
function main() {
    var options = {
        method: "POST",
        body: `{"test": 123}`,
        headers: {"Content-Type": "application/json"}
    }

    // WebHook URL 警报会自动发送POST请求，包含需要的 headers 设置
    return HttpQuery("https://www.youquant.com/api/v1?access_key=xxx&secret_key=xxx&method=CommandRobot&args=%5B186515%2C+%22%22%5D", options)
}
```

```Trading View```消息框中设置（要发送的请求中的Body数据）：
- JSON格式：

  https://www.youquant.com/upload/asset/16d8a37ef80d9ccd0079.png

  ```text
  {"close": {{close}}, "name": "aaa"}
  ```

  ID为```186515```的实盘即可收到交互命令：```{"close": 39773.75, "name": "aaa"}```。
- 文本格式：

  https://www.youquant.com/upload/asset/1777914b2cb52a606ebb9.png

  ```text
  XXX PERP 穿过(Crossing) 39700.00 close: {{close}}
  ```

  ID为```186515```的实盘即可收到交互命令：```XXX PERP 穿过(Crossing) 39700.00 close: 39739.4```。

```Python```、```Golang```语言调用示例：

```python
#!/usr/bin/python
# -*- coding: utf-8 -*-

import json
import ssl

ssl._create_default_https_context = ssl._create_unverified_context

try:
    import urllib2
except:
    import urllib.request as urllib2

accessKey = 'your accessKey'
secretKey = 'your secretKey'

def api(method, *args):
    return json.loads(urllib2.urlopen(('https://www.youquant.com/api/v1?access_key=%s&secret_key=%s&method=%s&args=%s' % (accessKey, secretKey, method, json.dumps(list(args)))).replace(' ', '')).read().decode('utf-8'))

# 如果APIKEY 没有该接口权限，调用 print(api('RestartRobot', 130350)) 会失败，返回数据：{'code': 4, 'data': None}
# print(api('RestartRobot', 130350))
# 打印ID为：130350的实盘详细信息

print(api('GetRobotDetail', 130350))
```

```go
package main

import (
    "fmt"
    "encoding/json"
    "net/http"
    "io/ioutil"
    "net/url"
)

// 填写自己的优宽量化交易平台账号的api key
var apiKey string = "your access_key"

// 填写自己的优宽量化交易平台账号的secret key
var secretKey string = "your secret_key"

var baseApi string = "https://www.youquant.com/api/v1"

func api(method string, args ... interface{}) (ret interface{}) {
    jsonStr, err := json.Marshal(args)
    if err != nil {
        panic(err)
    }

    params := map[string]string{
        "access_key" : apiKey,
        "secret_key" : secretKey,
        "method" : method,
        "args" : string(jsonStr),
    }

    // http request
    client := &http.Client{}

    // request
    urlValue := url.Values{}
    for k, v := range params {
        urlValue.Add(k, v)
    }
    urlStr := urlValue.Encode()
    request, err := http.NewRequest("GET", baseApi + "?" + urlStr, nil)
    if err != nil {
        panic(err)
    }

    resp, err := client.Do(request)
    if err != nil {
        panic(err)
    }

    defer resp.Body.Close()

    b, err := ioutil.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    ret = string(b)
    return
}

func main() {
    method := "GetRobotDetail"
    fmt.Println("调用接口：", method)
    ret := api(method, 130350)
    fmt.Println("main ret:", ret)
}
```

[使用优宽量化交易平台扩展API实现TradingView报警信号交易](https://www.youquant.com/digest-topic/9475#9.基于tradingview信号执行交易)
[使用优宽量化交易平台扩展API实现TradingView报警信号交易，B站视频链接](https://www.bilibili.com/video/BV1Wk4y1k7zz/)

### 扩展API接口详解

- 优宽量化交易平台扩展API接口
  在```https://www.youquant.com/api/v1?```中，```?```符号后面跟随请求参数。使用```Python```语言描述请求参数：

  ```python
  {
      'version'   : '1.0',
      'access_key': 'xxx',         # AccessKey，在账户管理页面申请
      'method'    : 'GetNodeList', # 具体调用的方法
      'args'      : [],            # 具体调用的method方法的参数列表
      'nonce'     : 1516292399361,                         # 时间戳，单位为毫秒，允许与标准时间戳前后误差1小时，nonce必须大于上一次访问时的nonce值
      'sign'      : '085b63456c93hfb243a757366600f9c2'     # 签名
  }
  ```

  各参数以字符```&```分隔，参数名和参数值用符号```=```连接，完整的请求URL（以```method=GetNodeList```为例）：

  ```text
  https://www.youquant.com/api/v1?
  access_key=xxx&
  nonce=1516292399361&
  args=%5B%5D&
  sign=085b63456c93hfb243a757366600f9c2&
  version=1.0&
  method=GetNodeList
  ```

  注意：请求参数中不包含```secret_key```参数。
- 签名方式
  请求参数中```sign```参数的加密方式如下，按照以下格式：

  ```text
  version + "|" + method + "|" + args + "|" + nonce + "|" + secretKey
  ```

  拼接字符串后，使用```MD5```加密算法对字符串进行加密，并转换为十六进制字符串，该值作为参数```sign```的值。签名部分参考```Python```代码，扩展API接口`「验证方式」`：

  ```python
  # 参数
  d = {
      'version': '1.0',
      'access_key': accessKey,
      'method': method,
      'args': json.dumps(list(args)),
      'nonce': int(time.time() * 1000),
  }

  # 计算sign签名
  d['sign'] = md5.md5(('%s|%s|%s|%d|%s' % (d['version'], d['method'], d['args'], d['nonce'], secretKey)).encode('utf-8')).hexdigest()
  ```
- 接口业务错误：
  - 参数不足：
    ```json
    {
        "code":0,
        "data":{
            "result":null,
            "error":"Params length incorrect"
        }
    }
    ```

##### GetNodeList

获取当前账号下的托管者列表。

Parameters:

无参数

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "all": 1,
            "nodes": [{
                "build": "3.7",
                "city": "...",
                "created": "2024-10-10 22:58:30",
                "date": "2024-11-25 13:30:50",
                "forward": "...",
                "guid": "...",
                "host": "node.youquant.com:9902",
                "id": 123,
                "ip": "...",
                "is_owner": true,
                "loaded": 1,
                "name": "linux",
                "online": true,
                "os": "linux/amd64",
                "peer": "...",
                "public": 0,
                "region": "...",
                "tunnel": false,
                "version": "...",
                "wd": 0
            }]
        },
        "error": null
    }
}
```

返回值字段说明（含义明显的字段不再赘述）：
- all: 当前账户关联的托管者总数。
- nodes: 托管者节点的详细信息列表。
  - build: 版本号。
  - city: 所在城市。
  - is_owner: true表示私有托管者，false表示公共托管者。
  - loaded: 负载数量，即当前运行的策略实例数。
  - public: 0表示私有托管者，1表示公共托管者。
  - region: 地理位置。
  - version: 托管者的详细版本信息。
  - wd: 离线报警开关，0表示未开启。
一键部署的托管者包含额外信息，相关字段以```ecs_```、```unit_```为前缀，记录了一键部署托管者服务器的相关信息（运营商名称、配置、状态等）以及计费周期、价格等信息，此处不再详述。

##### GetRobotGroupList

获取当前账号的实盘分组列表。

Parameters:

无参数

Returns:

```json
{
    "code":0,
    "data":{
        "result":{
            "items":[{
                "id":2426,
                "name":"商品期货实盘"
            }]
        },
        "error":null
    }
}
```

- items: 实盘分组信息。
  - id: 实盘分组ID。
  - name: 实盘分组名称。
```items```字段仅记录创建的新分组，「默认」分组不包含在```items```中。

##### GetPlatformList

获取当前账号已添加的交易所列表。

Parameters:

无参数

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "all": 1,
            "platforms": [{
                "category": "商品期货",
                "date": "2024-04-23 13:38:24",
                "eid": "Futures_CTP",
                "id": 123,
                "label": "期货主席(看穿式监管)",
                "logo": "...",
                "name": "CTP协议",
                "profiles": "...",
                "stocks": ["FUTURES"],
                "website": "http://www.sfit.com.cn/"
            }]
        },
        "error": null
    }
}
```

- all: 已添加或配置的交易所对象总数。
- platforms: 交易所相关信息。
  - eid: 优宽量化交易平台上的交易所标识符，在某些配置和参数中会使用```eid```。
  - profiles: 前置机配置信息。

##### GetRobotList

获取当前账号的实盘列表。

Parameters:

- `offset` (number, optional): 分页查询的偏移量设置。
- `length` (number, optional): 分页查询的数据长度设置。
- `robotStatus` (number, optional): 指定要查询的实盘状态，参考扩展API接口`「实盘状态码」`，传入```-1```表示获取全部实盘。
- `label` (string, optional): 指定要查询的实盘自定义标签，可筛选出包含该标签的所有实盘。
- `keyWord` (string, optional): 查询关键字。

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "all": 1,
            "concurrent": 0,
            "robots": [{
                "charge_time": 1729561129,
                "date": "2024-09-26 21:34:28",
                "end_time": "2024-10-22 09:12:47",
                "fixed_id": 1666928,
                "id": 473200,
                "is_sandbox": 0,
                "name": "测试",
                "node_guid": "0a77f717c15843910863a4c1b2867ca2",
                "node_id": 1666928,
                "node_public": 0,
                "profit": 123,
                "public": 0,
                "refresh": 1729559554000,
                "start_time": "2024-10-11 13:38:49",
                "status": 4,
                "strategy_id": 399872,
                "strategy_isowner": true,
                "strategy_language": 0,
                "strategy_name": "测试",
                "strategy_public": 0,
                "uid": "0a77f717c15843910863a4c1b2867ca2",
                "wd": 0
            }]
        },
        "error": null
    }
}
```

- robots: 实盘信息
  - group_id: 实盘分组ID；如果实盘位于默认分组中，则不包含```group_id```字段。

以```Python```语言的扩展API接口`「验证方式」`为例：

```print(api('GetRobotList'))```：获取全部实盘信息。

```print(api('GetRobotList', 'member2'))```：打印所有自定义标签为member2的实盘信息。

```print(api('GetRobotList', 0, 5, -1, 'member2'))```：分页查询，从偏移量0开始，最多返回5个标签为member2的实盘。

##### CommandRobot

向当前账号下的实盘发送交互命令。接收交互命令的实盘ID由```robotId```参数指定，交互命令由策略中调用的```GetCommand()```函数捕获并返回。

Parameters:

- `robotId` (number, required): 接收交互指令的实盘ID。可以通过```GetRobotList```方法获取账号下实盘的信息，其中包含实盘ID。
- `cmd` (string, required): 发送给实盘的交互指令。实盘策略中的```GetCommand()```函数会捕获该交互命令，触发策略的交互逻辑。策略代码中的具体交互逻辑实现，请参考`优宽量化交易平台API手册`中的```GetCommand()```函数说明。

Returns:

```json
{
    "code":0,
    "data":{
        "result":false,
        "error":null
    }
}
```

- result: 交互指令是否发送成功。向未运行的实盘发送指令时，返回数据中的result为false。

实盘策略示例（假设该策略实盘正在运行，实盘ID为123）：
```javascript
function main() {
    while (true) {
        var cmd = GetCommand()
        if (cmd) {
            Log(cmd)
        }
        Sleep(2000)
    }
}
```

如果使用本章节的Python测试脚本访问优宽量化交易平台的扩展API：```api("CommandRobot", 123, "test command")```，ID为123的实盘将收到交互指令```test command```，并通过Log函数输出打印。

##### StopRobot

停止当前账号下的实盘。停止运行的实盘ID由```robotId```参数指定。

Parameters:

- `robotId` (number, required): 需要停止的实盘ID。可通过```GetRobotList```方法获取账户下的实盘信息，其中包含实盘ID。

Returns:

```json
{
    "code":0,
    "data":{
        "result":4,
        "error":null
    }
}
```

- result: 实盘状态码，4表示已停止。

##### RestartRobot

重启当前账号下的实盘。重启的实盘ID由```robotId```参数指定。

Parameters:

- `robotId` (number, required): 要重启的实盘ID。可以使用```GetRobotList```方法获取账号下实盘的信息，其中包含实盘ID。
- `settings` (object, optional): 实盘配置参数。```settings```参数格式如下：

```json
{
    "appid":"test",
    "args":[],
    "exchanges":[
        {"pair":"FUTURES","pid":123}
    ],
    "name":"测试",
    "node":123,
    "period":60,
    "strategy":123
}
```

- appid: 自定义字段
  可以定义标签。
- args: 策略参数设置
  结构为数组，每个元素为一个参数。例如，策略有一个参数```Interval```，重启策略时希望将```Interval```设置为500，则```args```中应包含：```["Interval", 500]```，即：```"args": [["Interval", 500]]```。
- exchanges: 实盘绑定的交易所对象配置
  结构为数组，其中每个元素为一个交易所对象配置。
  - 可以绑定已在平台配置的交易所对象
    使用```pid```配置：```{"pair":"FUTURES","pid":123}```；```pid```可以通过```GetPlatformList```接口查询，返回数据中的```id```字段即为交易所```pid```。
  - 可以直接传入配置信息，绑定交易所对象
    使用```eid```配置：```{"eid":"Futures_CTP","meta":{},"pair":"FUTURES_CTP"}```；传入的配置信息不会被优宽量化交易平台存储。这些数据会直接转发给托管者程序，因此每次创建或重启实盘时必须配置该信息。```meta```的具体格式请参考GetExchangeList接口返回数据中的```meta```字段内容。
    以CTP协议为例，配置华安期货的信息，```meta```字段结构如下：
    ```json
    "meta":{
        "AppID":"xxx",
        "AuthCode":"xxx",
        "BrokerId":"6020",
        "ClientVer":"BT_T_V001",
        "MDFront":"...",
        "Name":"华安期货(看穿式监管)",
        "Password":"xxx",
        "TDFront":"...",
        "Username":"xxx",
        "V2":true
    }
    ```
    ```GetExchangeList```接口返回数据中```required```为真的配置项，在配置```meta```时不可为空。```required```为假的配置项在配置```meta```时可为空。例如上例中的```AuthCode```、```Name```。
    Username: 资金账号。
    Password: 资金账号的密码。
- name: 策略名称
- node: 托管者ID
  指定在哪个托管者上运行。如果不设置该属性，系统将自动分配运行。
- period: 默认K线周期
  K线周期参数，60表示60秒。
- strategy: 策略ID
  可以使用```GetStrategyList```方法获取。

Returns:

```json
{
    "code":0,
    "data":{
        "result":1,
        "error":null
    }
}
```

- result: 实盘状态码，1表示运行中。

如果实盘是使用扩展API接口创建的，重启时必须使用扩展API接口```RestartRobot```进行重启，并且必须传入```settings```参数。在平台页面上创建的实盘，可以通过扩展API接口重启或者点击实盘页面上的按钮重启。可以传入```settings```参数或不传入。如果只传入```robotId```参数，则按照实盘的当前设置启动运行。

##### GetRobotDetail

获取当前账号下指定实盘的详细信息。所要查询的实盘通过```robotId```参数指定。

Parameters:

- `robotId` (number, required): 需要获取详细信息的实盘ID。可通过```GetRobotList```方法获取账号下所有实盘的信息列表，其中包含各实盘的ID。

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "robot": {
                "charge_time": 1732520672,
                "charged": 1184400,
                "consumed": 87500000,
                "date": "2021-10-29 16:14:56",
                "debug": "{\"Nano\":1732518261405924960,\"Stderr\":\"\",\"Stdout\":\"\"}",
                "end_time": "2024-11-25 15:04:21",
                "favorite": {
                    "added": false,
                    "type": "R"
                },
                "fixed_id": 123,
                "hits": 0,
                "id": 123,
                "is_deleted": 0,
                "is_manager": true,
                "is_sandbox": 0,
                "name": "测试",
                "node_id": 123,
                "pexchanges": {
                    "-100": "Futures_CTP"
                },
                "phash": {},
                "plabels": {
                    "-100": "Futures_CTP"
                },
                "priority": 0,
                "profit": 0,
                "public": 0,
                "refresh": 1732518244000,
                "robot_args": "[]",
                "start_time": "2024-11-25 15:03:38",
                "status": 4,
                "strategy_args": "...",
                "strategy_exchange_pairs": "[60,[-100],[\"FUTURES_CTP\"]]",
                "strategy_id": 123,
                "strategy_last_modified": "2024-10-10 18:09:05",
                "strategy_name": "测试",
                "strategy_public": "0",
                "summary": "...",
                "uid": "03dd49e1de9c29f7a02ae015c65ef136",
                "username": "...",
                "wd": 0
            }
        },
        "error": null
    }
}
```

- charge_time: 下次扣费时间，即当前扣费后的有效截止时间。
- charged: 已消耗的时间。
- consumed: 已消耗的金额（0.125 CNY = 12500000 / 1e8）。
- date: 创建日期。
- fixed_id: 实盘运行时分配的托管者ID，如果是自动分配，该值为-1。
- is_manager: 是否拥有管理该实盘的权限。
- is_sandbox: 是否为模拟盘。
- name: 实盘名称。
- node_id: 托管者ID。
- pexchanges: 实盘配置的交易所对象，-100为pid，"Futures_CTP"为交易所类型。该实盘的交易所配置通过eid方式创建（通过meta字段配置），因此显示pid的内容为-100；通过eid方式创建的交易所对象pid依次递减，例如：```{"-100":"Futures_CTP","-101":"Futures_CTP"}```。
- plabels: 实盘配置的交易所对象的标签信息。
- profit: 实盘收益数据。
- public: 实盘是否公开。
- refresh: 最近活跃时间。
- strategy_exchange_pairs: 配置的交易所对象及设置的交易对信息。
- wd: 是否开启离线报警。

```strategy_exchange_pairs```属性说明，以下列数据为例：

```plaintext
[86400,[123456],["FUTURES"]]
```

其中第一个元素```86400```表示实盘配置的默认K线周期为1天（86400秒）。

```[123456]```为实盘配置的交易所对象```eid```列表（按添加顺序排列）。
```["FUTURES"]```为实盘配置的交易所对象设置的交易对（按添加顺序与```eid```一一对应）。因此```[86400,[123456],["FUTURES"]]```的数据结构为：```[K线周期，交易所对象ID列表，交易对列表]```。

##### GetAccount

获取当前账号的账户信息。

Returns:

```json
{
    "code":0,
    "data":{
        "result":{
            "balance":52437600,
            "concurrent":0,
            "consumed":200647562400,
            "currency":"CNY",
            "email":"...",
            "openai":false,
            "settings":null,
            "sns":{},
            "uid":"...",
            "username":"..."
        },
        "error":null
    }
}
```

- balance: 账户余额
  该数值采用整数表示以确保精度，实际金额需除以1e8（即10的8次方）进行换算。示例中的实际余额为：0.52437600

##### GetExchangeList

获取平台支持的交易所列表及其配置信息。

Parameters:

- `isSummary` (bool, required): 是否返回概要信息。

Returns:

当```isSummary```参数为```false```时，返回的数据：

```json
{
    "code": 0,
    "data": {
        "result": {
            "exchanges": [{
                "category": "商品期货",
                "eid": "Futures_CTP",
                "id": 123,
                "logo": "/upload/asset/236192b0caaca5fadf948.svg",
                "meta": "...",
                "name": "CTP协议",
                "priority": 10,
                "profiles": "...",
                "stocks": "FUTURES",
                "website": "http://www.sfit.com.cn/"
            }]
        },
        "error": null
    }
}
```

当```isSummary```参数为```true```时，返回的数据：

```json
{
    "code": 0,
    "data": {
        "result": {
            "exchanges": [{
                "category": "商品期货",
                "eid": "Futures_CTP",
                "id": 123,
                "logo": "/upload/asset/236192b0caaca5fadf948.svg",
                "name": "CTP协议",
                "priority": 10,
                "website": "http://www.sfit.com.cn/"
            }]
        },
        "error": null
    }
}
```

- meta: 交易所配置元数据。
- profiles: 前置机配置信息。

##### DeleteNode

删除当前账号的托管者节点，删除的托管者节点ID为```nid```参数指定的托管者ID。

Parameters:

- `nid` (number, required): 要删除的托管者ID，可通过```GetNodeList```方法获取账号下的托管者信息。

Returns:

```json
{
    "code":0,
    "data":{
        "result":true,
        "error":null
    }
}
```

- result: 是否成功删除关联的托管者程序。

##### DeleteRobot

删除当前账号下的实盘。删除的实盘ID为```robotId```参数指定的实盘ID。

Parameters:

- `robotId` (number, required): 要删除的实盘ID。可以使用```GetRobotList```方法获取账户下实盘的信息，其中包含实盘ID。
- `deleteLogs` (bool, required): 是否删除实盘日志。如果传入真值（例如：```true```），则删除实盘日志。

Returns:

```json
{
    "code":0,
    "data":{
        "result":0,
        "error":null
    }
}
```

- result: 实盘删除操作的反馈结果。
  - 0: 正常删除。
  - -2: 删除成功，但无法与实盘关联的托管器联系，请手动删除文件 123.db3！

##### GetStrategyList

获取平台策略信息。

Parameters:

- `offset` (number, required): 查询的偏移量。
- `length` (number, required): 查询返回的数据条数。
- `strategyType` (number, required): 要查询的策略类型。

- ```strategyType```参数设置为```0```：查询所有策略。

- ```strategyType```参数设置为```1```：查询已公开的策略。

- ```strategyType```参数设置为```2```：查询待审核的策略。
- `category` (number, required): 要查询的策略类别。

- ```category```参数设置为```-1```：查询所有策略。

- ```category```参数设置为```0```：查询通用策略。
- `needArgs` (number, required): 查询的策略是否需要参数。

- ```needArgs```参数设置为```0```：查询所有策略。
- `language` (number, required): 要查询策略的编程语言。

- ```language```参数设置为```0```：JavaScript语言。

- ```language```参数设置为```1```：Python语言。

- ```language```参数设置为```3```：已停用的策略类型，只会出现在存量策略中。

- ```language```参数设置为```4```：My语言。

- ```language```参数设置为```5```：PINE语言。

- ```language```参数设置为```6```：Workflow工作流。

- ```language```参数设置为```7```：Rust语言。
- `kw` (string, required): 查询策略的关键字。

- 设置为空字符串表示不使用关键字筛选。

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "all": 1784,
            "strategies": [{
                "category": 1,
                "date": "2024-11-24 00:36:01",
                "description": "...",
                "forked": 0,
                "hits": 0,
                "id": 401124,
                "is_buy": false,
                "is_owner": false,
                "language": 0,
                "last_modified": "2024-11-24 00:36:01",
                "name": "商品期货高频交易策略Penny Jump|CTP Penny Jump (Copy)",
                "profile": {
                    "avatar": "...",
                    "nickname": "eway",
                    "uid": "cc381d795af0912b4fbe4a1bfe00583e"
                },
                "public": 0,
                "tags": "",
                "uid": "cc381d795af0912b4fbe4a1bfe00583e",
                "username": "eway"
            }]
        },
        "error": null
    }
}
```

- all: 符合筛选条件的策略总数。
- strategies: 查询返回的策略详细信息。

##### NewRobot

在当前账号下创建一个实盘。

Parameters:

- `settings` (object, required): 实盘配置参数，```settings```参数格式如下：

```json
{
    "appid":"test",
    "args":[],
    "exchanges":[{"pair":"FUTURES","pid":123}],
    "name":"测试",
    "group":123,
    "node":123,
    "period":60,
    "strategy":123
}
```

- group: 指定实盘分组。
- args: 策略参数，如果策略没有参数则为空数组。
- exchanges: 交易所对象配置，可参考```RestartRobot```接口。

Returns:

```json
{
    "code":0,
    "data":{
        "result":473823,
        "error":null
    }
}
```

- result: 创建成功，返回实盘Id。

使用```eid```配置时，```{"eid":"Futures_CTP","meta":{},"pair":"FUTURES_CTP"}```；配置的敏感信息优宽量化交易平台不会存储。这些数据将直接转发给托管者程序，因此每次创建或重启实盘时必须配置该信息。```meta```具体格式请参考：```GetExchangeList```接口返回数据中的```meta```字段内容。

以CTP协议为例，配置华安期货的信息，```meta```字段结构如下：

```json
"meta":{
    "AppID":"xxx",
    "AuthCode":"xxx",
    "BrokerId":"6020",
    "ClientVer":"BT_T_V001",
    "MDFront":"...",
    "Name":"华安期货(看穿式监管)",
    "Password":"xxx",
    "TDFront":"...",
    "Username":"xxx",
    "V2":true
}
```

```GetExchangeList```接口返回数据中```required```为真的配置项，在配置```meta```时不可为空。```required```为假的配置项在配置```meta```时可为空。例如上例中的```AuthCode```、```Name```。

##### PluginRun

调用平台的**调试工具**功能；仅支持JavaScript语言。

Parameters:

- `settings` (object, required): 调试工具中的设置参数，```settings```配置中包含测试代码，位于```source```属性中。```settings```参数格式如下：

```json
{
    "exchanges":[{"pair":"FUTURES","pid":123}],
    "node":123,
    "period":60,
    "source":"function main() {Log(\"Hello YouQuant\")}"
}
```

- source: 需要调试的代码。
- node: 托管者ID，可指定在哪个托管者上运行实盘。若该值为-1，则表示自动分配。
- exchanges: 交易所对象配置，可参考```RestartRobot```接口。

Returns:

```json
{
    "code":0,
    "data":{
        "result":"{\"logs\":[{\"PlatformId\":\"\",\"OrderId\":\"0\",\"LogType\":6,\"Price\":0,\"Amount\":0,\"Extra\":\"\",\"Currency\":\"\",\"Instrument\":\"\",\"Direction\":\"\",\"Time\":1732525620326},{\"PlatformId\":\"\",\"OrderId\":\"0\",\"LogType\":5,\"Price\":0,\"Amount\":0,\"Extra\":\"Hello YouQuant\",\"Currency\":\"\",\"Instrument\":\"\",\"Direction\":\"\",\"Time\":1732525620330}],\"result\":\"\"}",
        "error":null
    }
}
```

- result: 调试工具成功执行传入的JavaScript代码后返回的测试结果数据。

```{"pid": 1234, "pair": "FUTURES"}```
```{"pid": 1223, "pair": "FUTURES"}```

对于```settings```中的```exchanges```属性，调用```PluginRun```方法时只需设置一个（在调试工具页面使用时也仅支持一个交易所对象）。在```settings```中设置2个交易所对象不会引发报错，但在代码中访问第二个交易所对象时将会报错。

##### GetRobotLogs

获取当前账号下一个实盘的日志信息，所要获取的日志信息对应的实盘Id由```robotId```参数指定。

Parameters:

- `robotId` (number, required): 要获取日志信息的实盘Id，可通过```GetRobotList```方法获取账号下的实盘信息，其中包含实盘Id。
- `logMinId` (number, required): 日志记录的最小Id。
- `logMaxId` (number, required): 日志记录的最大Id。
- `logOffset` (number, required): 偏移量，在由```logMinId```和```logMaxId```确定的范围内，根据```logOffset```跳过指定数量的记录，从而确定数据获取的起始位置。
- `logLimit` (number, required): 从起始位置开始获取的数据记录条数。
- `profitMinId` (number, required): 收益日志的最小Id。
- `profitMaxId` (number, required): 收益日志的最大Id。
- `profitOffset` (number, required): 偏移量，跳过指定数量的记录作为起始位置。
- `profitLimit` (number, required): 从起始位置开始获取的数据记录条数。
- `chartMinId` (number, required): 图表数据记录的最小Id。
- `chartMaxId` (number, required): 图表数据记录的最大Id。
- `chartOffset` (number, required): 偏移量。
- `chartLimit` (number, required): 获取的记录条数。
- `chartUpdateBaseId` (number, required): 查询更新记录的基准Id。
- `chartUpdateDate` (number, required): 数据记录的更新时间戳，将筛选出大于此时间戳的记录。
- `summaryLimit` (number, required): 查询状态栏数据的字节数。该参数为整型，设置为0表示不查询状态栏信息，设置为非0值表示需要查询的状态栏信息字节数（此接口不限制数据量，可指定较大的summaryLimit参数以获取所有状态栏信息），状态栏数据存储在返回数据的```summary```字段中。

Returns:

```json
{
    "code": 0,
    "data": {
        "result": {
            "chart": "",
            "chartTime": 0,
            "logs": [{
                "Total": 8,
                "Max": 94,
                "Min": 87,
                "Arr": []
            }, {
                "Total": 0,
                "Max": 0,
                "Min": 0,
                "Arr": []
            }, {
                "Total": 0,
                "Max": 0,
                "Min": 0,
                "Arr": []
            }],
            "node_id": 123,
            "online": true,
            "refresh": 1732520711000,
            "status": 4,
            "summary": "...",
            "updateTime": 1732520715044,
            "wd": 0
        },
        "error": null
    }
}
```

- logs: 日志信息；查询出的若干条日志数据存储在Arr字段中。
  logs中第一个数据结构为实盘数据库中策略日志表的日志记录。
  logs中第二个数据结构为实盘数据库中收益日志表的日志记录。
  logs中第三个数据结构为实盘数据库中图表日志表的日志记录。
- summary: 实盘状态栏数据。

- 数据库中的策略日志表
  返回数据中```logs```的属性值（数组结构）的第一个元素中（日志数据）```Arr```属性值描述如下：

  ```plaintext
  'Arr': [
      [12, 5, '', '', 0, 0, '[]', 1635495362912, '', ''],
      [11, 3, 'Futures_Futu', '', 0, 0, 'Buy(1826.08, 1000): TrdMarket_CN: 缺少必要的参数: secMarket', 1635495362904, '', '']
  ]
  ```

  |id|logType|eid|orderId|price|amount|extra|date|contractType|direction|
  |-|-|-|-|-|-|-|-|-|-|
  |12|5|''|''|0|0|'[]'|1635495362912|''|''|
  |11|3|'Futures_Futu'|''|0|0|'Buy(1826.08, 1000): TrdMarket_CN: 缺少必要的参数: secMarket'|1635495362904|''|''|

  ```extra```为打印日志的附加信息。

  ```logType```值对应的日志类型描述如下：

  | logType: | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
  | - | - | - | - | - | - | - | - |
  | logType意义：| BUY | SALE | RETRACT | ERROR | PROFIT | MESSAGE | RESTART |
  | 中文意义 | 买入订单日志 | 卖出订单日志 | 撤单 | 错误 | 收益 | 日志 | 重启 |
- 数据库中的收益图表日志表
  该图表日志表数据与策略日志表中的收益日志保持一致。

  ```plaintext
  "Arr": [
      [202, 2515.44, 1575896700315],
      [201, 1415.44, 1575896341568]
  ]
  ```

  以其中一条日志数据为例：

  ```plaintext
  [202, 2515.44, 1575896700315]
  ```

  ```202```为日志ID，```2515.44```为收益数值，```1575896700315```为时间戳。
- 数据库中的图表日志表

  ```plaintext
  "Arr": [
      [23637, 0, "{\"close\":648,\"high\":650.5,\"low\":647,\"open\":650,\"x\":1575960300000}"],
      [23636, 5, "{\"x\":1575960300000,\"y\":3.0735}"]
  ]
  ```

  以其中一条日志数据为例：

  ```plaintext
  [23637, 0, "{\"close\":648,\"high\":650.5,\"low\":647,\"open\":650,\"x\":1575960300000}"],
  ```

  ```23637```为日志ID，```0```为图表数据系列索引，最后的数据```"{\"close\":648,\"high\":650.5,\"low\":647,\"open\":650,\"x\":1575960300000}"```为日志数据，该条数据为图表上的K线数据。

## MCP 服务

把优宽量化接入Claude Code、Codex、Cursor等AI编程助手（AI agent）后，可以直接用对话完成写策略、回测、创建和管理实盘、查看日志与收益。AI助手通过平台提供的MCP（Model Context Protocol）服务调用这些功能，用的是一把专门为它创建的API KEY，权限由你在授权时决定，随时可以修改或吊销。

### 一句话接入

在AI助手里输入：

```text
读 https://www.youquant.com/agent/setup.zh-CN.md 然后接入优宽量化
```

AI助手会按这份说明完成以下步骤，你只需要在浏览器里点一次同意：

1. AI助手向平台申请授权，然后给出一个授权链接（形如```https://www.youquant.com/agent/authorize?code=XXXX-XXXX```），链接10分钟内有效。
2. 在已登录优宽量化的浏览器中打开链接，确认申请者名称和权限后点击同意。可以在页面上取消勾选不想给的权限。
3. AI助手取得API KEY，写入自己的MCP配置并连接。之后就可以直接对它说「列出我的实盘」「给这个策略跑一次回测」。

申请时AI助手会用「名字 @ 机器名」（例如```Claude Code @ MacBook```）作为这把API KEY的名称。同一个名称再次申请并同意时，旧的API KEY会被吊销、换成新的，重复接入不会累积多余的API KEY。

### 权限

| 权限 | 允许的操作 | 默认 |
| - | - | - |
| read | 查看策略、实盘、托管者、交易所账户列表与详情，读取日志、消息、账户概览（不含任何密钥） | 是 |
| backtest | 发起、查询、停止回测，参数调优 | 是 |
| write | 保存策略与版本、分组、告警开关，修改已停止实盘的配置 | 是 |
| trade | 创建、启动、停止实盘，给实盘发送交互命令（会扣费并真实下单） | 是 |
| danger | 删除策略、实盘、托管者，公开策略 | 否 |

```danger```权限默认不授予，只有AI助手明确申请、并在授权页面勾选时才会获得。AI助手调用```[trade]```或```[danger]```类工具前，应当先向你确认。

### 手动配置

不能执行命令的客户端（例如Cherry Studio）可以手动配置：

1. 在「账号设置 → API KEY」（```https://www.youquant.com/m/account#apikey```）创建API KEY，记下Access Key和Secret Key。
2. 在客户端添加一个MCP服务，类型选Streamable HTTP：
   - URL：```https://www.youquant.com/api/mcp/<Access Key>```
   - 请求头：```Authorization: Bearer <Secret Key>```

Secret Key只能放在请求头里，不能写进URL。各客户端的配置示例：

```bash
# Claude Code
claude mcp add --transport http youquant "https://www.youquant.com/api/mcp/<Access Key>" \
    --header "Authorization: Bearer <Secret Key>"
```

```json
{
    "mcpServers": {
        "youquant": {
            "url": "https://www.youquant.com/api/mcp/<Access Key>",
            "headers": {"Authorization": "Bearer <Secret Key>"}
        }
    }
}
```

上面的JSON用于Cursor（```~/.cursor/mcp.json```）等支持Streamable HTTP的客户端；Claude Desktop需要通过```npx mcp-remote```转接，见接入说明原文。

### 安装skills（推荐）

skills是给AI助手阅读的平台知识包：平台操作流程、完整的API文档、各编程语言的策略写法、回测和指标。装上之后AI助手写出的策略更准确。在终端执行：

```bash
npx skills add fmzquant/skills --global --yes -a claude-code
```

```-a```后面填你使用的AI助手名称（claude-code、codex、cursor、gemini-cli等）。也可以直接在GitHub阅读：```https://github.com/fmzquant/skills```。

### 可用的工具

连接后AI助手可以使用以下工具，完整说明以AI助手看到的工具列表为准：

- ```read```：```ping```、```get_account_summary```、```list_exchanges```、```list_platforms```、```list_nodes```、```list_strategies```、```get_strategy```、```search_strategy```、```list_strategy_versions```、```get_strategy_version```、```list_robots```、```get_robot```、```get_robot_logs```、```get_robot_profit```、```get_robot_output```、```list_messages```、```list_groups```、```get_klines```、```get_app```、```read_app_file```、```revoke_my_key```
- ```backtest```：```run_backtest```、```get_backtest```、```list_backtests```、```stop_backtest```、```tune_parameters```、```finish_tuning```
- ```write```：```save_strategy```、```edit_strategy```、```save_strategy_version```、```delete_strategy_version```、```save_strategy_backtest```、```write_app_file```、```delete_app_file```、```upload_app_bundle```、```set_app_settings```、```update_robot```、```save_group```、```move_to_group```、```delete_group```、```set_robot_alert```、```set_node_alert```、```delete_messages```
- ```trade```：```create_robot```、```start_robot```、```stop_robot```、```restart_robot```、```send_robot_command```，以及交易终端插件工具```plugin_*```（查询行情、下单等）
- ```danger```：```delete_strategy```、```delete_robot```、```delete_node```、```publish_strategy```

一个典型的流程：```list_platforms```和```list_nodes```了解账户里有哪些交易所账户和托管者；```save_strategy```保存新策略，改已有策略用```edit_strategy```只替换要改的几处；```run_backtest```和```get_backtest```回测，代码有错会在回测里报出；需要找更好的参数时用```tune_parameters```，它会检验参数是否只是碰巧，见`回测系统参数调优`；确认后```create_robot```创建实盘，再用```get_robot```、```get_robot_logs```观察运行情况。

策略代码较大（超过约40KB）时，```get_strategy```默认只返回开头一段和总行数：AI助手先用```search_strategy```找到要看的位置，再用```get_strategy```的```from_line```、```to_line```只读那几行，需要整份时传```full: true```。历史版本也可以这样读：```get_strategy_version```支持同样的参数，```search_strategy```传```version_id```就在那个版本里搜索。

### 安全与管理

- 交易所的API KEY不经过AI助手：在网页的「交易所」页面添加，AI助手按编号选择。所有工具的返回结果里都不包含任何密钥。
- 在```https://www.youquant.com/m/account#apikey```可以查看AI助手使用的API KEY，修改权限或锁定。权限除了填写上表的权限名，还可以填工具名，用```!工具名```排除某个工具。
- 不再使用时，让AI助手调用```revoke_my_key```吊销它自己的API KEY，或在上面的页面中删除。
- ```stop_robot```只停止实盘，不会平仓。
- 第一次让AI助手创建实盘时，建议先回测，再用模拟盘或小额资金运行。

### 常见问题

- 提示没有在线托管者：创建实盘需要至少一个在线的托管者，见`托管者`。
- 提示回测任务过多：同时运行的回测数量有上限，让AI助手先用```stop_backtest```停止不再需要的回测。
- AI助手说没有某个工具，或者调用被拒绝：这把API KEY没有对应的权限，在API KEY页面修改权限后重新连接。

同一把API KEY也可以用于`扩展API接口`，供脚本和定时任务调用；能用MCP的场景优先使用MCP。

## 交易终端

优宽量化交易平台提供模块化、可定制的[交易终端](https://www.youquant.com/m/trade)页面。用户可以自由添加各种数据模块、交易功能模块，甚至可以自行编写代码开发模块（交易终端插件）。

凭借高度灵活、自由的使用方式，极大地方便了手动交易、半程序化交易的用户。交易终端页面上的各种模块均可拖动、缩放，可修改模块绑定的交易对、交易所等设置，可添加多个同类型的模块。

优宽量化交易平台持续完善交易终端功能，为更好地方便手动交易，推出了交易终端的交易插件功能。

交易终端的相关数据存储在托管者程序（robot可执行文件）的运行目录下，具体路径为：```logs/storage/0```

### 插件原理

原理与**调试工具**相同，将一段代码发送到交易终端页面选定的托管者执行，支持返回图表和表格（调试工具目前也已升级支持此功能）。与**调试工具**功能相同，仅能执行3分钟，该功能不计费。可用于实现辅助手动交易的简单功能，复杂策略仍需运行实盘。

### 插件编写

创建交易终端插件，可在**新建策略**页面将策略类型设置为「交易插件」。交易插件只支持```JavaScript```。

### 插件用途

插件可以运行一段代码，执行一些简单的操作，例如冰山委托、挂单、撤单、计算等任务。与调试工具一样，插件通过 return 返回结果，也可以直接返回图表和表格。
以下列举几个示例，其他功能可自行探索。

- 返回深度的快照
  ```javascript
  // 返回深度的快照
  function main() {
      var tbl = {
          type: 'table',
          title: '深度快照 @ ' + _D(),
          cols: ['#', 'Amount', 'Ask', 'Bid', 'Amount'],
          rows: []
      }
      var d = exchange.GetDepth()
      for (var i = 0; i < Math.min(Math.min(d.Asks.length, d.Bids.length), 15); i++) {
          tbl.rows.push([i, d.Asks[i].Amount, d.Asks[i].Price+'#ff0000', d.Bids[i].Price+'#0000ff', d.Bids[i].Amount])
      }
      return tbl
  }
  ```

  ```python
  def main():
      tbl = {
          "type": "table",
          "title": "深度快照 @ " + _D(),
          "cols": ["#", "Amount", "Ask", "Bid", "Amount"],
          "rows": []
      }
      d = exchange.GetDepth()
      for i in range(min(min(len(d["Asks"]), len(d["Bids"])), 15)):
          tbl["rows"].append([i, d["Asks"][i]["Amount"], str(d["Asks"][i]["Price"]) + "#FF0000", str(d["Bids"][i]["Price"]) + "#0000FF", d["Bids"][i]["Amount"]])
      return tbl
  ```

  ```rust
  fn main() {
      let d = exchange.GetDepth(None).unwrap();
      let n = d.Asks.len().min(d.Bids.len()).min(15);
      let mut rows = Vec::new();
      for i in 0..n {
          rows.push(format!(r#"[{}, {}, "{}#ff0000", "{}#0000ff", {}]"#, i, d.Asks[i].Amount, d.Asks[i].Price, d.Bids[i].Price, d.Bids[i].Amount));
      }
      let tbl = format!(
          r##"{{"type": "table", "title": "深度快照 @ {}", "cols": ["#", "Amount", "Ask", "Bid", "Amount"], "rows": [{}]}}"##,
          _D(None), rows.join(","));

      LogStatus!(format!("`{}`", tbl));
      // Rust 不支持return json 显示表格，可以创建实盘显示状态栏表格
  }
  ```
- 画跨期差价

  ```javascript
  // 画跨期差价
  var chart = {
      __isStock: true,
      title : { text : '差价分析图'},
      xAxis: { type: 'datetime'},
      yAxis : {
          title: {text: '差价'},
          opposite: false
      },
      series : [
          {name : "diff", data : []}
      ]
  }

  function main() {
      exchange.SetContractType('rb2205')   // 实际使用时，需要自行修改需要的合约代码
      var recordsA = exchange.GetRecords(PERIOD_M5)
      exchange.SetContractType('rb2201')   // 实际使用时，需要自行修改需要的合约代码
      var recordsB = exchange.GetRecords(PERIOD_M5)

      for(var i = 0; i < Math.min(recordsA.length, recordsB.length); i++){
          var diff = recordsA[recordsA.length - Math.min(recordsA.length, recordsB.length) + i].Close - recordsB[recordsB.length - Math.min(recordsA.length, recordsB.length) + i].Close
          chart.series[0].data.push([recordsA[recordsA.length - Math.min(recordsA.length, recordsB.length) + i].Time, diff])
      }
      return chart
  }
  ```

  ```python
  chart = {
      "__isStock": True,
      "title": {"text": "差价分析图"},
      "xAxis": {"type": "datetime"},
      "yAxis": {
          "title": {"text": "差价"},
          "opposite": False
      },
      "series": [
          {"name": "diff", "data": []}
      ]
  }

  def main():
      exchange.SetContractType("rb2205")
      recordsA = exchange.GetRecords(PERIOD_M5)
      exchange.SetContractType("rb2201")
      recordsB = exchange.GetRecords(PERIOD_M5)

      for i in range(min(len(recordsA), len(recordsB))):
          diff = recordsA[len(recordsA) - min(len(recordsA), len(recordsB)) + i].Close - recordsB[len(recordsB) - min(len(recordsA), len(recordsB)) + i].Close
          chart["series"][0]["data"].append([recordsA[len(recordsA) - min(len(recordsA), len(recordsB)) + i]["Time"], diff])
      return chart
  ```

**策略广场**中还有其他范例可供参考，例如逐笔小量买入/卖出。

### 使用方式

- 添加交易终端插件模块
  在交易终端页面打开模块添加菜单，当前优宽量化交易平台账号策略库中的交易终端插件将自动显示在列表中，找到需要添加的插件并点击添加。
  - 运行插件
  点击「执行」按钮，交易终端插件即开始运行。插件不会显示日志信息，但可以返回并显示数据表格。
- 插件运行时间
  交易终端插件的最长运行时间为3分钟，超过3分钟将自动停止运行。

## 调试工具

[调试工具](https://www.youquant.com/m/debug)页面提供了一个用于快速测试实盘代码的免费环境，目前仅支持```JavaScript```语言。

![调试工具](https://www.youquant.com/upload/asset/1777288db46154c25c23e.png)

使用调试工具测试代码时，代码将直接在指定的托管者上运行，最长运行时间为3分钟。支持调用优宽量化交易平台的所有API函数，但仅支持单个交易所对象。

## 远程编辑

![远程编辑截图](https://www.youquant.com/upload/asset/177e04005e5a0eb1cfdf4.png)

支持本地编辑器远程同步策略代码到优宽量化交易平台，支持```Sublime Text```/```Atom```/```Vim```/```VSCode```编辑器。

![远程编辑支持的编辑器插件](https://www.youquant.com/upload/asset/17883e0b1762e2df8fcf7.png)

在策略编辑页面点击「远程编辑」展开插件下载地址按钮，显示当前策略的远程同步密钥（token）。

- 点击「更新密钥」可刷新当前策略的密钥（token）。
- 点击「删除密钥」可删除当前策略的密钥（token）。

点击页面上的```Sublime Text 3 Plugin```/```Atom Plugin```/```Vim Plugin```/```VSCode Plugin```编辑器插件下载按钮，即可跳转至对应的插件项目页面。不同编辑器的插件安装方式略有差异。

## 完整策略的导入与导出

![策略导入导出截图](https://www.youquant.com/upload/asset/177bdc0aee73d5ef7e351.png)

- 下载源码
  导出策略源代码，导出的文件类型取决于策略所使用的编程语言。```JavaScript```策略导出为扩展名为```js```的文件；Python策略导出为扩展名为```py```的文件；My语言（麦语言）策略导出为扩展名为```txt```的文件。
  注意：仅导出策略源代码，不包含策略参数、模板引用等配置信息。

- 导出策略
  导出完整的策略配置，包含策略源代码、参数设置等所有相关信息，导出的文件格式为```xml```。

- 导入策略
  使用「导出策略」功能生成的```xml```文件，在策略编辑页面点击「导入策略」按钮，选择需要导入的```xml```文件即可导入完整的策略配置。
  导入完成后需要点击「保存」按钮以保存策略。

## 多语言支持

策略名称与策略参数的描述均可采用```中文|英文```的格式书写，网页会自动识别并按语言显示。在其它使用位置，例如**策略描述**、**使用说明**等```Markdown```格式的文本中，可以使用```[trans]中文|英文[/trans]```或```[trans]中文||英文[/trans]```的格式，同样能够实现自动识别语言的效果。切换语言后，刷新网页即可生效。

在策略代码中，可写入字符串的函数同样支持语言切换，例如```Log()```函数、```LogStatus()```函数等。

```javascript
function main() {
    Log("[trans]日志|log[/trans]")
    var table = {
        type: "table",
        title: "[trans]操作|option[/trans]",
        cols: ["[trans]列1|col1[/trans]", "[trans]列2|col2[/trans]", "[trans]操作|option[/trans]"],
        rows: [
            ["[trans]甲醇|MA[/trans]", "[trans]螺纹钢|rb[/trans]", {"type": "button", "cmd": "coverAll", "name": "平仓|cover", "description": "描述|description"}]  // 注意：按钮中不用加[trans]标签
        ]
    }
    LogStatus("[trans]信息|message[/trans]", "\n`" + JSON.stringify(table) + "`")
    throw "[trans]错误|error[/trans]"
}
```

```python
import json

def main():
    Log("[trans]日志|log[/trans]")
    table = {
        "type": "table",
        "title": "[trans]操作|option[/trans]",
        "cols": ["[trans]列1|col1[/trans]", "[trans]列2|col2[/trans]", "[trans]操作|option[/trans]"],
        "rows": [
            ["[trans]甲醇|MA[/trans]", "[trans]螺纹钢|rb[/trans]", {"type": "button", "cmd": "coverAll", "name": "平仓|cover", "description": "描述|description"}]
        ]
    }
    LogStatus("[trans]信息|message[/trans]", "\n`" + json.dumps(table) + "`")
    raise Exception("[trans]错误|error[/trans]")
```

```rust
fn main() {
    Log!("[trans]日志|log[/trans]");
    let table = r#"{
        "type": "table",
        "title": "[trans]操作|option[/trans]",
        "cols": ["[trans]列1|col1[/trans]", "[trans]列2|col2[/trans]", "[trans]操作|option[/trans]"],
        "rows": [
            ["[trans]甲醇|MA[/trans]", "[trans]螺纹钢|rb[/trans]", {"type": "button", "cmd": "coverAll", "name": "平仓|cover", "description": "描述|description"}]
        ]
    }"#;
    LogStatus!("[trans]信息|message[/trans]", format!("\n`{}`", table));
    Panic!("[trans]错误|error[/trans]");
}
```

## 实盘、策略分组

在优宽量化交易平台的「实盘」页面和「策略库」页面，可以点击右侧的**分组管理**按钮，对策略和实盘进行分组管理。
例如，在进行策略分组管理时，可以将**模板类库**归为一组、**JavaScript语言的策略**归为一组、**测试用策略**归为一组。
- 策略分组
  ![策略分组](https://www.youquant.com/upload/asset/17766ba9b9aa272085d00.png)

- 实盘分组
  ![实盘分组](https://www.youquant.com/upload/asset/1773408515d0f5930f680.png)

## 实盘展示

优宽量化交易平台提供多种策略实盘展示方式。

### 实盘授权

把部分或全部实盘授权给别人查看或操作，对方用自己的账号登录，不需要你的账号和密码。

#### 授权给别人

1. 在[账号设置页面](https://www.youquant.com/m/account#access)打开「实盘授权」，点击「授权实盘」。
2. 填写对方的用户名或邮箱，选择权限、实盘和到期时间。实盘可以指定几个，也可以选全部，全部包括以后新建的。
3. 对方在同一页面接受后生效。

授权可以随时修改或取消，取消后马上失效。对同一个人只能有一份授权，需要调整时修改它。

#### 权限

| 权限 | 可以做什么 |
| - | - |
| 查看 | 查看实盘的状态、日志和收益 |
| 操作 | 除了查看，还可以启动、停止实盘，发送交互命令，查看和修改策略参数 |

对方不能修改实盘的名称、策略版本、托管者和交易所，也不能删除实盘；看不到交易所的密钥。

- 实盘费用仍从你的账户余额扣除。
- 对方的操作会记在操作记录里，写明是谁做的。
- 授权只在网页和App中有效，对方的API KEY和用它接入的AI助手不能访问这些实盘。
- 需要先验证登录密码才能启动的实盘（例如在公用托管者上运行的），要由你自己启动。

#### 接受别人的授权

别人授权给你的实盘列在同一页面的「别人授权给我的」中，接受后可以在实盘列表里查看，也可以随时退出。

#### 常见用途

- 量化团队分工管理多个实盘。
- 出租策略时，请策略作者协助调试实盘。

### 实盘围观

在优宽量化交易平台[实盘页面](https://www.youquant.com/m/robots)的实盘列表中点击「公开」按钮即可公开展示当前行的实盘。

实盘围观目前支持两种方式：
- 1、在优宽量化交易平台的[实盘围观](https://www.youquant.com/live)页面公开展示实盘。点击「公开」按钮后选择**公开分享**即可。
- 2、创建实盘围观私有链接。
  点击「公开」按钮后选择**内部分享**，设置有效期后即可生成私有链接，用于访问该策略实盘的私有围观页面。

## 策略分享与出租

在[策略库](https://www.youquant.com/m/strategies)页面，点击策略右侧的「操作项」按钮后，弹出菜单中包含分享和出租操作选项。

重要提示：创建和分发策略**注册码**时，请务必仔细确认是「注册码」还是「复制码」，以免误将策略分享出去。

### 策略分享

![策略分享](https://www.youquant.com/upload/asset/17877d57dc36afc004ef6.png)

- 公开分享
  点击「分享」按钮后会弹出对话框，可以选择「公开分享」。策略将完整发布到平台的策略广场，所有用户均可复制该策略。

- 内部分享
  点击「分享」按钮后会弹出对话框，可以选择「内部分享」。设置分享有效期和分享次数后，系统将生成该策略的**复制页面地址**和**复制码**。您可以将其分发给指定的优宽量化交易平台用户。需要该策略的用户通过**复制页面地址**链接访问**复制页面**，输入复制码即可获取策略。获取成功后，策略将自动出现在用户的策略库中。

### 策略出租

![策略出租](https://www.youquant.com/upload/asset/177cb8f6c46c9dde1ce90.png)

- 公开出售
  点击「出租」按钮后会弹出对话框，可以选择「公开出售」。策略即可申请上架（需要通过审核）。

- 内部出售
  点击「出租」按钮后会弹出对话框，可以选择「内部出售」。选择使用天数、最大并发数、注册码数量后，系统会生成该策略的**注册页面地址**和**注册码**。您可以将其分发给指定的优宽量化交易平台用户。需要该策略的用户只需访问**注册页面地址**链接，登录**注册页面**后输入注册码即可获取策略的使用权。策略也会出现在策略库中，但用户只有回测和实盘使用权，无法查看策略源码等信息。并发实盘个数设置为0时表示不限制并发数量，允许无限制地创建实盘。

## 实盘消息推送

在[推送设置页面](https://www.youquant.com/m/account#push)中，可以开启消息推送。

![推送设置](https://www.youquant.com/upload/asset/177a8ccaa36cb3f965930.png)

- 移动端（App）
  开启移动端App推送后，实盘程序发出的推送消息将推送至优宽量化移动端App。
- 邮箱
  开启邮箱推送需先验证邮箱，验证通过后即可接收实盘程序发出的推送消息。
- WebHook
  开启WebHook推送后，例如将推送地址设置为：```http://abc.com/push.php?data={body}```。
  当实盘程序发出推送消息时，平台会向所设置的地址```http://abc.com/push.php?data={body}```发送一个请求（仅支持```GET```方法），并将推送的消息填充至```{body}```位置。

在策略中推送消息
- JavaScript/Python/Rust语言
  在策略代码中使用```Log()```函数，以及其它可在日志区域输出日志信息的函数，例如：```exchange.CreateOrder()```、```exchange.CancelOrder()```等。
  为这些函数传入一个附加参数```@```（即在必要参数之外再增加一个附加参数），例如：```Log("这是推送的消息", "@")```，即可将该条日志信息进行推送，平台会根据「推送设置」执行消息推送。Rust语言中对应为```Log!```宏，用法相同：```Log!("这是推送的消息", "@");```。
- PINE语言/My语言
  在PINE语言/My语言策略所集成的「交易类库」参数中，可以开启交易日志推送，触发交易动作后将自动进行推送。

消息推送存在频率限制，具体规则如下：在一个实盘的20秒周期内，仅保留并推送最后一条消息，其余消息将被过滤，不予推送。

### 消息中心
推送消息同时保存在[消息中心](https://www.youquant.com/m/msg)，和系统提醒、社区回复、工单进展放在一起，可以按类型查看、搜索、标为已读。
不想再收到某个实盘的推送时，在它的消息上选择「不再提醒这个实盘」：以后的消息仍会存进消息中心并直接算作已读，不再发到手机和邮箱，WebHook照常发送。在「不再提醒的来源」里可以恢复。

## 实盘报错、异常退出的常见原因

- 策略静态语法错误

  ![编辑器中语法错误](https://www.youquant.com/upload/asset/1772f504395ed07cf9833.png)

  此类错误较为明显，通常在策略编辑页面可以看到错误标记，在回测时即可发现并纠正。
- 策略运行时错误
  最常见的情况是对函数返回值不进行合法性判断就直接使用。
- 内存占用过度
  在全局变量中保存过多无法进行垃圾回收的内容，导致内存占用过大。
- 函数递归调用
  函数递归调用层数过多，导致超出协程堆栈大小限制。
- 接口业务错误、网络请求错误等
  此类报错会显示相关的交易所对象名称、函数名称、错误相关的消息和原因等信息。此类错误不会导致实盘异常停止（此类报错通常是起因，但并非直接原因，直接原因通常是**未对接口返回值进行合法性判断就直接使用而引起的程序异常**）。
- 平台底层报错
  常见的有```decrypt connector config (<交易所标签>): field '<字段>': AES decrypt failed (wrong password?)```（少数情况下为```secret key decrypt failed (wrong password)```）错误，该错误会导致实盘无法启动。错误原因是修改了优宽量化交易平台的账号密码，导致所有已配置的```API KEY```失效，需要重新配置```API KEY```并重启托管者即可。
- ```interrupt```错误
  该错误是由于程序在执行某个操作（例如访问交易所接口）时，用户点击了实盘页面上的**停止实盘按钮**，实盘停止中断了当前操作而打印的报错信息。该报错不会产生实际影响，仅作为日志记录。

[常见问题汇总](https://www.youquant.com/bbs-topic/8278)。

## 交易所特殊说明、兼容记录

优宽量化交易平台文档记录了交易所特殊说明及兼容记录。

- 某些交易所和金融平台可能具有特定的功能或行为，需要特别注意。这些特殊说明可能包括特定市场的独特属性、交易规则或其他平台特定信息。

- 本用户指南文档记录了优宽量化交易平台API接口的兼容性信息，帮助您了解历史版本的API。

### 交易所特殊说明

- 富途证券
  支持富途牛牛实盘交易与模拟盘交易，需下载[```FutuOpenD```](https://www.futunn.com/download/OpenAPI?lang=zh-CN)软件。
  使用```FutuOpenD```接入模拟交易时，部分股票代码不受支持，因此无法交易；但富途牛牛手机APP支持模拟交易。
  在优宽量化平台上配置交易所对象、运行```FutuOpenD```软件等操作，请参阅[富途证券配置说明文档](https://www.youquant.com/bbs-topic/6270)。

  - 接口调用频率
    ```GetOrder```、```GetOrders```、```GetPositions```、```GetAccount```等函数默认使用**缓存数据**，因此不限制调用频率。
    当有新数据时，```FutuOpenD```会自动更新数据，**缓存数据**也会随之同步更新。

    调用```exchange.IO("refresh", true)```函数可禁用缓存。**禁用缓存**后，调用频率限制为**每30秒内最多请求10次查询**，超过该频率限制将会报错。

  - 股票代码
    例如：```600519.SH```
    - HK 港股
    - US 美股
    - SH 沪股
    - SZ 深股

    在策略代码中，使用```exchange.SetContractType()```函数设置股票代码，例如：

    ```javascript
    function main() {
        var info = exchange.SetContractType("600519.SH")    // 设置为股票600519.SH即贵州茅台，账户即切换到大陆市场
        Log(info)
        Log(exchange.GetAccount())                          // 当前设置的股票为贵州茅台，此时调用GetAccount函数获取账户资产，获取的为大陆市场账户资产
        Log(exchange.GetTicker())                           // 获取股票贵州茅台当前的价格信息
    }
    ```

    ```python
    def main():
        info = exchange.SetContractType("600519.SH")
        Log(info)
        Log(exchange.GetAccount())
        Log(exchange.GetTicker())
    ```

    ```rust
    fn main() {
        let info = exchange.SetContractType("600519.SH");    // 设置为股票600519.SH即贵州茅台，账户即切换到大陆市场
        Log!(info);
        Log!(exchange.GetAccount());                          // 当前设置的股票为贵州茅台，此时调用GetAccount函数获取账户资产，获取的为大陆市场账户资产
        Log!(exchange.GetTicker(None));                       // 获取股票贵州茅台当前的价格信息
    }
    ```

    设置交易方向的函数```exchange.SetDirection```、下单函数```exchange.Buy```/```exchange.Sell```、
    撤单函数```exchange.CancelOrder```、查询订单函数```exchange.GetOrder```等，其使用方法均与期货市场相同。

  - 账户信息数据格式：
    使用```TrdMarket```定义市场，用以区分```香港市场```、```美国市场```与```大陆市场```。

    摘录自[```Futu API```文档](https://openapi.futunn.com/futu-api-doc/)：

    ```go
    const (
        TrdMarket_TrdMarket_Unknown TrdMarket = 0 //未知市场
        TrdMarket_TrdMarket_HK      TrdMarket = 1 //香港市场
        TrdMarket_TrdMarket_US      TrdMarket = 2 //美国市场
        TrdMarket_TrdMarket_CN      TrdMarket = 3 //大陆市场
        TrdMarket_TrdMarket_HKCC    TrdMarket = 4 //香港A股通市场
        TrdMarket_TrdMarket_Futures TrdMarket = 5 //期货市场
    )
    ```

    获取账户信息数据时，```exchange.GetAccount()```函数返回：

    ```json
    {
        "Info": [{
            "Header": {
                ...                 // 省略
                "TrdMarket": 1      // Info原始信息中，市场ID，表示该账户资产用于香港市场交易
            },
            "Funds": {              // 账户在该市场的资产信息
                ...
            }
        }, ...],
        "Balance": 1000000,         // 当前市场的资产数值
        "FrozenBalance": 0
    }
    ```

  - ```FutuOpenD```根据登录的**IP**地址进行地区区分
    对于使用非大陆IP地址登录的账户，在获取行情数据时会有所限制，具体请查阅```FutuOpenD```（富途）官方文档。

### 兼容记录

为兼容历史版本而保留的函数，不推荐继续使用。
- GetRawJSON函数
  该函数返回最近一次API请求的原始响应内容。例如，调用```exchange.GetAccount()```后，再调用```exchange.GetRawJSON()```可获取未经封装的原始数据。注意：易盛协议不支持此函数。
  目前不推荐使用此函数，建议使用优宽量化交易平台API函数返回值中的```Info```字段。例如，```exchange.GetAccount()```函数返回值的```Info```字段包含账户的原始信息。
- GetPosition
  该函数用于请求当前持仓数据。目前不推荐使用此函数，建议使用优宽量化交易平台API函数```exchange.GetPositions()```。
