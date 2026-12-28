# 优宽策略 API 参考

由优宽语法手册（https://www.youquant.com/syntax-guide）生成，只适用于优宽（youquant.com）：全部内置函数、结构体与常量，按商品期货（CTP）与股票证券编写，示例覆盖 JavaScript、Python、Rust。按函数名（如 `exchange.SetContractType`）在本文件内搜索。

## 内置函数

策略代码可以直接调用的全部API，按用途分为全局函数、日志与图表、行情、交易、账户、期货、多线程、TA指标、talib指标和文件系统。

行情、交易、账户、期货函数是交易所对象（`exchange`）的成员函数，只作用于该对象绑定的账户；调用失败时返回空值，用`GetLastError`读取错误信息。商品期货策略调用这些函数前，先用```exchange.IO("status")```确认已连接期货公司前置机。

### Global

全局函数不依赖交易所对象，提供休眠与时间、错误处理与重试、数值格式化、JSON与编码、网络请求、数据持久化、事件监听、实盘间通信和运行环境信息。

最常用的是`Sleep`（轮询间隔）、`_D`（格式化时间）、`_N`（截断小数位）、`_C`（失败重试）、`_G`（持久化保存数据）和`GetLastError`（读取最近的错误）。

#### Version

```
Version()
```

返回系统当前的版本号。

Returns (string): 当前系统的版本号，例如：```3.6```。

输出平台的版本号。

```javascript
function main() {
    Log("version:", Version())
}
```

```python
def main():
    Log("version:", Version())
```

```rust
fn main() {
    Log!("version:", Version());
}
```

系统版本号即托管者程序的版本号。

#### Sleep

```
Sleep(millisecond)
```

休眠函数，使程序暂停运行一段时间。

Parameters:

- `millisecond` (number, required): 休眠时长，单位为毫秒。

暂停10秒。

```javascript
function main() {
    Sleep(1000 * 10)   // 等待10秒钟
    Log("等待了10秒钟")
}
```

```python
def main():
    Sleep(1000 * 10)
    Log("等待了10秒钟")
```

```rust
fn main() {
    Sleep(1000 * 10);   // 等待10秒钟
    Log!("等待了10秒钟");
}
```

例如，执行```Sleep(1000)```函数时，程序将休眠1秒。该函数支持小于1毫秒的休眠操作，例如```Sleep(0.1)```；支持的最小参数为```0.000001```，即纳秒级休眠，1纳秒等于```1e-6```毫秒。

在使用```Python```语言编写策略时，对于轮询间隔、时间等待等操作，应当使用```Sleep(millisecond)```函数，而不建议使用```Python```中```time```库的```time.sleep(second)```函数。因为在回测时，策略中的```time.sleep(second)```函数会使策略程序实际等待相应的时间（而非在回测系统的时间序列上跳过），从而导致回测速度非常缓慢。

#### IsVirtual

```
IsVirtual()
```

判断策略是否在虚拟环境中运行：策略在回测系统中运行，或所有交易所账户均为模拟交易账户。

Returns (bool): 策略在回测系统中运行，或实盘中的所有交易所账户均为模拟交易账户时返回真值，即布尔值：```true```。其他情况下返回假值，即布尔值：```false```。

根据策略运行环境（回测、模拟交易或实盘）输出对应的日志。

```javascript
function main() {
    if (IsVirtual()) {
        Log("当前为回测或模拟交易环境")
    } else {
        Log("当前为实盘环境")
    }
    // 输出：回测中、交易所账户全部是模拟交易时为「当前为回测或模拟交易环境」，连接真实账户的实盘中为「当前为实盘环境」
}
```

```python
def main():
    if IsVirtual():
        Log("当前为回测或模拟交易环境")
    else:
        Log("当前为实盘环境")
    # 输出：回测中、交易所账户全部是模拟交易时为「当前为回测或模拟交易环境」，连接真实账户的实盘中为「当前为实盘环境」
```

```rust
fn main() {
    if IsVirtual() {
        Log!("当前为回测或模拟交易环境");
    } else {
        Log!("当前为实盘环境");
    }
    // 输出：回测中、交易所账户全部是模拟交易时为「当前为回测或模拟交易环境」，连接真实账户的实盘中为「当前为实盘环境」
}
```

此函数用于区分回测、模拟交易与实盘环境。添加交易所时选择「模拟交易」模式的账户使用该交易所的真实行情，订单由托管者在本地撮合成交，不会发送至交易所。策略在实盘中运行时，若所有交易所对象均连接模拟交易账户则返回真值；只要有一个交易所对象连接真实账户就返回假值。期货公司提供的仿真账户（如 SimNow）连接真实柜台接口，不属于虚拟环境。模拟交易的撮合规则和支持的功能见用户指南「交易所 → 模拟交易」。

See also: `GetOS`, `Version`, `GetPid`

#### Mail

```
Mail(smtpServer, smtpUsername, smtpPassword, mailTo, title, body)
```

发送邮件。

Parameters:

- `smtpServer` (string, required): 用于指定邮件发送方的```SMTP```服务器地址。
- `smtpUsername` (string, required): 用于指定邮件发送方的邮箱地址。
- `smtpPassword` (string, required): 用于指定邮件发送方邮箱的```SMTP```服务密码。
- `mailTo` (string, required): 用于指定邮件接收方的邮箱地址。
- `title` (string, required): 邮件标题。
- `body` (string, required): 邮件正文。

Returns (bool): 邮件发送成功时返回真值，例如：```true```；发送失败时返回假值，例如：```false```。

通过SMTP服务器发送邮件。

```javascript
function main(){
    Mail("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body")
}
```

```python
def main():
    Mail("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body")
```

```rust
fn main() {
    Mail("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body");
}
```

```smtpPassword```参数设置的是```SMTP```服务的密码，而非邮箱登录密码。

设置```smtpServer```参数时，如果需要更改端口，可以直接在```smtpServer```参数中加入端口号。例如：QQ邮箱```smtp.qq.com:587```，该端口经测试可用。

如果出现报错：```unencryped connection```，需要修改```Mail```函数的```smtpServer```参数。参数格式为：```ssl://xxx.com:xxx```，例如QQ邮箱```SMTP```的```ssl```连接方式：```ssl://smtp.qq.com:465```，或者```smtp://xxx.com:xxx```。

该函数在回测系统中不起作用。

See also: `Mail_Go`

#### Mail_Go

```
Mail_Go(smtpServer, smtpUsername, smtpPassword, mailTo, title, body)
```

```Mail```函数的异步版本。

Parameters:

- `smtpServer` (string, required): 用于指定邮件发送方的```SMTP```服务地址。
- `smtpUsername` (string, required): 用于指定邮件发送方的邮箱地址。
- `smtpPassword` (string, required): 邮件发送方邮箱的```SMTP```密码。
- `mailTo` (string, required): 用于指定邮件接收方的邮箱地址。
- `title` (string, required): 邮件标题。
- `body` (string, required): 邮件正文。

Returns (object): 立即返回一个并发对象，可以使用该并发对象的```wait```方法获取邮件发送结果。邮件发送成功返回真值（例如：```true```），发送失败返回假值（例如：```false```）。

并发发送两封邮件，再分别等待结果。

```javascript
function main() {
    var r1 = Mail_Go("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body")
    var r2 = Mail_Go("smtp.163.com", "asdf@163.com", "password", "111@163.com", "title", "body")

    var ret1 = r1.wait()
    var ret2 = r2.wait()

    Log("ret1:", ret1)
    Log("ret2:", ret2)
}
```

```python
# 不支持
```

在回测系统中不起作用。

See also: `Mail`

#### SetErrorFilter

```
SetErrorFilter(filters)
```

过滤错误日志。

Parameters:

- `filters` (string, required): 正则表达式字符串。

过滤常见错误信息。

```javascript
function main() {
    SetErrorFilter("502:|503:|tcp|character|unexpected|network|timeout|WSARecv|Connect|GetAddr|no such|reset|http|received|EOF|reused")
}
```

```python
def main():
    SetErrorFilter("502:|503:|tcp|character|unexpected|network|timeout|WSARecv|Connect|GetAddr|no such|reset|http|received|EOF|reused")
```

```rust
fn main() {
    SetErrorFilter("502:|503:|tcp|character|unexpected|network|timeout|WSARecv|Connect|GetAddr|no such|reset|http|received|EOF|reused");
}
```

过滤某个接口的错误信息。

```javascript
function main() {
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票、证券交易无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")

    // 查询一个不存在的订单（id 为 123），故意触发接口报错
    var order = exchange.GetOrder("123")
    Log(order)
    // 过滤 http 502 错误及 GetOrder 接口错误；设置错误过滤后，再次调用 GetOrder 将不再报错
    SetErrorFilter("502:|GetOrder")
    order = exchange.GetOrder("123")
    Log(order)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")

    order = exchange.GetOrder("123")
    Log(order)
    SetErrorFilter("502:|GetOrder")
    order = exchange.GetOrder("123")
    Log(order)
```

```rust
fn main() {
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票、证券交易无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");

    // 查询一个不存在的订单（id 为 123），故意触发接口报错
    let orderId = OrderId { S: "123".to_string(), ..Default::default() };
    let order = exchange.GetOrder(&orderId);
    Log!(order);
    // 过滤 http 502 错误及 GetOrder 接口错误；设置错误过滤后，再次调用 GetOrder 将不再报错
    SetErrorFilter("502:|GetOrder");
    let order = exchange.GetOrder(&orderId);
    Log!(order);
}
```

被此正则表达式匹配的错误日志将不会上传至日志系统。该方法可多次调用（无次数限制）以设置多个过滤条件，多次设置的正则表达式会累积生效。若需重置用于过滤错误日志的正则表达式，可传入空字符串：```SetErrorFilter("")```。

被过滤的日志将不再写入托管者目录下对应实盘 Id 的数据库文件中，从而避免因频繁报错导致数据库文件膨胀。

#### GetPid

```
GetPid()
```

获取实盘进程的 Id。

Returns (string): 返回实盘进程的 Id。

输出实盘进程ID。

```javascript
function main(){
    var id = GetPid()
    Log(id)
}
```

```python
def main():
    id = GetPid()
    Log(id)
```

```rust
fn main() {
    let id = GetPid();
    Log!(id);
}
```

#### GetLastError

```
GetLastError()
```

获取最近一次的错误信息。

Returns (string): 最近一次的错误信息。

查询不存在的订单后读取错误信息。

```javascript
function main(){
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票、证券交易无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    exchange.SetContractType("rb888")

    // 由于不存在编号为 123 的订单，因此会触发错误
    exchange.GetOrder("123")
    var error = GetLastError()
    Log(error)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")

    exchange.GetOrder("123")
    error = GetLastError()
    Log(error)
```

```rust
fn main() {
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票、证券交易无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    exchange.SetContractType("rb888").unwrap();

    // 由于不存在编号为 123 的订单，因此会触发错误
    let id = OrderId { S: "123".to_string(), ..Default::default() };
    let _ = exchange.GetOrder(&id);
    let error = GetLastError();
    Log!(error);
}
```

该函数在回测系统中不起作用。

#### GetCommand

```
GetCommand()
```

获取策略的交互命令。

Returns (string): 返回的命令格式为```ControlName:Data```，其中```ControlName```为控件名称，```Data```为控件中输入的数据。如果交互控件不包含输入框、下拉框等输入组件（例如：不带输入框的按钮控件），则返回的命令格式为```ControlName```，即仅返回控件名称。

检测交互命令，并在检测到交互命令时使用```Log```函数输出该交互命令。

```javascript
function main(){
    while(true) {
        var cmd = GetCommand()
        if (cmd) {
            Log(cmd)
        }
        Sleep(1000)
    }
}
```

```python
def main():
    while True:
        cmd = GetCommand()
        if cmd:
            Log(cmd)
        Sleep(1000)
```

```rust
fn main() {
    loop {
        if let Some(cmd) = GetCommand(0) {
            Log!(cmd);
        }
        Sleep(1000);
    }
}
```

例如，在策略交互控件中添加一个不带输入框的控件，将交互控件命名为：```buy```，控件描述信息设置为：```买入```，这是一个按钮控件。接着再添加一个带输入框的控件，将交互控件命名为：```sell```，控件描述信息设置为：```卖出```，这是一个由按钮和输入框组合而成的交互控件。

在策略中编写交互代码，以响应不同的交互控件：

```javascript
function main() {
    while (true) {
        LogStatus(_D())
        var cmd = GetCommand()
        if (cmd) {
            Log("cmd:", cmd)
            var arr = cmd.split(":")
            if (arr[0] == "buy") {
                Log("买入，该控件不带数量")
            } else if (arr[0] == "sell") {
                Log("卖出，该控件带数量：", arr[1])
            } else {
                Log("其它控件触发：", arr)
            }
        }
        Sleep(1000)
    }
}
```

```python
def main():
    while True:
        LogStatus(_D())
        cmd = GetCommand()
        if cmd:
            Log("cmd:", cmd)
            arr = cmd.split(":")
            if arr[0] == "buy":
                Log("买入，该控件不带数量")
            elif arr[0] == "sell":
                Log("卖出，该控件带数量：", arr[1])
            else:
                Log("其它控件触发：", arr)
        Sleep(1000)
```

```rust
fn main() {
    loop {
        LogStatus!(_D(None));
        if let Some(cmd) = GetCommand(0) {
            Log!("cmd:", cmd);
            let arr: Vec<&str> = cmd.split(':').collect();
            if arr[0] == "buy" {
                Log!("买入，该控件不带数量");
            } else if arr[0] == "sell" {
                Log!("卖出，该控件带数量：", arr[1]);
            } else {
                Log!("其它控件触发：", arr);
            }
        }
        Sleep(1000);
    }
}
```

该函数在回测系统中不起作用。

#### GetMeta

```
GetMeta()
```

获取生成策略注册码时写入的 Meta 值。

Returns (string): ```Meta```数据。

应用场景示例：使用 ```Meta``` 限制策略可操作的资产数量。

```javascript
function main() {
    // 策略允许的计价币最大资产数量
    var maxBaseCurrency = null

    // 获取创建注册码时的元数据
    var level = GetMeta()

    // 检测 Meta 对应的条件
    if (level == "level1") {
        // -1 表示不限制
        maxBaseCurrency = -1
    } else if (level == "level2") {
        maxBaseCurrency = 10
    } else if (level == "level3") {
        maxBaseCurrency = 1
    } else {
        maxBaseCurrency = 0.5
    }

    // 鉴于此为测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断连接期货公司前置机成功后，立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    exchange.SetContractType("rb888")

    while(true) {
        Sleep(1000)
        var ticker = exchange.GetTicker()

        // 检测资产数值
        var acc = exchange.GetAccount()
        if (maxBaseCurrency != -1 && maxBaseCurrency < acc.Balance + acc.FrozenBalance) {
            // 停止执行策略交易逻辑
            LogStatus(_D(), "level:", level, "持仓超过注册码的使用限制，不再执行策略交易逻辑！")
            continue
        }

        // 其他交易逻辑

        // 正常输出状态栏信息
        LogStatus(_D(), "level:", level, "策略正常运行！ticker 数据：\n", ticker)
    }
}
```

```python
def main():
    maxBaseCurrency = null
    level = GetMeta()

    if level == "level1":
        maxBaseCurrency = -1
    elif level == "level2":
        maxBaseCurrency = 10
    elif level == "level3":
        maxBaseCurrency = 1
    else:
        maxBaseCurrency = 0.5

    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")

    while True:
        Sleep(1000)
        ticker = exchange.GetTicker()
        acc = exchange.GetAccount()
        if maxBaseCurrency != -1 and maxBaseCurrency < acc["Balance"] + acc["FrozenBalance"]:
            LogStatus(_D(), "level:", level, "持仓超过注册码的使用限制，不再执行策略交易逻辑！")
            continue

        # 其他交易逻辑

        # 正常输出状态栏信息
        LogStatus(_D(), "level:", level, "策略正常运行！ticker 数据：\n", ticker)
```

```rust
fn main() {
    // 策略允许的计价币最大资产数量
    let maxBaseCurrency;

    // 获取创建注册码时的元数据
    let meta = GetMeta();
    let level = meta.as_str().unwrap_or("");

    // 检测 Meta 对应的条件
    if level == "level1" {
        // -1 表示不限制
        maxBaseCurrency = -1.0;
    } else if level == "level2" {
        maxBaseCurrency = 10.0;
    } else if level == "level3" {
        maxBaseCurrency = 1.0;
    } else {
        maxBaseCurrency = 0.5;
    }

    // 鉴于此为测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断连接期货公司前置机成功后，立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    exchange.SetContractType("rb888").unwrap();

    loop {
        Sleep(1000);
        let ticker = exchange.GetTicker(None).unwrap();

        // 检测资产数值
        let acc = exchange.GetAccount().unwrap();
        if maxBaseCurrency != -1.0 && maxBaseCurrency < acc.Balance + acc.FrozenBalance {
            // 停止执行策略交易逻辑
            LogStatus!(_D(None), "level:", level, "持仓超过注册码的使用限制，不再执行策略交易逻辑！");
            continue;
        }

        // 其他交易逻辑

        // 正常输出状态栏信息
        LogStatus!(_D(None), "level:", level, "策略正常运行！ticker 数据：\n", ticker);
    }
}
```

应用场景：需要对不同的策略租用者进行资金限制。生成注册码时设置的```Meta```值长度不能超过 190 个字符，```GetMeta()```函数仅支持实盘环境。

如果生成策略注册码时未设置元数据（```Meta```），则```GetMeta()```函数返回空值。

该函数在回测系统中不起作用。

#### Dial

```
Dial(address)
Dial(address, timeout)
Dial(address, options)
```

用于原始的```Socket```访问，支持```tcp```、```udp```、```tls```、```unix```协议。

支持 4 种主流的通信协议：```mqtt```、```nats```、```amqp```、```kafka```。

支持连接数据库，可连接的数据库包括：```sqlite3```、```mysql```、```postgres```、```clickhouse```。

Parameters:

- `address` (string, required): 请求地址。
- `timeout` (number, optional): 超时时间，单位为秒。
- `options` (object, optional): 连接配置选项。

Returns (object): 如果连接超时，```Dial()```函数返回空值；正常调用时返回一个连接对象，该对象包含三个方法：```read```、```write```和```close```。```read```方法用于读取数据，```write```方法用于发送数据，```close```方法用于关闭连接。```read```的参数与缓冲区行为见备注。

Dial 函数调用示例：

```javascript
function main(){
    // Dial 支持 tcp://、udp://、tls://、unix:// 协议，可传入一个参数指定超时的秒数
    var client = Dial("tls://www.baidu.com:443")
    if (client) {
        // write 可再跟一个数字参数指定超时，write 返回成功发送的字节数
        client.write("GET / HTTP/1.1\nConnection: Closed\n\n")
        while (true) {
            // read 可再跟一个数字参数指定超时，单位：毫秒。返回 null 表示出错、超时或 socket 已关闭
            var buf = client.read()
            if (!buf) {
                break
            }
            Log(buf)
        }
        client.close()
    }
}
```

```python
def main():
    client = Dial("tls://www.baidu.com:443")
    if client:
        client.write("GET / HTTP/1.1\nConnection: Closed\n\n")
        while True:
            buf = client.read()
            if not buf:
                break
            Log(buf)
        client.close()
```

```rust
fn main() {
    // Dial 支持 tcp://、udp://、tls://、unix:// 协议，可使用 Dial::new(addr, timeout) 指定超时的秒数
    let mut client = Dial("tls://www.baidu.com:443");
    if client.Valid() {
        // write 的第二个数字参数指定超时，write 返回成功发送的字节数
        client.write("GET / HTTP/1.1\nConnection: Closed\n\n", 0);
        loop {
            // read 的数字参数指定超时，单位：毫秒。返回空字符串表示出错、超时或 socket 已关闭
            let buf = client.read(0);
            if buf == "" {
                break;
            }
            Log!(buf);
        }
        client.close();
    }
}
```

Dial函数连接数据库时返回的连接对象具有2个独有的方法函数：

    - ```exec(sqlString)```: 用于执行SQL语句，使用方式与```DBExec()```函数类似。

    - ```fd()```: ```fd()```函数返回一个句柄（例如：句柄变量为handle），用于在其它线程中重连（即使Dial创建的连接对象已通过```close()```函数关闭连接），只需将该句柄传入```Dial()```函数即可重用连接，例如：```Dial(handle)```。

    以下是使用Dial函数连接```sqlite3```数据库的示例。

```javascript
var client = null
function main() {
    // client = Dial("sqlite3://:memory:")   // 使用内存数据库
    client = Dial("sqlite3://test1.db")      // 打开/连接托管者所在目录的数据库文件

    // 记录句柄
    var sqlite3Handle = client.fd()
    Log("sqlite3Handle:", sqlite3Handle)

    // 查询数据库中的表
    var ret = client.exec("SELECT name FROM sqlite_master WHERE type='table'")
    Log(ret)
}

function onexit() {
    Log("执行client.close()")
    client.close()
}
```

```python
// 不支持
```

```rust
fn main() {
    // let mut client = Dial("sqlite3://:memory:");   // 使用内存数据库
    let mut client = Dial("sqlite3://test1.db");      // 打开/连接托管者所在目录的数据库文件

    // Rust 的连接对象不支持 fd() 方法

    // 查询数据库中的表
    let ret = client.exec("SELECT name FROM sqlite_master WHERE type='table'");
    Log!(format!("{:?}", ret));

    Log!("执行client.close()");
    client.close();
}
```

```address```参数的详细说明：在标准地址```wss://xxx.xxx.xxx:10441/websocket?compress```之后，以```|```符号进行分隔。如果参数字符串中包含```|```字符，则使用```||```作为分隔符。分隔符之后的部分为功能参数设置，各参数之间使用```&```字符连接。

例如，同时设置```ss5```代理与压缩参数时，可写作：

```Dial("wss://baidu.com/stream|proxy=socks5://xxx:9999&compress=gzip_raw&mode=recv")```

|Dial函数的address参数支持的功能|参数说明|
| - | - |
|WebSocket协议数据压缩相关的参数：compress=参数值|compress用于指定压缩方式，可选值包括gzip_raw、gzip等。如果所用的gzip并非标准gzip，可使用扩展方式：gzip_raw|
|WebSocket协议数据压缩相关的参数：mode=参数值|mode用于指定压缩模式，可选dual、send、recv三种。dual为双向压缩，即发送和接收均使用压缩数据；send为仅发送压缩数据；recv为接收压缩数据并在本地解压缩。|
|WebSocket协议启用compression设置：enableCompression=true|设置enableCompression=false可关闭该功能，默认不启用。|
|WebSocket协议设置底层自动重连相关的参数：reconnect=参数值|reconnect用于设置是否自动重连，reconnect=true表示启用重连。未设置该参数时默认不重连。|
|WebSocket协议设置底层自动重连相关的参数：interval=参数值|interval为重试时间间隔，单位为毫秒。例如interval=10000表示重试间隔为10秒；未设置时默认为1秒，即interval=1000。|
|WebSocket协议设置底层自动重连相关的参数：payload=参数值|payload为WebSocket重连时需要发送的订阅消息，例如：payload=okok。|
|socks5代理的相关参数：proxy=参数值|proxy用于设置ss5代理，参数值格式为：socks5://name:pwd@192.168.0.1:1080，其中name为ss5服务端用户名，pwd为ss5服务端登录密码，1080为ss5服务的端口。|
|WebSocket接收缓冲区上限：qsize=参数值|qsize为接收缓冲区最多保存的消息条数，不设置时默认4096。|
|WebSocket接收缓冲区上限：qbytes=参数值|qbytes为接收缓冲区最多保存的字节数，不设置时默认16777216（16MB）。|

```Dial()```函数仅支持实盘。

使用Dial函数连接数据库时，连接字符串的编写可参考各数据库的Go语言驱动项目。

| 支持的数据库 | 驱动项目 | 连接字符串（Connection String） | 备注 |
| - | - | - | - |
| sqlite3 | github.com/mattn/go-sqlite3 | sqlite3://file:test.db?cache=shared&mode=memory | ```sqlite3://```前缀表示使用sqlite3数据库，调用示例：```Dial("sqlite3://test1.db")``` |
| mysql | github.com/go-sql-driver/mysql | mysql://username:yourpassword@tcp(localhost:3306)/yourdatabase?charset=utf8mb4 | -- |
| postgres | github.com/lib/pq | postgres://user=postgres dbname=yourdatabase sslmode=disable password=yourpassword host=localhost port=5432 | -- |
| clickhouse | github.com/ClickHouse/clickhouse-go | clickhouse://tcp://host:9000?username=username&password=yourpassword&database=youdatabase | -- |

目前仅JavaScript语言支持在Dial函数中使用```mqtt```、```nats```、```amqp```、```kafka```通信协议。以下以JavaScript语言的策略代码为例，展示```mqtt```、```nats```、```amqp```、```kafka```四种协议的使用示例：

```javascript
// 需要先配置并部署完成各个协议的代理服务器
// 为便于演示，主题test_topic的订阅（read操作）与发布（write操作）均在当前策略中进行

var arrConn = []
var arrName = []

function main() {
    LogReset(1)
    conn_nats = Dial("nats://admin@127.0.0.1:4222?topic=test_topic")
    conn_mqtt = Dial("mqtt://127.0.0.1:1883?topic=test_topic")
    conn_amqp = Dial("amqp://q:admin@127.0.0.1:5672/?queue=test_Queue")
    conn_kafka = Dial("kafka://localhost:9092/test_topic")
    arrConn = [conn_nats, conn_amqp, conn_mqtt, conn_kafka]
    arrName = ["nats", "amqp", "mqtt", "kafka"]

    while (true) {
        for (var i in arrConn) {
            var conn = arrConn[i]
            var name = arrName[i]

            // 写数据
            conn.write(name + ", time: " + _D() + ", test msg.")

            // 读数据
            var readMsg = conn.read(1000)
            Log(name + " readMsg: ", readMsg, "#FF0000")
        }

        Sleep(1000)
    }
}

function onexit() {
    for (var i in arrConn) {
        arrConn[i].close()
        Log("关闭", arrName[i], "连接")
    }
}
```

Dial函数在访问Websocket接口时，支持设置wss请求头：

```javascript

let options = {"headers": {"Authorization": "Bearer token123"}}

let conn = Dial("wss://api.example.com/ws", options)

```

```python

options = {"headers": {"Authorization": "Bearer token123"}}

conn = Dial("wss://api.example.com/ws", options)

```

##### ```read```方法

```read```方法支持以下参数：
- 不传参数时，函数将阻塞等待，直到有消息到达时才返回。例如：```ws.read()```。
- 传入参数时，参数单位为毫秒，用于指定消息等待的超时时间。例如：```ws.read(2000)```表示超时时间为两秒（2000毫秒）。
- 以下两个参数仅对WebSocket有效：
  传入参数```-1```表示无论是否有消息，函数都立即返回。例如：```ws.read(-1)```。
  传入参数```-2```表示无论是否有消息，函数都立即返回，但仅返回最新的消息，缓冲区中的其余消息将被丢弃。例如：```ws.read(-2)```。

```read()```函数缓冲区说明：

WebSocket协议推送过来的数据，如果策略中两次```read()```函数调用之间的时间间隔过长，可能会造成数据累积。这些数据存储在缓冲区中，缓冲区的数据结构为队列，默认上限为4096条消息或16MB（先到者为准）。超出上限后，最新的数据进入缓冲区，最旧的数据将被清除。上限可以用```address```参数中的```qsize```（条数）、```qbytes```（字节数）调整。

| 场景 | 无参数 | 参数：-1 | 参数：-2 | 参数：2000，单位是毫秒 |
| - | - | - | - | - |
| 缓冲区已有数据 | 立即返回最旧数据 | 立即返回最旧数据 | 立即返回最新数据 | 立即返回最旧数据 |
| 缓冲区无数据 | 阻塞到有数据时返回 | 立即返回空值 | 立即返回空值 | 等待2000毫秒，无数据则返回空值，有数据则返回 |

WebSocket连接断开或底层重连时，```read()```返回空字符串```""```，```write()```返回```0```；可以用```close()```关闭连接，设置了自动重连时不用关闭，底层会自动重连。

#### HttpQuery

```
HttpQuery(url)
HttpQuery(url, options)
```

发送Http请求。

Parameters:

- `url` (string, required): Http请求的url。
- `options` (object, optional): 请求设置，所有字段都可选：```method```、```body```、```headers```、```cookie```、```timeout```（毫秒，```1000```为1秒）、```charset```（对应答数据转码，例如```GB18030```）、```debug```（为```true```时返回完整应答报文，否则只返回应答```Body```），字段说明见`HttpQuery-options`，示例见备注。

Returns (string / object): 返回请求的应答数据。如果返回值为```JSON```字符串，需要自行解析（```JSON.parse()```、```json.loads()```、```JSONParse()```）。

在参数```options```结构中，如果```debug```设置为true，返回值为对象（JSON）；如果```debug```设置为false，返回值为字符串。

HttpQuery函数使用代理设置的示例。

```javascript
function main() {
    // 本次设置代理并发送http请求，无用户名，无密码，此次http请求会通过代理发送
    HttpQuery("socks5://127.0.0.1:8889/http://www.baidu.com/")

    // 本次设置代理并发送http请求，输入用户名和密码，仅HttpQuery当前调用生效，之后再次调用HttpQuery("http://www.baidu.com")这样不会使用代理
    HttpQuery("socks5://username:password@127.0.0.1:8889/http://www.baidu.com/")
}
```

```python
def main():
    # 本次设置代理并发送http请求，无用户名，无密码，此次http请求会通过代理发送
    HttpQuery("socks5://127.0.0.1:8889/http://www.baidu.com/")

    # 本次设置代理并发送http请求，输入用户名和密码，仅HttpQuery当前调用生效
    HttpQuery("socks5://username:password@127.0.0.1:8889/http://www.baidu.com/")
```

```rust
fn main() {
    // 本次设置代理并发送http请求，无用户名，无密码，此次http请求会通过代理发送
    let ret1: String = HttpQuery("socks5://127.0.0.1:8889/http://www.baidu.com/", None);

    // 本次设置代理并发送http请求，输入用户名和密码，仅HttpQuery当前调用生效，之后再次调用HttpQuery("http://www.baidu.com")这样不会使用代理
    let ret2: String = HttpQuery("socks5://username:password@127.0.0.1:8889/http://www.baidu.com/", None);
}
```

```HttpQuery()```函数支持```JavaScript```、```Python```、```Rust```语言。

回测系统中可以使用```HttpQuery()```发送请求（仅支持```GET```请求）以获取数据。

回测时限制访问20个不同的```URL```，并且```HttpQuery()```访问会缓存数据，

相同的```URL```第二次访问时，```HttpQuery()```函数将返回缓存数据，不再发起实际的网络请求。

请求失败（没有收到应答，例如拒绝连接、DNS解析失败、超时、代理失败）时不返回空值，而是在日志中记录包含请求方法和URL的错误信息：```debug```为false时返回空字符串；```debug```为true时返回```StatusCode```为0、带```Error```字段（失败原因）的结构。HTTP状态码为4xx、5xx的应答不算请求失败。

```options```参数示例：
```json
{
    method: "POST",
    body: "a=10&b=20&c=30",
    charset: "UTF-8",
    cookie: "session_id=12345; lang=en",
    debug: false,
    headers: {"TEST-HTTP-QUERY": "123"},
    timeout: 1000
}
```

See also: `HttpQuery_Go`

#### HttpQuery_Go

```
HttpQuery_Go(url)
HttpQuery_Go(url, options)
```

发送HTTP请求，是```HttpQuery```函数的异步版本。

Parameters:

- `url` (string, required): HTTP请求的URL地址。
- `options` (object, optional): 请求设置，与`HttpQuery`的```options```参数相同，所有字段都可选，见`HttpQuery-options`；```debug```为```true```时返回完整应答报文，否则只返回应答```Body```。

Returns (object): 立即返回一个并发对象，用它的```wait```方法取请求结果；结果（包括请求失败时的返回值）与`HttpQuery`的返回值相同。```wait```的超时与重复调用见备注。

同时发起两个异步请求，再分别取回结果。

```javascript
function main() {
    // 创建第一个异步线程
    var r1 = HttpQuery_Go("https://xxx.xxx.xxx")   // https://xxx.xxx.xxx 仅为演示地址，可以是某个数据源
    // 创建第二个异步线程
    var r2 = HttpQuery_Go("https://xxx.xxx.xxx")

    // 获取第一个异步线程调用的返回值
    var tickers1 = r1.wait()
    // 获取第二个异步线程调用的返回值
    var tickers2 = r2.wait()

    // 打印结果
    Log("tickers1:", tickers1)
    Log("tickers2:", tickers2)
}
```

```python
def main():
    # 创建第一个异步请求
    r1 = HttpQuery_Go("https://xxx.xxx.xxx")   # https://xxx.xxx.xxx 仅为演示地址，可以是某个数据源
    # 创建第二个异步请求
    r2 = HttpQuery_Go("https://xxx.xxx.xxx")

    # 获取第一个异步请求的返回值
    tickers1 = r1.wait()
    # 获取第二个异步请求的返回值
    tickers2 = r2.wait()

    # 打印结果
    Log("tickers1:", tickers1)
    Log("tickers2:", tickers2)
```

```rust
fn main() {
    // 创建第一个异步请求，参数与HttpQuery相同（无options时传None）
    let r1 = HttpQuery_Go("https://xxx.xxx.xxx", None);   // https://xxx.xxx.xxx 仅为演示地址，可以是某个数据源
    // 创建第二个异步请求
    let r2 = HttpQuery_Go("https://xxx.xxx.xxx", None);

    // wait(0)一直等待到请求完成，由类型注解决定取Body字符串（String）或完整应答（HttpRet）
    let tickers1: String = r1.wait(0).unwrap_or_default();
    let tickers2: String = r2.wait(0).unwrap_or_default();

    // 打印结果
    Log!("tickers1:", tickers1);
    Log!("tickers2:", tickers2);
}
```

```HttpQuery_Go()```函数支持```JavaScript```、```Python```、```Rust```语言。
```HttpQuery_Go()```主要用于访问交易所无需签名的接口，例如行情信息等公共接口。回测系统不支持```HttpQuery_Go```函数。

```wait```方法可以传入超时参数（毫秒）：不传或传入```0```时一直等待到请求完成，传入```-1```时不等待，传入正数时最多等待该毫秒数。请求尚未完成时```JavaScript```返回```undefined```、```Python```返回```None```，之后可以再次调用```wait```获取结果；结果已被取走后再次调用```wait```时，```JavaScript```抛出异常```routine N already finished```，```Python```记录该错误并返回```None```。

```Rust```中```wait```方法返回```Result```，结果类型由返回值类型注解决定（```String```为应答```Body```，```HttpRet```为完整应答）；请求尚未完成时返回```Err```（```routine N not finished```），之后可以再次调用```wait```；结果取走后再调用```wait```返回```Err```（```routine N already finished```）。

See also: `HttpQuery`

#### Encode

```
Encode(algo, inputFormat, outputFormat, data)
Encode(algo, inputFormat, outputFormat, data, keyFormat, key)
```

此函数根据传入的参数对数据进行编码。

Parameters:

- `algo` (string, required): 编码计算使用的算法，例如```raw```（不使用算法）、```md5```、```sha256```、```sha512```、```keccak256```、```ed25519```、```text.encoder.utf8```，全部取值见备注。
- `inputFormat` (string, required): 用于指定```data```参数的数据格式。```inputFormat```参数支持设置为"raw"、"hex"、"base64"、"string"其中之一。"raw"表示原始数据，"hex"表示```hex```编码数据，"base64"表示```base64```编码数据，"string"表示字符串数据。
- `outputFormat` (string, required): 用于指定输出的数据格式。```outputFormat```参数支持设置为"raw"、"hex"、"base64"、"string"其中之一。"raw"表示原始数据，"hex"表示```hex```编码数据，"base64"表示```base64```编码数据，"string"表示字符串数据。
- `data` (string, required): 所要处理的数据。
- `keyFormat` (string, optional): 用于指定```key```参数的数据格式。```keyFormat```参数支持设置为"raw"、"hex"、"base64"、"string"其中之一。"raw"表示原始数据，"hex"表示```hex```编码数据，"base64"表示```base64```编码数据，"string"表示字符串数据。
- `key` (string, optional): 进行```HMAC```加密时使用的密钥。

当参数```algo```设置为"sign"或"signTx"时，需要提供参数```key```。

当参数```algo```设置为"raw"时，不会使用参数```key```进行```HMAC```加密（因为```HMAC```加密必须指定算法）。

Returns (string): 编码、加密之后的数据。

Encode 函数调用示例。

```javascript
function main() {
    Log(Encode("raw", "raw", "hex", "example", "raw", "123"))            // 6578616d706c65
    Log(Encode("raw", "raw", "hex", "example"))                          // 6578616d706c65
    Log(Encode("sha256", "raw", "hex", "example", "raw", "123"))         // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log(Encode("sha256", "raw", "hex", "example", "", "123"))            // 50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c
    Log(Encode("sha256", "raw", "hex", "example", null, "123"))          // 50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c
    Log(Encode("sha256", "raw", "hex", "example", "string", "123"))      // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba

    Log(Encode("raw", "raw", "hex", "123"))           // 313233
    Log(Encode("raw", "raw", "base64", "123"))        // MTIz

    Log(Encode("sha256", "raw", "hex", "example", "hex", "313233"))      // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log(Encode("sha256", "raw", "hex", "example", "base64", "MTIz"))     // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
}
```

```python
def main():
    Log(Encode("raw", "raw", "hex", "example", "raw", "123"))            # 6578616d706c65
    Log(Encode("raw", "raw", "hex", "example", "", ""))                  # 6578616d706c65
    Log(Encode("sha256", "raw", "hex", "example", "raw", "123"))         # 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log(Encode("sha256", "raw", "hex", "example", "", "123"))            # 50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c

    Log(Encode("sha256", "raw", "hex", "example", "string", "123"))      # 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba

    Log(Encode("raw", "raw", "hex", "123", "", ""))           # 313233
    Log(Encode("raw", "raw", "base64", "123", "", ""))        # MTIz

    Log(Encode("sha256", "raw", "hex", "example", "hex", "313233"))      # 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log(Encode("sha256", "raw", "hex", "example", "base64", "MTIz"))     # 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
```

```rust
fn main() {
    Log!(Encode("raw", "raw", "hex", "example", "raw", "123"));            // 6578616d706c65
    Log!(Encode("raw", "raw", "hex", "example", "", ""));                  // 6578616d706c65
    Log!(Encode("sha256", "raw", "hex", "example", "raw", "123"));         // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log!(Encode("sha256", "raw", "hex", "example", "", "123"));            // 50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c

    Log!(Encode("sha256", "raw", "hex", "example", "string", "123"));      // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba

    Log!(Encode("raw", "raw", "hex", "123", "", ""));           // 313233
    Log!(Encode("raw", "raw", "base64", "123", "", ""));        // MTIz

    Log!(Encode("sha256", "raw", "hex", "example", "hex", "313233"));      // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
    Log!(Encode("sha256", "raw", "hex", "example", "base64", "MTIz"));     // 698d54f0494528a759f19c8e87a9f99e75a5881b9267ee3926bcf62c992d84ba
}
```

参数```algo```还支持以下编码器与解码器："text.encoder.utf8"、"text.decoder.utf8"、"text.encoder.gbk"、"text.decoder.gbk"，用于对字符串进行编码和解码。

```javascript
function main(){
    var ret1 = Encode("text.encoder.utf8", "raw", "hex", "你好")     // e4bda0e5a5bd
    Log(ret1)
    var ret2 = Encode("text.decoder.utf8", "hex", "string", ret1)
    Log(ret2)

    var ret3 = Encode("text.encoder.gbk", "raw", "hex", "你好")      // c4e3bac3
    Log(ret3)
    var ret4 = Encode("text.decoder.gbk", "hex", "string", ret3)
    Log(ret4)
}
```

```python
def main():
    ret1 = Encode("text.encoder.utf8", "raw", "hex", "你好", "", "")     # e4bda0e5a5bd
    Log(ret1)
    ret2 = Encode("text.decoder.utf8", "hex", "string", ret1, "", "")
    Log(ret2)

    ret3 = Encode("text.encoder.gbk", "raw", "hex", "你好", "", "")      # c4e3bac3
    Log(ret3)
    ret4 = Encode("text.decoder.gbk", "hex", "string", ret3, "", "")
    Log(ret4)
```

```rust
fn main() {
    let ret1 = Encode("text.encoder.utf8", "raw", "hex", "你好", "", "");     // e4bda0e5a5bd
    Log!(ret1);
    let ret2 = Encode("text.decoder.utf8", "hex", "string", &ret1, "", "");
    Log!(ret2);

    let ret3 = Encode("text.encoder.gbk", "raw", "hex", "你好", "", "");      // c4e3bac3
    Log!(ret3);
    let ret4 = Encode("text.decoder.gbk", "hex", "string", &ret3, "", "");
    Log!(ret4);
}
```

```Encode()```函数仅支持实盘。若不传入```key```、```keyFormat```参数，则不使用```key```进行加密。

##### ```algo```取值

支持设置为："raw"（不使用算法）、"sign"、"signTx"、"md4"、"md5"、"sha256"、"sha512"、"sha1"、"keccak256"、"sha3.224"、"sha3.256"、"sha3.384"、"sha3.512"、"sha3.keccak256"、"sha3.keccak512"、"sha512.384"、"sha512.256"、"sha512.224"、"ripemd160"、"blake2b.256"、"blake2b.512"、"blake2s.128"、"blake2s.256"。

参数```algo```还支持："text.encoder.utf8"、"text.decoder.utf8"、"text.encoder.gbk"、"text.decoder.gbk"，用于对字符串进行编码与解码。

参数```algo```同样支持"ed25519"算法，并可搭配不同的哈希算法使用，例如可将参数```algo```设置为"ed25519.md5"、"ed25519.sha512"等，同时支持```ed25519.seed```计算。

#### UnixNano

```
UnixNano()
```

获取当前时刻的纳秒级时间戳。

Returns (number): 纳秒级时间戳。

如需获取毫秒级时间戳，可参考以下代码：

```javascript
function main() {
    var time = UnixNano() / 1000000
    Log(_N(time, 0))
}
```

```python
def main():
    time = UnixNano()
    Log(time)
```

```rust
fn main() {
    let time = UnixNano() / 1000000;
    Log!(time);
}
```

See also: `Unix`

#### Unix

```
Unix()
```

获取当前时刻的秒级时间戳。

Returns (number): 返回秒级时间戳。

获取当前秒级时间戳。

```javascript
function main() {
    var t = Unix()
    Log(t)
}
```

```python
def main():
    t = Unix()
    Log(t)
```

```rust
fn main() {
    let t = Unix();
    Log!(t);
}
```

See also: `UnixNano`

#### GetOS

```
GetOS()
```

获取托管者所在设备的操作系统信息。

Returns (string): 操作系统信息。

输出托管者所在系统的信息。

```javascript
function main() {
    Log("GetOS:", GetOS())
}
```

```python
def main():
    Log("GetOS:", GetOS())
```

```rust
fn main() {
    Log!("GetOS:", GetOS());
}
```

例如，运行在 **Mac OS** 操作系统上的托管者，调用 ```GetOS()``` 函数可能返回：```darwin/amd64```。由于苹果电脑采用多种硬件架构，返回值中会一并包含具体的架构信息。其中 ```darwin``` 即 **Mac OS** 系统的名称。

#### MD5

```
MD5(data)
```

计算参数```data```的MD5哈希值。

Parameters:

- `data` (string, required): 需要进行MD5计算的数据。

Returns (string): MD5哈希值。

计算字符串的MD5值。

```javascript
function main() {
    Log("MD5", MD5("hello world"))
}
```

```python
def main():
    Log("MD5", MD5("hello world"))
```

```rust
fn main() {
    Log!("MD5", MD5("hello world"));
}
```

调用```MD5("hello world")```函数后，返回值为：```5eb63bbbe01eeed093cb22bb8f5acdc3```。

See also: `Encode`

#### DBExec

```
DBExec(sql)
```

数据库接口函数。

Parameters:

- `sql` (string, required): **sql** 语句字符串。

Returns (object): 包含 **sql** 语句执行结果的对象，例如：

```json
{"columns":["TS","HIGH","OPEN","LOW","CLOSE","VOLUME"],"values":[[1518970320000,100,99.1,90,100,12345.6]]}
```

支持内存数据库。对于```DBExec```函数的参数，如果**sql**语句以```:```开头，则在内存数据库中执行操作，无需写入文件，速度更快。

适用于无需持久化保存的数据库操作，例如：

```javascript
function main() {
    var strSql = [
        ":CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ].join("")
    var ret = DBExec(strSql)
    Log(ret)

    // 增加一条数据
    Log(DBExec(":INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);"))

    // 查询数据
    Log(DBExec(":SELECT * FROM TEST_TABLE;"))
}
```

```python
def main():
    arr = [
        ":CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ]
    strSql = ""
    for i in range(len(arr)):
        strSql += arr[i]
    ret = DBExec(strSql)
    Log(ret)

    # 增加一条数据
    Log(DBExec(":INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);"))

    # 查询数据
    Log(DBExec(":SELECT * FROM TEST_TABLE;"))
```

```rust
fn main() {
    let arr = [
        ":CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)",
    ];
    let strSql = arr.join("");
    let ret = DBExec(&strSql);
    Log!(format!("{:?}", ret));

    // 增加一条数据
    Log!(format!("{:?}", DBExec(":INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);")));

    // 查询数据
    Log!(format!("{:?}", DBExec(":SELECT * FROM TEST_TABLE;")));
}
```

创建数据表。

```javascript
function main() {
    var strSql = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ].join("")
    var ret = DBExec(strSql)
    Log(ret)
}
```

```python
def main():
    arr = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ]
    strSql = ""
    for i in range(len(arr)):
        strSql += arr[i]
    ret = DBExec(strSql)
    Log(ret)
```

```rust
fn main() {
    let arr = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)",
    ];
    let strSql = arr.join("");
    let ret = DBExec(&strSql);
    Log!(format!("{:?}", ret));
}
```

对数据表中记录进行增、删、改、查（增删改查）操作。

```javascript
function main() {
    var strSql = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ].join("")
    Log(DBExec(strSql))

    // 增加一条数据
    Log(DBExec("INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);"))

    // 查询数据
    Log(DBExec("SELECT * FROM TEST_TABLE;"))

    // 修改数据
    Log(DBExec("UPDATE TEST_TABLE SET HIGH=? WHERE TS=?", 110, 1518970320000))

    // 删除数据
    Log(DBExec("DELETE FROM TEST_TABLE WHERE HIGH=?", 110))
}
```

```python
def main():
    arr = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)"
    ]
    strSql = ""
    for i in range(len(arr)):
        strSql += arr[i]
    Log(DBExec(strSql))

    # 增加一条数据
    Log(DBExec("INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);"))

    # 查询数据
    Log(DBExec("SELECT * FROM TEST_TABLE;"))

    # 修改数据
    Log(DBExec("UPDATE TEST_TABLE SET HIGH=? WHERE TS=?", 110, 1518970320000))

    # 删除数据
    Log(DBExec("DELETE FROM TEST_TABLE WHERE HIGH=?", 110))
```

```rust
fn main() {
    let arr = [
        "CREATE TABLE TEST_TABLE(",
        "TS INT PRIMARY KEY NOT NULL,",
        "HIGH REAL NOT NULL,",
        "OPEN REAL NOT NULL,",
        "LOW REAL NOT NULL,",
        "CLOSE REAL NOT NULL,",
        "VOLUME REAL NOT NULL)",
    ];
    let strSql = arr.join("");
    Log!(format!("{:?}", DBExec(&strSql)));

    // 增加一条数据
    Log!(format!("{:?}", DBExec("INSERT INTO TEST_TABLE (TS, HIGH, OPEN, LOW, CLOSE, VOLUME) VALUES (1518970320000, 100, 99.1, 90, 100, 12345.6);")));

    // 查询数据
    Log!(format!("{:?}", DBExec("SELECT * FROM TEST_TABLE;")));

    // 修改数据，Rust 的 DBExec() 函数只接受单个 SQL 语句字符串参数，不支持 ? 占位符传参，参数值需直接写入语句中
    Log!(format!("{:?}", DBExec("UPDATE TEST_TABLE SET HIGH=110 WHERE TS=1518970320000;")));

    // 删除数据
    Log!(format!("{:?}", DBExec("DELETE FROM TEST_TABLE WHERE HIGH=110;")));
}
```

函数 ```DBExec()``` 通过传入参数操作实盘数据库（SQLite 数据库），可对实盘数据库中的数据执行增、删、查、改等操作，并支持 **SQLite** 语法。实盘数据库中的系统保留表包括 ```kvdb```、```cfg```、```log```、```profit```、```chart```，请勿对这些表进行任何操作。目前不支持**事务**，不建议执行此类操作，否则会引发系统冲突。
  ```DBExec()``` 函数仅支持实盘。

See also: `_G`

#### UUID

```
UUID()
```

生成一个 UUID。

Returns (string): 32 位的 UUID 字符串。

生成两个UUID。

```javascript
function main() {
    var uuid1 = UUID()
    var uuid2 = UUID()
    Log(uuid1, uuid2)
}
```

```python
def main():
    uuid1 = UUID()
    uuid2 = UUID()
    Log(uuid1, uuid2)
```

```rust
fn main() {
    let uuid1 = UUID();
    let uuid2 = UUID();
    Log!(uuid1, uuid2);
}
```

```UUID()``` 函数仅支持在实盘中使用。

#### EventLoop

```
EventLoop()
EventLoop(timeout)
```

监听事件，有任意事件发生时即返回。

Parameters:

- `timeout` (number, optional): 超时时间，单位为毫秒。
参数```timeout```设置为0时，阻塞等待，直到有事件发生才返回；大于0时，设置事件等待的超时时间；小于0时，立即返回最近的事件。

Returns (object): 返回的对象如果不为空值，则返回内容中的```Event```字段表示事件触发类型。返回值结构示例如下：

```json
{"Seq":10,"Event":"tick","ThreadId":0,"Index":0,"Nano":1689216222796834300,"Symbol":"rb2311","Ticker": {...}}
```

连接CTP后等待事件并输出。

```javascript
function main(){
    while(true){
        // 只有在exchange.IO("status")函数返回1（真值）时，才可调用行情、交易等函数
        if(exchange.IO("status")){
            exchange.SetContractType("rb888")
            LogStatus(_D(), "已经连接CTP ！")
            var msg = EventLoop()
            Log(msg)
        } else {
            LogStatus(_D(), "未连接CTP ！")
            Sleep(1000)
        }
    }
}
```

```python
def main():
    while True:
        # 只有在exchange.IO("status")函数返回1（真值）时，才可调用行情、交易等函数
        if exchange.IO("status"):
            exchange.SetContractType("rb888")
            LogStatus(_D(), "已经连接CTP ！")
            msg = EventLoop()
            Log(msg)
        else:
            LogStatus(_D(), "未连接CTP ！")
            Sleep(1000)
```

```rust
fn main() {
    loop {
        // 只有在exchange.IO("status")函数返回1（真值）时，才可调用行情、交易等函数
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            exchange.SetContractType("rb888").unwrap();
            LogStatus!(_D(None), "已经连接CTP ！");
            let msg = EventLoop(0);
            Log!(msg);
        } else {
            LogStatus!(_D(None), "未连接CTP ！");
            Sleep(1000);
        }
    }
}
```

```HttpQuery_Go()```等并发任务在提交时即已登记，即使任务在首次调用```EventLoop()```之前就已完成，也不会错过其完成事件。底层系统封装的队列结构中，每个线程最多缓存10240个事件；如果程序执行过程中没有及时调用```EventLoop()```函数取出事件，超出上限时最早的事件会被丢弃。```EventLoop()```函数的调用不会影响系统底层WebSocket的缓存队列。

对于这些缓存，仍需使用各自的方法取出数据。在```EventLoop()```函数返回之前已经取出的数据，不会在```EventLoop()```函数中产生返回事件。```EventLoop()```函数的主要用途是通知策略层：系统底层已接收到新的网络数据，从而以事件驱动整个策略。当```EventLoop()```函数返回事件时，只需遍历所有数据来源即可。 ```EventLoop()```函数仅支持实盘。

推送数据使用`ctx.subscribe`订阅、使用`ctx.poll`取出；```EventLoop()```会为商品期货CTP自动订阅当前合约的行情和订单回报。在```JavaScript```、```Rust```中，同一线程内的```EventLoop()```与```ctx.poll()```从同一个事件队列中获取事件，因此一个线程只应使用其中一种；```Python```的```EventLoop()```拥有独立的队列，与```ctx.poll()```互不争抢。

在主函数```main()```中调用时，监听主线程的事件。在使用```JavaScript```语言编写的策略中，也可以在```threading.Thread()```函数所创建线程的执行函数中调用，用于监听当前线程的事件。

See also: `Dial`, `ctx.subscribe`, `ctx.poll`

#### _G

```
_G()
_G(k)
_G(k, v)
```

该函数用于持久化保存数据，实现了一个可保存的全局字典功能。数据以键值对（KV）表的结构存储，并永久保存在托管者的本地数据库文件中。

Parameters:

- `k` (string / 空值, optional): 键值对中的键名，不区分大小写。
- `v` (string / number / bool / object / array / 空值, optional): 键值对中的键值，可以是任何能够进行```JSON```序列化的数据。

Returns (string / number / bool / object / array / 空值): 持久化保存的```k-v```键值对中的键值数据。

保存、修改、删除持久化数据。

```javascript
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main(){
    // 设置一个全局变量num，值为1
    _G("num", 1)
    // 更改一个全局变量num，值为字符串ok
    _G("num", "ok")
    // 删除全局变量num
    _G("num", null)
    // 返回全局变量num的值
    Log(_G("num"))
    // 删除所有全局变量
    _G(null)
    // 返回实盘ID
    var robotId = _G()
}
```

```python
def main():
    _G("num", 1)
    _G("num", "ok")
    _G("num", None)
    Log(_G("num"))
    _G(None)
    robotId = _G()
```

```rust
fn main() {
    // 设置一个全局变量num，值为1
    _G!("num", 1);
    // 更改一个全局变量num，值为字符串ok
    _G!("num", "ok");
    // 删除全局变量num
    _G!("num", null);
    // 返回全局变量num的值
    Log!(_G!("num"));
    // Rust 不支持 _G!(null) 删除所有全局变量的形式
    // 返回实盘ID
    let robotId = _G!();
}
```

每个实盘单独使用一个数据库。策略重启或托管者停止运行后，```_G()```函数保存的数据依然会保留。而回测结束后，```_G()```函数在回测系统中保存的数据将被清除。使用```_G()```函数持久化保存数据时，应根据硬件设备的内存和硬盘空间合理使用，切勿滥用。

在实盘运行中，当调用```_G()```函数且不传入任何参数时，```_G()```函数返回当前实盘的```Id```。

调用```_G()```函数时，若参数```v```传入空值，表示删除该```k-v```键值对。

调用```_G()```函数时，若仅传入字符串参数```k```，```_G()```函数返回参数```k```对应的已保存键值。

调用```_G()```函数时，若仅参数```k```传入空值，表示删除所有已记录的```k-v```键值对。

当```k-v```键值对已经持久化保存后，再次调用```_G()```函数，传入已持久化保存的键名作为参数```k```，并传入新的键值作为参数```v```，即可更新该```k-v```键值对。

以实盘Id为```123456```为例，使用```_G()```函数持久化保存的K-V键值数据存储在实盘（即策略实例程序）所属托管者目录下的```/logs/storage/123456/123456.db3```数据库文件中（123456.db3），数据记录在```kvdb```表中。

See also: `DBExec`

#### _D

```
_D()
_D(timestamp)
_D(timestamp, fmt)
```

将毫秒时间戳或```Date```对象转换为时间字符串。

Parameters:

- `timestamp` (number / object, optional): 毫秒时间戳或```Date```对象。
- `fmt` (string, optional): 格式化字符串，默认格式为：```yyyy-MM-dd hh:mm:ss```。

Returns (string): 时间字符串。

获取并打印当前时间字符串：

```javascript
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main(){
    var time = _D()
    Log(time)
}
```

```python
def main():
    strTime = _D()
    Log(strTime)
```

```rust
fn main() {
    let strTime = _D(None);
    Log!(strTime);
}
```

时间戳为1574993606000，使用代码进行转换：

```javascript
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main() {
    Log(_D(1574993606000))
}
```

```python
def main():
    # 北京时间的服务器上运行：2019-11-29 10:13:26 ，另一台其它地区的服务器上的托管者运行此代码结果则为：2019-11-29 02:13:26
    Log(_D(1574993606))
```

```rust
fn main() {
    Log!(_D(1574993606000));
}
```

使用参数```fmt```进行格式化，```JavaScript```、```Python```语言的格式化字符串有所不同，具体请参看以下示例：

```javascript
function main() {
    Log(_D(1574993606000, "yyyy--MM--dd hh--mm--ss"))   // 2019--11--29 10--13--26
}
```

```python
def main():
    # 1574993606为秒级别时间戳
    Log(_D(1574993606, "%Y--%m--%d %H--%M--%S"))        #  2019--11--29 10--13--26
```

```rust
fn main() {
    // Rust 的 _D() 函数不支持 fmt 参数，仅支持默认格式：yyyy-MM-dd hh:mm:ss
    Log!(_D(1574993606000));    // 2019-11-29 10:13:26
}
```

若不传入任何参数，则返回当前时间字符串。在```Python```策略中使用```_D()```函数时，需要注意传入的参数为秒级别时间戳（在```JavaScript```、```Rust```策略中为毫秒级别时间戳，1秒等于1000毫秒）。

在实盘中使用```_D()```函数将时间戳解析为可读的时间字符串时，需要注意托管者程序所在操作系统的时区与时间设置。```_D()```函数将时间戳解析为可读时间字符串时，是依据托管者系统的时间而定的。

See also: `UnixNano`, `Unix`

#### _N

```
_N()
_N(num)
_N(num, precision)
```

格式化浮点数。

Parameters:

- `num` (number, required): 需要格式化的浮点数。
- `precision` (number, optional): 用于设置格式化精度，参数```precision```为整数，默认值为4。

Returns (number): 根据精度设置格式化后的浮点数。

例如```_N(3.1415, 2)```会舍弃```3.1415```小数点后第二位以后的数值，函数返回```3.14```。

```javascript
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main() {
    var i = 3.1415
    Log(i)
    var ii = _N(i, 2)
    Log(ii)
}
```

```python
def main():
    i = 3.1415
    Log(i)
    ii = _N(i, 2)
    Log(ii)
```

```rust
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
fn main() {
    let i = 3.1415;
    Log!(i);
    let ii = _N(i, 2);
    Log!(ii);
}
```

如果需要将小数点左边的N位数字都置为0，可以这样写：

```javascript
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main() {
    var i = 1300
    Log(i)
    var ii = _N(i, -3)
    // 查看日志得知为1000
    Log(ii)
}
```

```python
def main():
    i = 1300
    Log(i)
    ii = _N(i, -3)
    Log(ii)
```

```rust
// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
fn main() {
    let i = 1300;
    Log!(i);
    let ii = _N(i, -3);
    // 查看日志得知为1000
    Log!(ii);
}
```

参数```precision```可以为正整数，也可以为负整数。

See also: `exchange.SetPrecision`

#### _C

```
_C(pfn)
_C(pfn, ...args)
```

容错重试函数，用于对接口调用进行容错处理。

Parameters:

- `pfn` (function, required): 函数引用，即一个**回调函数**。
- `arg` (string / number / bool / object / array / function / any, optional): **回调函数**的参数，参数```arg```可以有多个。参数```arg```的类型与个数取决于**回调函数**所需的参数。

Returns (any): 回调函数执行后的返回值（不会是**假值**或**空值**）。

针对无参数函数的容错处理：

```javascript
function main(){
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    // 测试代码部分
    // 将合约设置为rb888，即螺纹钢主力连续合约；或设置为股票代码
    exchange.SetContractType("rb888")

    var ticker = _C(exchange.GetTicker)
    // 将_C()函数的重试时间间隔调整为2秒
    _CDelay(2000)
    var depth = _C(exchange.GetDepth)
    Log(ticker)
    Log(depth)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")

    ticker = _C(exchange.GetTicker)
    _CDelay(2000)
    depth = _C(exchange.GetDepth)
    Log(ticker)
    Log(depth)
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 测试代码部分
    // 将合约设置为rb888，即螺纹钢主力连续合约；或设置为股票代码
    exchange.SetContractType("rb888").unwrap();

    let ticker = _C!(exchange.GetTicker(None));
    // 将_C!()宏的重试时间间隔调整为2秒
    _CDelay(2000);
    let depth = _C!(exchange.GetDepth(None));
    Log!(ticker);
    Log!(depth);
}
```

针对有参数函数的容错处理：

```javascript
function main(){
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    // 测试代码部分
    // 将合约设置为rb888，即螺纹钢主力连续合约；或设置为股票代码
    exchange.SetContractType("rb888")

    var records = _C(exchange.GetRecords, PERIOD_D1)
    Log(records)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")

    records = _C(exchange.GetRecords, PERIOD_D1)
    Log(records)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    exchange.SetContractType("rb888").unwrap();

    let records = _C!(exchange.GetRecords(None, PERIOD_D1, None));
    Log!(records);
}
```

也可用于自定义函数的容错处理：

```javascript
var test = function(a, b){
    var time = new Date().getTime() / 1000
    if(time % b == 3){
        Log("符合条件！", "#FF0000")
        return true
    }
    Log("重试！", "#FF0000")
    return false
}

function main(){
    // 此测试不通过接口获取数据，因此无需调用 exchange.IO("status") 函数判断连接状态，也无需设置合约代码，因为这里仅用于测试自定义函数
    var ret = _C(test, 1, 5)
    Log(ret)
}
```

```python
import time
def test(a, b):
    ts = time.time()
    if ts % b == 3:
        Log("符合条件！", "#FF0000")
        return True
    Log("重试！", "#FF0000")
    return False

def main():
    ret = _C(test, 1, 5)
    Log(ret)
```

```rust
fn test(a: i64, b: i64) -> Result<bool> {
    let time = Unix();
    if time % b == 3 {
        Log!("符合条件！", "#FF0000");
        return Ok(true);
    }
    Log!("重试！", "#FF0000");
    Err(Error::Api("retry".to_string()))
}

fn main() {
    // 此测试不通过接口获取数据，因此无需调用 exchange.IO("status") 函数判断连接状态，也无需设置合约代码，因为这里仅用于测试自定义函数
    // 在 Rust 中，自定义函数返回 Result 类型即可使用 _C! 宏进行容错，返回 Err 时会自动重试
    let ret = _C!(test(1, 5));
    Log!(ret);
}
```

```_C()```函数会反复调用指定的函数，直到其成功返回为止（当参数```pfn```所引用的函数返回**空值**或**假值**时，```_C()```会重试调用```pfn```）。

  例如```_C(exchange.GetTicker)```。默认的重试间隔为3秒，可以调用```_CDelay()```函数来设置重试间隔。

  例如```_CDelay(1000)```，表示将```_C()```函数的重试间隔改为1秒。

可以对以下函数进行容错处理，但不限于此：

  - ```exchange.GetTicker()```

  - ```exchange.GetDepth()```

  - ```exchange.GetTrades()```

  - ```exchange.GetRecords()```

  - ```exchange.GetAccount()```

  - ```exchange.GetOrders()```

  - ```exchange.GetOrder()```

  - ```exchange.GetPositions()```

  以上函数均可通过```_C()```函数调用来实现容错。```_C()```函数的容错能力并不局限于上述列出的函数。参数```pfn```为函数引用而非函数调用，请注意应写作```_C(exchange.GetTicker)```，而不是```_C(exchange.GetTicker())```。

#### _Cross

```
_Cross(arr1, arr2)
```

返回数组```arr1```与数组```arr2```的交叉周期数。

Parameters:

- `arr1` (array, required): 元素为```number```类型的数组。
- `arr2` (array, required): 元素为```number```类型的数组。

Returns (number): 数组```arr1```与数组```arr2```的交叉周期数。

可以模拟一组数据来测试```_Cross(Arr1, Arr2)```函数：

```javascript
// 快线指标
var arr1 = [1,2,3,4,5,6,8,8,9]

// 慢线指标
var arr2 = [2,3,4,5,6,7,7,7,7]

// 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
function main(){
    Log("_Cross(arr1, arr2) : ", _Cross(arr1, arr2))
    Log("_Cross(arr2, arr1) : ", _Cross(arr2, arr1))
}
```

```python
arr1 = [1,2,3,4,5,6,8,8,9]
arr2 = [2,3,4,5,6,7,7,7,7]
def main():
    Log("_Cross(arr1, arr2) : ", _Cross(arr1, arr2))
    Log("_Cross(arr2, arr1) : ", _Cross(arr2, arr1))
```

```rust
fn main() {
    // 快线指标
    let arr1 = [1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 8.0, 8.0, 9.0];

    // 慢线指标
    let arr2 = [2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 7.0, 7.0, 7.0];

    Log!("_Cross(arr1, arr2) : ", _Cross(&arr1, &arr2));
    Log!("_Cross(arr2, arr1) : ", _Cross(&arr2, &arr1));
}
```

```_Cross()```函数的返回值为正数时表示上穿的周期数，为负数时表示下穿的周期数，为0时表示当前价格相等。详细使用说明请参阅：[内置函数_Cross分析及使用说明](https://www.youquant.com/bbs-topic/8294)。

#### JSON.parse

```
JSON.parse(s)
JSON.parse(s, safeStr)
```

解码（解析）JSON 字符串，是 **ECMAScript** 标准内建对象 ```JSON``` 的方法。优宽量化交易平台为其扩展了一个 ```safeStr``` 参数。

Parameters:

- `s` (string, required): 该参数为需要解码（解析）的 ```JSON``` 字符串。
- `safeStr` (bool, optional): 当该参数设置为 ```true``` 时，若在解析过程中遇到可能超出精度范围的数值，会将其以字符串形式返回，以避免精度丢失或数值溢出问题。

Returns (object): 返回值为 ```JSON``` 对象。

解码（解析）一个包含大数值的 ```JSON``` 字符串。

```javascript
function main() {
    let s1 = '{"num": 8754613216564987646512354656874651651358}'
    Log("JSON.parse:", JSON.parse(s1))          // JSON.parse: {"num":8.754613216564987e+39}
    Log("JSON.parse:", JSON.parse(s1, true))    // JSON.parse: {"num":"8754613216564987646512354656874651651358"}

    let s2 = '{"num": 123}'
    Log("JSON.parse:", JSON.parse(s2))          // JSON.parse: {"num":123}
    Log("JSON.parse:", JSON.parse(s2, true))    // JSON.parse: {"num":123}
}
```

```python
# 可以使用 Python 的第三方库处理大数值数据。
```

```rust
fn main() {
    let s1 = r#"{"num": 8754613216564987646512354656874651651358}"#;
    Log!("JSONParse:", JSONParse(s1).unwrap());    // JSONParse: {"num":8.754613216564987e+39}
    // Rust 的 JSONParse() 函数不支持 safeStr 参数，大数值可使用第三方库处理

    let s2 = r#"{"num": 123}"#;
    Log!("JSONParse:", JSONParse(s2).unwrap());    // JSONParse: {"num":123}
}
```

```JSON.parse()``` 函数可以正确解析包含较大数值的 JSON 字符串；当 ```safeStr``` 参数设置为真值时，会将较大的数值解析为字符串类型。

```safeStr``` 参数位也支持作为 ```reviver``` 参数使用，即一个用于转换解析结果的函数，该函数会为对象的每个成员被调用。具体用法可查阅相关资料，此处不再赘述。

仅支持 JavaScript 语言。

回测系统中不支持 ```JSON.parse()``` 函数的 ```safeStr``` 参数功能。

#### JSON.stringify

```
JSON.stringify(obj)
```

将JavaScript值编码为JSON字符串，是**ECMAScript**标准内置对象```JSON```的方法。

Parameters:

- `obj` (string / number / bool / object / array / function / any, required): 需要编码为JSON字符串的值。

Returns (string): 返回编码后的```JSON```字符串。

编码一个对象，输出编码后的JSON字符串。

```javascript
function main() {
    let s1 = {"num": "8754613216564987646512354656874651651358"}
    Log("JSON.stringify:", JSON.stringify(s1))

    // JSON.stringify: {"num":"8754613216564987646512354656874651651358"}
    // JSON.stringify(s1) 返回的变量为一个字符串类型
}
```

```python
// 略
```

仅支持JavaScript语言。

#### SetChannelData

```
SetChannelData(data)
```

在频道上发布最新的状态数据。该函数用于实盘之间的通信，可将当前实盘的状态数据广播到频道上，供其他实盘订阅获取。

Parameters:

- `data` (object / array / string / number / bool / 空值, required): 需要发布到频道的数据，可以是任何能够通过```JSON```序列化的数据结构，通常为包含实盘状态信息的对象。

Returns (空值): 此函数无返回值。

频道广播端示例 - 发布市场行情数据

```javascript
function main() {
    var updateId = 0
    var robotId = _G()  // 获取当前实盘ID

    while(true) {
        if (!exchange.IO("status")) {
            Sleep(1000)
            continue
        }

        // 获取实时市场价格
        var ticker = exchange.GetTicker("rb888")
        if (!ticker) {
            Sleep(5000)
            continue
        }

        // 构建当前频道状态数据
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

        // 向频道发布最新状态（覆盖旧状态）
        SetChannelData(channelState)

        // 显示当前频道状态
        LogStatus("频道广播端 [实盘ID: " + robotId + "]\n" +
                  "更新ID: #" + channelState.updateId + "\n" +
                  "时间: " + _D(channelState.timestamp) + "\n" +
                  "交易对: " + channelState.symbol + "\n" +
                  "最新价: $" + channelState.lastPrice.toFixed(2) + "\n" +
                  "成交量: " + channelState.volume.toFixed(4) + "\n" +
                  "最高价: $" + channelState.high.toFixed(2) + "\n" +
                  "最低价: $" + channelState.low.toFixed(2))

        Sleep(60000)  // 每分钟更新一次频道状态
    }
}
```

```python
def main():
    updateId = 0
    robotId = _G()  # 获取当前实盘ID

    while True:
        if not exchange.IO("status"):
            Sleep(1000)
            continue

        # 获取实时市场价格
        ticker = exchange.GetTicker("rb888")
        if not ticker:
            Sleep(5000)
            continue

        # 构建当前频道状态数据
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

        # 向频道发布最新状态（覆盖旧状态）
        SetChannelData(channelState)

        # 显示当前频道状态
        LogStatus("频道广播端 [实盘ID: {}]\n".format(robotId) +
                  "更新ID: #{}\n".format(channelState["updateId"]) +
                  "时间: {}\n".format(_D(channelState["timestamp"])) +
                  "交易对: {}\n".format(channelState["symbol"]) +
                  "最新价: ${:.2f}\n".format(channelState["lastPrice"]) +
                  "成交量: {:.4f}\n".format(channelState["volume"]) +
                  "最高价: ${:.2f}\n".format(channelState["high"]) +
                  "最低价: ${:.2f}".format(channelState["low"]))

        Sleep(60000)  # 每分钟更新一次频道状态
```

```rust
fn main() {
    let mut updateId = 0;
    let robotId = _G!();  // 获取当前实盘ID

    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(1000);
            continue;
        }

        // 获取实时市场价格
        let ticker = match exchange.GetTicker("rb888") {
            Ok(t) => t,
            Err(_) => {
                Sleep(5000);
                continue;
            }
        };

        // 构建当前频道状态数据
        updateId += 1;
        let timestamp = Unix() * 1000;
        let channelState = format!(
            r#"{{"robotId": {}, "updateId": {}, "timestamp": {}, "symbol": "rb888", "lastPrice": {}, "volume": {}, "high": {}, "low": {}}}"#,
            robotId, updateId, timestamp, ticker.Last, ticker.Volume, ticker.High, ticker.Low
        );

        // 向频道发布最新状态（覆盖旧状态）
        SetChannelData(&channelState);

        // 显示当前频道状态
        LogStatus!(format!(
            "频道广播端 [实盘ID: {}]\n更新ID: #{}\n时间: {}\n交易对: rb888\n最新价: ${:.2}\n成交量: {:.4}\n最高价: ${:.2}\n最低价: ${:.2}",
            robotId, updateId, _D(timestamp), ticker.Last, ticker.Volume, ticker.High, ticker.Low
        ));

        Sleep(60000);  // 每分钟更新一次频道状态
    }
}
```

跨平台发送示例 - 模拟外部平台（如 TradingView）向优宽量化实盘发送数据

```javascript
// 本示例演示如何使用 HttpQuery 发送 HTTP POST 请求，模拟外部平台向优宽量化实盘发送数据
// 在实际场景中，外部平台（如 TradingView 的 Webhook 告警 URL、第三方交易系统等）会直接调用优宽量化 API 端点

function main() {
    let uuid = "6BC42A119B5DBFA2188A8279DA3B5C30"
    let robotId = 123456  // 目标实盘 ID（即需要接收数据的实盘）
    let baseUrl = "https://www.youquant.com"

    while (true) {
        // 准备要发送的数据（可以是 JSON、文本或其他格式）
        let sendData = {
            "action": "buy",
            "symbol": "rb888",
            "price": 3500,
            "timestamp": Date.now()
        }

        // 构造 HTTP POST 请求
        let options = {
            method: "POST",
            body: JSON.stringify(sendData)  // body 可以是 JSON 字符串、普通文本等
        }
        let url = `${baseUrl}/api/v1?method=pub&robot=${robotId}&channel=${uuid}`

        // 发送数据
        let ret = HttpQuery(url, options)
        Log("Simulated external platform sending data, result:", ret)

        Sleep(10000)  // 每 10 秒发送一次
    }
}
```

```python
# 本示例演示如何使用 HttpQuery 发送 HTTP POST 请求，模拟外部平台向优宽量化实盘发送数据
# 在实际场景中，外部平台（如 TradingView 的 Webhook 告警 URL、第三方交易系统等）会直接调用优宽量化 API 端点

import json

def main():
    uuid = "6BC42A119B5DBFA2188A8279DA3B5C30"
    robotId = 123456  # 目标实盘 ID（即需要接收数据的实盘）
    baseUrl = "https://www.youquant.com"

    while True:
        # 准备要发送的数据（可以是 JSON、文本或其他格式）
        sendData = {
            "action": "buy",
            "symbol": "rb888",
            "price": 3500,
            "timestamp": time.time() * 1000
        }

        # 构造 HTTP POST 请求
        options = {
            "method": "POST",
            "body": json.dumps(sendData)  # body 可以是 JSON 字符串、普通文本等
        }
        url = "{}/api/v1?method=pub&robot={}&channel={}".format(baseUrl, robotId, uuid)

        # 发送数据
        ret = HttpQuery(url, options)
        Log("Simulated external platform sending data, result:", ret)

        Sleep(10000)  # 每 10 秒发送一次
```

```rust
// 本示例演示如何使用 HttpQuery 发送 HTTP POST 请求，模拟外部平台向优宽量化实盘发送数据
// 在实际场景中，外部平台（如 TradingView 的 Webhook 告警 URL、第三方交易系统等）会直接调用优宽量化 API 端点

fn main() {
    let uuid = "6BC42A119B5DBFA2188A8279DA3B5C30";
    let robotId = 123456;  // 目标实盘 ID（即需要接收数据的实盘）
    let baseUrl = "https://www.youquant.com";

    loop {
        // 准备要发送的数据（可以是 JSON、文本或其他格式）
        let sendData = format!(
            r#"{{"action": "buy", "symbol": "rb888", "price": 3500, "timestamp": {}}}"#,
            Unix() * 1000
        );

        // 构造 HTTP POST 请求
        let options = format!(r#"{{"method": "POST", "body": {:?}}}"#, sendData);
        let url = format!("{}/api/v1?method=pub&robot={}&channel={}", baseUrl, robotId, uuid);

        // 发送数据
        let ret: String = HttpQuery(&url, options.as_str());
        Log!("Simulated external platform sending data, result:", ret);

        Sleep(10000);  // 每 10 秒发送一次
    }
}
```

```SetChannelData()```函数为非阻塞调用，调用后立即返回，不会等待数据传输完成。

每个实盘都拥有一个独立的频道，频道ID即为实盘ID（可通过```_G()```函数获取）。

频道上仅保存最新的状态数据，每次调用```SetChannelData()```都会覆盖之前发布的数据，而非追加历史消息。

频道数据可跨实盘、跨托管者、跨服务器进行广播，多个实盘可订阅同一个频道。

订阅端使用```GetChannelData()```函数订阅频道数据。

频道通信适用于实盘环境，在回测系统中该功能可能受限。

传入的数据参数```data```经JSON序列化后的字节长度不得超过1024字节，超出该限制可能导致数据发布失败。建议仅传输必要的状态信息，避免传输过大的数据对象。

发布数据时应根据硬件设备的内存及网络带宽合理使用，避免发布过大的数据对象。

```SetChannelData()```函数发布的数据除可被优宽量化平台内的其它实盘订阅外，还支持跨平台数据发送功能。外部平台（如TradingView的Webhook告警、第三方交易系统、监控软件等）可通过HTTP POST请求向指定的优宽量化实盘发送数据。

**跨平台发送数据的方式：** 外部系统通过HTTP POST请求将数据发送到优宽量化平台API端点：```https://www.youquant.com/api/v1?method=pub&robot={robotId}&channel={uuid}```，其中```robotId```为目标实盘ID，```uuid```为32位字符的频道标识符。发送的数据在请求body中传递，可以是JSON格式、文本或其它格式。注意：必须先有实盘订阅该UUID频道，外部系统才能成功发送数据；广播的数据会发送至```robotId```实盘所在托管者下的所有实盘，同一托管者下订阅了该UUID频道的实盘均可接收数据。

See also: `GetChannelData`; `_G`

#### GetChannelData

```
GetChannelData(channelId)
```

订阅指定实盘的频道数据。该函数用于实盘间通信，可获取其他实盘通过```SetChannelData()```函数发布的最新状态数据。

Parameters:

- `channelId` (string / number, required): 频道标识符，支持两种类型：

1. **实盘ID**：用于订阅其它实盘的频道数据（实盘间通信）。可通过```_G()```函数获取实盘ID。

2. **32位UUID**：用于订阅跨平台发送的数据（由外部系统通过HTTP API向优宽量化平台发送数据）。

Returns (object / array / string / number / bool / 空值): 返回所订阅频道的最新状态数据。首次调用返回```null```，需重试。数据结构由广播端发布的数据决定。

频道订阅端示例 - 订阅两个实盘的频道数据

```javascript
function main() {
    // 需要订阅的两个频道ID（请根据实际情况修改）
    var channelId1 = "632799"  // 频道1的实盘ID
    var channelId2 = "632800"  // 频道2的实盘ID

    while(true) {
        // 读取频道1的当前状态
        var state1 = GetChannelData(channelId1)

        // 读取频道2的当前状态
        var state2 = GetChannelData(channelId2)

        // 构建状态显示内容
        var statusMsg = "频道订阅端 - 当前订阅状态\n\n"

        // 显示频道1状态
        statusMsg += "═══ 频道1 [" + channelId1 + "] ═══\n"
        if (state1 !== null) {
            statusMsg += "更新ID: #" + state1.updateId + "\n"
            statusMsg += "时间: " + _D(state1.timestamp) + "\n"
            statusMsg += "交易对: " + state1.symbol + "\n"
            statusMsg += "最新价: $" + state1.lastPrice.toFixed(2) + "\n"
            statusMsg += "成交量: " + state1.volume.toFixed(4) + "\n"
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n"
        }

        statusMsg += "\n"

        // 显示频道2状态
        statusMsg += "═══ 频道2 [" + channelId2 + "] ═══\n"
        if (state2 !== null) {
            statusMsg += "更新ID: #" + state2.updateId + "\n"
            statusMsg += "时间: " + _D(state2.timestamp) + "\n"
            statusMsg += "交易对: " + state2.symbol + "\n"
            statusMsg += "最新价: $" + state2.lastPrice.toFixed(2) + "\n"
            statusMsg += "成交量: " + state2.volume.toFixed(4) + "\n"
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n"
        }

        LogStatus(statusMsg)

        Sleep(5000)  // 每5秒读取一次频道数据
    }
}
```

```python
def main():
    # 需要订阅的两个频道ID（请根据实际情况修改）
    channelId1 = "632799"  # 频道1的实盘ID
    channelId2 = "632800"  # 频道2的实盘ID

    while True:
        # 读取频道1的当前状态
        state1 = GetChannelData(channelId1)

        # 读取频道2的当前状态
        state2 = GetChannelData(channelId2)

        # 构建状态显示内容
        statusMsg = "频道订阅端 - 当前订阅状态\n\n"

        # 显示频道1状态
        statusMsg += "═══ 频道1 [{}] ═══\n".format(channelId1)
        if state1 is not None:
            statusMsg += "更新ID: #{}\n".format(state1["updateId"])
            statusMsg += "时间: {}\n".format(_D(state1["timestamp"]))
            statusMsg += "交易对: {}\n".format(state1["symbol"])
            statusMsg += "最新价: ${:.2f}\n".format(state1["lastPrice"])
            statusMsg += "成交量: {:.4f}\n".format(state1["volume"])
        else:
            statusMsg += "状态: 等待中... (首次调用返回 None)\n"

        statusMsg += "\n"

        # 显示频道2状态
        statusMsg += "═══ 频道2 [{}] ═══\n".format(channelId2)
        if state2 is not None:
            statusMsg += "更新ID: #{}\n".format(state2["updateId"])
            statusMsg += "时间: {}\n".format(_D(state2["timestamp"]))
            statusMsg += "交易对: {}\n".format(state2["symbol"])
            statusMsg += "最新价: ${:.2f}\n".format(state2["lastPrice"])
            statusMsg += "成交量: {:.4f}\n".format(state2["volume"])
        else:
            statusMsg += "状态: 等待中... (首次调用返回 None)\n"

        LogStatus(statusMsg)

        Sleep(5000)  # 每5秒读取一次频道数据
```

```rust
fn main() {
    // Rust 的 GetChannelData() 函数不接受频道 ID 参数，只能读取当前实盘自身频道
    // （即本实盘通过 SetChannelData() 发布）的最新数据，无法订阅其它实盘或 UUID 频道
    loop {
        // 读取频道的当前状态
        let state = GetChannelData();

        // 构建状态显示内容
        let mut statusMsg = String::from("频道订阅端 - 当前订阅状态\n\n");

        if !state.is_null() {
            statusMsg += &format!("更新ID: #{}\n", state["updateId"].as_i64().unwrap_or(0));
            statusMsg += &format!("时间: {}\n", _D(state["timestamp"].as_i64().unwrap_or(0)));
            statusMsg += &format!("交易对: {}\n", state["symbol"].as_str().unwrap_or(""));
            statusMsg += &format!("最新价: ${:.2}\n", state["lastPrice"].as_f64().unwrap_or(0.0));
            statusMsg += &format!("成交量: {:.4}\n", state["volume"].as_f64().unwrap_or(0.0));
        } else {
            statusMsg += "状态: 等待中... (首次调用返回 null)\n";
        }

        LogStatus!(statusMsg);

        Sleep(5000);  // 每5秒读取一次频道数据
    }
}
```

跨平台订阅示例 —— 使用 UUID 订阅外部系统发送的数据

```javascript
function main() {
    // 使用 32 位 UUID 作为频道标识符
    let uuid = "6BC42A119B5DBFA2188A8279DA3B5C30"

    while (true) {
        // 订阅该 UUID 频道的数据
        let data = GetChannelData(uuid)

        if (data !== null) {
            Log("Received cross-platform data:", data)
        } else {
            Log("Waiting for data... (first call returns null)")
        }

        Sleep(10000)  // 每 10 秒检查一次
    }
}
```

```python
def main():
    # 使用 32 位 UUID 作为频道标识符
    uuid = "6BC42A119B5DBFA2188A8279DA3B5C30"

    while True:
        # 订阅该 UUID 频道的数据
        data = GetChannelData(uuid)

        if data is not None:
            Log("Received cross-platform data:", data)
        else:
            Log("Waiting for data... (first call returns None)")

        Sleep(10000)  # 每 10 秒检查一次
```

```rust
fn main() {
    // Rust 的 GetChannelData() 函数不接受频道 ID 参数，只能读取当前实盘自身频道
    // （即本实盘通过 SetChannelData() 发布）的最新数据，无法订阅其它实盘或 UUID 频道
    loop {
        // 订阅当前频道的数据
        let data = GetChannelData();

        if !data.is_null() {
            Log!("Received cross-platform data:", data);
        } else {
            Log!("Waiting for data... (first call returns null)");
        }

        Sleep(10000);  // 每 10 秒检查一次
    }
}
```

```GetChannelData()```函数为非阻塞调用，调用后立即返回，不会等待数据接收完成。

首次调用```GetChannelData()```函数时会返回```null```，需重试以等待频道数据同步完成。

每次调用获取的均为频道上的最新状态数据，而非历史消息队列。

一个实盘可同时订阅多个不同实盘的频道，只需多次调用```GetChannelData()```并传入不同的实盘ID即可。

当前实盘也可订阅自身的频道，即```robotId```参数可为当前实盘ID。

频道数据可跨实盘、跨托管者、跨服务器进行传输。

广播端使用```SetChannelData()```函数发布频道数据。

频道通信适用于实盘环境，在回测系统中该功能可能受限。

```GetChannelData()```函数支持跨平台订阅功能。当使用32位UUID作为频道标识符时，可接收来自优宽量化平台外部系统通过HTTP API发送的数据。外部系统需同时指定实盘ID和UUID才能发送数据；同一托管者下的所有实盘均可订阅该UUID频道的数据，而不同托管者的实盘则无法订阅。

See also: `SetChannelData`; `_G`

### Log

日志与图表函数把信息输出到实盘或回测页面：日志栏（`Log`）、状态栏（`LogStatus`）、收益曲线（`LogProfit`）和自定义图表（`Chart`、`KLineChart`）。

日志写入实盘数据库，长期运行的策略用`LogReset`、`LogVacuum`控制数据量；`console.log`、`console.error`只写「调试信息」栏，不进日志栏。交易日志用`exchange.Log`输出。

#### Log

```
Log(...msgs)
```

输出日志信息。

Parameters:

- `msg` (string / number / bool / object / array / any, optional): 需要输出的内容，可传入多个```msg```参数。

可以传入多个```msg```参数：

```javascript
function main() {
    Log("msg1", "msg2", "msg3")
}
```

```python
def main():
    Log("msg1", "msg2", "msg3")
```

```rust
fn main() {
    Log!("msg1", "msg2", "msg3");
}
```

支持设置输出消息的颜色。如果需要同时设置颜色与推送，需先设置颜色，最后使用```@```字符启用推送。

```javascript
function main() {
    Log("优宽量化你好 !@")
    Sleep(1000 * 5)
    // 字符串内加入#ff0000，打印日志显示为红色，并且推送消息
    Log("你好, #ff0000@")
}
```

```python
def main():
    Log("优宽量化你好 !@")
    Sleep(1000 * 5)
    Log("你好, #ff0000@")
```

```rust
fn main() {
    Log!("优宽量化你好 !@");
    Sleep(1000 * 5);
    // 字符串内加入#ff0000，打印日志显示为红色，并且推送消息
    Log!("你好, #ff0000@");
}
```

```Log()```函数支持打印经```base64```编码的图片，以``` ` ```开头、以``` ` ```结尾，例如：

```javascript
function main() {
    Log("`data:image/png;base64,AAAA`")
}
```

```python
def main():
    Log("`data:image/png;base64,AAAA`")
```

```rust
fn main() {
    Log!("`data:image/png;base64,AAAA`");
}
```

```Log()```函数支持直接打印```Python```的```matplotlib.pyplot```对象。只要对象包含```savefig```方法，即可直接使用```Log```函数打印，例如：

```python
import matplotlib.pyplot as plt
def main():
    plt.plot([3,6,2,4,7,1])
    Log(plt)
```

```Log()```函数支持语言切换。```Log()```函数输出的文本会根据平台页面的语言设置自动切换为对应的语言，例如：

```javascript
function main() {
    Log("[trans]中文|abc[/trans]")
}
```

```python
def main():
    Log("[trans]中文|abc[/trans]")
```

```rust
fn main() {
    Log!("[trans]中文|abc[/trans]");
}
```

```Log()```函数在实盘或回测系统的日志区域输出一条日志信息，实盘运行时该日志会保存至实盘数据库中。

若```Log()```函数输出的内容以```@```字符结尾，则该条日志会进入消息推送队列。

消息将推送到当前优宽量化交易平台账号[推送设置](https://www.youquant.com/m/account)中配置的邮箱、WebHook地址等。[调试工具](https://www.youquant.com/m/debug)与回测系统不支持消息推送。消息推送存在频率限制，具体规则如下：在一个实盘的20秒周期内，仅保留并推送最后一条推送消息，其余消息将被过滤而不予推送（通过 Log 函数输出的推送日志仍会正常打印显示在日志区域）。

若```Log()```函数输出的内容以```&```字符结尾，则该条日志将被标记为私密日志。当实盘公开展示时，该条日志对其他用户隐藏，但在实盘拥有者账户视角下不隐藏。可用于记录API密钥、账户余额等敏感信息。例如：```Log("私密信息", "&")```。

关于```WebHook```推送，可以使用```Golang```编写服务程序：

```go
package main

import (
    "fmt"
    "net/http"
)

func Handle (w http.ResponseWriter, r *http.Request) {
    defer func() {
        fmt.Println("req:", *r)
    }()
}

func main () {
    fmt.Println("listen http://localhost:9090")
    http.HandleFunc("/data", Handle)
    http.ListenAndServe(":9090", nil)
}
```

在[推送设置](https://www.youquant.com/m/account)中设置```WebHook```地址：```http://XXX.XX.XXX.XX:9090/data?data=Hello_youquant```。运行编写好的```Golang```服务程序后，启动策略进行实盘运行。以下为使用```JavaScript```语言编写的策略，策略运行时会执行```Log()```函数并推送消息：
```javascript
function main() {
    Log("msg", "@")
}
```

```Golang```语言编写的服务程序接收到推送后，打印如下信息：
```text
listen http://localhost:9090

req: {GET /data?data=Hello_youquant HTTP/1.1 1 1
map[User-Agent:[Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_3)
AppleWebKit/537.36 (KHTML, like Gecko) Chrome/xx.x.xxxx.xxx
Safari/537.36] Accept-Encoding:[gzip]] {} <nil> 0 [] false
1XX.XX.X.XX:9090 map[] map[] <nil> map[] XXX.XX.XXX.XX:4xxx2
/data?data=Hello_youquant <nil> <nil> <nil> 0xc420056300
```

See also: `LogReset`, `LogVacuum`

#### LogProfit

```
LogProfit(profit)
LogProfit(profit, ...args)
```

记录并打印盈亏数值，并根据盈亏数值绘制收益曲线。

Parameters:

- `profit` (number, required): 收益数据，由策略中设计的算法计算得出。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，用于向这条收益日志中输出附带信息，```arg```参数可以传入多个。

```LogProfit```函数的参数如果以字符```&```结尾，则不将日志写入数据库，仅更新收益图表。使用```&```参数可以避免频繁的收益记录产生大量日志，从而保持日志清爽。例如：

```javascript
function main() {
    // 在收益图表上打印30个点
    for(var i = 0; i < 30; i++) {
        LogProfit(i, '&')
        Sleep(500)
    }
}
```

```python
def main():
    for i in range(30):
        LogProfit(i, '&')
        Sleep(500)
```

```rust
fn main() {
    // 在收益图表上打印30个点
    // Rust 中 LogProfit 只接受收益数值参数，不支持 '&' 等扩展参数
    for i in 0..30 {
        LogProfit(i);
        Sleep(500);
    }
}
```

See also: `LogProfitReset`

#### LogProfitReset

```
LogProfitReset()
LogProfitReset(remain)
```

清空所有收益日志与收益图表。

Parameters:

- `remain` (number, optional): 需要保留的日志条数（整数值）。

在收益图表上打印30个数据点，然后重置，仅保留最后10个数据点。

```javascript
function main() {
    // 在收益图表上打印30个点，然后重置，只保留最后10个点
    for(var i = 0; i < 30; i++) {
        LogProfit(i)
        Sleep(500)
    }
    LogProfitReset(10)
}
```

```python
def main():
    for i in range(30):
        LogProfit(i)
        Sleep(500)
    LogProfitReset(10)
```

```rust
fn main() {
    // 在收益图表上打印30个点，然后重置，只保留最后10个点
    for i in 0..30 {
        LogProfit(i);
        Sleep(500);
    }
    LogProfitReset(10);
}
```

See also: `LogProfit`

#### LogStatus

```
LogStatus(...msgs)
```

刷新回测或实盘页面的状态栏：输出文字、表格、按钮，或带 `type` 的组件对象（指标卡、图表、标签页等）；每次调用替换上一次的内容。

Parameters:

- `msg` (string / number / bool / object / array, optional): 要显示的内容：文字、数字、表格或按钮对象、`状态栏组件`对象，或它们组成的数组。可以传多个，用空格拼接；`"\n"` 换行。

支持设置输出内容的颜色：

```javascript
function main() {
    LogStatus('这是一个普通的状态提示')
    LogStatus('这是一个红色字体的状态提示#ff0000')
    LogStatus('这是一个多行的状态信息\n我是第二行')
}
```

```python
def main():
    LogStatus('这是一个普通的状态提示')
    LogStatus('这是一个红色字体的状态提示#ff0000')
    LogStatus('这是一个多行的状态信息\n我是第二行')
```

```rust
fn main() {
    LogStatus!("这是一个普通的状态提示");
    LogStatus!("这是一个红色字体的状态提示#ff0000");
    LogStatus!("这是一个多行的状态信息\n我是第二行");
}
```

直接传组件对象：文字后面跟一张最新价指标卡。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var ticker = exchange.GetTicker()
    if (!ticker) return
    // 组件对象直接传，不用 JSON.stringify，也不用加反引号
    LogStatus("更新时间 " + _D(), {type: "kpi", title: "最新价", value: ticker.Last})
    // 输出：一行「更新时间 …」文字，后面是最新价指标卡
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    ticker = exchange.GetTicker()
    if not ticker:
        return
    # 组件字典直接传，不用 json.dumps，也不用加反引号
    LogStatus("更新时间 " + _D(), {"type": "kpi", "title": "最新价", "value": ticker["Last"]})
    # 输出：一行「更新时间 …」文字，后面是最新价指标卡
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(t) = exchange.GetTicker(None) else { return };
    // 组件写成一行 JSON 文本跟在文字后面，不用加反引号
    let kpi = format!(r#"{{"type": "kpi", "title": "最新价", "value": {}}}"#, t.Last);
    LogStatus!(format!("更新时间 {}", _D(None)), kpi);
    // 输出：一行「更新时间 …」文字，后面是最新价指标卡
}
```

组合仪表盘：grid排列指标卡、权益曲线和持仓表。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var times = [], curve = [], f2 = {precision: 2}
    while (true) {
        var account = exchange.GetAccount()
        var positions = exchange.GetPositions()
        if (account && positions) {
            var profit = 0
            var rows = positions.map(function (p) {
                profit += p.Profit
                var side = p.Type == PD_LONG || p.Type == PD_LONG_YD ? "多" : "空"
                return [p.Symbol, side, p.Amount, p.Price, p.Profit]
            })
            // 期货账户有 Equity（权益），没有时用可用 + 冻结
            var equity = account.Equity || account.Balance + account.FrozenBalance
            times.push(Date.now())
            curve.push(equity)
            if (curve.length > 500) { times.shift(); curve.shift() }
            var color = profit >= 0 ? "up" : "down"
            LogStatus({type: "grid", cols: 3, items: [
                {type: "kpi", title: "权益", value: equity, unit: "元", format: f2},
                {type: "kpi", title: "可用", value: account.Balance, format: f2},
                {type: "kpi", title: "浮动盈亏", value: profit, color: color},
                {type: "chart", span: 3, kind: "area", title: "权益曲线", x: times,
                    series: [{name: "权益", data: curve}]},
                {type: "table", span: 3, title: "持仓", rows: rows,
                    cols: ["品种", "方向", "数量", "均价", "浮动盈亏"]}
            ]})
        }
        Sleep(60 * 1000)
    }
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    times, curve, f2 = [], [], {"precision": 2}
    while True:
        account = exchange.GetAccount()
        positions = exchange.GetPositions()
        if account and positions is not None:
            rows, profit = [], 0
            for p in positions:
                profit += p["Profit"]
                side = "多" if p["Type"] in (PD_LONG, PD_LONG_YD) else "空"
                rows.append([p["Symbol"], side, p["Amount"], p["Price"], p["Profit"]])
            # 期货账户有 Equity（权益），没有时用可用 + 冻结
            equity = account.get("Equity") or account["Balance"] + account["FrozenBalance"]
            times.append(int(time.time() * 1000))
            curve.append(equity)
            del times[:-500], curve[:-500]
            color = "up" if profit >= 0 else "down"
            LogStatus({"type": "grid", "cols": 3, "items": [
                {"type": "kpi", "title": "权益", "value": equity, "unit": "元", "format": f2},
                {"type": "kpi", "title": "可用", "value": account["Balance"], "format": f2},
                {"type": "kpi", "title": "浮动盈亏", "value": profit, "color": color},
                {"type": "chart", "span": 3, "kind": "area", "title": "权益曲线", "x": times,
                 "series": [{"name": "权益", "data": curve}]},
                {"type": "table", "span": 3, "title": "持仓", "rows": rows,
                 "cols": ["品种", "方向", "数量", "均价", "浮动盈亏"]}
            ]})
        Sleep(60 * 1000)
```

```rust
fn join<T: ToString>(v: &[T]) -> String {
    v.iter().map(|x| x.to_string()).collect::<Vec<_>>().join(",")
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let (mut times, mut curve) = (Vec::new(), Vec::new());
    loop {
        if let (Ok(a), Ok(ps)) = (exchange.GetAccount(), exchange.GetPositions(None)) {
            let profit: f64 = ps.iter().map(|p| p.Profit).sum();
            let rows: Vec<String> = ps.iter().map(|p| {
                let long = p.Type == PD_LONG || p.Type == PD_LONG_YD;
                let side = if long { "多" } else { "空" };
                format!(r#"["{}","{}",{},{},{}]"#, p.Symbol, side, p.Amount, p.Price, p.Profit)
            }).collect();
            // 期货账户有 Equity（权益），没有时用可用 + 冻结
            let equity = if a.Equity > 0.0 { a.Equity } else { a.Balance + a.FrozenBalance };
            times.push(UnixNano() / 1_000_000);
            curve.push(equity);
            if curve.len() > 500 { times.remove(0); curve.remove(0); }
            let color = if profit >= 0.0 { "up" } else { "down" };
            LogStatus!(format!(r#"{{"type": "grid", "cols": 3, "items": [
{{"type": "kpi", "title": "权益", "value": {}, "unit": "元", "format": {{"precision": 2}}}},
{{"type": "kpi", "title": "可用", "value": {}, "format": {{"precision": 2}}}},
{{"type": "kpi", "title": "浮动盈亏", "value": {}, "color": "{}"}},
{{"type": "chart", "span": 3, "kind": "area", "title": "权益曲线", "x": [{}],
  "series": [{{"name": "权益", "data": [{}]}}]}},
{{"type": "table", "span": 3, "title": "持仓", "rows": [{}],
  "cols": ["品种", "方向", "数量", "均价", "浮动盈亏"]}}]}}"#,
                equity, a.Balance, profit, color, join(&times), join(&curve), rows.join(",")));
        }
        Sleep(60 * 1000);
    }
}
```

表格增强：列设置格式、涨跌色和单位，点击表头按原始数值排序。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var positions = exchange.GetPositions()
    if (!positions) return
    var rows = positions.map(function (p) {
        var ratio = p.Margin > 0 ? p.Profit / p.Margin : 0
        // 单元格对象：单独指定这个格子的单位和颜色
        var lever = {value: p.MarginLevel, unit: "x",
            color: p.MarginLevel > 10 ? "warning" : "muted"}
        return [p.Symbol, p.Amount, p.Price, p.Profit, ratio, lever]
    })
    var f2 = {precision: 2}, pct = {percent: true, precision: 2}
    // 单独输出表格：JavaScript、Python 自动加反引号
    LogStatus({type: "table", title: "持仓", rows: rows, cols: [
        "品种",
        {title: "数量", align: "right"},
        {title: "均价", format: f2, align: "right"},
        {title: "浮动盈亏", format: f2, color: "sign", unit: "元", align: "right"},
        {title: "收益率", format: pct, color: "sign", align: "right"},
        {title: "杠杆", align: "right"}
    ]})
    // 输出：盈亏、收益率按正负着色，排序按数值而不是文字
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    positions = exchange.GetPositions()
    if positions is None:
        return
    rows = []
    for p in positions:
        ratio = p["Profit"] / p["Margin"] if p["Margin"] > 0 else 0
        # 单元格对象：单独指定这个格子的单位和颜色
        lever = {"value": p["MarginLevel"], "unit": "x",
                 "color": "warning" if p["MarginLevel"] > 10 else "muted"}
        rows.append([p["Symbol"], p["Amount"], p["Price"], p["Profit"], ratio, lever])
    f2, pct = {"precision": 2}, {"percent": True, "precision": 2}
    # 单独输出表格：JavaScript、Python 自动加反引号
    LogStatus({"type": "table", "title": "持仓", "rows": rows, "cols": [
        "品种",
        {"title": "数量", "align": "right"},
        {"title": "均价", "format": f2, "align": "right"},
        {"title": "浮动盈亏", "format": f2, "color": "sign", "unit": "元", "align": "right"},
        {"title": "收益率", "format": pct, "color": "sign", "align": "right"},
        {"title": "杠杆", "align": "right"}
    ]})
    # 输出：盈亏、收益率按正负着色，排序按数值而不是文字
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(positions) = exchange.GetPositions(None) else { return };
    let rows: Vec<String> = positions.iter().map(|p| {
        let ratio = if p.Margin > 0.0 { p.Profit / p.Margin } else { 0.0 };
        let warn = if p.MarginLevel > 10.0 { "warning" } else { "muted" };
        // 单元格对象：单独指定这个格子的单位和颜色
        let lever = format!(r#"{{"value": {}, "unit": "x", "color": "{}"}}"#, p.MarginLevel, warn);
        format!(r#"["{}", {}, {}, {}, {}, {}]"#,
            p.Symbol, p.Amount, p.Price, p.Profit, ratio, lever)
    }).collect();
    let table = format!(r#"{{"type": "table", "title": "持仓", "rows": [{}], "cols": [
        "品种", {{"title": "数量", "align": "right"}},
        {{"title": "均价", "format": {{"precision": 2}}, "align": "right"}},
        {{"title": "浮动盈亏", "format": {{"precision": 2}}, "color": "sign",
          "unit": "元", "align": "right"}},
        {{"title": "收益率", "format": {{"percent": true, "precision": 2}},
          "color": "sign", "align": "right"}},
        {{"title": "杠杆", "align": "right"}}]}}"#, rows.join(","));
    // 单独输出表格要自己加反引号，且反引号里的 JSON 要在一行里
    LogStatus!(format!("`{}`", table.replace('\n', "")));
    // 输出：盈亏、收益率按正负着色，排序按数值而不是文字
}
```

用tabs分页显示行情、持仓和账户，刷新时保持当前选中的页。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    while (true) {
        var ticker = exchange.GetTicker()
        var account = exchange.GetAccount()
        var positions = exchange.GetPositions()
        if (ticker && account && positions) {
            var rows = positions.map(function (p) { return [p.Symbol, p.Amount, p.Profit] })
            var table = {type: "table", cols: ["品种", "数量", "浮动盈亏"], rows: rows}
            LogStatus({type: "tabs", id: "main", items: [
                {title: "行情", cols: 3, items: [
                    {type: "kpi", title: "最新价", value: ticker.Last},
                    {type: "kpi", title: "买一", value: ticker.Buy},
                    {type: "kpi", title: "卖一", value: ticker.Sell}
                ]},
                {title: "持仓", items: [table]},
                {title: "账户", items: [{type: "stat", cols: 2, items: [
                    {label: "可用", value: account.Balance},
                    {label: "冻结", value: account.FrozenBalance}
                ]}]}
            ]})
        }
        Sleep(5000)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    while True:
        ticker = exchange.GetTicker()
        account = exchange.GetAccount()
        positions = exchange.GetPositions()
        if ticker and account and positions is not None:
            rows = [[p["Symbol"], p["Amount"], p["Profit"]] for p in positions]
            table = {"type": "table", "cols": ["品种", "数量", "浮动盈亏"], "rows": rows}
            LogStatus({"type": "tabs", "id": "main", "items": [
                {"title": "行情", "cols": 3, "items": [
                    {"type": "kpi", "title": "最新价", "value": ticker["Last"]},
                    {"type": "kpi", "title": "买一", "value": ticker["Buy"]},
                    {"type": "kpi", "title": "卖一", "value": ticker["Sell"]}
                ]},
                {"title": "持仓", "items": [table]},
                {"title": "账户", "items": [{"type": "stat", "cols": 2, "items": [
                    {"label": "可用", "value": account["Balance"]},
                    {"label": "冻结", "value": account["FrozenBalance"]}
                ]}]}
            ]})
        Sleep(5000)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    loop {
        let t = exchange.GetTicker(None);
        let (a, ps) = (exchange.GetAccount(), exchange.GetPositions(None));
        if let (Ok(t), Ok(a), Ok(ps)) = (t, a, ps) {
            let rows: Vec<String> = ps.iter()
                .map(|p| format!(r#"["{}", {}, {}]"#, p.Symbol, p.Amount, p.Profit))
                .collect();
            LogStatus!(format!(r#"{{"type": "tabs", "id": "main", "items": [
{{"title": "行情", "cols": 3, "items": [{{"type": "kpi", "title": "最新价", "value": {}}},
  {{"type": "kpi", "title": "买一", "value": {}}}, {{"type": "kpi", "title": "卖一", "value": {}}}]}},
{{"title": "持仓", "items": [{{"type": "table",
  "cols": ["品种", "数量", "浮动盈亏"], "rows": [{}]}}]}},
{{"title": "账户", "items": [{{"type": "stat", "cols": 2, "items": [
  {{"label": "可用", "value": {}}}, {{"label": "冻结", "value": {}}}]}}]}}]}}"#,
                t.Last, t.Buy, t.Sell, rows.join(","), a.Balance, a.FrozenBalance));
        }
        Sleep(5000);
    }
}
```

多种图表：sparkline、gauge、progress、pie、histogram和heatmap。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    var account = exchange.GetAccount()
    if (!r || r.length < 73 || !account) return
    r = r.slice(-73)
    var closes = r.map(function (b) { return b.Close })
    var rets = closes.slice(1).map(function (c, i) { return c / closes[i] - 1 })
    var day = r.slice(-24)
    var hi = Math.max.apply(null, day.map(function (b) { return b.High }))
    var lo = Math.min.apply(null, day.map(function (b) { return b.Low }))
    var pos = hi > lo ? (closes[72] - lo) / (hi - lo) : 0.5
    var total = account.Balance + account.FrozenBalance
    var frozen = total > 0 ? account.FrozenBalance / total : 0
    var pct = {percent: true, precision: 2}
    LogStatus({type: "grid", cols: 3, items: [
        {type: "sparkline", title: "最近24小时", data: closes.slice(-24)},
        {type: "gauge", title: "24小时区间位置", value: pos, format: {percent: true},
            thresholds: [{value: 0.8, color: "up"}]},
        {type: "progress", title: "冻结资金占比", value: frozen},
        {type: "pie", title: "资金分布", items: [
            {name: "可用", value: account.Balance},
            {name: "冻结", value: account.FrozenBalance}]},
        {type: "histogram", title: "小时涨跌分布", data: rets, format: pct},
        {type: "heatmap", title: "逐小时涨跌", format: pct,
            x: day.map(function (b) { return _D(b.Time, "hh:00") }),
            y: ["前天", "昨天", "今天"],
            z: [rets.slice(0, 24), rets.slice(24, 48), rets.slice(48, 72)]}
    ]})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    account = exchange.GetAccount()
    if not r or len(r) < 73 or not account:
        return
    r = r[-73:]
    closes = [b["Close"] for b in r]
    rets = [closes[i] / closes[i - 1] - 1 for i in range(1, 73)]
    day = r[-24:]
    hi, lo = max(b["High"] for b in day), min(b["Low"] for b in day)
    pos = (closes[72] - lo) / (hi - lo) if hi > lo else 0.5
    total = account["Balance"] + account["FrozenBalance"]
    frozen = account["FrozenBalance"] / total if total > 0 else 0
    pct = {"percent": True, "precision": 2}
    LogStatus({"type": "grid", "cols": 3, "items": [
        {"type": "sparkline", "title": "最近24小时", "data": closes[-24:]},
        {"type": "gauge", "title": "24小时区间位置", "value": pos,
         "format": {"percent": True}, "thresholds": [{"value": 0.8, "color": "up"}]},
        {"type": "progress", "title": "冻结资金占比", "value": frozen},
        {"type": "pie", "title": "资金分布", "items": [
            {"name": "可用", "value": account["Balance"]},
            {"name": "冻结", "value": account["FrozenBalance"]}]},
        {"type": "histogram", "title": "小时涨跌分布", "data": rets, "format": pct},
        {"type": "heatmap", "title": "逐小时涨跌", "format": pct,
         "x": [_D(b["Time"] / 1000, "%H:00") for b in day],
         "y": ["前天", "昨天", "今天"],
         "z": [rets[0:24], rets[24:48], rets[48:72]]}
    ]})
```

```rust
fn join<T: ToString>(v: &[T]) -> String {
    v.iter().map(|x| x.to_string()).collect::<Vec<_>>().join(",")
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    let Ok(a) = exchange.GetAccount() else { return };
    if r.len() < 73 { return; }
    let r = &r[r.len() - 73..];
    let closes: Vec<f64> = r.iter().map(|b| b.Close).collect();
    let rets: Vec<f64> = closes.windows(2).map(|w| w[1] / w[0] - 1.0).collect();
    let day = &r[49..];
    let hi = day.iter().map(|b| b.High).fold(f64::MIN, f64::max);
    let lo = day.iter().map(|b| b.Low).fold(f64::MAX, f64::min);
    let pos = if hi > lo { (closes[72] - lo) / (hi - lo) } else { 0.5 };
    let total = a.Balance + a.FrozenBalance;
    let frozen = if total > 0.0 { a.FrozenBalance / total } else { 0.0 };
    // Rust 的 _D() 固定输出 UTC 时间
    let hours: Vec<String> = day.iter()
        .map(|b| format!("\"{}:00\"", &_D(b.Time)[11..13]))
        .collect();
    let z = format!("[{}],[{}],[{}]", join(&rets[..24]), join(&rets[24..48]), join(&rets[48..]));
    LogStatus!(format!(r#"{{"type": "grid", "cols": 3, "items": [
{{"type": "sparkline", "title": "最近24小时", "data": [{}]}},
{{"type": "gauge", "title": "24小时区间位置", "value": {}, "format": {{"percent": true}},
  "thresholds": [{{"value": 0.8, "color": "up"}}]}},
{{"type": "progress", "title": "冻结资金占比", "value": {}}},
{{"type": "pie", "title": "资金分布", "items": [{{"name": "可用", "value": {}}},
  {{"name": "冻结", "value": {}}}]}},
{{"type": "histogram", "title": "小时涨跌分布", "data": [{}],
  "format": {{"percent": true, "precision": 2}}}},
{{"type": "heatmap", "title": "逐小时涨跌", "format": {{"percent": true, "precision": 2}},
  "x": [{}], "y": ["前天", "昨天", "今天"], "z": [{}]}}]}}"#,
        join(&closes[49..]), pos, frozen, a.Balance, a.FrozenBalance,
        join(&rets), hours.join(","), z));
}
```

标题行加badge状态标签，下面是alert风控提示、markdown说明和timeline事件。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var events = [{time: Date.now(), text: "策略启动", color: "primary"}]
    while (true) {
        var account = exchange.GetAccount()
        if (account) {
            var low = account.Balance < 100
            if (low) {
                events.unshift({time: Date.now(), text: "可用资金低于100", color: "down"})
            }
            events = events.slice(0, 10)
            var alert = low
                ? {type: "alert", level: "warning", title: "可用资金不足",
                    text: "低于100，暂停开新仓"}
                : {type: "alert", level: "success", title: "风控检查通过"}
            // 用 "\n" 分行：第一行文字加标签，第二行是组件数组（从上到下排列）
            LogStatus("网格策略", {type: "badge", items: [
                {text: IsVirtual() ? "回测" : "实盘", color: "muted"},
                {text: low ? "暂停开仓" : "运行中", color: low ? "warning" : "up"}
            ]}, "\n", [
                alert,
                {type: "markdown", text: "#### 策略说明\n- 网格间距 **0.5%**\n- 每格数量 0.01"},
                {type: "timeline", title: "最近事件", items: events}
            ])
        }
        Sleep(10 * 1000)
    }
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    now = lambda: int(time.time() * 1000)
    events = [{"time": now(), "text": "策略启动", "color": "primary"}]
    while True:
        account = exchange.GetAccount()
        if account:
            low = account["Balance"] < 100
            if low:
                events.insert(0, {"time": now(), "text": "可用资金低于100", "color": "down"})
            del events[10:]
            if low:
                alert = {"type": "alert", "level": "warning", "title": "可用资金不足",
                         "text": "低于100，暂停开新仓"}
            else:
                alert = {"type": "alert", "level": "success", "title": "风控检查通过"}
            # 用 "\n" 分行：第一行文字加标签，第二行是组件数组（从上到下排列）
            LogStatus("网格策略", {"type": "badge", "items": [
                {"text": "回测" if IsVirtual() else "实盘", "color": "muted"},
                {"text": "暂停开仓" if low else "运行中", "color": "warning" if low else "up"}
            ]}, "\n", [
                alert,
                {"type": "markdown", "text": "#### 策略说明\n- 网格间距 **0.5%**\n- 每格数量 0.01"},
                {"type": "timeline", "title": "最近事件", "items": events}
            ])
        Sleep(10 * 1000)
```

```rust
fn item(text: &str, color: &str) -> String {
    format!(r#"{{"text": "{}", "color": "{}"}}"#, text, color)
}
fn ev(text: &str, color: &str) -> String {
    let ms = UnixNano() / 1_000_000;
    format!(r#"{{"time": {}, "text": "{}", "color": "{}"}}"#, ms, text, color)
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let mut events = vec![ev("策略启动", "primary")];
    loop {
        if let Ok(a) = exchange.GetAccount() {
            let low = a.Balance < 100.0;
            if low { events.insert(0, ev("可用资金低于100", "down")); events.truncate(10); }
            let mode = if IsVirtual() { "回测" } else { "实盘" };
            let (state, color) = if low { ("暂停开仓", "warning") } else { ("运行中", "up") };
            let badge = format!(r#"{{"type": "badge", "items": [{}, {}]}}"#,
                item(mode, "muted"), item(state, color));
            let (level, title, text) = match low {
                true => ("warning", "可用资金不足", "低于100，暂停开新仓"),
                false => ("success", "风控检查通过", ""),
            };
            let alert = format!(
                r#"{{"type": "alert", "level": "{}", "title": "{}", "text": "{}"}}"#,
                level, title, text
            );
            let notes = r"#### 策略说明\n- 网格间距 **0.5%**\n- 每格数量 0.01";
            let md = format!(r#"{{"type": "markdown", "text": "{}"}}"#, notes);
            let tl = format!(r#"{{"type": "timeline", "title": "最近事件", "items": [{}]}}"#,
                events.join(","));
            // 用 "\n" 分行：第一行文字加标签，第二行是组件数组（从上到下排列）（每段 JSON 都写成一行）
            LogStatus!("网格策略", badge, "\n", format!("[{},{},{}]", alert, md, tl));
        }
        Sleep(10 * 1000);
    }
}
```

与旧写法混用：反引号表格、按钮和新组件分行输出。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var account = exchange.GetAccount()
    if (!account) return
    var table = {type: "table", title: "账户", cols: ["可用", "冻结"],
        rows: [[account.Balance, account.FrozenBalance]]}
    var btn = {type: "button", cmd: "pause", name: "暂停"}
    LogStatus(
        "`" + JSON.stringify(table) + "`",           // 旧写法：反引号包裹的 JSON，显示不变
        "\n汇总",
        {type: "grid", cols: 3, items: [             // 新组件放在这一行的最后
            {type: "kpi", title: "可用", value: account.Balance},
            table, btn                                // 表格、按钮放进 grid 时不用加反引号
        ]},
        "\n`" + JSON.stringify(btn) + "`"
    )
    // 输出：第一行旧表格；第二行文字加组件网格；第三行按钮，点击后用 GetCommand() 读取
}
```

```python
import json

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    account = exchange.GetAccount()
    if not account:
        return
    table = {"type": "table", "title": "账户", "cols": ["可用", "冻结"],
             "rows": [[account["Balance"], account["FrozenBalance"]]]}
    btn = {"type": "button", "cmd": "pause", "name": "暂停"}
    LogStatus(
        "`" + json.dumps(table) + "`",               # 旧写法：反引号包裹的 JSON，显示不变
        "\n汇总",
        {"type": "grid", "cols": 3, "items": [       # 新组件放在这一行的最后
            {"type": "kpi", "title": "可用", "value": account["Balance"]},
            table, btn                                # 表格、按钮放进 grid 时不用加反引号
        ]},
        "\n`" + json.dumps(btn) + "`"
    )
    # 输出：第一行旧表格；第二行文字加组件网格；第三行按钮，点击后用 GetCommand() 读取
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(a) = exchange.GetAccount() else { return };
    // 反引号里、或和文字同一行的 JSON 要写成一行，去掉换行
    let table = format!(r#"{{"type": "table", "title": "账户", "cols": ["可用", "冻结"],
        "rows": [[{}, {}]]}}"#, a.Balance, a.FrozenBalance).replace('\n', "");
    let btn = r#"{"type": "button", "cmd": "pause", "name": "暂停"}"#;
    let kpi = format!(r#"{{"type": "kpi", "title": "可用", "value": {}}}"#, a.Balance);
    // 新组件放在这一行的最后；表格、按钮放进 grid 时不用加反引号
    let grid = format!(r#"{{"type": "grid", "cols": 3, "items": [{}, {}, {}]}}"#, kpi, table, btn);
    // 旧写法：反引号包裹的 JSON，显示不变
    LogStatus!(format!("`{}`", table), "\n汇总", grid, format!("\n`{}`", btn));
    // 输出：第一行旧表格；第二行文字加组件网格；第三行按钮，点击后用 GetCommand() 读取
}
```

状态栏中数据输出示例：

```javascript
function main() {
    var table = {type: 'table', title: '持仓信息', cols: ['列1', '列2'], rows: [ ['abc', 'def'], ['ABC', 'support color #ff0000']]}
    // JSON序列化后两边加上`字符,视为一个复杂消息格式(当前支持表格)
    LogStatus('`' + JSON.stringify(table) + '`')
    // 表格信息也可以在多行中出现
    LogStatus('第一行消息\n`' + JSON.stringify(table) + '`\n第三行消息')
    // 支持多个表格同时显示,将以TAB显示到一组里
    LogStatus('`' + JSON.stringify([table, table]) + '`')

    // 也可以构造一个按钮在表格中,策略用GetCommand接收cmd属性的内容
    var table = {
        type: 'table',
        title: '持仓操作',
        cols: ['列1', '列2', 'Action'],
        rows: [
            ['abc', 'def', {'type':'button', 'cmd': 'coverAll', 'name': '平仓'}]
        ]
    }
    LogStatus('`' + JSON.stringify(table) + '`')
    // 或者构造一单独的按钮
    LogStatus('`' + JSON.stringify({'type':'button', 'cmd': 'coverAll', 'name': '平仓'}) + '`')
    // 可以自定义按钮风格(bootstrap的按钮属性)
    LogStatus('`' + JSON.stringify({'type':'button', 'class': 'btn btn-xs btn-danger', 'cmd': 'coverAll', 'name': '平仓'}) + '`')
}
```

```python
import json
def main():
    table = {"type": "table", "title": "持仓信息", "cols": ["列1", "列2"], "rows": [["abc", "def"], ["ABC", "support color #ff0000"]]}
    LogStatus('`' + json.dumps(table) + '`')
    LogStatus('第一行消息\n`' + json.dumps(table) + '`\n第三行消息')
    LogStatus('`' + json.dumps([table, table]) + '`')

    table = {
        "type" : "table",
        "title" : "持仓操作",
        "cols" : ["列1", "列2", "Action"],
        "rows" : [
            ["abc", "def", {"type": "button", "cmd": "coverAll", "name": "平仓"}]
        ]
    }
    LogStatus('`' + json.dumps(table) + '`')
    LogStatus('`' + json.dumps({"type": "button", "cmd": "coverAll", "name": "平仓"}) + '`')
    LogStatus('`' + json.dumps({"type": "button", "class": "btn btn-xs btn-danger", "cmd": "coverAll", "name": "平仓"}) + '`')
```

```rust
fn main() {
    let table = r#"{"type": "table", "title": "持仓信息", "cols": ["列1", "列2"], "rows": [["abc", "def"], ["ABC", "support color #ff0000"]]}"#;
    // JSON字符串两边加上`字符，视为一个复杂消息格式（当前支持表格）
    LogStatus!(format!("`{}`", table));
    // 表格信息也可以在多行中出现
    LogStatus!(format!("第一行消息\n`{}`\n第三行消息", table));
    // 支持多个表格同时显示，将以TAB显示到一组里
    LogStatus!(format!("`[{},{}]`", table, table));

    // 也可以构造一个按钮在表格中，策略用GetCommand接收cmd属性的内容
    let table = r#"{"type": "table", "title": "持仓操作", "cols": ["列1", "列2", "Action"], "rows": [["abc", "def", {"type": "button", "cmd": "coverAll", "name": "平仓"}]]}"#;
    LogStatus!(format!("`{}`", table));
    // 或者构造一单独的按钮
    LogStatus!(r#"`{"type": "button", "cmd": "coverAll", "name": "平仓"}`"#);
    // 可以自定义按钮风格(bootstrap的按钮属性)
    LogStatus!(r#"`{"type": "button", "class": "btn btn-xs btn-danger", "cmd": "coverAll", "name": "平仓"}`"#);
}
```

支持状态栏中设计按钮控件（旧版按钮结构）：

```javascript
function main() {
    var table = {
        type: "table",
        title: "状态栏按钮样式",
        cols: ["默认", "原始", "成功", "信息", "警告", "危险"],
        rows: [
            [
                {"type":"button", "class": "btn btn-xs btn-default", "name": "默认"},
                {"type":"button", "class": "btn btn-xs btn-primary", "name": "原始"},
                {"type":"button", "class": "btn btn-xs btn-success", "name": "成功"},
                {"type":"button", "class": "btn btn-xs btn-info", "name": "信息"},
                {"type":"button", "class": "btn btn-xs btn-warning", "name": "告警"},
                {"type":"button", "class": "btn btn-xs btn-danger", "name": "危险"}
            ]
        ]
    }
    LogStatus("`" + JSON.stringify(table) + "`")
}
```

```python
import json
def main():
    table = {
        "type": "table",
        "title": "状态栏按钮样式",
        "cols": ["默认", "原始", "成功", "信息", "警告", "危险"],
        "rows": [
            [
                {"type":"button", "class": "btn btn-xs btn-default", "name": "默认"},
                {"type":"button", "class": "btn btn-xs btn-primary", "name": "原始"},
                {"type":"button", "class": "btn btn-xs btn-success", "name": "成功"},
                {"type":"button", "class": "btn btn-xs btn-info", "name": "信息"},
                {"type":"button", "class": "btn btn-xs btn-warning", "name": "告警"},
                {"type":"button", "class": "btn btn-xs btn-danger", "name": "危险"}
            ]
        ]
    }
    LogStatus("`" + json.dumps(table) + "`")
```

```rust
fn main() {
    let table = String::from(r#"{"type": "table", "title": "状态栏按钮样式", "cols": ["默认", "原始", "成功", "信息", "警告", "危险"], "rows": [["#)
        + r#"{"type": "button", "class": "btn btn-xs btn-default", "name": "默认"},"#
        + r#"{"type": "button", "class": "btn btn-xs btn-primary", "name": "原始"},"#
        + r#"{"type": "button", "class": "btn btn-xs btn-success", "name": "成功"},"#
        + r#"{"type": "button", "class": "btn btn-xs btn-info", "name": "信息"},"#
        + r#"{"type": "button", "class": "btn btn-xs btn-warning", "name": "告警"},"#
        + r#"{"type": "button", "class": "btn btn-xs btn-danger", "name": "危险"}"#
        + r#"]]}"#;
    LogStatus!(format!("`{}`", table));
}
```

设置状态栏按钮的禁用、描述功能（旧版按钮结构）：

```javascript
function main() {
    var table = {
        type: "table",
        title: "状态栏按钮的禁用、描述功能测试",
        cols: ["列1", "列2", "列3"],
        rows: []
    }
    var button1 = {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
    var button2 = {"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮，设置为禁用", "disabled": true}
    var button3 = {"type": "button", "name": "按钮3", "cmd": "button3", "description": "这是第三个按钮，设置为启用", "disabled": false}
    table.rows.push([button1, button2, button3])
    LogStatus("`" + JSON.stringify(table) + "`")
}
```

```python
import json
def main():
    table = {
        "type": "table",
        "title": "状态栏按钮的禁用、描述功能测试",
        "cols": ["列1", "列2", "列3"],
        "rows": []
    }
    button1 = {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
    button2 = {"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮，设置为禁用", "disabled": True}
    button3 = {"type": "button", "name": "按钮3", "cmd": "button3", "description": "这是第三个按钮，设置为启用", "disabled": False}
    table["rows"].append([button1, button2, button3])
    LogStatus("`" + json.dumps(table) + "`")
```

```rust
fn main() {
    let button1 = r#"{"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}"#;
    let button2 = r#"{"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮，设置为禁用", "disabled": true}"#;
    let button3 = r#"{"type": "button", "name": "按钮3", "cmd": "button3", "description": "这是第三个按钮，设置为启用", "disabled": false}"#;
    let table = format!(
        r#"{{"type": "table", "title": "状态栏按钮的禁用、描述功能测试", "cols": ["列1", "列2", "列3"], "rows": [[{}, {}, {}]]}}"#,
        button1, button2, button3
    );
    LogStatus!(format!("`{}`", table));
}
```

结合```GetCommand()```函数，构造状态栏按钮交互功能（旧版按钮结构）：

```javascript
function test1() {
    Log("调用自定义函数")
}

function main() {
    while (true) {
        var table = {
            type: 'table',
            title: '操作',
            cols: ['列1', '列2', 'Action'],
            rows: [
                ['a', '1', {
                    'type': 'button',
                    'cmd': "CoverAll",
                    'name': '平仓'
                }],
                ['b', '1', {
                    'type': 'button',
                    'cmd': 10,
                    'name': '发送数值'
                }],
                ['c', '1', {
                    'type': 'button',
                    'cmd': _D(),
                    'name': '调用函数'
                }],
                ['d', '1', {
                    'type': 'button',
                    'cmd': 'test1',
                    'name': '调用自定义函数'
                }]
            ]
        }
        LogStatus(_D(), "\n", '`' + JSON.stringify(table) + '`')

        var str_cmd = GetCommand()
        if (str_cmd) {
            Log("接收到的交互数据 str_cmd:", "类型：", typeof(str_cmd), "值：", str_cmd)
            if(str_cmd == "test1") {
                test1()
            }
        }

        Sleep(500)
    }
}
```

```python
import json
def test1():
    Log("调用自定义函数")

def main():
    while True:
        table = {
            "type": "table",
            "title": "操作",
            "cols": ["列1", "列2", "Action"],
            "rows": [
                ["a", "1", {
                    "type": "button",
                    "cmd": "CoverAll",
                    "name": "平仓"
                }],
                ["b", "1", {
                    "type": "button",
                    "cmd": 10,
                    "name": "发送数值"
                }],
                ["c", "1", {
                    "type": "button",
                    "cmd": _D(),
                    "name": "调用函数"
                }],
                ["d", "1", {
                    "type": "button",
                    "cmd": "test1",
                    "name": "调用自定义函数"
                }]
            ]
        }

        LogStatus(_D(), "\n", "`" + json.dumps(table) + "`")
        str_cmd = GetCommand()
        if str_cmd:
            Log("接收到的交互数据 str_cmd", "类型：", type(str_cmd), "值：", str_cmd)
            if str_cmd == "test1":
                test1()
        Sleep(500)
```

```rust
fn test1() {
    Log!("调用自定义函数");
}

fn main() {
    loop {
        let table = String::from(r#"{"type": "table", "title": "操作", "cols": ["列1", "列2", "Action"], "rows": ["#)
            + r#"["a", "1", {"type": "button", "cmd": "CoverAll", "name": "平仓"}],"#
            + r#"["b", "1", {"type": "button", "cmd": 10, "name": "发送数值"}],"#
            + &format!(r#"["c", "1", {{"type": "button", "cmd": "{}", "name": "调用函数"}}],"#, _D(None))
            + r#"["d", "1", {"type": "button", "cmd": "test1", "name": "调用自定义函数"}]"#
            + r#"]}"#;
        LogStatus!(_D(None), "\n", format!("`{}`", table));

        if let Some(str_cmd) = GetCommand(0) {
            Log!("接收到的交互数据 str_cmd:", "类型：", "String", "值：", &str_cmd);
            if str_cmd == "test1" {
                test1();
            }
        }

        Sleep(500);
    }
}
```

在构造状态栏按钮进行交互时也支持输入数据，交互指令最终由```GetCommand()```函数捕获。
给状态栏中的按钮控件的数据结构中增加```input```项（旧版按钮结构），例如给```{"type": "button", "cmd": "open", "name": "开仓"}```增加： ```"input": {"name": "开仓数量", "type": "number", "defValue": 1}```，就可以使按钮在被点击时弹出一个带输入框控件的弹窗（输入框中默认值为1，即```defValue```设置的数据），可以输入一个数据和按钮命令一起发送。例如以下测试代码运行时，在点击「开仓」按钮后，弹出一个带输入框的弹窗，在输入框中输入111后点击「确定」。```GetCommand()```函数就会捕获消息：```open:111```。

```javascript
function main() {
    var tbl = {
        type: "table",
        title: "操作",
        cols: ["列1", "列2"],
        rows: [
            ["开仓操作", {"type": "button", "cmd": "open", "name": "开仓", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}],
            ["平仓操作", {"type": "button", "cmd": "coverAll", "name": "全部平仓"}]
        ]
    }

    LogStatus(_D(), "\n", "`" + JSON.stringify(tbl) + "`")
    while (true) {
        var cmd = GetCommand()
        if (cmd) {
            Log("cmd:", cmd)
        }
        Sleep(1000)
    }
}
```

```python
import json

def main():
    tbl = {
        "type": "table",
        "title": "操作",
        "cols": ["列1", "列2"],
        "rows": [
            ["开仓操作", {"type": "button", "cmd": "open", "name": "开仓", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}],
            ["平仓操作", {"type": "button", "cmd": "coverAll", "name": "全部平仓"}]
        ]
    }

    LogStatus(_D(), "\n", "`" + json.dumps(tbl) + "`")
    while True:
        cmd = GetCommand()
        if cmd:
            Log("cmd:", cmd)
        Sleep(1000)
```

```rust
fn main() {
    let tbl = String::from(r#"{"type": "table", "title": "操作", "cols": ["列1", "列2"], "rows": ["#)
        + r#"["开仓操作", {"type": "button", "cmd": "open", "name": "开仓", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}],"#
        + r#"["平仓操作", {"type": "button", "cmd": "coverAll", "name": "全部平仓"}]"#
        + r#"]}"#;

    LogStatus!(_D(None), "\n", format!("`{}`", tbl));
    loop {
        if let Some(cmd) = GetCommand(0) {
            Log!("cmd:", cmd);
        }
        Sleep(1000);
    }
}
```

支持分组按钮控件（旧版按钮结构），功能与**支持输入数据的状态栏按钮**（使用"input"字段设置）一致。交互指令最终由```GetCommand()```函数捕获。区别在于使用```group```字段设置，当点击按钮触发交互时，页面弹出的对话框中有设置好的**一组**输入控件，可以一次性输入一组数据。

关于状态栏按钮控件和分组按钮控件结构中```group```字段，需要注意的几点：
- group中```type```属性仅支持以下4种类型，```defValue```属性为默认值。
  "selected"：下拉框控件，在设置下拉框中每个选项时使用```|```符号分隔。
  "number"：数值输入框控件。
  "string"：字符串输入框控件。
  "boolean"：勾选框控件，勾选为（布尔值）真，不勾选为（布尔值）假。
- 交互输入时的控件支持依赖设置：
  例如以下例子中的：```"name": "tradePrice@orderType==1"```设置，该设置使**交易价格**（```tradePrice```）输入控件仅当**下单方式**（orderType）下拉框控件选择为**挂单**时可用。
- 交互输入时的控件名称支持双语设置：
  例如以下例子中的："description": "下单方式|order type"设置，使用```|```符号分隔中英文描述内容。
- group中的```name```、```description```与按钮结构中的```name```、```description```虽然字段名一致，但是定义并不相同：
  group中的```name```与input中的```name```定义也不同。
- 分组按钮控件触发后，发送交互内容的格式为：按钮的cmd字段值、group字段相关数据，例如以下例子测试时```Log("cmd:", cmd)```语句输出的内容：
  ```cmd: open:{"orderType":1,"tradePrice":99,"orderAmount":"99","boolean":true}```，即发生交互操作时```GetCommand()```函数返回的内容：```open:{"orderType":1,"tradePrice":99,"orderAmount":"99","boolean":true}```。
- 按钮控件的```type```属性仅支持：```button```：
  支持输入数据的按钮控件，即设置了```input```属性的控件，```input```字段的配置信息中的```type```属性支持多种控件类型。
参考以下例子：

```javascript
function main() {
    var tbl = {
        type: "table",
        title: "演示分组按钮控件",
        cols: ["操作"],
        rows: []
    }

    // 创建分组按钮控件结构
    var groupBtn = {
        type: "button",
        cmd: "open",
        name: "开仓",
        group: [
            {"name": "orderType", "description": "下单方式|order type", "type": "selected", "defValue": "市价单|挂单"},
            {"name": "tradePrice@orderType==1", "description": "交易价格|trade price", "type": "number", "defValue": 100},
            {"name": "orderAmount", "description": "委托数量|order amount", "type": "string", "defValue": 100},
            {"name": "boolean", "description": "是/否|boolean", "type": "boolean", "defValue": true}
        ]
    }

    // 测试按钮1
    var testBtn1 = {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
    var testBtn2 = {"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}

    // 在tbl中添加groupBtn
    tbl.rows.push([groupBtn])
    // 支持状态栏表格的一个单元格内设置多个按钮，即一个单元格内的数据为一个按钮结构数组：[testBtn1, testBtn2]
    tbl.rows.push([[testBtn1, testBtn2]])

    while (true) {
        LogStatus("`" + JSON.stringify(tbl) + "`", "\n", "分组按钮控件除了设置在状态栏表格中，也可以直接设置在状态栏上：", "`" + JSON.stringify(groupBtn) + "`")
        var cmd = GetCommand()
        if (cmd) {
            Log("cmd:", cmd)
        }
        Sleep(5000)
    }
}
```

```python
import json

def main():
    tbl = {
        "type": "table",
        "title": "演示分组按钮控件",
        "cols": ["操作"],
        "rows": []
    }

    groupBtn = {
        "type": "button",
        "cmd": "open",
        "name": "开仓",
        "group": [
            {"name": "orderType", "description": "下单方式|order type", "type": "selected", "defValue": "市价单|挂单"},
            {"name": "tradePrice@orderType==1", "description": "交易价格|trade price", "type": "number", "defValue": 100},
            {"name": "orderAmount", "description": "委托数量|order amount", "type": "string", "defValue": 100},
            {"name": "boolean", "description": "是/否|boolean", "type": "boolean", "defValue": True}
        ]
    }

    testBtn1 = {"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}
    testBtn2 = {"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}

    tbl["rows"].append([groupBtn])
    tbl["rows"].append([[testBtn1, testBtn2]])

    while True:
        LogStatus("`" + json.dumps(tbl) + "`", "\n", "分组按钮控件除了设置在状态栏表格中，也可以直接设置在状态栏上：", "`" + json.dumps(groupBtn) + "`")
        cmd = GetCommand()
        if cmd:
            Log("cmd:", cmd)
        Sleep(5000)
```

```rust
fn main() {
    // 创建分组按钮控件结构
    let group_btn = String::from(r#"{"type": "button", "cmd": "open", "name": "开仓", "group": ["#)
        + r#"{"name": "orderType", "description": "下单方式|order type", "type": "selected", "defValue": "市价单|挂单"},"#
        + r#"{"name": "tradePrice@orderType==1", "description": "交易价格|trade price", "type": "number", "defValue": 100},"#
        + r#"{"name": "orderAmount", "description": "委托数量|order amount", "type": "string", "defValue": 100},"#
        + r#"{"name": "boolean", "description": "是/否|boolean", "type": "boolean", "defValue": true}"#
        + r#"]}"#;

    // 测试按钮1、测试按钮2
    let test_btn1 = r#"{"type": "button", "name": "按钮1", "cmd": "button1", "description": "这是第一个按钮"}"#;
    let test_btn2 = r#"{"type": "button", "name": "按钮2", "cmd": "button2", "description": "这是第二个按钮", "input": {"name": "开仓数量", "type": "number", "defValue": 1}}"#;

    // 在tbl中添加groupBtn；支持状态栏表格的一个单元格内设置多个按钮，即一个单元格内的数据为一个按钮结构数组：[testBtn1, testBtn2]
    let tbl = format!(
        r#"{{"type": "table", "title": "演示分组按钮控件", "cols": ["操作"], "rows": [[{}], [[{}, {}]]]}}"#,
        group_btn, test_btn1, test_btn2
    );

    loop {
        LogStatus!(format!("`{}`", tbl), "\n", "分组按钮控件除了设置在状态栏表格中，也可以直接设置在状态栏上：", format!("`{}`", group_btn));
        if let Some(cmd) = GetCommand(0) {
            Log!("cmd:", cmd);
        }
        Sleep(5000);
    }
}
```

状态栏分组按钮控件（设置```group```字段实现）与状态栏按钮控件（设置```input```字段实现）被点击触发交互时（旧版按钮结构），页面弹出的对话框中的下拉框控件也支持多选，以下例子演示如何设计包含多选选项的下拉框控件：

```javascript
function main() {
    // 状态栏按钮控件（设置input字段实现）testBtn1按钮触发的页面中的下拉框控件使用options字段设置选项，使用defValue字段设置默认选项。区别于本章其它例子中直接使用defValue设置选项。
    var testBtn1 = {
        type: "button",
        name: "testBtn1",
        cmd: "cmdTestBtn1",
        input: {name: "testBtn1ComboBox", type: "selected", options: ["A", "B"], defValue: 1}
    }

    /*
      状态栏按钮控件（设置input字段实现）testBtn2按钮触发的页面中的下拉框控件使用options字段设置选项，options字段中的选项不仅支持字符串，
      也支持使用```{text: "描述", value: "值"}```结构。使用defValue字段设置默认选项，默认选项可以是多选（通过数组结构实现多选）。多选需要设置额外的字段multiple为真值（true）。
    */
    var testBtn2 = {
        type: "button",
        name: "testBtn2",
        cmd: "cmdTestBtn2",
        input: {
            name: "testBtn2MultiComboBox",
            type: "selected",
            description: "实现下拉框多选",
            options: [{text: "选项A", value: "A"}, {text: "选项B", value: "B"}, {text: "选项C", value: "C"}],
            defValue: ["A", "C"],
            multiple: true
        }
    }

    // 状态栏分组按钮控件（设置group字段实现）testBtn3按钮触发的页面中的下拉框控件使用options字段设置选项，也支持直接使用defValue设置选项。
    var testBtn3 = {
        type: "button",
        name: "testBtn3",
        cmd: "cmdTestBtn3",
        group: [
            {name: "comboBox1", label: "labelComboBox1", description: "下拉框1", type: "selected", defValue: 1, options: ["A", "B"]},
            {name: "comboBox2", label: "labelComboBox2", description: "下拉框2", type: "selected", defValue: "A|B"},
            {name: "comboBox3", label: "labelComboBox3", description: "下拉框3", type: "selected", defValue: [0, 2], multiple: true, options: ["A", "B", "C"]},
            {
                name: "comboBox4",
                label: "labelComboBox4",
                description: "下拉框4",
                type: "selected",
                defValue: ["A", "C"],
                multiple: true,
                options: [{text: "选项A", value: "A"}, {text: "选项B", value: "B"}, {text: "选项C", value: "C"}, {text: "选项D", value: "D"}]
            }
        ]
    }
    while (true) {
        LogStatus("`" + JSON.stringify(testBtn1) + "`\n", "`" + JSON.stringify(testBtn2) + "`\n", "`" + JSON.stringify(testBtn3) + "`\n")
        var cmd = GetCommand()
        if (cmd) {
            Log(cmd)
        }
        Sleep(5000)
    }
}
```

```python
import json

def main():
    testBtn1 = {
        "type": "button",
        "name": "testBtn1",
        "cmd": "cmdTestBtn1",
        "input": {"name": "testBtn1ComboBox", "type": "selected", "options": ["A", "B"], "defValue": 1}
    }

    testBtn2 = {
        "type": "button",
        "name": "testBtn2",
        "cmd": "cmdTestBtn2",
        "input": {
            "name": "testBtn2MultiComboBox",
            "type": "selected",
            "description": "实现下拉框多选",
            "options": [{"text": "选项A", "value": "A"}, {"text": "选项B", "value": "B"}, {"text": "选项C", "value": "C"}],
            "defValue": ["A", "C"],
            "multiple": True
        }
    }

    testBtn3 = {
        "type": "button",
        "name": "testBtn3",
        "cmd": "cmdTestBtn3",
        "group": [
            {"name": "comboBox1", "label": "labelComboBox1", "description": "下拉框1", "type": "selected", "defValue": 1, "options": ["A", "B"]},
            {"name": "comboBox2", "label": "labelComboBox2", "description": "下拉框2", "type": "selected", "defValue": "A|B"},
            {"name": "comboBox3", "label": "labelComboBox3", "description": "下拉框3", "type": "selected", "defValue": [0, 2], "multiple": True, "options": ["A", "B", "C"]},
            {
                "name": "comboBox4",
                "label": "labelComboBox4",
                "description": "下拉框4",
                "type": "selected",
                "defValue": ["A", "C"],
                "multiple": True,
                "options": [{"text": "选项A", "value": "A"}, {"text": "选项B", "value": "B"}, {"text": "选项C", "value": "C"}, {"text": "选项D", "value": "D"}]
            }
        ]
    }

    while True:
        LogStatus("`" + json.dumps(testBtn1) + "`\n", "`" + json.dumps(testBtn2) + "`\n", "`" + json.dumps(testBtn3) + "`\n")
        cmd = GetCommand()
        if cmd:
            Log(cmd)
        Sleep(5000)
```

```rust
fn main() {
    // 状态栏按钮控件（设置input字段实现）testBtn1按钮触发的页面中的下拉框控件使用options字段设置选项，使用defValue字段设置默认选项。区别于本章其它例子中直接使用defValue设置选项。
    let test_btn1 = r#"{"type": "button", "name": "testBtn1", "cmd": "cmdTestBtn1", "input": {"name": "testBtn1ComboBox", "type": "selected", "options": ["A", "B"], "defValue": 1}}"#;

    /*
      状态栏按钮控件（设置input字段实现）testBtn2按钮触发的页面中的下拉框控件使用options字段设置选项，options字段中的选项不仅支持字符串，
      也支持使用{"text": "描述", "value": "值"}结构。使用defValue字段设置默认选项，默认选项可以是多选（通过数组结构实现多选）。多选需要设置额外的字段multiple为真值（true）。
    */
    let test_btn2 = String::from(r#"{"type": "button", "name": "testBtn2", "cmd": "cmdTestBtn2", "input": {"#)
        + r#""name": "testBtn2MultiComboBox", "type": "selected", "description": "实现下拉框多选","#
        + r#""options": [{"text": "选项A", "value": "A"}, {"text": "选项B", "value": "B"}, {"text": "选项C", "value": "C"}],"#
        + r#""defValue": ["A", "C"], "multiple": true}}"#;

    // 状态栏分组按钮控件（设置group字段实现）testBtn3按钮触发的页面中的下拉框控件使用options字段设置选项，也支持直接使用defValue设置选项。
    let test_btn3 = String::from(r#"{"type": "button", "name": "testBtn3", "cmd": "cmdTestBtn3", "group": ["#)
        + r#"{"name": "comboBox1", "label": "labelComboBox1", "description": "下拉框1", "type": "selected", "defValue": 1, "options": ["A", "B"]},"#
        + r#"{"name": "comboBox2", "label": "labelComboBox2", "description": "下拉框2", "type": "selected", "defValue": "A|B"},"#
        + r#"{"name": "comboBox3", "label": "labelComboBox3", "description": "下拉框3", "type": "selected", "defValue": [0, 2], "multiple": true, "options": ["A", "B", "C"]},"#
        + r#"{"name": "comboBox4", "label": "labelComboBox4", "description": "下拉框4", "type": "selected", "defValue": ["A", "C"], "multiple": true, "options": [{"text": "选项A", "value": "A"}, {"text": "选项B", "value": "B"}, {"text": "选项C", "value": "C"}, {"text": "选项D", "value": "D"}]}"#
        + r#"]}"#;

    loop {
        LogStatus!(format!("`{}`\n", test_btn1), format!("`{}`\n", test_btn2), format!("`{}`\n", test_btn3));
        if let Some(cmd) = GetCommand(0) {
            Log!(cmd);
        }
        Sleep(5000);
    }
}
```

使用当前最新的按钮结构，构造状态栏表格中的按钮，点击按钮触发交互时弹出一个多控件弹窗。
详细内容可以参考：`用户指南-状态栏中的交互控件`。

```javascript
var symbols = ["rb2410", "MA501", "hc2501", "i2501", "TA888"]

function createBtn(tmp, group) {
    var btn = JSON.parse(JSON.stringify(tmp))

    Object.values(group).forEach(function(eleByGroup) {
        btn["group"].unshift(eleByGroup)
    })

    return btn
}

function main() {
    var arrManager = []

    Object.values(symbols).forEach(function(symbol) {
        arrManager.push({
            "symbol": symbol,
        })
    })

    // Btn
    var tmpBtnOpen = {
        "type": "button",
        "cmd": "open",
        "name": "开仓下单",
        "group": [{
            "type": "selected",
            "name": "tradeType",
            "label": "下单类型",
            "description": "市价单、限价单",
            "default": 0,
            "group": "交易设置",
            "settings": {
                "options": ["市价单", "限价单"],
                "required": true,
            }
        }, {
            "type": "selected",
            "name": "direction",
            "label": "交易方向",
            "description": "买入、卖出",
            "default": "buy",
            "group": "交易设置",
            "settings": {
                "render": "segment",
                "required": true,
                "options": [{"name": "买入", "value": "buy"}, {"name": "卖出", "value": "sell"}],
            }
        }, {
            "type": "number",
            "name": "price",
            "label": "价格",
            "description": "订单的价格",
            "group": "交易设置",
            "filter": "tradeType==1",
            "settings": {
                "required": true,
            }
        }, {
            "type": "number",
            "name": "amount",
            "label": "下单量",
            "description": "订单的下单量",
            "group": "交易设置",
            "settings": {
                "required": true,
            }
        }],
    }

    while (true) {
        var tbl = {"type": "table", "title": "dashboard", "cols": ["symbol", "actionOpen"], "rows": []}

        Object.values(arrManager).forEach(function(m) {
            var btnOpen = createBtn(tmpBtnOpen, [{"type": "string", "name": "symbol", "label": "交易品种", "default": m["symbol"], "settings": {"required": true}}])
            tbl["rows"].push([m["symbol"], btnOpen])
        })

        var cmd = GetCommand()
        if (cmd) {
            Log("收到交互：", cmd)

            // 解析交互消息: open:{"symbol":"TA888","tradeType":0,"direction":"buy","amount":111}
            // 根据第一个冒号:之前的指令判断是哪种按钮模板触发的消息
            var arrCmd = cmd.split(":", 2)
            if (arrCmd[0] == "open") {
                var msg = JSON.parse(cmd.slice(5))
                Log("交易品种：", msg["symbol"], "，交易方向：", msg["direction"], "，订单类型：", msg["tradeType"] == 0 ? "市价单" : "限价单", msg["tradeType"] == 0 ? "，订单价格：当前市价" : "，订单价格：" + msg["price"], "，订单数量：", msg["amount"])
            }
        }

        LogStatus(_D(), "\n", "`" + JSON.stringify(tbl) + "`")
        Sleep(1000)
    }
}
```

```python
import json

symbols = ["rb2410", "MA501", "hc2501", "i2501", "TA888"]

def createBtn(tmp, group):
    btn = json.loads(json.dumps(tmp))
    for eleByGroup in group:
        btn["group"].insert(0, eleByGroup)
    return btn

def main():
    arrManager = []

    for symbol in symbols:
        arrManager.append({"symbol": symbol})

    # Btn
    tmpBtnOpen = {
        "type": "button",
        "cmd": "open",
        "name": "开仓下单",
        "group": [{
            "type": "selected",
            "name": "tradeType",
            "label": "下单类型",
            "description": "市价单、限价单",
            "default": 0,
            "group": "交易设置",
            "settings": {
                "options": ["市价单", "限价单"],
                "required": True,
            }
        }, {
            "type": "selected",
            "name": "direction",
            "label": "交易方向",
            "description": "买入、卖出",
            "default": "buy",
            "group": "交易设置",
            "settings": {
                "render": "segment",
                "required": True,
                "options": [{"name": "买入", "value": "buy"}, {"name": "卖出", "value": "sell"}],
            }
        }, {
            "type": "number",
            "name": "price",
            "label": "价格",
            "description": "订单的价格",
            "group": "交易设置",
            "filter": "tradeType==1",
            "settings": {
                "required": True,
            }
        }, {
            "type": "number",
            "name": "amount",
            "label": "下单量",
            "description": "订单的下单量",
            "group": "交易设置",
            "settings": {
                "required": True,
            }
        }],
    }

    while True:
        tbl = {"type": "table", "title": "dashboard", "cols": ["symbol", "actionOpen"], "rows": []}
        for m in arrManager:
            btnOpen = createBtn(tmpBtnOpen, [{"type": "string", "name": "symbol", "label": "交易品种", "default": m["symbol"], "settings": {"required": True}}])
            tbl["rows"].append([m["symbol"], btnOpen])

        cmd = GetCommand()

        if cmd != "" and cmd != None:
            Log("收到交互：", cmd)

            # 解析交互消息: open:{"symbol":"TA888","tradeType":0,"direction":"buy","amount":111}
            # 根据第一个冒号:之前的指令判断是哪种按钮模板触发的消息
            arrCmd = cmd.split(":")
            if arrCmd[0] == "open":
                msg = json.loads(cmd[5:])
                Log("交易品种：", msg["symbol"], "，交易方向：", msg["direction"], "，订单类型：", "市价单" if msg["tradeType"] == 0 else "限价单", "，订单价格：当前市价" if msg["tradeType"] == 0 else "，订单价格：" + str(msg["price"]), "，订单数量：", msg["amount"])

        # 输出状态栏信息
        LogStatus(_D(), "\n", "`" + json.dumps(tbl) + "`")
        Sleep(1000)
```

```rust
fn main() {
    let symbols = ["rb2410", "MA501", "hc2501", "i2501", "TA888"];

    // Btn：按钮模板，"group"的第一个元素为交易品种控件，__SYMBOL__为占位符，构造按钮时替换
    let tmp_btn_open = String::from(r#"{"type": "button", "cmd": "open", "name": "开仓下单", "group": ["#)
        + r#"{"type": "string", "name": "symbol", "label": "交易品种", "default": "__SYMBOL__", "settings": {"required": true}},"#
        + r#"{"type": "selected", "name": "tradeType", "label": "下单类型", "description": "市价单、限价单", "default": 0, "group": "交易设置", "settings": {"options": ["市价单", "限价单"], "required": true}},"#
        + r#"{"type": "selected", "name": "direction", "label": "交易方向", "description": "买入、卖出", "default": "buy", "group": "交易设置", "settings": {"render": "segment", "required": true, "options": [{"name": "买入", "value": "buy"}, {"name": "卖出", "value": "sell"}]}},"#
        + r#"{"type": "number", "name": "price", "label": "价格", "description": "订单的价格", "group": "交易设置", "filter": "tradeType==1", "settings": {"required": true}},"#
        + r#"{"type": "number", "name": "amount", "label": "下单量", "description": "订单的下单量", "group": "交易设置", "settings": {"required": true}}"#
        + r#"]}"#;

    loop {
        let mut rows: Vec<String> = Vec::new();
        for symbol in &symbols {
            let btn_open = tmp_btn_open.replace("__SYMBOL__", symbol);
            rows.push(format!(r#"["{}", {}]"#, symbol, btn_open));
        }
        let tbl = format!(r#"{{"type": "table", "title": "dashboard", "cols": ["symbol", "actionOpen"], "rows": [{}]}}"#, rows.join(","));

        if let Some(cmd) = GetCommand(0) {
            Log!("收到交互：", &cmd);

            // 解析交互消息: open:{"symbol":"TA888","tradeType":0,"direction":"buy","amount":111}
            // 根据第一个冒号:之前的指令判断是哪种按钮模板触发的消息
            if cmd.starts_with("open:") {
                let msg = JSONParse(&cmd[5..]).unwrap();
                let trade_type = msg["tradeType"].as_i64().unwrap_or(0);
                Log!("交易品种：", msg["symbol"].as_str().unwrap_or(""),
                    "，交易方向：", msg["direction"].as_str().unwrap_or(""),
                    "，订单类型：", if trade_type == 0 { "市价单" } else { "限价单" },
                    if trade_type == 0 { "，订单价格：当前市价".to_string() } else { format!("，订单价格：{}", msg["price"].as_f64().unwrap_or(0.0)) },
                    "，订单数量：", msg["amount"].as_f64().unwrap_or(0.0));
            }
        }

        LogStatus!(_D(None), "\n", format!("`{}`", tbl));
        Sleep(1000);
    }
}
```

实盘运行时```LogStatus()```函数输出的信息不保存到实盘数据库，只更新当前实盘的状态栏内容。

##### 输入写法

多个参数先转成文字再用空格拼接：字符串原样，数字转成文字，对象和数组编码成JSON（JavaScript、Python中 `type` 为 `table` 的表格对象另加反引号）。拼好的内容按 `\n` 分行，下表是每一行的显示方式。

| 写法 | 显示 |
| - | - |
| 普通文字 | 文字；结尾写 `#ff0000` 设置颜色，`[trans]` 标记按页面语言显示 |
| 带 `type` 的组件对象，或含组件的数组 | `状态栏组件`，数组里的组件从上到下排列 |
| 反引号包裹的JSON：`` `{...}` `` | 表格、表格数组（显示为标签页）、按钮，也可以是组件 |
| 整个状态栏是一段（可以跨多行的）组件JSON | 整体识别为组件 |

- 一行最多一段JSON。不带反引号的组件要放在这一行的最后，前面可以有文字（如 `LogStatus("更新时间", kpi)`）；同一行要显示多个组件时放进数组或 `grid`，或者用 `"\n"` 分行。
- 带反引号的JSON前后都可以有文字。一行里已经有反引号时，这一行不带反引号的组件不再识别。
- 不带反引号时只识别组件：`type` 不是组件的对象（例如 `GetAccount()` 的返回值、单独的按钮对象）、只含表格的数组按JSON文字显示，与以前一致。

##### 状态栏组件

组件对象按 `type` 渲染：`grid`、`tabs` 负责布局，`kpi`、`stat`、`progress`、`gauge`、`sparkline`、`chart`、`heatmap`、`calendar`、`histogram`、`pie`、`timeline`、`markdown`、`alert`、`badge` 负责展示；表格和按钮对象也可以放进 `grid`、`tabs` 的 `items`。各组件的字段与示例见`状态栏组件`。

- `grid` 按容器宽度自动减少列数，窄屏上也能正常显示。
- 写错的组件（缺少必填字段、类型不认识、数据超出上限）只在自己的位置显示一张错误卡片，写明出错的字段并附上原始JSON，其它组件照常显示。
- 配色随页面的明暗主题切换；`up`、`down` 跟随页面的涨跌色设置（优宽默认红涨绿跌）。
- 与旧写法完全兼容：文字、反引号表格和按钮的显示不变，可以和组件混用。表格还支持列格式、涨跌色与单位，见`LogStatus-table`。
- 组件只用于展示，交互用下文的状态栏按钮；按钮可以放进表格单元格，也可以放进 `grid`、`tabs`。
- 上限：图表每条序列5000个点，热力图40000格，`grid`、`tabs` 嵌套6层；超出的组件显示错误卡片。

按钮也可以放进`grid`、`tabs`的 `items`，和状态栏组件排在一起，此时不用加反引号。

```LogStatus()```函数支持打印```base64```编码后的图片，以``` ` ```开头，以``` ` ```结尾。例如： ```LogStatus("`data:image/png;base64,AAAA`")```。

策略实盘运行时，在实盘页面如果翻看历史记录，状态栏会进入休眠状态，停止更新。只有日志在第一页的时候状态栏数据才会刷新。支持在状态栏输出```base64```编码后的图片，也支持在状态栏显示的表格中输出```base64```编码后的图片。由于编码后的图片的字符串数据一般很长，所以不再展示范例代码。

Rust没有对象字面量：把组件写成JSON文本（用 `format!` 拼接时 `{`、`}` 写成 `{{`、`}}`），或者传 `JSONParse()` 得到的 `JsonValue`，前端同样识别。字符串参数不会自动加反引号，单独输出表格时写 ``format!("`{}`", table)``；表格放进 `grid`、`tabs` 或含组件的数组时不用加。数值要是有限数，`NaN` 会让整段JSON无法解析而按文字显示。

```LogStatus()```函数支持直接传入```Python```的```matplotlib.pyplot```对象，只要对象包含```savefig```方法就可以作为参数传入```LogStatus()```函数，例如：

```python
import matplotlib.pyplot as plt

def main():
    plt.plot([3,6,2,4,7,1])
    LogStatus(plt)
```

See also: `GetCommand`, `状态栏组件`, `LogStatus-table`, `Chart`

#### EnableLog

```
EnableLog(enable)
```

启用或关闭订单信息的日志记录。

Parameters:

- `enable` (bool, required): 当```enable```参数设置为假值（例如```false```）时，将不打印订单日志（即```exchange.Buy()```等函数产生的日志），也不会写入实盘数据库。

关闭订单信息的日志记录。

```javascript
function main() {
    EnableLog(false)
}
```

```python
def main():
    EnableLog(False)
```

```rust
fn main() {
    EnableLog(false);
}
```

See also: `exchange.Buy`, `exchange.Sell`, `exchange.CancelOrder`

#### Chart

```
Chart(options)
```

用于自定义绘制图表的函数。

Parameters:

- `options` (object / object数组, required): 图表配置：可以```JSON```序列化的```Highcharts.StockChart```参数（见[HighStocks图表库](http://api.highcharts.com/highstock)），另加```__isStock```属性：为真值（默认）时使用```Highstocks```图表，为假值（例如```false```）时使用普通的```Highcharts```图表。

Returns (object): 图表对象。

多图表绘制配置：
- ```extension.layout```属性
  若将该属性设置为 "single"，则图表不会叠加显示（即不以分页标签的方式显示），而是独立平铺显示。
- ```extension.height```属性
  该属性用于设置图表的高度，取值可以为数值类型，也可以采用 "300px" 的形式设置。
- ```extension.col```属性
  该属性用于设置图表的宽度。页面宽度共划分为 12 个单元，设置为 8 即表示该图表占用 8 个单元的宽度。

```javascript
function main() {
    var cfgA = {
        extension: {
            layout: 'single', // 不参与分组，单独显示，默认为分组 'group'
            height: 300, // 指定高度
        },
        title: {
            text: '盘口图表'
        },
        xAxis: {
            type: 'datetime'
        },
        series: [{
            name: '买一',
            data: [],
        }, {
            name: '卖一',
            data: [],
        }]
    }
    var cfgB = {
        title: {
            text: '差价图'
        },
        xAxis: {
            type: 'datetime'
        },
        series: [{
            name: '差价',
            type: 'column',
            data: [],
        }]
    }

    var cfgC = {
        __isStock: false,
        title: {
            text: '饼图'
        },
        series: [{
            type: 'pie',
            name: 'one',
            data: [
                ["A", 25],
                ["B", 25],
                ["C", 25],
                ["D", 25],
            ]  // 指定初始数据后无需使用 add 函数更新，直接更改图表配置即可更新序列
        }]
    };
    var cfgD = {
        extension: {
            layout: 'single',
            col: 8, // 指定宽度所占的单元值，总值为 12
            height: '300px',
        },
        title: {
            text: '盘口图表'
        },
        xAxis: {
            type: 'datetime'
        },
        series: [{
            name: '买一',
            data: [],
        }, {
            name: '卖一',
            data: [],
        }]
    }
    var cfgE = {
        __isStock: false,
        extension: {
            layout: 'single',
            col: 4,
            height: '300px',
        },
        title: {
            text: '饼图2'
        },
        series: [{
            type: 'pie',
            name: 'one',
            data: [
                ["A", 25],
                ["B", 25],
                ["C", 25],
                ["D", 25],
            ]
        }]
    };

    var chart = Chart([cfgA, cfgB, cfgC, cfgD, cfgE]);
    chart.reset()
        // 为饼图追加一个数据点，add 只能更新通过 add 方式添加的数据点，内置的数据点无法后期更新
    chart.add(3, {
        name: "ZZ",
        y: Math.random() * 100
    });
    while (true) {
        Sleep(1000)
        exchange.SetContractType("rb888")
        var ticker = exchange.GetTicker()
        if (!ticker) {
            continue;
        }
        var diff = ticker.Sell - ticker.Buy
        cfgA.subtitle = {
            text: '买一 ' + ticker.Buy + ', 卖一 ' + ticker.Sell,
        };
        cfgB.subtitle = {
            text: '价差 ' + diff,
        };

        chart.add([0, [new Date().getTime(), ticker.Buy]]);
        chart.add([1, [new Date().getTime(), ticker.Sell]]);
        // 相当于更新第二个图表的第一个数据序列
        chart.add([2, [new Date().getTime(), diff]]);
        chart.add(4, [new Date().getTime(), ticker.Buy]);
        chart.add(5, [new Date().getTime(), ticker.Buy]);
        cfgC.series[0].data[0][1] = Math.random() * 100;
        cfgE.series[0].data[0][1] = Math.random() * 100;
        // update 实际上等于重置图表的配置
        chart.update([cfgA, cfgB, cfgC, cfgD, cfgE]);
    }
}
```

```python
import random
import time
def main():
    cfgA = {
        "extension" : {
            "layout" : "single",
            "height" : 300,
            "col" : 8
        },
        "title" : {
            "text" : "盘口图表"
        },
        "xAxis" : {
            "type" : "datetime"
        },
        "series" : [{
            "name" : "买一",
            "data" : []
        }, {
            "name" : "卖一",
            "data" : []
        }]
    }

    cfgB = {
        "title" : {
            "text" : "差价图"
        },
        "xAxis" : {
            "type" : "datetime",
        },
        "series" : [{
            "name" : "差价",
            "type" : "column",
            "data" : []
        }]
    }

    cfgC = {
        "__isStock" : False,
        "title" : {
            "text" : "饼图"
        },
        "series" : [{
            "type" : "pie",
            "name" : "one",
            "data" : [
                ["A", 25],
                ["B", 25],
                ["C", 25],
                ["D", 25],
            ]
        }]
    }

    cfgD = {
        "extension" : {
            "layout" : "single",
            "col" : 8,
            "height" : "300px"
        },
        "title" : {
            "text" : "盘口图表"
        },
        "series" : [{
            "name" : "买一",
            "data" : []
        }, {
            "name" : "卖一",
            "data" : []
        }]
    }

    cfgE = {
        "__isStock" : False,
        "extension" : {
            "layout" : "single",
            "col" : 4,
            "height" : "300px"
        },
        "title" : {
            "text" : "饼图2"
        },
        "series" : [{
            "type" : "pie",
            "name" : "one",
            "data" : [
                ["A", 25],
                ["B", 25],
                ["C", 25],
                ["D", 25]
            ]
        }]
    }

    chart = Chart([cfgA, cfgB, cfgC, cfgD, cfgE])
    chart.reset()
    chart.add(3, {
        "name" : "ZZ",
        "y" : random.random() * 100
    })

    while True:
        Sleep(1000)
        exchange.SetContractType("rb888")
        ticker = exchange.GetTicker()
        if not ticker :
            continue
        diff = ticker["Sell"] - ticker["Buy"]
        cfgA["subtitle"] = {
            "text" : "买一" + str(ticker["Buy"]) + "卖一" + str(ticker["Sell"])
        }
        cfgB["subtitle"] = {
            "text" : "价差 " + str(diff)
        }

        chart.add(0, [time.time() * 1000, ticker["Buy"]])
        chart.add(1, [time.time() * 1000, ticker["Sell"]])
        chart.add(2, [time.time() * 1000, diff])
        chart.add(4, [time.time() * 1000, ticker["Buy"]])
        chart.add(5, [time.time() * 1000, ticker["Buy"]])
        cfgC["series"][0]["data"][0][1] = random.random() * 100
        cfgE["series"][0]["data"][0][1] = random.random() * 100
```

```rust
fn main() {
    // Rust 中图表配置为 JSON 字符串，可变部分使用占位符表示，更新时替换占位符重新构建配置
    let cfg_a_tpl = r#"{
        "extension": {
            "layout": "single",
            "height": 300,
            "col": 8
        },
        "title": {"text": "盘口图表"},
        "subtitle": {"text": "__SUBTITLE__"},
        "xAxis": {"type": "datetime"},
        "series": [{"name": "买一", "data": []}, {"name": "卖一", "data": []}]
    }"#;
    let cfg_b_tpl = r#"{
        "title": {"text": "差价图"},
        "subtitle": {"text": "__SUBTITLE__"},
        "xAxis": {"type": "datetime"},
        "series": [{"name": "差价", "type": "column", "data": []}]
    }"#;
    let cfg_c_tpl = r#"{
        "__isStock": false,
        "title": {"text": "饼图"},
        "series": [{
            "type": "pie",
            "name": "one",
            "data": [["A", __Y__], ["B", 25], ["C", 25], ["D", 25]]
        }]
    }"#;
    let cfg_d = r#"{
        "extension": {
            "layout": "single",
            "col": 8,
            "height": "300px"
        },
        "title": {"text": "盘口图表"},
        "xAxis": {"type": "datetime"},
        "series": [{"name": "买一", "data": []}, {"name": "卖一", "data": []}]
    }"#;
    let cfg_e_tpl = r#"{
        "__isStock": false,
        "extension": {
            "layout": "single",
            "col": 4,
            "height": "300px"
        },
        "title": {"text": "饼图2"},
        "series": [{
            "type": "pie",
            "name": "one",
            "data": [["A", __Y__], ["B", 25], ["C", 25], ["D", 25]]
        }]
    }"#;

    let cfg_a = cfg_a_tpl.replace("__SUBTITLE__", "");
    let cfg_b = cfg_b_tpl.replace("__SUBTITLE__", "");
    let cfg_c = cfg_c_tpl.replace("__Y__", "25");
    let cfg_e = cfg_e_tpl.replace("__Y__", "25");

    let chart = Chart::new(&format!("[{},{},{},{},{}]", cfg_a, cfg_b, cfg_c, cfg_d, cfg_e));
    chart.reset(0);
    // 为饼图追加一个数据点，add 只能更新通过 add 方式添加的数据点，内置的数据点无法后期更新
    let y = (UnixNano() % 100) as f64;    // 用时间戳模拟随机数
    chart.add(3, &format!(r#"{{"name": "ZZ", "y": {}}}"#, y), -1);

    loop {
        Sleep(1000);
        let _ = exchange.SetContractType("rb888");
        let ticker = match exchange.GetTicker(None) {
            Ok(t) => t,
            Err(_) => continue,
        };
        let diff = ticker.Sell - ticker.Buy;
        let cfg_a = cfg_a_tpl.replace("__SUBTITLE__", &format!("买一 {}, 卖一 {}", ticker.Buy, ticker.Sell));
        let cfg_b = cfg_b_tpl.replace("__SUBTITLE__", &format!("价差 {}", diff));

        let now = Unix() * 1000;
        chart.add(0, &format!("[{}, {}]", now, ticker.Buy), -1);
        chart.add(1, &format!("[{}, {}]", now, ticker.Sell), -1);
        // 相当于更新第二个图表的第一个数据序列
        chart.add(2, &format!("[{}, {}]", now, diff), -1);
        chart.add(4, &format!("[{}, {}]", now, ticker.Buy), -1);
        chart.add(5, &format!("[{}, {}]", now, ticker.Buy), -1);
        let cfg_c = cfg_c_tpl.replace("__Y__", &format!("{}", (UnixNano() % 100) as f64));
        let cfg_e = cfg_e_tpl.replace("__Y__", &format!("{}", (UnixNano() % 100) as f64));
        // update 实际上等于重置图表的配置
        chart.update(&format!("[{},{},{},{},{}]", cfg_a, cfg_b, cfg_c, cfg_d, cfg_e));
    }
}
```

简单的绘图示例：

```javascript
// 在 JavaScript 中，chart 是一个对象。在调用 Chart 函数之前，我们需要先声明一个用于配置图表的对象变量 chart
var chart = {
    // 该字段标记图表是否为普通图表，感兴趣的话可以改成 false 运行看看
    __isStock: true,
    // 工具提示
    tooltip: {xDateFormat: '%Y-%m-%d %H:%M:%S, %A'},
    // 标题
    title : { text : '差价分析图'},
    // 范围选择器
    rangeSelector: {
        buttons:  [{type: 'hour',count: 1, text: '1h'}, {type: 'hour',count: 3, text: '3h'}, {type: 'hour', count: 8, text: '8h'}, {type: 'all',text: 'All'}],
        selected: 0,
        inputEnabled: false
    },
    // 横坐标轴（即 x 轴），当前设置的类型为时间
    xAxis: { type: 'datetime'},
    // 纵坐标轴（即 y 轴），默认数值随数据大小自动调整
    yAxis : {
        // 标题
        title: {text: '差价'},
        // 是否启用右侧纵轴
        opposite: false
    },
    // 数据系列，该属性保存各个数据系列（折线、K 线图、标签等）
    series : [
        // 索引为 0，data 数组内存放的是该索引系列的数据
        {name : "line1", id : "线1,buy1Price", data : []},
        // 索引为 1，设置了 dashStyle: 'shortdash'，即设置为虚线
        {name : "line2", id : "线2,lastPrice", dashStyle : 'shortdash', data : []}
    ]
}

function main(){
    // 调用 Chart 函数，初始化图表
    var ObjChart = Chart(chart)
    // 清空
    ObjChart.reset()
    while(true){
        // 判断是否成功连接期货公司前置机。股票、证券无需使用 exchange.IO("status") 判断连接状态
        if (!exchange.IO("status")) {
            Sleep(1000)
            continue
        }
        exchange.SetContractType("rb888")

        // 获取本次轮询的时间戳（毫秒级），用于确定写入图表的 X 轴位置
        var nowTime = new Date().getTime()
        // 获取行情数据
        var ticker = _C(exchange.GetTicker)
        // 从行情数据的返回值中取得买一价
        var buy1Price = ticker.Buy
        // 取得最新成交价，为了使两条线不重合，这里加 1
        var lastPrice = ticker.Last + 1
        // 以时间戳作为 X 值、买一价作为 Y 值，传入索引 0 的数据序列
        ObjChart.add(0, [nowTime, buy1Price])
        // 同上
        ObjChart.add(1, [nowTime, lastPrice])
        Sleep(2000)
    }
}
```

```python
import time
chart = {
    "__isStock" : True,
    "tooltip" : {"xDateFormat" : "%Y-%m-%d %H:%M:%S, %A"},
    "title" : {"text" : "差价分析图"},
    "rangeSelector" : {
        "buttons" : [{"type": "count", "count": 1, "text": "1h"}, {"type": "hour", "count": 3, "text": "3h"}, {"type": "hour", "count": 8, "text": "8h"}, {"type": "all", "text": "All"}],
        "selected": 0,
        "inputEnabled": False
    },
    "xAxis": {"type": "datetime"},
    "yAxis": {
        "title": {"text": "差价"},
        "opposite": False
    },
    "series": [{
        "name": "line1", "id": "线1,buy1Price", "data": []
    }, {
        "name": "line2", "id": "线2,lastPrice", "dashStyle": "shortdash", "data": []
    }]
}
def main():
    ObjChart = Chart(chart)
    ObjChart.reset()
    while True:
        if not exchange.IO("status"):
            Sleep(1000)
            continue
        exchange.SetContractType("rb888")

        nowTime = time.time() * 1000
        ticker = exchange.GetTicker()
        buy1Price = ticker["Buy"]
        lastPrice = ticker["Last"] + 1
        ObjChart.add(0, [nowTime, buy1Price])
        ObjChart.add(1, [nowTime, lastPrice])
        Sleep(2000)
```

```rust
fn main() {
    // 在 Rust 中图表配置为 JSON 字符串，在使用 Chart::new 之前先定义配置内容
    let chart = r#"{
        "__isStock": true,
        "tooltip": {"xDateFormat": "%Y-%m-%d %H:%M:%S, %A"},
        "title": {"text": "差价分析图"},
        "rangeSelector": {
            "buttons": [{"type": "hour", "count": 1, "text": "1h"}, {"type": "hour", "count": 3, "text": "3h"}, {"type": "hour", "count": 8, "text": "8h"}, {"type": "all", "text": "All"}],
            "selected": 0,
            "inputEnabled": false
        },
        "xAxis": {"type": "datetime"},
        "yAxis": {
            "title": {"text": "差价"},
            "opposite": false
        },
        "series": [{
            "name": "line1", "id": "线1,buy1Price", "data": []
        }, {
            "name": "line2", "id": "线2,lastPrice", "dashStyle": "shortdash", "data": []
        }]
    }"#;
    // 调用 Chart::new 函数，初始化图表
    let obj_chart = Chart::new(chart);
    // 清空
    obj_chart.reset(0);
    loop {
        // 判断是否成功连接期货公司前置机。股票、证券无需使用 exchange.IO("status") 判断连接状态
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(1000);
            continue;
        }
        let _ = exchange.SetContractType("rb888");

        // 获取本次轮询的时间戳（毫秒级），用于确定写入图表的 X 轴位置
        let now_time = Unix() * 1000;
        // 获取行情数据
        let ticker = _C!(exchange.GetTicker(None));
        // 从行情数据的返回值中取得买一价
        let buy1_price = ticker.Buy;
        // 取得最新成交价，为了使两条线不重合，这里加 1
        let last_price = ticker.Last + 1.0;
        // 以时间戳作为 X 值、买一价作为 Y 值，传入索引 0 的数据序列
        obj_chart.add(0, &format!("[{}, {}]", now_time, buy1_price), -1);
        // 同上
        obj_chart.add(1, &format!("[{}, {}]", now_time, last_price), -1);
        Sleep(2000);
    }
}
```

三角函数曲线绘图示例：

```javascript
// 用于初始化图表的配置对象
var chart = {
    // 图表标题
    title: {text: "line数值触发 plotLines 值"},
    // Y 轴相关设置
    yAxis: {
        // 垂直于 Y 轴的水平线，用作触发线；这是一个结构数组，可以设置多条触发线
        plotLines: [{
            // 触发线的值，设置为多少，该触发线就显示在对应的数值位置
            value: 0,
            // 设置触发线的颜色
            color: 'red',
            // 宽度
            width: 2,
            // 显示的标签
            label: {
                // 标签文本
                text: '触发值',
                // 标签位置居中
                align: 'center'
            }
        }]
    },
    // X 轴相关设置，此处将类型设置为时间轴
    xAxis: {type: "datetime"},
    series: [
        {name: "sin", type: "spline", data: []},
        // 这是较为重要的数据系列，可以设置多个数据系列，通过数组索引进行控制
        {name: "cos", type: "spline", data: []}
    ]
}
function main(){
    // 圆周率
    var pi = 3.1415926535897
    // 用于记录时间戳的变量
    var time = 0
    // 角度
    var angle = 0
    // 坐标 y 值，用于接收正弦值或余弦值
    var y = 0
    // 调用 API 接口，使用 chart 对象初始化图表
    var objChart = Chart(chart)
    // 初始化时清空图表
    objChart.reset()
    // 将触发线的值设置为 1
    chart.yAxis.plotLines[0].value = 1
    // 循环
    while(true){
        // 获取当前时刻的时间戳
        time = new Date().getTime()
        // 每 5 秒将角度 angle 增加 5 度，并计算正弦值
        y = Math.sin(angle * 2 * pi / 360)
        // 将计算得到的 y 值写入图表中对应索引的数据系列；add 函数的第一个参数为指定的数据系列索引
        objChart.add(0, [time, y])
        // 计算余弦值
        y = Math.cos(angle * 2 * pi / 360)
        objChart.add(1, [time, y])
        // 角度增加 5 度
        angle += 5
        // 暂停 5 秒，避免绘图过于频繁、数据增长过快
        Sleep(5000)
    }
}
```

```python
import math
import time
chart = {
    "title": {"text": "line数值触发 plotLines 值"},
    "yAxis": {
        "plotLines": [{
            "value": 0,
            "color": "red",
            "width": 2,
            "label": {
                "text": "触发值",
                "align": "center"
            }
        }]
    },
    "xAxis": {"type": "datetime"},
    "series": [{"name": "sin", "type": "spline", "data": []},
               {"name": "cos", "type": "spline", "data": []}]
}
def main():
    pi = 3.1415926535897
    ts = 0
    angle = 0
    y = 0
    objChart = Chart(chart)
    objChart.reset()
    chart["yAxis"]["plotLines"][0]["value"] = 1
    while True:
        ts = time.time() * 1000
        y = math.sin(angle * 2 * pi / 360)
        objChart.add(0, [ts, y])
        y = math.cos(angle * 2 * pi / 360)
        objChart.add(1, [ts, y])
        angle += 5
        Sleep(5000)
```

```rust
fn main() {
    // 用于初始化图表的 JSON 配置字符串，触发线的值在配置中直接设置为 1
    let chart = r#"{
        "title": {"text": "line数值触发 plotLines 值"},
        "yAxis": {
            "plotLines": [{
                "value": 1,
                "color": "red",
                "width": 2,
                "label": {
                    "text": "触发值",
                    "align": "center"
                }
            }]
        },
        "xAxis": {"type": "datetime"},
        "series": [{"name": "sin", "type": "spline", "data": []},
                   {"name": "cos", "type": "spline", "data": []}]
    }"#;
    // 圆周率
    let pi = 3.1415926535897_f64;
    // 角度
    let mut angle = 0.0_f64;
    // 调用 API 接口，使用 chart 配置初始化图表
    let obj_chart = Chart::new(chart);
    // 初始化时清空图表
    obj_chart.reset(0);
    // 循环
    loop {
        // 获取当前时刻的毫秒时间戳
        let ts = Unix() * 1000;
        // 每 5 秒将角度 angle 增加 5 度，并计算正弦值
        let mut y = (angle * 2.0 * pi / 360.0).sin();
        // 将计算得到的 y 值写入图表中对应索引的数据系列；add 函数的第一个参数为指定的数据系列索引
        obj_chart.add(0, &format!("[{}, {}]", ts, y), -1);
        // 计算余弦值
        y = (angle * 2.0 * pi / 360.0).cos();
        obj_chart.add(1, &format!("[{}, {}]", ts, y), -1);
        // 角度增加 5 度
        angle += 5.0;
        // 暂停 5 秒，避免绘图过于频繁、数据增长过快
        Sleep(5000);
    }
}
```

使用混合图表的复杂示例：

```javascript
var chartCfg = {
    subtitle: {
        text: "subtitle",
    },
    yAxis: [{
        height: "40%",
        lineWidth: 2,
        title: {
            text: 'PnL',
        },
        tickPixelInterval: 20,
        minorGridLineWidth: 1,
        minorTickWidth: 0,
        opposite: true,
        labels: {
            align: "right",
            x: -3,
        }
    }, {
        title: {
            text: 'Profit',
        },
        top: "42%",
        height: "18%",
        offset: 0,
        lineWidth: 2
    }, {
        title: {
            text: 'Vol',
        },
        top: '62%',
        height: '18%',
        offset: 0,
        lineWidth: 2
    }, {
        title: {
            text: 'Asset',
        },
        top: '82%',
        height: '18%',
        offset: 0,
        lineWidth: 2
    }],
    series: [{
        name: 'PnL',
        data: [],
        id: 'primary',
        tooltip: {
            xDateFormat: '%Y-%m-%d %H:%M:%S'
        },
        yAxis: 0
    }, {
        type: 'column',
        lineWidth: 2,
        name: 'Profit',
        data: [],
        yAxis: 1,
    }, {
        type: 'column',
        name: 'Trade',
        data: [],
        yAxis: 2
    }, {
        type: 'area',
        step: true,
        lineWidth: 0,
        name: 'Long',
        data: [],
        yAxis: 2
    }, {
        type: 'area',
        step: true,
        lineWidth: 0,
        name: 'Short',
        data: [],
        yAxis: 2
    }, {
        type: 'line',
        step: true,
        color: '#5b4b00',
        name: 'Asset',
        data: [],
        yAxis: 3
    }, {
        type: 'pie',
        innerSize: '70%',
        name: 'Random',
        data: [],
        center: ['3%', '6%'],
        size: '15%',
        dataLabels: {
            enabled: false
        },
        startAngle: -90,
        endAngle: 90,
    }],
};

function main() {
    let c = Chart(chartCfg);
    let preTicker = null;
    while (true) {
        if (!exchange.IO("status")) {
            Sleep(1000)
            continue
        }
        exchange.SetContractType("rb888")

        let t = exchange.GetTicker();

        c.add(0, [t.Time, t.Last]); // PnL
        c.add(1, [t.Time, preTicker ? t.Last - preTicker.Last : 0]); // profit
        let r = Math.random();
        var pos = parseInt(t.Time/86400);
        c.add(2, [t.Time, pos/2]); // Vol
        c.add(3, [t.Time, r > 0.8 ? pos : null]); // Long
        c.add(4, [t.Time, r < 0.8 ? -pos : null]); // Short
        c.add(5, [t.Time, Math.random() * 100]); // Asset
        // update pie
        chartCfg.series[chartCfg.series.length-1].data = [
            ["A", Math.random()*100],
            ["B", Math.random()*100],
         ];
        c.update(chartCfg)
        preTicker = t;
    }
}
```

```python
import random

chartCfg = {
    "subtitle": {
        "text": "subtitle"
    },
    "yAxis": [{
        "height": "40%",
        "lineWidth": 2,
        "title": {
            "text": 'PnL'
        },
        "tickPixelInterval": 20,
        "minorGridLineWidth": 1,
        "minorTickWidth": 0,
        "opposite": True,
        "labels": {
            "align": "right",
            "x": -3
        }
    }, {
        "title": {
            "text": 'Profit'
        },
        "top": "42%",
        "height": "18%",
        "offset": 0,
        "lineWidth": 2
    }, {
        "title": {
            "text": 'Vol'
        },
        "top": '62%',
        "height": '18%',
        "offset": 0,
        "lineWidth": 2
    }, {
        "title": {
            "text": 'Asset'
        },
        "top": '82%',
        "height": '18%',
        "offset": 0,
        "lineWidth": 2
    }],
    "series": [{
        "name": 'PnL',
        "data": [],
        "id": 'primary',
        "tooltip": {
            "xDateFormat": '%Y-%m-%d %H:%M:%S'
        },
        "yAxis": 0
    }, {
        "type": 'column',
        "lineWidth": 2,
        "name": 'Profit',
        "data": [],
        "yAxis": 1
    }, {
        "type": 'column',
        "name": 'Trade',
        "data": [],
        "yAxis": 2
    }, {
        "type": 'area',
        "step": True,
        "lineWidth": 0,
        "name": 'Long',
        "data": [],
        "yAxis": 2
    }, {
        "type": 'area',
        "step": True,
        "lineWidth": 0,
        "name": 'Short',
        "data": [],
        "yAxis": 2
    }, {
        "type": 'line',
        "step": True,
        "color": '#5b4b00',
        "name": 'Asset',
        "data": [],
        "yAxis": 3
    }, {
        "type": 'pie',
        "innerSize": '70%',
        "name": 'Random',
        "data": [],
        "center": ['3%', '6%'],
        "size": '15%',
        "dataLabels": {
            "enabled": False
        },
        "startAngle": -90,
        "endAngle": 90
    }]
}

def main():
    c = Chart(chartCfg)
    preTicker = None
    while True:
        if not exchange.IO("status"):
            Sleep(1000)
            continue
        exchange.SetContractType("rb888")

        t = exchange.GetTicker()
        c.add(0, [t["Time"], t["Last"]])
        profit = t["Last"] - preTicker["Last"] if preTicker else 0
        c.add(1, [t["Time"], profit])
        r = random.random()
        pos = t["Time"] / 86400
        c.add(2, [t["Time"], pos / 2])
        long = pos if r > 0.8 else None
        c.add(3, [t["Time"], long])
        short = -pos if r < 0.8 else None
        c.add(4, [t["Time"], short])
        c.add(5, [t["Time"], random.random() * 100])

        # update pie
        chartCfg["series"][len(chartCfg["series"]) - 1]["data"] = [
            ["A", random.random() * 100],
            ["B", random.random() * 100]
        ]
        c.update(chartCfg)
        preTicker = t
```

```rust
fn main() {
    // 在 Rust 中，图表配置为 JSON 字符串；饼图数据使用占位符 __PIE_DATA__ 表示，更新时替换该占位符后重建配置
    let chart_cfg_tpl = r##"{
        "subtitle": {"text": "subtitle"},
        "yAxis": [{
            "height": "40%",
            "lineWidth": 2,
            "title": {"text": "PnL"},
            "tickPixelInterval": 20,
            "minorGridLineWidth": 1,
            "minorTickWidth": 0,
            "opposite": true,
            "labels": {"align": "right", "x": -3}
        }, {
            "title": {"text": "Profit"},
            "top": "42%",
            "height": "18%",
            "offset": 0,
            "lineWidth": 2
        }, {
            "title": {"text": "Vol"},
            "top": "62%",
            "height": "18%",
            "offset": 0,
            "lineWidth": 2
        }, {
            "title": {"text": "Asset"},
            "top": "82%",
            "height": "18%",
            "offset": 0,
            "lineWidth": 2
        }],
        "series": [{
            "name": "PnL",
            "data": [],
            "id": "primary",
            "tooltip": {"xDateFormat": "%Y-%m-%d %H:%M:%S"},
            "yAxis": 0
        }, {
            "type": "column",
            "lineWidth": 2,
            "name": "Profit",
            "data": [],
            "yAxis": 1
        }, {
            "type": "column",
            "name": "Trade",
            "data": [],
            "yAxis": 2
        }, {
            "type": "area",
            "step": true,
            "lineWidth": 0,
            "name": "Long",
            "data": [],
            "yAxis": 2
        }, {
            "type": "area",
            "step": true,
            "lineWidth": 0,
            "name": "Short",
            "data": [],
            "yAxis": 2
        }, {
            "type": "line",
            "step": true,
            "color": "#5b4b00",
            "name": "Asset",
            "data": [],
            "yAxis": 3
        }, {
            "type": "pie",
            "innerSize": "70%",
            "name": "Random",
            "data": __PIE_DATA__,
            "center": ["3%", "6%"],
            "size": "15%",
            "dataLabels": {"enabled": false},
            "startAngle": -90,
            "endAngle": 90
        }]
    }"##;

    let c = Chart::new(&chart_cfg_tpl.replace("__PIE_DATA__", "[]"));
    let mut pre_ticker: Option<Ticker> = None;
    loop {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(1000);
            continue;
        }
        let _ = exchange.SetContractType("rb888");

        let t = exchange.GetTicker(None).unwrap();

        c.add(0, &format!("[{}, {}]", t.Time, t.Last), -1); // PnL
        let profit = if let Some(p) = &pre_ticker { t.Last - p.Last } else { 0.0 };
        c.add(1, &format!("[{}, {}]", t.Time, profit), -1); // profit
        let r = (UnixNano() % 100) as f64 / 100.0;          // 使用时间戳模拟随机数
        let pos = (t.Time / 86400) as f64;
        c.add(2, &format!("[{}, {}]", t.Time, pos / 2.0), -1); // Vol
        c.add(3, &format!("[{}, {}]", t.Time, if r > 0.8 { pos.to_string() } else { "null".to_string() }), -1); // Long
        c.add(4, &format!("[{}, {}]", t.Time, if r < 0.8 { (-pos).to_string() } else { "null".to_string() }), -1); // Short
        c.add(5, &format!("[{}, {}]", t.Time, (UnixNano() % 10000) as f64 / 100.0), -1); // Asset
        // update pie
        let pie = format!(r#"[["A", {}], ["B", {}]]"#, (UnixNano() % 100) as f64, (UnixNano() % 100) as f64);
        c.update(&chart_cfg_tpl.replace("__PIE_DATA__", &pie));
        pre_ticker = Some(t);
    }
}
```

图表中 ```pie``` 类型的图表没有时间轴，更新数据时需要直接更新图表配置。例如上述范例中的代码，更新数据后调用 ```c.update(chartCfg)``` 更新图表，如下所示：

```javascript
// update pie
chartCfg.series[chartCfg.series.length-1].data = [
    ["A", Math.random()*100],
    ["B", Math.random()*100],
];
c.update(chartCfg)
```

```python
# update pie
chartCfg["series"][len(chartCfg["series"]) - 1]["data"] = [
    ["A", random.random() * 100],
    ["B", random.random() * 100]
]
c.update(chartCfg)
```

```rust
// update pie
// Rust 中图表配置为 JSON 字符串，重建包含新数据的配置后调用 update 更新图表
let pie = format!(r#"[["A", {}], ["B", {}]]"#, (UnixNano() % 100) as f64, (UnixNano() % 100) as f64);
c.update(&chart_cfg_tpl.replace("__PIE_DATA__", &pie));
```

```Chart()```函数返回一个图表对象，该对象包含4个方法：```add()```、```reset()```、```update()```、```del()```。
- 1、```update()```方法：
  ```update()```方法用于更新图表配置信息，其参数为Chart图表配置对象（JSON）。
- 2、```del()```方法：
  ```del()```方法可根据传入的series参数，删除指定索引的数据系列。
- 3、```add()```方法：
  ```add()```方法用于向图表中写入数据，参数依次为：
  - ```series```：用于设置数据系列索引，为整数。
  - ```data```：用于设置写入的具体数据，为一个数组。
  - ```index```（可选）：用于设置数据索引，为整数，指定要修改数据的具体索引位置，支持使用负数表示，设置为```-1```表示数据集的最后一个数据。
    例如画线时，若要修改线上最后一个点的数据：```chart.add(0, [1574993606000, 13.5], -1)```，即更改图表```series[0].data```中倒数第一个点的数据。不设置```index```参数则表示向当前数据系列（series）末尾添加数据。
- 4、```reset()```方法：
  ```reset()```方法用于清空图表数据，该方法可传入一个参数```remain```，用于指定保留数据的条数。不传入```remain```参数则表示清除全部数据。

See also: `KLineChart`

#### KLineChart

```
KLineChart(options)
```

该函数用于采用类似```Pine```语言的绘图方式，在策略运行时进行自定义绘图。

Parameters:

- `options` (object / object数组, required): 图表配置对象，支持以下属性：

- ```overlay```：布尔值，用于设置绘图内容的输出位置。设置为```true```时在主图显示，设置为```false```时在副图显示。

- ```pricePrecision```：数字，价格数据精度，用于控制图表中价格数据的小数位数。例如，设置为2表示保留2位小数，设置为0表示不保留小数（四舍五入为整数）。

- ```volumePrecision```：数字，成交量数据精度，用于控制图表中成交量数据的小数位数。例如，设置为2表示保留2位小数，设置为0表示不保留小数（四舍五入为整数）。

Returns (object): 图表对象。

```KLineChart()```函数返回的图表对象包含多个方法，其中需要特别注意```begin(bar)```和```close(bar)```。在K线数据上遍历执行绘图操作时，绘图操作必须以```begin(bar)```函数调用作为起始，以```close(bar)```函数调用作为结束。

若需在策略的自定义画图区域进行绘图，必须先创建图表控制对象，使用```KLineChart()```函数创建该对象。```KLineChart()```函数的参数为一个图表配置结构，参考代码中使用的图表配置结构非常简单：```{overlay: true}```。

该图表配置结构仅将绘图内容输出到图表的主图上。如果将```overlay```设置为假值（例如```false```），则图表内容将全部输出到副图上；如果需要指定某个画图函数在主图上绘制，也可以在该函数的调用中将参数```overlay```指定为真值（例如```true```）。

```javascript
function main() {
    // 调用KLineChart函数创建图表控制对象c
    let c = KLineChart({
        overlay: true
    })

    while(true) {
        if (exchange.IO("status")) {
            break
        }
        Sleep(1000)
    }
    exchange.SetContractType("rb888")

    // 获取K线
    let bars = exchange.GetRecords()
    if (!bars) {
        return
    }

    bars.forEach(function(bar, index) {
        c.begin(bar)
        c.barcolor(bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(0, 0, 0, 0.2)')
        if (bar.Close > bar.Open) {
            c.bgcolor('rgba(0, 255, 0, 0.5)')
        }
        let h = c.plot(bar.High, 'high')
        let l = c.plot(bar.Low, 'low')

        c.fill(h, l, {
            color: bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(255, 0, 0, 0.2)'
        })
        c.hline(bar.High)
        c.plotarrow(bar.Close - bar.Open)
        c.plotshape(bar.Low, {
            style: 'diamond'
        })
        c.plotchar(bar.Close, {
            char: 'X'
        })
        c.plotcandle(bar.Open*0.9, bar.High*0.9, bar.Low*0.9, bar.Close*0.9)
        if (bar.Close > bar.Open) {
            // long/short/closelong/closeshort
            c.signal("long", bar.High, 1.5)
        } else if (bar.Close < bar.Open) {
            c.signal("closelong", bar.Low, 1.5)
        }
        c.close(bar)
    })
}
```

```python
def main():
    # 调用KLineChart函数创建图表控制对象c
    c = KLineChart({
        "overlay": True
    })

    while True:
        if exchange.IO("status"):
            break
        Sleep(1000)
    exchange.SetContractType("rb888")

    # 获取K线
    bars = exchange.GetRecords()
    if not bars:
        return

    for bar in bars:
        c.begin(bar)
        c.barcolor('rgba(255, 0, 0, 0.2)' if bar.Close > bar.Open else 'rgba(0, 0, 0, 0.2)')
        if bar.Close > bar.Open:
            c.bgcolor('rgba(0, 255, 0, 0.5)')

        h = c.plot(bar.High, 'high')
        l = c.plot(bar.Low, 'low')

        c.fill(h, l, 'rgba(255, 0, 0, 0.2)' if bar.Close > bar.Open else 'rgba(255, 0, 0, 0.2)')
        c.hline(bar.High)
        c.plotarrow(bar.Close - bar.Open)
        c.plotshape(bar.Low, style = 'diamond')
        c.plotchar(bar.Close, char = 'X')
        c.plotcandle(bar.Open*0.9, bar.High*0.9, bar.Low*0.9, bar.Close*0.9)
        if bar.Close > bar.Open:
            # long/short/closelong/closeshort
            c.signal("long", bar.High, 1.5)
        elif bar.Close < bar.Open:
            c.signal("closelong", bar.Low, 1.5)

        c.close(bar)
```

```rust
fn main() {
    // 调用KLineChart::new创建图表控制对象c
    let mut c = KLineChart::new(r#"{"overlay": true}"#);

    // 判断连接期货公司前置机是否成功
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    exchange.SetContractType("rb888").unwrap();

    // 获取K线
    let bars = exchange.GetRecords(None, None, None).unwrap();

    for bar in &bars {
        c.begin(bar);
        c.barcolor(if bar.Close > bar.Open { "rgba(255, 0, 0, 0.2)" } else { "rgba(0, 0, 0, 0.2)" }, "{}");
        if bar.Close > bar.Open {
            c.bgcolor("rgba(0, 255, 0, 0.5)", "{}");
        }
        let h = c.plot(bar.High, r#"{"title": "high"}"#);
        let l = c.plot(bar.Low, r#"{"title": "low"}"#);

        c.fill(h, l, if bar.Close > bar.Open { r#"{"color": "rgba(255, 0, 0, 0.2)"}"# } else { r#"{"color": "rgba(255, 0, 0, 0.2)"}"# });
        c.hline(bar.High, "{}");
        c.plotarrow(bar.Close - bar.Open, "{}");
        c.plotshape(bar.Low > 0.0, r#"{"style": "diamond"}"#);
        c.plotchar(bar.Close > 0.0, r#"{"char": "X"}"#);
        c.plotcandle(bar.Open * 0.9, bar.High * 0.9, bar.Low * 0.9, bar.Close * 0.9, "{}");
        if bar.Close > bar.Open {
            // long/short/closelong/closeshort
            c.signal("long", bar.High, 1.5, "long");
        } else if bar.Close < bar.Open {
            c.signal("closelong", bar.Low, 1.5, "closelong");
        }
        c.close();
    }
}
```

使用 ```pricePrecision``` 和 ```volumePrecision``` 参数控制图表数据的显示精度。可根据实际需求设置价格与成交量的显示精度：例如，对于价格波动较大的品种，可将精度设置为 0 以显示整数；对于价格较为精细的品种，可设置为 2 或更高精度。

```javascript
function main() {
    // 创建图表控制对象，设置价格精度为 0（整数）、成交量精度为 0（整数）
    let c = KLineChart({
        overlay: true,
        pricePrecision: 0,   // 价格数据精度，例如设置为 2 即保留 2 位小数
        volumePrecision: 0   // 成交量数据精度
    })

    // 等待交易所连接就绪
    while (true) {
        if (exchange.IO("status")) {
            break
        }
        Sleep(1000)
    }

    // 设置合约类型（以螺纹钢主力合约为例）
    exchange.SetContractType("rb888")
    Log("Test symbol: rb888")

    // 获取 K 线数据
    let bars = exchange.GetRecords()
    if (!bars) {
        return
    }

    // 遍历 K 线数据并绘制图表
    bars.forEach(function(bar, index) {
        c.begin(bar)
        c.barcolor(bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(0, 0, 0, 0.2)')
        c.plot(bar.High, 'high')
        c.plot(bar.Low, 'low')
        c.close(bar)
    })
}
```

```python
def main():
    # 创建图表控制对象，设置价格精度为 0（整数）、成交量精度为 0（整数）
    c = KLineChart({
        "overlay": True,
        "pricePrecision": 0,   # 价格数据精度，例如设置为 2 即保留 2 位小数
        "volumePrecision": 0   # 成交量数据精度
    })

    # 等待交易所连接就绪
    while True:
        if exchange.IO("status"):
            break
        Sleep(1000)

    # 设置合约类型（以螺纹钢主力合约为例）
    exchange.SetContractType("rb888")
    Log("Test symbol: rb888")

    # 获取 K 线数据
    bars = exchange.GetRecords()
    if not bars:
        return

    # 遍历 K 线数据并绘制图表
    for bar in bars:
        c.begin(bar)
        c.barcolor('rgba(255, 0, 0, 0.2)' if bar.Close > bar.Open else 'rgba(0, 0, 0, 0.2)')
        c.plot(bar.High, 'high')
        c.plot(bar.Low, 'low')
        c.close(bar)
```

```rust
fn main() {
    // 创建图表控制对象，设置价格精度为 0（整数）、成交量精度为 0（整数）
    // pricePrecision 为价格数据精度，例如设置为 2 即保留 2 位小数；volumePrecision 为成交量数据精度
    let mut c = KLineChart::new(r#"{"overlay": true, "pricePrecision": 0, "volumePrecision": 0}"#);

    // 等待交易所连接就绪
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 设置合约类型（以螺纹钢主力合约为例）
    exchange.SetContractType("rb888").unwrap();
    Log!("Test symbol: rb888");

    // 获取 K 线数据
    let bars = exchange.GetRecords(None, None, None).unwrap();

    // 遍历 K 线数据并绘制图表
    for bar in &bars {
        c.begin(bar);
        c.barcolor(if bar.Close > bar.Open { "rgba(255, 0, 0, 0.2)" } else { "rgba(0, 0, 0, 0.2)" }, "{}");
        c.plot(bar.High, r#"{"title": "high"}"#);
        c.plot(bar.Low, r#"{"title": "low"}"#);
        c.close();
    }
}
```

画图操作中支持的```Pine```语言画图接口函数如下：

```barcolor```，用于设置K线颜色。

> barcolor(color, offset, editable, show_last, title, display)

> display参数可选值："none", "all"

```javascript
c.barcolor(bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(0, 0, 0, 0.2)')   // 使用本例中参考代码中的例子说明，不再赘述
```

```python
c.barcolor('rgba(255, 0, 0, 0.2)' if bar.Close > bar.Open else 'rgba(0, 0, 0, 0.2)')
```

```rust
c.barcolor(if bar.Close > bar.Open { "rgba(255, 0, 0, 0.2)" } else { "rgba(0, 0, 0, 0.2)" }, "{}");   // 使用本例中参考代码中的例子说明，不再赘述
```

```bgcolor```，用于以指定颜色填充K线背景。

> bgcolor(color, offset, editable, show_last, title, display, overlay)

> display参数可选值："none", "all"

```javascript
c.bgcolor('rgba(0, 255, 0, 0.5)')
```

```python
c.bgcolor('rgba(0, 255, 0, 0.5)')
```

```rust
c.bgcolor("rgba(0, 255, 0, 0.5)", "{}");
```

```plot```，用于在图表上绘制一系列数据。

> plot(series, title, color, linewidth, style, trackprice, histbase, offset, join, editable, show_last, display)

> style参数可选值："stepline_diamond", "stepline", "cross", "areabr", "area", "circles", "columns", "histogram", "linebr", "line"

> display参数可选值："none", "all"

```javascript
c.plot(bar.High, 'high')
c.plot(bar.Open < bar.Close ? NaN : bar.Close, "Close", {style: "linebr"})  // 支持绘制不连续的数据线
```

```python
h = c.plot(bar.High, 'high')
h = c.plot(None if bar.Open < bar.Close else bar.Close, "Close", style = "linebr")  # 支持绘制不连续的数据线
```

```rust
let h = c.plot(bar.High, r#"{"title": "high"}"#);
c.plot(if bar.Open < bar.Close { f64::NAN } else { bar.Close }, r#"{"title": "Close", "style": "linebr"}"#);  // 支持绘制不连续的数据线
```

```fill```，使用指定的颜色填充两个绘图或```hline```之间的背景。

> fill(hline1, hline2, color, title, editable, fillgaps, display)

> display 参数可选："none", "all"

由于 ```JavaScript``` 语言无法通过函数形参名称来指定所传入的参数，为解决这一问题，可以使用 ```{key: value}``` 结构为指定的形参名称传入参数。例如，参考代码中使用 ```{color: bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(255, 0, 0, 0.2)'}``` 为 ```fill``` 函数的 ```color``` 参数赋值。

如需连续为多个形参名称指定参数，可以使用 ```{key1: value1, key2: value2, key3: value3}```。例如，在本例中额外指定一个 ```title``` 参数：```{color: bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(255, 0, 0, 0.2)', title: 'fill'}```。颜色值既可以使用 ```'rgba(255, 0, 0, 0.2)'``` 的形式设置，也可以使用 ```'#FF0000'``` 的形式设置。

```javascript
let h = c.plot(bar.High, 'high')

let l = c.plot(bar.Low, 'low')

c.fill(h, l, {color: bar.Close > bar.Open ? 'rgba(255, 0, 0, 0.2)' : 'rgba(255, 0, 0, 0.2)'})
```

```python
h = c.plot(bar.High, 'high')

l = c.plot(bar.Low, 'low')

c.fill(h, l, color = 'rgba(255, 0, 0, 0.2)' if bar.Close > bar.Open else 'rgba(255, 0, 0, 0.2)')
```

```rust
let h = c.plot(bar.High, r#"{"title": "high"}"#);

let l = c.plot(bar.Low, r#"{"title": "low"}"#);

c.fill(h, l, if bar.Close > bar.Open { r#"{"color": "rgba(255, 0, 0, 0.2)"}"#
} else { r#"{"color": "rgba(255, 0, 0, 0.2)"}"# });
```

```hline```，在给定的固定价格水平上绘制一条水平线。

> hline(price, title, color, linestyle, linewidth, editable, display)

> linestyle 参数可选："dashed", "dotted", "solid"

> display 参数可选："none", "all"

```javascript
c.hline(bar.High)
```

```python
c.hline(bar.High)
```

```rust
c.hline(bar.High, "{}");
```

```plotarrow```，在图表上绘制向上和向下的箭头。

> plotarrow(series, title, colorup, colordown, offset, minheight, maxheight, editable, show_last, display)

> display 参数可选："none", "all"

```javascript
c.plotarrow(bar.Close - bar.Open)
```

```python
c.plotarrow(bar.Close - bar.Open)
```

```rust
c.plotarrow(bar.Close - bar.Open, "{}");
```

```plotshape```，在图表上绘制可视化形状。

> plotshape(series, title, style, location, color, offset, text, textcolor, editable, size, show_last, display)

> style参数可选值包括："diamond", "square", "label_down", "label_up", "arrow_down", "arrow_up", "circle", "flag", "triangle_down", "triangle_up", "cross", "xcross"

> location参数可选值包括："abovebar", "belowbar", "top", "bottom", "absolute"

> size参数可选值包括："10px", "14px", "20px", "40px", "80px"，分别对应Pine语言中的size.tiny、size.small、size.normal、size.large、size.huge

> size.auto等同于size.small。

> display参数可选值包括："none", "all"

```javascript
c.plotshape(bar.Low, {style: 'diamond'})
```

```python
c.plotshape(bar.Low, style = 'diamond')
```

```rust
c.plotshape(bar.Low > 0.0, r#"{"style": "diamond"}"#);
```

```plotchar```，在图表上使用任意给定的Unicode字符绘制可视化形状。

> plotchar(series, title, char, location, color, offset, text, textcolor, editable, size, show_last, display)

> location参数可选值包括："abovebar", "belowbar", "top", "bottom", "absolute"

> size参数可选值包括："10px", "14px", "20px", "40px", "80px"，分别对应Pine语言中的size.tiny、size.small、size.normal、size.large、size.huge

> size.auto等同于size.small。

> display参数可选值包括："none", "all"

```javascript
c.plotchar(bar.Close, {char: 'X'})
```

```python
c.plotchar(bar.Close, char = 'X')
```

```rust
c.plotchar(bar.Close > 0.0, r#"{"char": "X"}"#);
```

```plotcandle```，在图表上绘制K线图。

> plotcandle(open, high, low, close, title, color, wickcolor, editable, show_last, bordercolor, display)

> display参数可选值包括："none", "all"

```javascript
c.plotcandle(bar.Open*0.9, bar.High*0.9, bar.Low*0.9, bar.Close*0.9)
```

```python
c.plotcandle(bar.Open*0.9, bar.High*0.9, bar.Low*0.9, bar.Close*0.9)
```

```rust
c.plotcandle(bar.Open * 0.9, bar.High * 0.9, bar.Low * 0.9, bar.Close * 0.9, "{}");
```

```signal```是Pine语言中没有的函数，此处用于绘制买卖信号。

> signal(direction, price, qty, id)

参数"long"表示交易方向，可选值包括"long"、"closelong"、"short"、"closeshort"。参数```bar.High```用于标记信号在Y轴上的位置。

参数1.5表示信号的交易数量。可传入第四个参数以替换默认绘制的文本内容，信号标记的默认文本为交易方向，例如："closelong"。

```javascript
c.signal("long", bar.High, 1.5)
```

```python
c.signal("long", bar.High, 1.5)
```

```rust
c.signal("long", bar.High, 1.5, "long");
```

```order```是Pine语言中没有的函数，用于在K线上标出一张成交的订单。

> order(id, options)
>
> options的字段：side（"buy"、"sell"）、price（成交价格）、qty（成交数量）、text（标记上的文字）、close（平仓单设置为真）、time（成交时间，毫秒时间戳，不写时为当前K线的时间）

用同一个```id```再次调用是修改这张订单的标记，只需写要改的字段。同一个图表中```order()```和```signal()```只使用一种，两种都使用时只显示```signal()```的标记。

```javascript
c.order("open1", {side: "buy", price: bar.Close, qty: 1, text: "开多"})
```

```python
c.order("open1", {"side": "buy", "price": bar.Close, "qty": 1, "text": "开多"})
```

```rust
c.order("open1", &format!(r#"{{"side": "buy", "price": {}, "qty": 1, "text": "开多"}}"#, bar.Close));
```

```draw```是Pine语言中没有的函数，用于画一个图形。

> draw(id, options)
>
> options的type字段为图形的种类，其余字段由种类决定。横坐标都是毫秒时间戳，纵坐标都是价格
>
> "line"（线）：x1、y1、x2、y2、color、width、style（"solid"、"dashed"、"dotted"）、extend（"left"、"right"、"both"，向哪一边延长）
>
> "label"（标签）：x、y、text、color、textColor、size、style（"label_down"、"label_up"等）
>
> "box"（方块）：left、top、right、bottom、bgcolor、borderColor、borderWidth、text
>
> "polyline"（多段线）：points（[[x, y], ...]）、closed、lineColor、fillColor、lineWidth
>
> "table"（表格）：position（"top_right"等）、cells（[{column, row, text, textColor, bgcolor}, ...]）

用同一个```id```再次调用是修改这个图形，只需写要改的字段。图形默认画在主图，```overlay```设置为假时画在副图。

```javascript
c.draw("stop", {type: "line", x1: bar.Time, y1: bar.Low, x2: bar.Time + 3600000, y2: bar.Low, extend: "right"})
```

```python
c.draw("stop", {"type": "line", "x1": bar.Time, "y1": bar.Low, "x2": bar.Time + 3600000, "y2": bar.Low, "extend": "right"})
```

```rust
c.draw("stop", &format!(r#"{{"type": "line", "x1": {}, "y1": {}, "x2": {}, "y2": {}, "extend": "right"}}"#, bar.Time, bar.Low, bar.Time + 3600000, bar.Low));
```

```remove```是Pine语言中没有的函数，用于去掉以这个```id```添加的订单标记或图形。

> remove(id)

```order()```、```draw()```、```remove()```都在```close(bar)```时一起更新到图表。

```javascript
c.remove("stop")
```

```python
c.remove("stop")
```

```rust
c.remove("stop");
```

```reset```是Pine语言中没有的函数，用于清空图表数据。

> reset(remain)

```reset()```方法可接受一个参数```remain```，用于指定需要保留的数据条数。若不传入```remain```参数，则表示清除全部数据。

```javascript
c.reset()
```

```python
c.reset()
```

```rust
c.reset(0);
```

标出成交的订单，画一条止损线：止损价变了移动这条线，平仓后去掉。

```javascript
function main() {
    var c = KLineChart({overlay: true})
    var records = exchange.GetRecords("rb888")
    if (!records) return
    var n = 0, stop = 0
    for (var bar of records) {
        c.begin(bar)
        if (stop == 0 && bar.Close > bar.Open) {
            // 开仓：标出订单，画一条止损线
            n++
            stop = bar.Low
            c.order("open" + n, {side: "buy", price: bar.Close, qty: 1, text: "开多"})
            c.draw("stop", {type: "line", x1: bar.Time, y1: stop, x2: bar.Time + 3600000, y2: stop, extend: "right", color: "#ef5350"})
        } else if (stop > 0 && bar.Low <= stop) {
            // 平仓：标出订单，去掉止损线
            c.order("close" + n, {side: "sell", close: true, price: stop, qty: 1, text: "止损"})
            c.remove("stop")
            stop = 0
        } else if (stop > 0 && bar.Low > stop * 1.01) {
            // 价格上涨后移动止损线：同一个id，只写要改的字段
            stop = bar.Low
            c.draw("stop", {y1: stop, y2: stop})
        }
        c.close()
    }
}
```

```python
def main():
    c = KLineChart({"overlay": True})
    records = exchange.GetRecords("rb888")
    if not records:
        return
    n = 0
    stop = 0
    for bar in records:
        c.begin(bar)
        if stop == 0 and bar.Close > bar.Open:
            # 开仓：标出订单，画一条止损线
            n += 1
            stop = bar.Low
            c.order("open" + str(n), {"side": "buy", "price": bar.Close, "qty": 1, "text": "开多"})
            c.draw("stop", {"type": "line", "x1": bar.Time, "y1": stop, "x2": bar.Time + 3600000, "y2": stop, "extend": "right", "color": "#ef5350"})
        elif stop > 0 and bar.Low <= stop:
            # 平仓：标出订单，去掉止损线
            c.order("close" + str(n), {"side": "sell", "close": True, "price": stop, "qty": 1, "text": "止损"})
            c.remove("stop")
            stop = 0
        elif stop > 0 and bar.Low > stop * 1.01:
            # 价格上涨后移动止损线：同一个id，只写要改的字段
            stop = bar.Low
            c.draw("stop", {"y1": stop, "y2": stop})
        c.close()
```

```rust
fn main() {
    let mut c = KLineChart::new(r#"{"overlay": true}"#);
    let Ok(records) = exchange.GetRecords("rb888", None, None) else { return };
    let mut n = 0;
    let mut stop = 0.0;
    for bar in &records {
        c.begin(bar);
        if stop == 0.0 && bar.Close > bar.Open {
            // 开仓：标出订单，画一条止损线
            n += 1;
            stop = bar.Low;
            c.order(&format!("open{}", n), &format!(r#"{{"side": "buy", "price": {}, "qty": 1, "text": "开多"}}"#, bar.Close));
            c.draw("stop", &format!(
                r##"{{"type": "line", "x1": {}, "y1": {}, "x2": {}, "y2": {}, "extend": "right", "color": "#ef5350"}}"##,
                bar.Time, stop, bar.Time + 3600000, stop
            ));
        } else if stop > 0.0 && bar.Low <= stop {
            // 平仓：标出订单，去掉止损线
            c.order(&format!("close{}", n), &format!(r#"{{"side": "sell", "close": true, "price": {}, "qty": 1, "text": "止损"}}"#, stop));
            c.remove("stop");
            stop = 0.0;
        } else if stop > 0.0 && bar.Low > stop * 1.01 {
            // 价格上涨后移动止损线：同一个id，只写要改的字段
            stop = bar.Low;
            c.draw("stop", &format!(r#"{{"y1": {}, "y2": {}}}"#, stop, stop));
        }
        c.close();
    }
}
```

策略自定义绘图只能采用```KLineChart()```函数或```Chart()```函数两种方式中的一种。有关```KLineChart()```函数调用时所用的颜色、样式等设置，请参阅[使用KLineChart函数画图的专题文章](https://www.youquant.com/digest-topic/9471)。

```pricePrecision```和```volumePrecision```参数用于控制图表中数据的显示精度。若不设置这些参数，图表将以默认精度显示数据。设置精度参数后，图表中的价格和成交量数据将按照指定的小数位数进行四舍五入显示，这有助于简化图表显示、提高可读性。

See also: `Chart`

#### LogReset

```
LogReset(remain)
```

清除日志。

Parameters:

- `remain` (number, optional): 需要保留的最近日志条数。

使用```LogReset()```函数清除日志。

```javascript
function main() {
    // 保留最近10条日志，清除其余日志
    LogReset(10)
}
```

```python
def main():
    LogReset(10)
```

```rust
fn main() {
    // 保留最近10条日志，清除其余日志
    LogReset(10);
}
```

策略实盘每次启动时的启动日志会计为一条，因此如果不传入参数，且策略启动时没有任何日志输出，日志将完全不显示，需等待托管者回传日志（此为正常现象，并非异常情况）。

See also: `Log`, `LogVacuum`

#### LogVacuum

```
LogVacuum()
```

用于在调用```LogReset()```函数清除日志后，回收**SQLite**删除数据时所占用的存储空间。

测试```LogVacuum()```函数。

```javascript
function main() {
    LogReset()
    LogVacuum()
}
```

```python
def main():
    LogReset()
    LogVacuum()
```

```rust
fn main() {
    LogReset(0);
    LogVacuum();
}
```

由于```SQLite```在删除数据时不会自动回收所占用的空间，因此需要执行```VACUUM```命令来清理数据表并释放空间。该函数在调用时会执行文件移动操作，延迟较大，建议以合适的时间间隔进行调用。

See also: `LogReset`

#### console.log

```
console.log(...msgs)
```

用于在实盘页面的「调试信息」栏中输出调试信息。例如，实盘ID为```123456```时，```console.log```函数在实盘页面输出调试信息的同时，会在实盘所属托管者目录```/logs/storage/123456/```下创建一个扩展名为```.log```的日志文件并写入调试信息，文件名前缀为```stdout_```。

Parameters:

- `msg` (string / number / bool / object / array / any, optional): 输出的内容，可以传入多个参数。

测试```console.log()```函数。

```javascript
function main() {
    console.log("test console.log")
}
```

```python
# 不支持
```

注意事项：
- 仅```JavaScript```语言支持此函数。
- 仅实盘环境支持此函数，「调试工具」和「回测系统」均不支持。
- 输出对象时会被转换为字符串```[object Object]```，因此建议输出可读的信息。

See also: `console.error`

#### console.error

```
console.error(...msgs)
```

用于在实盘页面的「调试信息」栏中输出错误信息。例如，实盘ID为```123456```时，```console.error```函数在实盘页面输出错误信息的同时，会在实盘所属托管者目录```/logs/storage/123456/```下创建一个以```stderr_```为前缀、```.log```为扩展名的日志文件，并将错误信息写入该文件。

Parameters:

- `msg` (string / number / bool / object / array / any, optional): 需要输出的内容，可以传入多个参数。

测试```console.error()```函数。

```javascript
function main() {
    console.error("test console.error")
}
```

```python
# 不支持
```

注意事项：
- 仅```JavaScript```语言支持此函数。
- 仅实盘环境支持此函数，「调试工具」和「回测系统」均不支持。
- 输出对象时会被转换为字符串```[object Object]```，因此建议输出可读性较好的信息。

See also: `console.log`

### Market

行情函数通过交易所对象获取市场数据：行情、深度、成交、K线和品种信息；不传```symbol```时取当前设置的合约。

商品期货的行情由期货公司前置机推送，首次请求某个合约时自动订阅；行情的更新与等待方式用`exchange.IO`的```mode```指令设置。请求失败返回空值，使用前先判断。`exchange.SetData`、`exchange.GetData`加载和读取自定义数据。

#### exchange.GetTicker

```
exchange.GetTicker()
exchange.GetTicker(symbol)
```

获取当前设置的交易对、合约代码对应的`Ticker`结构，即行情数据。```GetTicker()```函数是交易所对象`exchange`的成员函数，```exchange```对象的成员函数（方法）仅与```exchange```对象相关，后续文档中不再赘述。

Parameters:

- `symbol` (string, optional): 请求的`Ticker`数据对应的合约代码。若不传入该参数，则默认请求当前设置的合约代码的行情数据。

Returns (`Ticker` / 空值): 成功时返回`Ticker`结构；失败时返回空值。

测试 ```exchange.GetTicker()``` 函数：

```javascript
function main(){
    // 由于这是测试代码，此处不采用商品期货策略的通用架构，仅通过 exchange.IO("status") 函数判断成功连接期货公司前置机后，立即执行测试代码。股票证券则无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    Log(exchange.SetContractType("rb888"))

    var ticker = exchange.GetTicker()
    Log("Symbol:", ticker.Symbol, "High:", ticker.High, "Low:", ticker.Low, "Sell:", ticker.Sell, "Buy:", ticker.Buy, "Last:", ticker.Last, "Open:", ticker.Open, "Volume:", ticker.Volume)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    Log(exchange.SetContractType("rb888"))

    ticker = exchange.GetTicker()
    Log("Symbol:", ticker["Symbol"], "High:", ticker["High"], "Low:", ticker["Low"], "Sell:", ticker["Sell"], "Buy:", ticker["Buy"], "Last:", ticker["Last"], "Open:", ticker.Open, "Volume:", ticker["Volume"])
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));

    let ticker = exchange.GetTicker(None).unwrap();
    Log!("Symbol:", ticker.Symbol, "High:", ticker.High, "Low:", ticker.Low, "Sell:", ticker.Sell, "Buy:", ticker.Buy, "Last:", ticker.Last, "Open:", ticker.Open, "Volume:", ticker.Volume);
}
```

在回测系统中，```exchange.GetTicker()```函数返回的```Ticker```数据中，```High```、```Low```为模拟值，取自当时盘口的卖一价与买一价。

在商品期货策略实盘中，如果没有行情推送过来，```exchange.GetTicker()```函数会阻塞，等待行情推送。```exchange.GetDepth()```、```exchange.GetTrades()```、```exchange.GetRecords()```同理。如果不希望阻塞，可以通过切换行情模式来实现：

- exchange.IO("mode", 0)
  立即返回模式。如果当前尚未接收到交易所最新的行情推送数据，则立即返回旧的行情数据；如果有新数据，则返回新数据。
- exchange.IO("mode", 1)
  缓存模式（默认模式）。如果当前尚未收到交易所最新的行情数据（与上一次接口获取的数据相比较），则等待接收后再返回；如果在调用该函数之前已收到最新的行情数据，则立即返回最新数据。
- exchange.IO("mode", 2)
  强制更新模式。进入等待状态，直到接收到交易所下一次推送的最新数据后再返回。

在实盘时（非回测），```exchange.GetTicker()```函数返回值中的```Info```属性存储接口调用时返回的原始数据。

- 商品期货
  返回商品期货CTP协议/易盛协议接口的应答数据，以CTP协议为例：
  ```json
  {
      "BidPrice4": 1.7976931348623157e+308,
      "AskVolume4": 0,
      "AskVolume5": 0,
      "Turnover": 26229625880,
      "OpenInterest": 1364847,                  // 持仓量
      "ClosePrice": 1.7976931348623157e+308,
      "LowerLimitPrice": 3473,
      "BidPrice3": 1.7976931348623157e+308,
      "ExchangeID": "",
      "BidPrice2": 1.7976931348623157e+308,
      "BidPrice5": 1.7976931348623157e+308,
      "AveragePrice": 37323.89130239898,
      "BidVolume4": 0,
      "BidVolume5": 0,
      "ExchangeInstID": "",
      "LowestPrice": 3715,
      "Volume": 702757,
      "BidVolume3": 0,
      "AskPrice3": 1.7976931348623157e+308,
      "AskVolume3": 0,
      "ActionDay": "20200714",
      "PreClosePrice": 3739,
      "SettlementPrice": 1.7976931348623157e+308,
      "UpdateTime": "13:40:01",
      "BidPrice1": 3727,
      "AskPrice2": 1.7976931348623157e+308,
      "UpperLimitPrice": 3996,
      "CurrDelta": 1.7976931348623157e+308,
      "UpdateMillisec": 500,
      "AskVolume1": 154,
      "BidVolume2": 0,
      "PreOpenInterest": 1372843,
      "PreDelta": 0,
      "AskPrice1": 3728,
      "AskVolume2": 0,
      "TradingDay": "20200714",
      "InstrumentID": "rb2010",
      "LastPrice": 3727,
      "HighestPrice": 3749,
      "BidVolume1": 444,
      "PreSettlementPrice": 3735,
      "OpenPrice": 3740,
      "AskPrice4": 1.7976931348623157e+308,
      "AskPrice5": 1.7976931348623157e+308
  }
  ```

See also: `exchange.GetDepth`, `exchange.GetTrades`, `exchange.GetRecords`, `exchange.IO（API限流控制）`

#### exchange.GetDepth

```
exchange.GetDepth()
exchange.GetDepth(symbol)
```

获取当前设置的交易对、合约代码对应的`Depth`结构，即订单簿数据。

结构体`Depth`包含两个结构体数组，分别为```Asks[]```和```Bids[]```。```Asks```和```Bids```数组中的元素均包含以下结构体变量：

| 数据类型 | 变量名 | 说明 |
| - | - | - |
| number | Price | 价格 |
| number | Amount | 数量 |

Parameters:

- `symbol` (string, optional): 所请求的`Depth`数据对应的合约代码。若不传入该参数，则默认请求当前已设置合约代码的订单簿数据。

Returns (`Depth` / 空值): 成功时返回`Depth`结构；失败时返回空值。

测试```exchange.GetDepth()```函数：

```javascript
function main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    Log(exchange.SetContractType("rb888"))

    var depth = exchange.GetDepth()
    var price = depth.Asks[0].Price
    Log("卖一价为:", price)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    Log(exchange.SetContractType("rb888"))

    depth = exchange.GetDepth()
    price = depth["Asks"][0]["Price"]
    Log("卖一价为:", price)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));

    let depth = exchange.GetDepth(None).unwrap();
    let price = depth.Asks[0].Price;
    Log!("卖一价为:", price);
}
```

在回测系统中，使用**模拟级 Tick**回测时，```exchange.GetDepth()```函数返回数据的各档位均为模拟值。

在回测系统中，使用**实盘级 Tick**回测时，```exchange.GetDepth()```函数返回的数据为秒级别深度快照。

商品期货实盘交易时需要注意：

涨停时，卖单卖一的价格为涨停价格，订单量为 0；跌停时，买单买一的价格为跌停价格，订单量为 0。通过判断买一、卖一订单数据中的订单量，即可判断当前是否处于涨停或跌停状态。

See also: `exchange.GetTicker`, `exchange.GetTrades`, `exchange.GetRecords`, `exchange.IO（API限流控制）`

#### exchange.GetTrades

```
exchange.GetTrades()
exchange.GetTrades(symbol)
```

获取当前设置的交易对、合约代码对应的`Trade`结构数组，即市场的成交数据。对于商品期货，通过算法根据行情数据（Tick 数据）推算出市场成交记录。

Parameters:

- `symbol` (string, optional): 所请求的`Trade`数组数据对应的合约代码。若不传该参数，则默认请求当前设置的合约代码的最近成交记录数据。

Returns (`Trade`数组 / 空值): 成功时返回`Trade`结构数组；失败时返回空值。

测试```exchange.GetTrades()```函数：

```javascript
function main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    Log(exchange.SetContractType("rb888"))

    var trades = exchange.GetTrades()
    Log(trades)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    Log(exchange.SetContractType("rb888"))

    trades = exchange.GetTrades()
    Log(trades)
```

```rust
fn main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));

    let trades = exchange.GetTrades(None).unwrap();
    Log!(trades);
}
```

根据 Tick 数据推算成交记录的策略示例：
- [商品期货根据ticker反推逐笔交易历史](https://www.youquant.com/strategy/201568)
- [商品期货根据ticker反推逐笔交易历史(Python版)](https://www.youquant.com/strategy/314959)

See also: `exchange.GetTicker`, `exchange.GetDepth`, `exchange.GetRecords`

#### exchange.GetRecords

```
exchange.GetRecords()
exchange.GetRecords(symbol)
exchange.GetRecords(symbol, period)
exchange.GetRecords(symbol, period, limit)
exchange.GetRecords(period)
exchange.GetRecords(period, limit)
```

获取当前设置的交易对、合约代码所对应的`Record`结构数组，即K线数据。

Parameters:

- `symbol` (string, optional): 所请求的`Record`数组数据对应的合约代码。若不传该参数，则默认请求当前设置的合约代码的K线数据。
- `period` (number, optional): 所请求K线数据的周期，例如：`PERIOD_M1`、`PERIOD_M5`、`PERIOD_M15`等。参数```period```的值除了可以传入预定义的标准周期外，还可以传入整数数值，单位为秒。
- `limit` (string, optional): 所请求K线数据的长度。

Returns (`Record`数组 / 空值): 成功时返回`Record`结构数组；失败时返回空值。

对于 exchange.GetRecords(Period) 函数，商品期货的实盘与回测均支持自定义周期，参数 Period 的单位为秒。

```javascript
function main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    Log(exchange.SetContractType("rb888"))

    // 打印周期为 120 秒（2 分钟）的 K 线数据
    Log(exchange.GetRecords(60 * 2))
    // 打印周期为 5 分钟的 K 线数据
    Log(exchange.GetRecords(PERIOD_M5))
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    Log(exchange.SetContractType("rb888"))

    Log(exchange.GetRecords(60 * 2))
    Log(exchange.GetRecords(PERIOD_M5))
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));

    // 打印周期为 120 秒（2 分钟）的 K 线数据
    Log!(exchange.GetRecords(None, 60 * 2, None));
    // 打印周期为 5 分钟的 K 线数据
    Log!(exchange.GetRecords(None, PERIOD_M5, None));
}
```

输出 K 线柱数据：

```javascript
function main(){
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断，在成功连接期货公司前置机后立即执行测试代码。股票、证券无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    Log(exchange.SetContractType("rb888"))

    var records = exchange.GetRecords(PERIOD_H1)
    Log("第一根 K 线数据为，Time:", records[0].Time, "Open:", records[0].Open, "High:", records[0].High)
    Log("第二根 K 线数据为，Time:", records[1].Time ,"Close:", records[1].Close)
    Log("当前 K 线（最新）", records[records.length-1], "上一根 K 线", records[records.length-2])
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    Log(exchange.SetContractType("rb888"))

    records = exchange.GetRecords(PERIOD_H1)
    Log("第一根 K 线数据为，Time:", records[0]["Time"], "Open:", records[0]["Open"], "High:", records[0]["High"])
    Log("第二根 K 线数据为，Time:", records[1]["Time"], "Close:", records[1]["Close"])
    Log("当前 K 线（最新）", records[-1], "上一根 K 线", records[-2])
```

```rust
fn main() {
    // 由于这是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断，在成功连接期货公司前置机后立即执行测试代码。股票、证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));

    let records = exchange.GetRecords(None, PERIOD_H1, None).unwrap();
    Log!("第一根 K 线数据为，Time:", records[0].Time, "Open:", records[0].Open, "High:", records[0].High);
    Log!("第二根 K 线数据为，Time:", records[1].Time, "Close:", records[1].Close);
    Log!("当前 K 线（最新）", records[records.len() - 1], "上一根 K 线", records[records.len() - 2]);
}
```

通过指定具体的合约代码请求K线数据：

```javascript
function main() {
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    var records = exchange.GetRecords("rb888")
    Log("当前K线（最新）", records[records.length - 1])
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    records = exchange.GetRecords("rb888")
    Log("当前K线（最新）", records[-1])
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    let records = exchange.GetRecords("rb888", None, None).unwrap();
    Log!("当前K线（最新）", records[records.len() - 1]);
}
```

默认K线周期可在回测、实盘页面进行设置。如果在调用```exchange.GetRecords()```函数时指定了参数，则获取的是该参数指定周期对应的K线数据；如果调用时未指定参数，则按照回测、实盘参数中设置的K线周期返回对应的K线数据。

返回值为```Record```结构数组，返回的K线数据会随时间累积，累积的K线柱数量上限受```exchange.SetMaxBarLen()```函数设置的影响，未设置时默认上限为5000个K线柱。当K线数据达到累积上限后，之后每更新加入一根K线柱的同时会删除时间最早的一根K线柱（类似队列的先进先出）。

初始调用```GetRecords```函数时获取的K线柱数量：

  - 回测系统中会预先取回回测周期起始时刻之前的1000根K线柱，作为初始K线数据。

参数```period```设置为5，即表示请求获取以5秒为周期的K线数据。

  如果```period```参数不能被60整除（即所代表的周期不是以分钟为单位的周期），系统底层则使用tick数据合成所需的K线数据。

  如果```period```参数能被60整除，则最小使用1分钟K线数据（尽可能使用较大的周期）来合成所需的K线数据。

股票证券：
- 富途证券
  在K线周期为日线周期以下时，调用```GetRecords()```函数返回的数据中，数组的每个元素为一根K线柱数据（即Record结构体），每根K线柱数据结构的Time属性为该周期的结束时间（毫秒级时间戳），而非起始时间（毫秒级时间戳）。
  在K线周期为日线周期时，Record结构体的Time属性为该周期的起始时间（毫秒级时间戳）。

在回测系统的模拟级别回测中，由于需要设置底层K线周期（回测系统进行模拟级别回测时，会根据设置的底层K线周期使用对应的K线数据生成Tick数据），因此需要注意：策略中获取的K线数据周期不能小于底层K线周期。因为在模拟级别回测中，各个周期的K线数据在回测系统中都是通过底层K线周期对应的K线数据合成的。

See also: `exchange.GetTicker`, `exchange.GetDepth`, `exchange.GetTrades`, `exchange.SetMaxBarLen`, `exchange.IO（API限流控制）`

#### exchange.GetPeriod

```
exchange.GetPeriod()
```

获取在回测或实盘运行策略时，于优宽量化交易平台网页上所设置的K线周期，即调用```exchange.GetRecords()```函数且不传入参数时使用的默认K线周期。

Returns (number): K线周期的长度，为整数数值，单位为秒。

获取当前默认的K线周期。

```javascript
function main() {
    // 例如，回测或实盘时在优宽量化交易平台网页上设置的K线周期为1小时
    var period = exchange.GetPeriod()
    Log("K线周期：", period / (60 * 60), "小时")
}
```

```python
def main():
    period = exchange.GetPeriod()
    Log("K线周期：", period / (60 * 60), "小时")
```

```rust
fn main() {
    // 例如，回测或实盘时在优宽量化交易平台网页上设置的K线周期为1小时
    let period = exchange.GetPeriod();
    Log!("K线周期：", period as f64 / (60.0 * 60.0), "小时");
}
```

See also: `exchange.GetRecords`

#### exchange.SetMaxBarLen

```
exchange.SetMaxBarLen(n)
```

设置 K 线的最大长度。

Parameters:

- `n` (number, required): K 线的最大长度。

测试```exchange.SetMaxBarLen()```函数：

```javascript
function main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过exchange.IO("status")函数判断成功连接期货公司前置机后立即执行测试代码。股票证券策略无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    exchange.SetMaxBarLen(50)
    Log(exchange.SetContractType("rb888"))

    var records = exchange.GetRecords()
    Log(records.length, records)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetMaxBarLen(50)
    Log(exchange.SetContractType("rb888"))

    r = exchange.GetRecords()
    Log(len(r), r)
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过exchange.IO("status")函数判断成功连接期货公司前置机后立即执行测试代码。股票证券策略无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    exchange.SetMaxBarLen(50);
    Log!(exchange.SetContractType("rb888"));

    let records = exchange.GetRecords(None, None, None).unwrap();
    Log!(records.len(), records);
}
```

对于商品期货策略，```exchange.SetMaxBarLen(Len)```函数在运行时决定 K 线柱（BAR）数量的上限。

```exchange.SetMaxBarLen```函数必须在调用```exchange.SetContractType```函数之前执行，因为一旦调用```exchange.SetContractType```函数，系统底层便已开始处理 K 线数据。

See also: `exchange.GetRecords`

#### exchange.GetRate

```
exchange.GetRate()
```

获取交易所对象当前设置的汇率。

Returns (number): 交易所对象当前的汇率值。

获取交易所对象当前设置的汇率。

```javascript
function main(){
    Log(exchange.GetTicker())
    // 设置汇率转换
    exchange.SetRate(7)
    Log(exchange.GetTicker())
    Log("当前汇率：", exchange.GetRate())
}
```

```python
def main():
    Log(exchange.GetTicker())
    exchange.SetRate(7)
    Log(exchange.GetTicker())
    Log("当前汇率：", exchange.GetRate())
```

```rust
fn main() {
    Log!(exchange.GetTicker(None));
    // 设置汇率转换
    exchange.SetRate(7);
    Log!(exchange.GetTicker(None));
    Log!("当前汇率：", exchange.GetRate());
}
```

如果没有调用```exchange.SetRate()```设置过转换汇率，```exchange.GetRate()```函数将返回默认汇率值1，即当前显示的计价货币（quoteCurrency）相关数据未经过汇率转换。

如果已使用```exchange.SetRate()```设置了汇率值（例如```exchange.SetRate(7)```），那么通过```exchange```交易所对象获取的行情、深度、下单价格等所有价格信息，都会乘以所设置的汇率```7```进行转换。

如果```exchange```对应的是以美元为计价货币的交易所，在调用```exchange.SetRate(7)```后，实盘中所有价格都会乘以```7```，转换为接近人民币（CNY）的价格。此时使用```exchange.GetRate()```获取的汇率值即为```7```。

See also: `exchange.SetRate`

#### exchange.SetData

```
exchange.SetData(key, value)
```

设置策略运行时所加载的数据。

Parameters:

- `key` (string, required): 数据集合的名称。
- `value` (array, required): ```exchange.SetData()``` 函数所要加载的数据，其数据结构为数组。该数据结构与 ```exchange.GetData()``` 函数请求外部数据时所要求的数据格式相同，即：```"schema": ["time", "data"]```。

Returns (number): 参数 ```value``` 经 JSON 编码后的字符串长度。

在策略中直接写入数据，数据格式需与以下示例中的```data```变量保持一致。运行以下测试代码时，程序会在对应的时间点获取相应的数据。可以看到，时间戳```1579622400000```对应的时间为```2020-01-22 00:00:00```。当策略程序运行到该时间之后、且在下一条数据的时间戳```1579708800000```（即时间```2020-01-23 00:00:00```）之前时，调用```exchange.GetData(Source)```函数获取数据，返回的均为```[1579622400000, 123]```这条数据的内容。随着程序继续运行、时间推移，即可依此类推逐条获取数据。

在以下示例中，运行时（回测或实盘）当前时刻到达或超过```1579795200000```这个时间戳时，调用```exchange.GetData()```函数，返回值为：```{"Time":1579795200000,"Data":["abc",123,{"price":123}]}```。其中```"Time":1579795200000```对应数据```[1579795200000, ["abc", 123, {"price": 123}]]```中的```1579795200000```；```"Data":["abc",123,{"price":123}]```对应数据```[1579795200000, ["abc", 123, {"price": 123}]]```中的```["abc", 123, {"price": 123}]```。

```javascript
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/
function main() {
    var data = [
        [1579536000000, "abc"],
        [1579622400000, 123],
        [1579708800000, {"price": 123}],
        [1579795200000, ["abc", 123, {"price": 123}]]
    ]
    exchange.SetData("test", data)
    while(true) {
        Log(exchange.GetData("test"))
        Sleep(1000)
    }
}
```

```python
'''backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''

def main():
    data = [
        [1579536000000, "abc"],
        [1579622400000, 123],
        [1579708800000, {"price": 123}],
        [1579795200000, ["abc", 123, {"price": 123}]]
    ]
    exchange.SetData("test", data)
    while True:
        Log(exchange.GetData("test"))
        Sleep(1000)
```

```rust
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    let data = r#"[
        [1579536000000, "abc"],
        [1579622400000, 123],
        [1579708800000, {"price": 123}],
        [1579795200000, ["abc", 123, {"price": 123}]]
    ]"#;
    exchange.SetData("test", data);
    loop {
        Log!(exchange.GetData("test"));
        Sleep(1000);
    }
}
```

所加载的数据可以是任意经济指标、行业数据、相关指数等，用于策略量化考核各类可量化的信息。

See also: `exchange.GetData`

#### exchange.GetData

```
exchange.GetData(key)
exchange.GetData(key, timeout)
```

获取由```exchange.SetData()```函数加载的数据，或外部链接提供的数据。

Parameters:

- `key` (string, required): 数据集合的名称。
- `timeout` (number, optional): 用于设置缓存超时时间，单位为毫秒。实盘时默认的缓存超时时间为一分钟。

Returns (object): 数据集合中的记录。

获取直接写入数据的调用方式示例。

```javascript
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

function main() {
    exchange.SetData("test", [[1579536000000, _D(1579536000000)], [1579622400000, _D(1579622400000)], [1579708800000, _D(1579708800000)]])
    while(true) {
        Log(exchange.GetData("test"))
        Sleep(1000 * 60 * 60 * 24)
    }
}
```

```python
'''backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''
def main():
    exchange.SetData("test", [[1579536000000, _D(1579536000000/1000)], [1579622400000, _D(1579622400000/1000)], [1579708800000, _D(1579708800000/1000)]])
    while True:
        Log(exchange.GetData("test"))
        Sleep(1000 * 60 * 60 * 24)
```

```rust
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    let data = format!(
        r#"[[1579536000000, "{}"], [1579622400000, "{}"], [1579708800000, "{}"]]"#,
        _D(1579536000000), _D(1579622400000), _D(1579708800000)
    );
    exchange.SetData("test", &data);
    loop {
        Log!(exchange.GetData("test"));
        Sleep(1000 * 60 * 60 * 24);
    }
}
```

支持通过外部链接请求数据，请求返回的数据格式如下：

```json
{
    "schema":["time","data"],
    "data":[
        [1579536000000, "abc"],
        [1579622400000, 123],
        [1579708800000, {"price": 123}],
        [1579795200000, ["abc", 123, {"price": 123}]]
    ]
}
```

其中，```schema``` 定义了数据主体中每条记录的数据格式，该格式固定为 ```["time","data"]```，与 ```data``` 属性中每条数据的格式一一对应。
```data``` 属性中存储的是数据主体，每条数据由毫秒级时间戳和数据内容构成（数据内容可以是任何可 JSON 编码的数据）。

以下为测试用的服务程序，使用 Go 语言编写：
```go
package main

import (
    "fmt"
    "net/http"
    "encoding/json"
)

func Handle (w http.ResponseWriter, r *http.Request) {
    defer func() {
        fmt.Println("req:", *r)
        ret := map[string]interface{}{
            "schema": []string{"time","data"},
            "data": []interface{}{
                []interface{}{1579536000000, "abc"},
                []interface{}{1579622400000, 123},
                []interface{}{1579708800000, map[string]interface{}{"price":123}},
                []interface{}{1579795200000, []interface{}{"abc", 123, map[string]interface{}{"price":123}}},
            },
        }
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

程序接收到请求后返回的应答数据：
```json
{
    "schema":["time","data"],
    "data":[
        [1579536000000, "abc"],
        [1579622400000, 123],
        [1579708800000, {"price": 123}],
        [1579795200000, ["abc", 123, {"price": 123}]]
    ]
}
```

测试策略代码如下：

```javascript
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/
function main() {
    while(true) {
        Log(exchange.GetData("http://xxx.xx.x.xx:9090/data"))
        Sleep(1000)
    }
}
```

```python
'''backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''

def main():
    while True:
        Log(exchange.GetData("http://xxx.xx.x.xx:9090/data"))
        Sleep(1000)
```

```rust
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    loop {
        Log!(exchange.GetData("http://xxx.xx.x.xx:9090/data"));
        Sleep(1000);
    }
}
```

获取外部链接数据的调用方式。

```javascript
function main() {
    Log(exchange.GetData("http://xxx.xx.x.xx:9090/data"))
}
```

```python
def main():
    Log(exchange.GetData("http://xxx.xx.x.xx:9090/data"))
```

```rust
fn main() {
    Log!(exchange.GetData("http://xxx.xx.x.xx:9090/data"));
}
```

请求在[datadata](https://www.datadata.cn)平台上创建的查询数据，要求应答的数据格式如下（schema中必须包含time、data字段的描述）：
```json
{
    "data": [],
    "schema": ["time", "data"]
}
```

其中"data"字段为所需的数据内容，且"data"字段中的数据需与"schema"中约定的字段保持一致。调用```exchange.GetData()```函数时，将返回一个JSON对象，例如：```{"Time":1579795200000, "Data":"..."}```。

```javascript
function main() {
    // 链接中的xxx部分为查询数据的编码，此处xxx仅为示例。具体查询链接可登录datadata.cn平台创建
    Log(exchange.GetData("https://www.datadata.cn/api/v1/query/xxx/data"))
}
```

```python
def main():
    Log(exchange.GetData("https://www.datadata.cn/api/v1/query/xxx/data"))
```

```rust
fn main() {
    // 链接中的xxx部分为查询数据的编码，此处xxx仅为示例。具体查询链接可登录datadata.cn平台创建
    Log!(exchange.GetData("https://www.datadata.cn/api/v1/query/xxx/data"));
}
```

回测时一次性获取全部数据，实盘时缓存一分钟的数据。

在回测系统中，当使用访问接口请求数据的方式时，回测系统会自动为请求添加```from```（时间戳，单位为秒）、```to```（时间戳，单位为秒）、```period```（底层K线周期，时间戳，单位为毫秒）等参数，用于确定所要获取数据的时间范围。

See also: `exchange.SetData`

#### exchange.GetMarkets

```
exchange.GetMarkets()
```

获取已订阅交易品种的市场信息。

Returns (object): 包含`Market`结构体的字典。

在回测系统中调用 ```exchange.GetMarkets()``` 函数时，仅返回已订阅的合约信息。

```javascript
/*backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

function main() {
    var arrSymbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"]
    var tbl = {type: "table", title: "test markets", cols: ["key", "Symbol", "BaseAsset", "QuoteAsset", "TickSize", "AmountSize", "PricePrecision", "AmountPrecision", "MinQty", "MaxQty", "MinNotional", "MaxNotional", "CtVal"], rows: []}
    for (var i = 0; i < 10; i++) {
        if (exchange.IO("status")) {
            for (var symbol of arrSymbol) {
                exchange.SetContractType(symbol)
            }

            var markets = exchange.GetMarkets()
            for (var symbol in markets) {
                var market = markets[symbol]
                tbl.rows.push([symbol, market.Symbol, market.BaseAsset, market.QuoteAsset, market.TickSize, market.AmountSize, market.PricePrecision, market.AmountPrecision, market.MinQty, market.MaxQty, market.MinNotional, market.MaxNotional, market.CtVal])
            }

            LogStatus(_D(), "\n", "`" + JSON.stringify(tbl) + "`")
            return
        }

        Sleep(1000)
    }
}
```

```python
'''backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''

import json

def main():
    arrSymbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"]
    tbl = {"type": "table", "title": "test markets", "cols": ["key", "Symbol", "BaseAsset", "QuoteAsset", "TickSize", "AmountSize", "PricePrecision", "AmountPrecision", "MinQty", "MaxQty", "MinNotional", "MaxNotional", "CtVal"], "rows": []}
    for i in range(10):
        if exchange.IO("status"):
            for symbol in arrSymbol:
                exchange.SetContractType(symbol)

            markets = exchange.GetMarkets()
            for symbol in markets:
                market = markets[symbol]
                tbl["rows"].append([symbol, market["Symbol"], market["BaseAsset"], market["QuoteAsset"], market["TickSize"], market["AmountSize"], market["PricePrecision"], market["AmountPrecision"], market["MinQty"], market["MaxQty"], market["MinNotional"], market["MaxNotional"], market["CtVal"]])

            LogStatus(_D(), "\n", "`" + json.dumps(tbl) + "`")
            return

        Sleep(1000)
```

```rust
/*backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    let arr_symbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"];
    for _i in 0..10 {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            for symbol in arr_symbol {
                exchange.SetContractType(symbol).unwrap();
            }

            // Rust 中直接拼接 JSON 字符串构造状态栏表格
            let markets = exchange.GetMarkets();
            let mut rows: Vec<String> = Vec::new();
            for (key, market) in &markets {
                rows.push(format!(
                    r#"["{}", "{}", "{}", "{}", {}, {}, {}, {}, {}, {}, {}, {}, {}]"#,
                    key, market.Symbol, market.BaseAsset, market.QuoteAsset, market.TickSize, market.AmountSize, market.PricePrecision, market.AmountPrecision, market.MinQty, market.MaxQty, market.MinNotional, market.MaxNotional, market.CtVal
                ));
            }
            let tbl = format!(
                r#"{{"type": "table", "title": "test markets", "cols": ["key", "Symbol", "BaseAsset", "QuoteAsset", "TickSize", "AmountSize", "PricePrecision", "AmountPrecision", "MinQty", "MaxQty", "MinNotional", "MaxNotional", "CtVal"], "rows": [{}]}}"#,
                rows.join(", ")
            );
            LogStatus!(_D(None), "\n", format!("`{}`", tbl));
            return;
        }

        Sleep(1000);
    }
}
```

```exchange.GetMarkets()```函数的返回值为一个字典，其中键名为合约代码。例如：

```json
{
    "MA888": {
        "AmountPrecision": 1,
        "AmountSize": 1,
        "BaseAsset": "FUTURES",
        "CtVal": 10,
        "CtValCcy": "FUTURES",
        "MaxNotional": 10000000,
        "MaxQty": 1000,
        "MinNotional": 1,
        "MinQty": 1,
        "PricePrecision": 0,
        "QuoteAsset": "CNY",
        "Symbol": "MA888",
        "TickSize": 1
    }
    // ...
}
```

- ```exchange.GetMarkets()```函数支持实盘交易与回测系统。

  - ```exchange.GetMarkets()```函数仅返回已订阅品种的相关数据。

See also: `Market`

#### exchange.GetTickers

```
exchange.GetTickers()
```

获取已订阅交易品种的聚合行情数据（由`Ticker`结构组成的数组）。

Returns (`Ticker`数组 / 空值): 在数据请求成功时返回`Ticker`结构数组，在数据请求失败时返回空值。

在回测系统中调用```exchange.GetTickers()```函数时，仅返回已订阅合约的聚合行情数据。

```javascript
/*backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

function main() {
    var arrSymbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"]
    var tbl = {type: "table", title: "test tickers", cols: ["Symbol", "Buy", "Sell", "Open", "Last", "High", "Low", "Volume", "Time", "OpenInterest"], rows: []}
    for (var i = 0; i < 10; i++) {
        if (exchange.IO("status")) {
            for (var symbol of arrSymbol) {
                exchange.SetContractType(symbol)
            }

            var tickers = exchange.GetTickers()
            for (var ticker of tickers) {
                tbl.rows.push([ticker.Symbol, ticker.Buy, ticker.Sell, ticker.Open, ticker.Last, ticker.High, ticker.Low, ticker.Volume, ticker.Time, ticker.OpenInterest])
            }

            LogStatus(_D(), "\n", "`" + JSON.stringify(tbl) + "`")
            return
        }

        Sleep(1000)
    }
}
```

```python
'''backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''

import json

def main():
    arrSymbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"]
    tbl = {"type": "table", "title": "test tickers", "cols": ["Symbol", "Buy", "Sell", "Open", "Last", "High", "Low", "Volume", "Time", "OpenInterest"], "rows": []}
    for i in range(10):
        if exchange.IO("status"):
            for symbol in arrSymbol:
                exchange.SetContractType(symbol)

            tickers = exchange.GetTickers()
            for ticker in tickers:
                tbl["rows"].append([ticker["Symbol"], ticker["Buy"], ticker["Sell"], ticker["Open"], ticker["Last"], ticker["High"], ticker["Low"], ticker["Volume"], ticker["Time"], ticker["OpenInterest"]])

            LogStatus(_D(), "\n", "`" + json.dumps(tbl) + "`")
            return

        Sleep(1000)
```

```rust
/*backtest
start: 2024-07-01 00:00:00
end: 2024-07-07 00:00:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    let arr_symbol = ["rb2501", "MA888", "i2501", "p2501", "TA501"];
    for _i in 0..10 {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            for symbol in arr_symbol {
                exchange.SetContractType(symbol).unwrap();
            }

            // Rust 中直接拼接 JSON 字符串构造状态栏表格
            let tickers = exchange.GetTickers().unwrap();
            let mut rows: Vec<String> = Vec::new();
            for ticker in &tickers {
                rows.push(format!(
                    r#"["{}", {}, {}, {}, {}, {}, {}, {}, {}, {}]"#,
                    ticker.Symbol, ticker.Buy, ticker.Sell, ticker.Open, ticker.Last, ticker.High, ticker.Low, ticker.Volume, ticker.Time, ticker.OpenInterest
                ));
            }
            let tbl = format!(
                r#"{{"type": "table", "title": "test tickers", "cols": ["Symbol", "Buy", "Sell", "Open", "Last", "High", "Low", "Volume", "Time", "OpenInterest"], "rows": [{}]}}"#,
                rows.join(", ")
            );
            LogStatus!(_D(None), "\n", format!("`{}`", tbl));
            return;
        }

        Sleep(1000);
    }
}
```

注意事项：

  - ```exchange.GetTickers()```函数支持实盘交易与回测系统。

  - ```exchange.GetTickers()```函数仅返回已订阅品种的相关数据。

See also: `Ticker`, `exchange.GetTicker`

### Trade

交易函数负责下单、撤单和查询订单，只作用于调用它的交易所对象绑定的账户。

`exchange.CreateOrder`可以直接指定合约与方向下单；`exchange.Buy`、`exchange.Sell`按当前合约下单，期货下单前先用`exchange.SetDirection`设置开平仓方向。订单结构见`Order`。`exchange.IO`调用CTP柜台的其它功能（连接状态、行情模式、合约与费率查询、直接发送CTP请求等）。

#### exchange.Buy

```
exchange.Buy(price, amount)
exchange.Buy(price, amount, ...args)
```

下达买单。```Buy()```函数是交易所对象`exchange`的成员函数。

  ```Buy()```函数操作交易所对象```exchange```所绑定的交易所账户。```exchange```对象的成员函数（方法）的用途仅与```exchange```相关，后续文档中不再赘述。

Parameters:

- `price` (number, required): 订单价格。
- `amount` (number, required): 下单量。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，可用于向该条下单日志中输出附带信息。```arg```参数可以传入多个。

Returns (string / 空值): 下单成功时返回订单Id，下单失败时返回空值。

```exchange.Buy()```返回的订单编号，可用于查询订单信息和撤销订单。

```javascript
function main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("buy")

    // 注意，此处的下单价格 100 仅为示例，实际测试时可自行设置和修改
    var id = exchange.Buy(100, 1)
    Log("id:", id)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("buy")

    id = exchange.Buy(100, 1)
    Log("id:", id)
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("buy");

    // 注意，此处的下单价格 100 仅为示例，实际测试时可自行设置和修改
    let id = exchange.Buy(100, 1);
    Log!("id:", id);
}
```

商品期货和股票证券除了可以使用市价单（价格参数传入 -1，实际上系统会使用一个较高的买入价或较低的卖出价来确保成交），还可以使用限价单方式下单。此时可以设置一个较大的滑点，以确保与对手盘成交，具体请参看```exchange.Sell```中的范例。

```javascript
function main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("buy")

    // 下单价格参数传入 -1 即为市价单
    var id = exchange.Buy(-1, 1)
    Log("id:", id)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("buy")

    id = exchange.Buy(-1, 1)
    Log("id:", id)
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("buy");

    // 下单价格参数传入 -1 即为市价单
    let id = exchange.Buy(-1, 1);
    Log!("id:", id);
}
```

期货合约下单时，必须注意交易方向是否设置正确。如果交易方向与交易函数不匹配，将会报错。参考：`exchange.SetDirection`

参数```price```设置为```-1```时用于下达市价单，回测系统与实盘环境均支持市价单。

股票证券下单：

  下单量为股票股数，而非股票手数（在股票证券交易所对象中，如无特殊说明，相关的量均指股票股数）。下单量需符合股票信息中的每手股数要求。例如，```02333.HK```为港股长城汽车，每手500股，下单量必须是500的整数倍；```601633.SH```为A股长城汽车，每手100股，下单量必须是100的整数倍。每手股数可以从```SetContractType```函数返回的数据结构中获取（```VolumeMultiple```字段），也可以从```GetTicker()```函数返回的数据结构的```Info```属性中获取（```LotSize```字段）。

See also: `exchange.Sell`, `exchange.SetContractType`, `exchange.SetDirection`

#### exchange.Sell

```
exchange.Sell(price, amount)
exchange.Sell(price, amount, ...args)
```

下达卖单。

Parameters:

- `price` (number, required): 订单价格。
- `amount` (number, required): 下单量。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，可用于将附带信息输出到该条下单日志中，```arg```参数支持传入多个。

Returns (string / 空值): 下单成功时返回订单Id，下单失败时返回空值。参考`exchange.Buy`。

```exchange.Sell()``` 返回的订单编号，可用于查询订单信息及撤销订单。

```javascript
function main(){
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("sell")

    // 注意，这里的下单价格100为举例，具体测试的时候可以自行设置、改动
    var id = exchange.Sell(100, 1)
    Log("id:", id)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("sell")

    id = exchange.Sell(100, 1)
    Log("id:", id)
```

```rust
fn main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("sell");

    // 注意，这里的下单价格100为举例，具体测试的时候可以自行设置、改动
    let id = exchange.Sell(100, 1);
    Log!("id:", id);
}
```

商品期货除了可以使用市价单下单外，还可以使用限价单下单。此时可设置一个较大的滑价，以确保与对手盘成交。

```javascript
function main() {
    while(true) {
        if (exchange.IO("status")) {
            // 设置当前合约为 rb2001，测试时请根据回测时间设置合适的合约
            exchange.SetContractType("rb2001")
            exchange.SetDirection("buy")
            // 获取当前行情
            var ticker = exchange.GetTicker()
            // 获取当前卖一价格
            var currSell1Price = ticker.Sell
            // 加 50 元滑价，即以比卖一挂单价高 50 的价格买入 1 手
            var id = exchange.Buy(currSell1Price + 50, 1)
            Log(exchange.GetOrder(id))
            break
        } else {
            Log("未连接")
            Sleep(1000)
        }
    }
}
```

```python
def main():
    while True:
        if exchange.IO("status"):
            exchange.SetContractType("rb2001")
            exchange.SetDirection("buy")
            ticker = exchange.GetTicker()
            currSell1Price = ticker["Sell"]
            id = exchange.Buy(currSell1Price + 50, 1)
            Log(exchange.GetOrder(id))
            break
        else :
            Log("未连接")
            Sleep(1000)
```

```rust
fn main() {
    loop {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            // 设置当前合约为 rb2001，测试时请根据回测时间设置合适的合约
            let _ = exchange.SetContractType("rb2001");
            let _ = exchange.SetDirection("buy");
            // 获取当前行情
            let ticker = exchange.GetTicker(None).unwrap();
            // 获取当前卖一价格
            let currSell1Price = ticker.Sell;
            // 加 50 元滑价，即以比卖一挂单价高 50 的价格买入 1 手
            let id = exchange.Buy(currSell1Price + 50.0, 1).unwrap();
            Log!(exchange.GetOrder(&id));
            break;
        } else {
            Log!("未连接");
            Sleep(1000);
        }
    }
}
```

期货合约下单时务必注意交易方向是否设置正确，若交易方向与交易函数不匹配将会报错。参考：`exchange.SetDirection`

参数```price```设置为```-1```时用于下达市价单，回测系统与实盘环境均支持市价单。

下单量为股票股数，而非股票手数（在股票证券交易所对象中，若无特殊说明，相关的量均指股票股数）。下单量需符合股票信息中每手股数的要求。参考`exchange.Buy`。

See also: `exchange.Buy`, `exchange.SetContractType`, `exchange.SetDirection`

#### exchange.CreateOrder

```
exchange.CreateOrder(symbol, side, price, amount)
exchange.CreateOrder(symbol, side, price, amount, ...args)
```

下单。

Parameters:

- `symbol` (string, required): 订单的合约代码。若传入空字符串```""```，则默认以当前设置的合约代码下单。
- `side` (string, required): 可选值为：```buy```、```closebuy```、```sell```、```closesell```、```closesell_today```、```closebuy_today```。

其中，```buy```表示开多仓，```closebuy```表示平多昨仓，```sell```表示开空仓，```closesell```表示平空昨仓，```closebuy_today```表示平多今仓，```closesell_today```表示平空今仓。
- `price` (number, required): 订单价格。
- `amount` (number, required): 订单数量。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，用于向该条下单日志输出附带信息，```arg```参数可传入多个。

Returns (string / 空值): 下单成功时返回订单ID，下单失败时返回空值。

商品期货交易所对象调用```exchange.CreateOrder()```函数下单。

```javascript
function main() {
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    // 调用CreateOrder函数下单
    var id = exchange.CreateOrder("rb2410", "buy", 3500, 1)
    Log(id)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    id = exchange.CreateOrder("rb2410", "buy", 3500, 1)
    Log(id)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 调用CreateOrder函数下单
    let id = exchange.CreateOrder("rb2410", "buy", 3500, 1);
    Log!(id);
}
```

See also: `exchange.Buy`, `exchange.Sell`, `exchange.IO（API限流控制）`

#### exchange.CancelOrder

```
exchange.CancelOrder(orderId)
exchange.CancelOrder(orderId, ...args)
```

取消订单。

Parameters:

- `orderId` (string, required): 要取消的订单。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，用于向该撤单日志中输出附带信息，```arg```参数可传入多个。

Returns (bool): 返回真值（例如```true```）表示取消订单请求发送成功，返回假值（例如```false```）表示取消订单请求发送失败。返回值仅代表请求发送成功或失败，如需判断交易所是否已取消订单，可调用```exchange.GetOrders()```进行确认。

撤销订单。

```javascript
function main(){
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断成功连接期货公司前置机后，立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("sell")

    // 下单价格仅为示例，价格过高将无法成交，订单会停留在订单簿中等待成交，具体测试时可自行调整价格
    var id = exchange.Sell(99999, 1)
    exchange.CancelOrder(id)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("sell")

    id = exchange.Sell(99999, 1)
    exchange.CancelOrder(id)
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，此处仅通过 exchange.IO("status") 函数判断成功连接期货公司前置机后，立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("sell");

    // 下单价格仅为示例，价格过高将无法成交，订单会停留在订单簿中等待成交，具体测试时可自行调整价格
    let id = exchange.Sell(99999, 1).unwrap();
    let _ = exchange.CancelOrder(&id);
}
```

在优宽量化的API函数中，能够产生日志输出的函数（例如```Log(...)```、```exchange.Buy(Price, Amount)```、```exchange.CancelOrder(Id)```等）均可在必要参数之后附加一些额外的输出参数。

例如：```exchange.CancelOrder(orders[j].Id, orders[j])```，即在取消Id为```orders[j].Id```的订单时，附带输出该订单的信息，也就是```orders[j]```这个```Order```结构。

```javascript
function main() {
    // 由于这是测试代码，未采用商品期货策略的一般架构，这里仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券则无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("sell")

    Log("数据1", "数据2", "数据3", "...")
    var data2 = 200
    // 下单价格仅为示例，价格过高不会成交，订单会处于订单簿中等待成交状态，实际测试时可自行调整价格
    var id = exchange.Sell(100000, 0.1, "附带数据1", data2, "...")
    exchange.CancelOrder(id, "附带数据1", data2, "...")
    LogProfit(100, "附带数据1", data2, "...")
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("sell")

    Log("数据1", "数据2", "数据3", "...")
    data2 = 200
    id = exchange.Sell(100000, 0.1, "附带数据1", data2, "...")
    exchange.CancelOrder(id, "附带数据1", data2, "...")
    LogProfit(100, "附带数据1", data2, "...")
```

```rust
fn main() {
    // 由于这是测试代码，未采用商品期货策略的一般架构，这里仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券则无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("sell");

    Log!("数据1", "数据2", "数据3", "...");
    let data2 = 200;
    // Rust 不支持在 exchange.Sell()、exchange.CancelOrder()、LogProfit() 等函数中传入附带输出参数，可使用 Log! 宏单独输出附带信息
    // 下单价格仅为示例，价格过高不会成交，订单会处于订单簿中等待成交状态，实际测试时可自行调整价格
    let id = exchange.Sell(100000, 0.1).unwrap();
    Log!("附带数据1", data2, "...");
    let _ = exchange.CancelOrder(&id);
    LogProfit(100);
}
```

参数```orderId```为字符串类型。

See also: `exchange.Buy`, `exchange.Sell`, `exchange.GetOrders`, `exchange.IO（API限流控制）`

#### exchange.GetOrder

```
exchange.GetOrder(orderId)
```

获取订单信息。

Parameters:

- `orderId` (string, required): 要查询的订单。

Returns (`Order` / 空值): 根据订单号查询订单详情，查询成功时返回`Order`结构，查询失败时返回空值。

根据指定的订单Id查询订单的详细信息。

```javascript
function main(){
    // 由于此处为测试代码，未采用商品期货策略的通用架构，仅通过exchange.IO("status")函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("sell")

    // 此处下单价格仅为示例，价格过高不会成交，订单将处于订单簿中的待成交状态，实际测试时可自行调整价格
    var id = exchange.Sell(99999, 1)
    // 参数id为订单号，需填入所要查询订单的订单号
    var order = exchange.GetOrder(id)
    Log("Id:", order.Id, "Price:", order.Price, "Amount:", order.Amount, "DealAmount:",
        order.DealAmount, "Status:", order.Status, "Type:", order.Type)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("sell")

    id = exchange.Sell(99999, 1)
    order = exchange.GetOrder(id)
    Log("Id:", order["Id"], "Price:", order["Price"], "Amount:", order["Amount"], "DealAmount:",
        order["DealAmount"], "Status:", order["Status"], "Type:", order["Type"])
```

```rust
fn main() {
    // 由于此处为测试代码，未采用商品期货策略的通用架构，仅通过exchange.IO("status")函数判断是否成功连接期货公司前置机，连接成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("sell");

    // 此处下单价格仅为示例，价格过高不会成交，订单将处于订单簿中的待成交状态，实际测试时可自行调整价格
    let id = exchange.Sell(99999, 1).unwrap();
    // 参数id为订单号，需填入所要查询订单的订单号
    let order = exchange.GetOrder(&id).unwrap();
    Log!("Id:", order.Id, "Price:", order.Price, "Amount:", order.Amount, "DealAmount:",
        order.DealAmount, "Status:", order.Status, "Type:", order.Type);
}
```

返回值为`Order`结构。

See also: `Order`, `exchange.GetOrders`

#### exchange.GetOrders

```
exchange.GetOrders()
exchange.GetOrders(symbol)
```

获取所有合约当前未完成的订单，并支持查询指定合约的未完成订单。

Parameters:

- `symbol` (string, optional): 要查询的订单所属的合约代码。若不传入该参数，则默认查询所有合约的当前未完成订单数据。

Returns (`Order`数组 / 空值): 成功时返回`Order`结构数组；失败时返回空值。

以较高的价格下单，然后查询未成交订单的信息。

```javascript
function main(){
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")
    // 设置下单方向
    exchange.SetDirection("sell")

    // 此处的下单价格仅为示例，过高的价格不会成交，订单将处于订单簿中等待成交，实际测试时可自行调整价格
    exchange.Sell(99999, 1)
    exchange.Sell(88888, 1)
    var orders = exchange.GetOrders()
    Log("未完成订单一的信息,ID:", orders[0].Id, "Price:", orders[0].Price, "Amount:", orders[0].Amount,
        "DealAmount:", orders[0].DealAmount, "Type:", orders[0].Type, "Symbol:", orders[0].Symbol)
    Log("未完成订单二的信息,ID:", orders[1].Id, "Price:", orders[1].Price, "Amount:", orders[1].Amount,
        "DealAmount:", orders[1].DealAmount, "Type:", orders[1].Type, "Symbol:", orders[1].Symbol)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    exchange.SetDirection("sell")

    exchange.Sell(99999, 1)
    exchange.Sell(88888, 1)
    orders = exchange.GetOrders()
    Log("未完成订单一的信息,ID:", orders[0]["Id"], "Price:", orders[0]["Price"], "Amount:", orders[0]["Amount"],
        "DealAmount:", orders[0]["DealAmount"], "Type:", orders[0]["Type"], "Symbol:", orders[0]["Symbol"])
    Log("未完成订单二的信息,ID:", orders[1]["Id"], "Price:", orders[1]["Price"], "Amount:", orders[1]["Amount"],
        "DealAmount:", orders[1]["DealAmount"], "Type:", orders[1]["Type"], "Symbol:", orders[1]["Symbol"])
```

```rust
fn main() {
    // 由于是测试代码，未采用商品期货策略的通用架构，这里仅通过exchange.IO("status")函数进行判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");
    // 设置下单方向
    let _ = exchange.SetDirection("sell");

    // 此处的下单价格仅为示例，过高的价格不会成交，订单将处于订单簿中等待成交，实际测试时可自行调整价格
    let _ = exchange.Sell(99999, 1);
    let _ = exchange.Sell(88888, 1);
    let orders = exchange.GetOrders(None).unwrap();
    Log!("未完成订单一的信息,ID:", orders[0].Id, "Price:", orders[0].Price, "Amount:", orders[0].Amount,
        "DealAmount:", orders[0].DealAmount, "Type:", orders[0].Type, "Symbol:", orders[0].Symbol);
    Log!("未完成订单二的信息,ID:", orders[1].Id, "Price:", orders[1].Price, "Amount:", orders[1].Amount,
        "DealAmount:", orders[1].DealAmount, "Type:", orders[1].Type, "Symbol:", orders[1].Symbol);
}
```

在商品期货和股票证券中，```exchange.GetOrders()```函数获取的是所有未完成的订单。在商品期货中，```exchange.GetOrders()```函数获取的订单与当前设置的合约无关。可以使用以下示例进行回测、模拟盘和实盘测试。

```javascript
/*backtest
start: 2020-06-17 10:00:00
end: 2020-06-18 00:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

function main() {
    var contractTypeList = ["MA009", "rb2010", "i2009"]
    while (true) {
        if (exchange.IO("status")) {
            for (var i = 0; i < contractTypeList.length; i++) {
                var ret = exchange.SetContractType(contractTypeList[i])
                var ticker = exchange.GetTicker()
                exchange.SetDirection("sell")
                var id = exchange.Sell(ticker.Sell + 5, 1)
                Log(contractTypeList[i], "开空仓订单ID：", id)
            }
            var orders = exchange.GetOrders()
            for (var j = 0; j < orders.length; j++) {
                Log(orders[j])
            }
            break
        } else {
            LogStatus(_D(), "未连接")
            Sleep(1000)
        }
    }
}
```

```python
'''backtest
start: 2020-06-17 10:00:00
end: 2020-06-18 00:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
'''

def main():
    contractTypeList = ["MA009", "rb2010", "i2009"]
    while True:
        if exchange.IO("status"):
            for i in range(len(contractTypeList)):
                ret = exchange.SetContractType(contractTypeList[i])
                ticker = exchange.GetTicker()
                exchange.SetDirection("sell")
                id = exchange.Sell(ticker["Sell"] + 5, 1)
                Log(contractTypeList[i], "开空仓订单ID：", id)

            orders = exchange.GetOrders()
            for i in range(len(orders)):
                Log(orders[i])
            break
        else:
            LogStatus(_D(), "未连接")
            Sleep(1000)
```

```rust
/*backtest
start: 2020-06-17 10:00:00
end: 2020-06-18 00:00:00
period: 1d
basePeriod: 1h
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/

fn main() {
    let contractTypeList = ["MA009", "rb2010", "i2009"];
    loop {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            for i in 0..contractTypeList.len() {
                let ret = exchange.SetContractType(contractTypeList[i]);
                let ticker = exchange.GetTicker(None).unwrap();
                let _ = exchange.SetDirection("sell");
                let id = exchange.Sell(ticker.Sell + 5.0, 1);
                Log!(contractTypeList[i], "开空仓订单ID：", id);
            }
            let orders = exchange.GetOrders(None).unwrap();
            for j in 0..orders.len() {
                Log!(orders[j]);
            }
            break;
        } else {
            LogStatus!(_D(None), "未连接");
            Sleep(1000);
        }
    }
}
```

当交易所对象```exchange```所代表的账户没有挂单（即处于未成交状态的活动订单）时，调用```exchange.GetOrders()```函数将返回空数组，即：```[]```。

```exchange.GetOrders()```函数不依赖于当前的合约代码设置；当不传入```symbol```参数时，将获取所有合约的未完成订单。

See also: `Order`, `exchange.GetOrder`

#### exchange.GetHistoryOrders

```
exchange.GetHistoryOrders()
exchange.GetHistoryOrders(symbol)
```

获取当前交易日内所有合约的历史订单，并支持查询指定合约的历史订单。

Parameters:

- `symbol` (string, optional): 要获取历史订单的合约名称。

Returns (`Order`数组 / 空值): 成功时返回 `Order` 结构数组；失败时返回空值。

查询当前交易日的历史订单。

```javascript
function main(){
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    var orders = exchange.GetHistoryOrders()
    Log(orders)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    orders = exchange.GetHistoryOrders()
    Log(orders)
```

```rust
fn main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    let orders = exchange.GetHistoryOrders(None, None, None);
    Log!(orders);
}
```

注意：```exchange.GetHistoryOrders()``` 函数不依赖于当前合约代码的设置。未传入 ```symbol``` 参数时，获取当前交易日内所有合约的历史订单；传入 ```symbol``` 参数时，获取当前交易日内指定合约的历史订单。

See also: `Order`, `exchange.GetOrder`, `exchange.GetOrders`

#### exchange.SetPrecision

```
exchange.SetPrecision(pricePrecision, amountPrecision)
```

设置```exchange```交易所对象的**价格**精度与**下单量**精度。设置后，系统会自动截断并忽略超出精度范围的多余部分。

Parameters:

- `pricePrecision` (number, required): 价格数据的精度。
- `amountPrecision` (number, required): 下单量数据的精度。

设置价格精度与下单量精度。

```javascript
function main(){
    // 设置价格小数位精度为2位,品种下单量小数位精度为3位
    exchange.SetPrecision(2, 3)
}
```

```python
def main():
    exchange.SetPrecision(2, 3)
```

```rust
fn main() {
    // 设置价格小数位精度为2位,品种下单量小数位精度为3位
    exchange.SetPrecision(2, 3);
}
```

回测系统不支持该函数，回测系统的数值精度会自动处理。```pricePrecision```和```amountPrecision```均必须为整型数值。

See also: `exchange.Buy`, `exchange.Sell`

#### exchange.SetRate

```
exchange.SetRate(rate)
```

设置交易所对象当前的汇率。

Parameters:

- `rate` (number, required): 转换汇率。

设置交易所对象当前的汇率。

```javascript
function main(){
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // 设置合约代码
    exchange.SetContractType("rb888")

    // 设置汇率之前打印行情数据
    Log(exchange.GetTicker())
    // 设置汇率转换
    exchange.SetRate(7)
    Log(exchange.GetTicker())
    // 设置为1，不转换
    exchange.SetRate(1)
    Log(exchange.GetTicker())
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")

    Log(exchange.GetTicker())
    exchange.SetRate(7)
    Log(exchange.GetTicker())
    exchange.SetRate(1)
    Log(exchange.GetTicker())
```

```rust
fn main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    // 设置合约代码
    let _ = exchange.SetContractType("rb888");

    // 设置汇率之前打印行情数据
    Log!(exchange.GetTicker(None));
    // 设置汇率转换
    exchange.SetRate(7);
    Log!(exchange.GetTicker(None));
    // 设置为1，不转换
    exchange.SetRate(1);
    Log!(exchange.GetTicker(None));
}
```

如果使用```exchange.SetRate()```函数设置了汇率值（例如设置为7），那么当前```exchange```交易所对象所代表交易所的行情、深度、下单价格等所有价格信息，都会乘以所设置的汇率7进行转换。例如，```exchange```是以美元为计价货币的交易所，执行```exchange.SetRate(7)```之后，实盘中所有价格都会乘以7，转换为接近**CNY**计价的价格。

See also: `exchange.GetRate`

#### exchange.IO

```
exchange.IO(k, ...args)
```

调用交易所对象的协议接口及其他相关接口。

Parameters:

- `k` (string, required): 指令名称，例如```status```、```mode```、```wait```、```api```；商品期货CTP支持的完整指令列表见备注。
- `arg` (string / number / bool / object / array / any, required): 扩展参数，根据调用场景传入，```arg```参数可传入多个。由于```exchange.IO()```函数支持多态，不同的参数组合对应不同的功能。```exchange.IO()```函数的参数个数、类型随调用方式而异。

Returns (string / number / bool / object / array / any): 调用交易所对象的其他接口时，成功则返回接口响应数据，失败则返回空值。

使用```status```指令检查与期货公司前置机的连接状态，返回```1```表示已登录行情服务器和交易服务器。

```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }
}
```

使用```wait```指令接收行情更新和订单回报并调用相应的回调函数。

```javascript
function on_tick(symbol, ticker) {
    Log("symbol:", symbol, "update")
    Log("ticker:", ticker)
}

function on_order(order) {
    Log("order update", order)
}

function main() {
    while(!exchange.IO("status")) {
        Sleep(10)
    }
    // 如果在程序中不使用诸如exchange.GetTicker()之类的获取行情的函数，可以不设置exchange.IO("mode", 0)
    exchange.IO("mode", 0)
    _C(exchange.SetContractType, "MA005")
    while(true) {
        var e = exchange.IO("wait")
        if(e) {
            if(e.Event == "tick") {
                on_tick(e.Symbol, e.Ticker)
            } else if(e.Event == "order") {
                on_order(e.Order)
            }
        }
    }
}
```

```python
def on_tick(symbol, ticker):
    Log("symbol:", symbol, "update")
    # ticker 为 Ticker 结构
    Log("ticker:", ticker)

def on_order(order):
    Log("order update", order)

def main():
    # wait connect trade server
    while not exchange.IO("status"):
        Sleep(10)
    # switch push mode
    exchange.IO("mode", 0)
    # subscribe instrument
    _C(exchange.SetContractType, "MA001")
    while True:
        e = exchange.IO("wait")
        if e:
            if e.Event == "tick":
                on_tick(e['Symbol'], e['Ticker'])
            elif e.Event == "order":
                on_order(e['Order'])
```

```rust
fn on_tick(symbol: &JsonValue, ticker: &JsonValue) {
    Log!("symbol:", *symbol, "update");
    Log!("ticker:", *ticker);
}

fn on_order(order: &JsonValue) {
    Log!("order update", *order);
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(10);
    }
    // 如果在程序中不使用诸如exchange.GetTicker()之类的获取行情的函数，可以不设置exchange.IO("mode", 0)
    let _ = exchange.IO(("mode", 0));
    _C!(exchange.SetContractType("MA005"));
    loop {
        // exchange.IO("wait")返回事件对象，超时返回Null
        if let Ok(e) = exchange.IO("wait") {
            if e["Event"].as_str() == Some("tick") {
                on_tick(&e["Symbol"], &e["Ticker"]);
            } else if e["Event"].as_str() == Some("order") {
                on_order(&e["Order"]);
            }
        }
    }
}
```

多品种行情回调示例：

```javascript
function on_tick(symbol, ticker) {
    Log("symbol:", symbol, "update", "ticker:", ticker)
}

function main() {
    while(!exchange.IO("status")) {
        Sleep(10)
    }

    _C(exchange.SetContractType, "MA101")
    _C(exchange.SetContractType, "rb2101")
    _C(exchange.SetContractType, "i2101")
    while(true) {
        var e = exchange.IO("wait", -1)
        if(e) {
            if(e.Event == "tick") {
                on_tick(e.Symbol, e.Ticker)
            }
        }
        Sleep(10)
    }
}
```

```python
def on_tick(symbol, ticker):
    Log("symbol:", symbol, "update", "ticker:", ticker)

def main():
    while not exchange.IO("status"):
        Sleep(10)
    _C(exchange.SetContractType, "MA101")
    _C(exchange.SetContractType, "rb2101")
    _C(exchange.SetContractType, "i2101")
    while True:
        e = exchange.IO("wait", -1)
        if e:
            if e.Event == "tick":
                on_tick(e['Symbol'], e['Ticker'])
        Sleep(10)
```

```rust
fn on_tick(symbol: &JsonValue, ticker: &JsonValue) {
    Log!("symbol:", *symbol, "update", "ticker:", *ticker);
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(10);
    }

    _C!(exchange.SetContractType("MA101"));
    _C!(exchange.SetContractType("rb2101"));
    _C!(exchange.SetContractType("i2101"));
    loop {
        if let Ok(e) = exchange.IO(("wait", -1)) {
            if e["Event"].as_str() == Some("tick") {
                on_tick(&e["Symbol"], &e["Ticker"]);
            }
        }
        Sleep(10);
    }
}
```

指定```instruments```参数，调用方式如下：```exchange.IO("instruments")```，返回交易所的完整合约列表，仅支持实盘运行。

```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }

    Log("开始获取所有合约")
    var instruments = _C(exchange.IO, "instruments")
    Log("合约列表获取成功")
    var len = 0
    for (var instrumentId in instruments) {
        len++
    }
    Log("合约列表长度为:",len)
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)

    Log("开始获取所有合约")
    instruments = _C(exchange.IO, "instruments")
    Log("合约列表获取成功")
    length = 0
    for i in range(len(instruments)):
        length += 1
    Log("合约列表长度为:", length)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }

    Log!("开始获取所有合约");
    let instruments = _C!(exchange.IO("instruments"));
    Log!("合约列表获取成功");
    // 返回以合约代码为键的对象，统计合约个数
    let mut len = 0;
    if let Some(obj) = instruments.as_object() {
        for _instrumentId in obj.keys() {
            len += 1;
        }
    }
    Log!("合约列表长度为:", len);
}
```

使用```api```指令直接调用CTP接口，请求名称与CTP官方API一致，调用会在收到```isLast```字段为```true```的响应包后返回。CTP协议接口：[CTP协议接口参考资料](https://www.youquant.com/bbs-topic/3756)。以下是调用示例。

查询投资者信息：

```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }

    Log(exchange.IO("api", "ReqQryInvestor"))
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)

    Log(exchange.IO("api", "ReqQryInvestor"))
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }

    Log!(exchange.IO(("api", "ReqQryInvestor")));
}
```

修改用户密码：

```javascript
function main() {
    // CTP协议建立连接时需要时间
    Sleep(6000)
    exchange.IO("api", "ReqUserPasswordUpdate", {BrokerID: "9999", UserID: "11111", OldPassword: "oldpass", NewPassword: "newpass"})
}
```

```python
def main():
    Sleep(6000)
    exchange.IO("api", "ReqUserPasswordUpdate", {"BrokerID": "9999", "UserID": "11111", "OldPassword": "oldpass", "NewPassword": "newpass"})
```

```rust
fn main() {
    // CTP协议建立连接时需要时间
    Sleep(6000);
    let _ = exchange.IO(("api", "ReqUserPasswordUpdate", r#"{"BrokerID": "9999", "UserID": "11111", "OldPassword": "oldpass", "NewPassword": "newpass"}"#));
}
```

复杂示例：

```javascript
function main() {
    // CTP协议建立连接时需要时间
    Sleep(6000)
    // 如果再加一个参数值为false表示不等待返回值，只发送请求，第三个参数只需要填充需要的字段，也可省略此参数，如果类型为char，传长度为1的字符串即可
    var r = exchange.IO("api", "ReqQryProduct", {ProductID: "MA"})
    // CTP未登录的时候会失败
    if (!r) {
        return
    }
    Object.values(r).forEach(function(item) {
        // IO请求可能返回多个数据包,所以以数组的形式返回。便历数据包的所有数据类型，一个数据包可能包含多个具体数据，具体数据类型的名称，请参看CTP官方文档http://www.sfit.com.cn/5_2_DocumentDown.htm
        Object.values(item).forEach(function(f) {
            // 取出来需要的数据，Name为此数据的类型，Value为此数据的值
            if (f.Name == 'CThostFtdcProductField') {
                // 打印查询的的甲醇的信息
                Log(f.Value)
            }
        })
    });
}
```

```python
def main():
    Sleep(6000)
    r = exchange.IO("api", "ReqQryProduct", {"ProductID": "MA"})
    if not r:
        return

    for r_index in range(len(r)):
        for f_index in range(len(r[r_index])):
            if r[r_index][f_index]["Name"] == 'CThostFtdcProductField':
                Log(r[r_index][f_index]["Value"])
```

```rust
fn main() {
    // CTP协议建立连接时需要时间
    Sleep(6000);
    // 第三个参数只需要填充需要的字段（JSON文本形式），如果类型为char，传长度为1的字符串即可
    let r = match exchange.IO(("api", "ReqQryProduct", r#"{"ProductID": "MA"}"#)) {
        Ok(v) => v,
        // CTP未登录的时候会失败
        Err(_) => return,
    };
    // IO请求可能返回多个数据包，所以以数组的形式返回。遍历数据包的所有数据类型，一个数据包可能包含多个具体数据，具体数据类型的名称，请参看CTP官方文档http://www.sfit.com.cn/5_2_DocumentDown.htm
    if let Some(packets) = r.as_array() {
        for item in packets {
            if let Some(fields) = item.as_array() {
                for f in fields {
                    // 取出来需要的数据，Name为此数据的类型，Value为此数据的值
                    if f["Name"].as_str() == Some("CThostFtdcProductField") {
                        // 打印查询的的甲醇的信息
                        Log!(f["Value"]);
                    }
                }
            }
        }
    }
}
```

查询结算信息示例：

```javascript
function main() {
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }
    // 也可不指定日期
    var r = exchange.IO("api", "ReqQrySettlementInfo", {TradingDay: "20190506"})
    var s = ''
    Object.values(r).forEach(function(item) {
        Object.values(item).forEach(function(f) {
            if (f.Name == 'CThostFtdcSettlementInfoField') {
                s += f.Value.Content
            }
        })
    })
    Log(s)
}
```

```python
def main():
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)
    r = exchange.IO("api", "ReqQrySettlementInfo", {"TradingDay": "20190506"})
    s = ''
    for i in range(len(r)):
        for ii in range(len(r[i])):
            if r[i][ii]["Name"] == "CThostFtdcSettlementInfoField":
                s += r[i][ii]["Value"]["Content"]

    Log(s)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }
    // 也可不指定日期
    let parsed = exchange.IO(("api", "ReqQrySettlementInfo" , r#"{"TradingDay": "20190506"}"#)).unwrap_or_default();
    let mut s = String::new();
    if let Some(packets) = parsed.as_array() {
        for item in packets {
            if let Some(fields) = item.as_array() {
                for f in fields {
                    if f["Name"].as_str() == Some("CThostFtdcSettlementInfoField") {
                        s += f["Value"]["Content"].as_str().unwrap_or("");
                    }
                }
            }
        }
    }
    Log!(s);
}
```

将GetTicker的调用频率限制为每秒最多3次，超出限制时返回空值或错误：

```javascript
function main() {
    // 等待与交易服务器连接
    while (!exchange.IO("status")) {
        LogStatus("正在等待与交易服务器连接, " + new Date())
        Sleep(1000)
    }

    // 场景1: 限制GetTicker每秒最多调用3次，超限返回null
    exchange.IO("rate", "GetTicker", 3, "1s")

    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Log("Exchange not ready, waiting...", "#FF0000")
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("rb888")  // 螺纹钢主力合约
        if (ticker) {
            Log("Call", i+1, "Success, Price:", ticker.Last)
        } else {
            Log("Call", i+1, "Failed: Rate limit exceeded", "#FF0000")
        }
        Sleep(100)
    }
}
```

```python
def main():
    # 等待与交易服务器连接
    while not exchange.IO("status"):
        LogStatus("正在等待与交易服务器连接, " + _D())
        Sleep(1000)

    # 场景1: 限制GetTicker每秒最多调用3次，超限返回null
    exchange.IO("rate", "GetTicker", 3, "1s")

    for i in range(10):
        if not exchange.IO("status"):
            Log("Exchange not ready, waiting...", "#FF0000")
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("rb888")  # 螺纹钢主力合约
        if ticker:
            Log("Call", i+1, "Success, Price:", ticker["Last"])
        else:
            Log("Call", i+1, "Failed: Rate limit exceeded", "#FF0000")
        Sleep(100)
```

```rust
fn main() {
    // 等待与交易服务器连接
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        LogStatus!("正在等待与交易服务器连接,", _D(None));
        Sleep(1000);
    }

    // 场景1: 限制GetTicker每秒最多调用3次，超限返回错误
    let _ = exchange.IO(("rate", "GetTicker", 3, "1s"));

    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Log!("Exchange not ready, waiting...", "#FF0000");
            Sleep(5000);
            continue;
        }

        // 螺纹钢主力合约
        match exchange.GetTicker("rb888") {
            Ok(ticker) => Log!("Call", i + 1, "Success, Price:", ticker.Last),
            Err(_) => Log!("Call", i + 1, "Failed: Rate limit exceeded", "#FF0000"),
        }
        Sleep(100);
    }
}
```

设置GetTicker每秒最多调用3次，超限时自动等待：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 场景2: 使用delay参数，超限时自动等待
    exchange.IO("rate", "GetTicker", 3, "1s", "delay")

    Log("Start testing delay mode with m888 (soybean meal)", "#00FF00")
    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var startTime = new Date().getTime()
        var ticker = exchange.GetTicker("m888")  // 豆粕主力合约
        var endTime = new Date().getTime()

        if (ticker) {
            Log("Call", i+1, "Price:", ticker.Last, "Time cost:", endTime - startTime, "ms")
        }
    }
}
```

```python
import time
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 场景2: 使用delay参数，超限时自动等待
    exchange.IO("rate", "GetTicker", 3, "1s", "delay")

    Log("Start testing delay mode with m888 (soybean meal)", "#00FF00")
    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        startTime = time.time() * 1000
        ticker = exchange.GetTicker("m888")  # 豆粕主力合约
        endTime = time.time() * 1000

        if ticker:
            Log("Call", i+1, "Price:", ticker["Last"], "Time cost:", endTime - startTime, "ms")
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 场景2: 使用delay参数，超限时自动等待
    let _ = exchange.IO(("rate", "GetTicker", 3, "1s", "delay"));

    Log!("Start testing delay mode with m888 (soybean meal)", "#00FF00");
    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let startTime = UnixNano() / 1000000;
        // 豆粕主力合约
        let ticker = exchange.GetTicker("m888");
        let endTime = UnixNano() / 1000000;

        if let Ok(ticker) = ticker {
            Log!("Call", i + 1, "Price:", ticker.Last, "Time cost:", endTime - startTime, "ms");
        }
    }
}
```

为多个函数设置共享调用频率上限：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 场景3: GetTicker和GetDepth共享限制，合计每秒最多5次
    exchange.IO("mode", 0)  // 切换为接口立即返回模式
    exchange.IO("rate", "GetTicker,GetDepth", 5, "1s")

    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        if (i % 2 == 0) {
            var ticker = exchange.GetTicker("i888")  // 铁矿石主力合约
            Log("Call", i+1, "GetTicker:", ticker ? "Success" : "Failed")
        } else {
            var depth = exchange.GetDepth("i888")
            Log("Call", i+1, "GetDepth:", depth ? "Success" : "Failed")
        }
        Sleep(100)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 场景3: GetTicker和GetDepth共享限制，合计每秒最多5次
    exchange.IO("mode", 0)  # 切换为接口立即返回模式
    exchange.IO("rate", "GetTicker,GetDepth", 5, "1s")

    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        if i % 2 == 0:
            ticker = exchange.GetTicker("i888")  # 铁矿石主力合约
            Log("Call", i+1, "GetTicker:", "Success" if ticker else "Failed")
        else:
            depth = exchange.GetDepth("i888")
            Log("Call", i+1, "GetDepth:", "Success" if depth else "Failed")
        Sleep(100)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 场景3: GetTicker和GetDepth共享限制，合计每秒最多5次
    let _ = exchange.IO(("mode", 0));  // 切换为接口立即返回模式
    let _ = exchange.IO(("rate", "GetTicker,GetDepth", 5, "1s"));

    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        if i % 2 == 0 {
            // 铁矿石主力合约
            let ticker = exchange.GetTicker("i888");
            Log!("Call", i + 1, "GetTicker:", if ticker.is_ok() { "Success" } else { "Failed" });
        } else {
            let depth = exchange.GetDepth("i888");
            Log!("Call", i + 1, "GetDepth:", if depth.is_ok() { "Success" } else { "Failed" });
        }
        Sleep(100);
    }
}
```

使用通配符```*```限制所有未单独配置限频规则的API调用频率：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 场景4: 限制所有API调用每秒最多5次
    exchange.IO("mode", 0)  // 设置为立即返回模式
    exchange.IO("rate", "*", 5, "1s")

    var symbols = ["rb888", "m888", "i888"]  // 螺纹钢、豆粕、铁矿石
    for (var i = 0; i < 10; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var symbol = symbols[i % symbols.length]
        var ticker = exchange.GetTicker(symbol)
        var depth = exchange.GetDepth(symbol)
        var account = exchange.GetAccount()

        Log("Round", i+1, symbol, "Ticker:", ticker ? "✓" : "✗",
            "Depth:", depth ? "✓" : "✗",
            "Account:", account ? "✓" : "✗")
        Sleep(100)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 场景4: 限制所有API调用每秒最多5次
    exchange.IO("mode", 0)  # 设置为立即返回模式
    exchange.IO("rate", "*", 5, "1s")

    symbols = ["rb888", "m888", "i888"]  # 螺纹钢、豆粕、铁矿石
    for i in range(10):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        symbol = symbols[i % len(symbols)]
        ticker = exchange.GetTicker(symbol)
        depth = exchange.GetDepth(symbol)
        account = exchange.GetAccount()

        Log("Round", i+1, symbol, "Ticker:", "✓" if ticker else "✗",
            "Depth:", "✓" if depth else "✗",
            "Account:", "✓" if account else "✗")
        Sleep(100)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 场景4: 限制所有API调用每秒最多5次
    let _ = exchange.IO(("mode", 0));  // 设置为立即返回模式
    let _ = exchange.IO(("rate", "*", 5, "1s"));

    let symbols = ["rb888", "m888", "i888"];  // 螺纹钢、豆粕、铁矿石
    for i in 0..10 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        let symbol = symbols[i % symbols.len()];
        let ticker = exchange.GetTicker(symbol);
        let depth = exchange.GetDepth(symbol);
        let account = exchange.GetAccount();

        Log!("Round", i + 1, symbol, "Ticker:", if ticker.is_ok() { "✓" } else { "✗" },
            "Depth:", if depth.is_ok() { "✓" } else { "✗" },
            "Account:", if account.is_ok() { "✓" } else { "✗" });
        Sleep(100);
    }
}
```

使用quota模式按严格对齐的时间窗口限流：

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 场景5: quota模式，严格时间窗口对齐
    exchange.IO("mode", 0)  // 切换到立即返回模式
    exchange.IO("quota", "GetTicker", 3, "1s")

    Log("Testing quota mode with c888 (corn)", "#00FF00")
    for (var i = 0; i < 8; i++) {
        if (!exchange.IO("status")) {
            Sleep(5000)
            continue
        }

        var ticker = exchange.GetTicker("c888")  // 玉米主力合约
        Log(_D(), "Call", i+1, ticker ? "Success" : "Quota exceeded")
        Sleep(150)  // 每150ms一次，一秒内约6-7次
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    # 场景5: quota模式，严格时间窗口对齐
    exchange.IO("mode", 0)  # 切换到立即返回模式
    exchange.IO("quota", "GetTicker", 3, "1s")

    Log("Testing quota mode with c888 (corn)", "#00FF00")
    for i in range(8):
        if not exchange.IO("status"):
            Sleep(5000)
            continue

        ticker = exchange.GetTicker("c888")  # 玉米主力合约
        Log(_D(), "Call", i+1, "Success" if ticker else "Quota exceeded")
        Sleep(150)  # 每150ms一次，一秒内约6-7次
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 场景5: quota模式，严格时间窗口对齐
    let _ = exchange.IO(("mode", 0));  // 切换到立即返回模式
    let _ = exchange.IO(("quota", "GetTicker", 3, "1s"));

    Log!("Testing quota mode with c888 (corn)", "#00FF00");
    for i in 0..8 {
        if !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            Sleep(5000);
            continue;
        }

        // 玉米主力合约
        let ticker = exchange.GetTicker("c888");
        Log!(_D(None), "Call", i + 1, if ticker.is_ok() { "Success" } else { "Quota exceeded" });
        Sleep(150);  // 每150ms一次，一秒内约6-7次
    }
}
```

##### 商品期货CTP支持的指令

商品期货CTP交易所对象支持下表所列指令，调用格式为```exchange.IO(指令, 参数...)```；调用失败时返回空值，可通过`GetLastError`读取错误信息。```instruments```、```products```、```subscribed```、```settlement```、```wait```仅支持实盘运行。

| 指令 | 参数 | 返回 | 说明 |
| - | - | - | - |
| ```status``` | ```[which]``` | ```1``` / ```0``` | 柜台登录状态：省略参数时仅在行情和交易均已登录的情况下返回```1```；```0```仅检查行情登录状态，非```0```仅检查交易登录状态 |
| ```login``` | ```[which]``` | ```true``` | 立即发起登录并等待结果（最多30秒）；```0```表示登录交易柜台，非```0```表示登录行情柜台，省略参数时同时登录行情和交易柜台 |
| ```logout``` | ```[which]``` | ```true``` | 退出登录，参数含义与```login```相同 |
| ```auto``` / ```manual``` | ```[which]``` | ```true``` | 启用 / 禁用断线后自动登录，参数含义与```login```相同 |
| ```mode``` | ```0``` / ```1``` / ```2``` | — | 行情更新模式，默认为```1```，见下文 |
| ```wait``` | ```[timeout]``` | 事件对象 / 空值 | 等待下一笔行情更新或下一条订单回报，见下文 |
| ```tick``` | — | ```{Time, Price, Amount, Type, TypeDesc, ...}``` | 判定当前合约最新一笔行情的开平仓类型（开多、开空、平多、平空、换手等）；首次调用仅记录基准数据，返回空值 |
| ```instruments``` | — | 数组 | 柜台提供的全部合约信息；别名为```ins``` |
| ```products``` | — | 数组 | 品种信息 |
| ```refreshInstruments``` | — | ```{instruments}``` | 绕过缓存重新查询合约列表，返回合约数量；用于获取缓存建立后新挂牌的合约 |
| ```subscribed``` | — | 对象 | 已订阅的实际合约详情，以合约代码为键，不包含虚拟合约；别名为```sub``` |
| ```snapshot``` | ```symbol``` | 对象 | 指定合约最新一笔CTP深度行情的完整字段，例如涨停价```UpperLimitPrice```、跌停价```LowerLimitPrice``` |
| ```instrumentStatus``` | — | 数组 | 柜台推送的合约交易状态，读取后清空已返回的状态记录；别名为```istatus``` |
| ```isMarketOpen``` | ```[ts, ]["CN", ]product``` | ```{timestamp, market, product, isOpen, adjustTime}``` | 判断指定品种（也可传入合约代码）在指定时间是否处于交易时段，省略```ts```时使用当前时间；别名为```ismarketopen``` |
| ```maxOrderVolume``` | ```symbol``` / 对象 | 对象 | 查询最大可下单量（ReqQryMaxOrderVolume），见下文；别名为```maxvol``` |
| ```commission``` | ```[instrument]``` | 对象 | 查询手续费率（ReqQryInstrumentCommissionRate）；有多条结果时返回以合约代码为键的对象 |
| ```margin``` | ```[instrument[, hedgeFlag]]``` | 对象 | 查询保证金率（ReqQryInstrumentMarginRate），```hedgeFlag```取值：```"1"```表示投机、```"2"```表示套利、```"3"```表示套期保值；返回格式与```commission```相同 |
| ```settlement``` | ```[tradingDay]``` | 对象 | 查询结算单，结算单全文位于```Content```字段；```tradingDay```的格式如```"20170317"```，省略时查询最近一次结算单；别名为```settlement_info``` |
| ```flow``` | ```[ns]``` | ```true``` | 设置柜台查询请求的最小发送间隔（单位为纳秒，默认值为```1000000000```即1秒，```0```表示不限制间隔）；别名为```flow_trade``` |
| ```diag``` | — | 对象 | 诊断快照：行情和交易的登录状态，尚未完成的请求及其等待时间，流文件目录 |
| ```dlog``` | ```[on]``` | ```{md, td}``` | 查询CTP调试日志状态或切换日志开关（```1```开启、```0```关闭），同时作用于行情和交易日志 |
| ```version``` | — | string | 已配置的终端标识（ClientVer）；别名为```ver``` |
| ```api``` | ```name[, params[, wait]]``` | 数组 / string | 直接发送CTP请求，见下文 |

```mode```指定```exchange.GetTicker()```、```exchange.GetDepth()```、```exchange.GetRecords()```、```exchange.GetTrades()```读取行情的方式：```0```为立即返回模式，直接返回缓存中的数据，没有新行情时返回上一次的缓存数据；```1```为缓存模式（默认），同类函数再次读取同一笔行情时等待下一笔更新，如果调用前已收到新行情则立即返回；```2```为强制更新模式，每次调用均等待下一笔行情推送后再返回。若指定合约尚未收到任何行情则最多等待5秒，届时仍无数据则报错。

```wait```等待任一已订阅合约的下一笔行情更新或当前交易所对象的下一条订单回报，返回最先到达的事件。```timeout```的单位为毫秒，负数表示立即检查、不阻塞，传入```0```或省略参数时最多等待5分钟，超时返回空值。行情事件格式为```{Event:"tick", Index:交易所索引, Nano:纳秒时间戳, Symbol:合约代码, Ticker:行情数据, ...}```，订单事件格式为```{Event:"order", Index:交易所索引, Nano:纳秒时间戳, Order:订单信息, ...}```。若仅订阅已交割合约则不会收到新的行情事件，只会等到订单回报或超时。配合```exchange.IO("mode", 0)```使用时，行情读取函数不会阻塞，```wait```的等待行为不受影响。

```maxOrderVolume```接受合约代码或参数对象```{symbol, side, closeToday, closeYesterday, reduceOnly, hedge, arbitrage}```：```side```指定买卖方向，取值为```buy```（默认）或```sell```；```closeToday```、```closeYesterday```分别用于查询平今仓和平昨仓的最大可下单量，```reduceOnly```用于查询平仓的最大可下单量（上海期货交易所和上海国际能源交易中心必须明确指定平今仓或平昨仓）；```hedge```、```arbitrage```分别指定套期保值和套利，默认按开仓和投机查询。

```api```根据CTP官方API的请求名称直接发送请求（例如```ReqQryInvestor```），```params```为包含请求字段的对象，```BrokerID```、```UserID```、```InvestorID```字段的值为空字符串时自动填入对应的配置值。等待应答时返回```[[{Name: 应答结构名, Value: 字段对象}, ...]]```；```wait```为```false```时仅发送请求而不等待应答，返回空字符串。也可以使用```exchange.IO("ReqQryXxx", params)```，直接返回由应答字段对象组成的数组。

##### 模拟交易账户

添加交易所时选择「模拟交易」模式的账户使用柜台提供的真实行情、由托管者在本地模拟成交（完整说明见用户指南「交易所 → 模拟交易」）。此类账户支持以下操作：
- ```exchange.IO("paper.reset")```用于重置模拟账户：撤销全部挂单、清空持仓，并将账户资金恢复至交易所配置中的初始资金。修改初始资金后，已运行过的实盘策略需调用此指令才能按新的初始资金重新开始模拟交易。
- 只读查询指令仍可使用，例如```status```、```instruments```、```snapshot```、```isMarketOpen```、```margin```、```commission```。
- 涉及真实账户的指令会返回错误，例如```api```（以及直接调用```ReqQryXxx```的写法）、```settlement```、```maxOrderVolume```。

##### API调用限流

优宽量化平台支持限制交易所API的调用频率，避免触发交易所的限流规则。支持两种限流模式：

- **rate模式（平滑限流）**：时间窗口无需对齐固定时间边界，适用于常规限流场景。
- **quota模式（额度限流）**：时间窗口与固定时间边界严格对齐，例如1m对齐到整分钟，1s对齐到整秒。

###### 函数签名
```javascript
exchange.IO("rate", functionNames, maxCalls, period, [behavior])
exchange.IO("quota", functionNames, maxCalls, period, [behavior])
```

###### 参数说明

| 参数 | 类型 | 说明 |
| - | - | - |
| mode | string | 限流模式："rate"（平滑限流）或 "quota"（额度限流） |
| functionNames | string | 要限流的函数名，支持单个函数名、多个函数名（以逗号分隔）、通配符（```*```指定默认规则，适用于未单独配置限流规则的函数） |
| maxCalls | number | 每个限流窗口内允许的最大调用次数 |
| period | string | 限流窗口时长或重置时间点。支持的时间单位有：ns, us, µs, ms, s, m, h, d（例如："1s", "1m", "1h"）。支持的重置时间格式有：@HHMM 或 @HHMMSS（例如："@0815"表示每天08:15重置） |
| behavior | string | 可选参数，指定超限时的处理方式。默认为空（超限时返回null并报错）；设置为"delay"时超限的调用将等待 |

###### 支持的函数列表

交易类：```CreateOrder```, ```CancelOrder```

账户类：```GetAccount```, ```GetPositions```

订单类：```GetOrder```, ```GetOrders```, ```GetHistoryOrders```

行情类：```GetTicker```, ```GetDepth```, ```GetRecords```

其他：```IO/api```

###### 注意事项

- 优宽量化平台支持的市场：商品期货（如螺纹钢rb888、豆粕m888等）
- 使用API限流功能前，必须先调用```exchange.IO("status")```确认与交易服务器的连接正常
- 建议通过```exchange.IO("mode", 0)```启用立即返回模式，避免不必要的等待
- ```IO/api```的限流规则仅适用于```exchange.IO("api", ...)```调用
- quota模式的时间窗口严格对齐固定时间边界，例如设置```1s```时，每个时间窗口从整秒开始
- 将超限行为设为```delay```时，调用时间与日志记录时间可能存在差异，这是预期行为

#### exchange.Log

```
exchange.Log(orderType, price, amount)
exchange.Log(orderType, price, amount, ...args)
```

在日志栏区域输出下单、撤单日志。该函数被调用时不会实际下单，仅用于输出和记录交易日志。

Parameters:

- `orderType` (number, required): 输出的日志类型，可选值为`LOG_TYPE_BUY`、`LOG_TYPE_SELL`、`LOG_TYPE_CANCEL`。
- `price` (number, required): 日志中显示的价格。
- `amount` (number, required): 日志中显示的下单量。
- `arg` (string / number / bool / object / array / any, optional): 扩展参数，用于向该条日志输出附带信息，```arg```参数可以传入多个。

使用```exchange.Log(orderType, price, amount)```可以进行实盘跟单测试和模拟下单，也可以辅助记录下单信息。

```javascript
var id = 123
function main() {
    // 下单类型买入，价格999，数量 0.1
    exchange.Log(LOG_TYPE_BUY, 999, 0.1)
    // 取消订单
    exchange.Log(LOG_TYPE_CANCEL, id)
}
```

```python
id = 123
def main():
    exchange.Log(LOG_TYPE_BUY, 999, 0.1)
    exchange.Log(LOG_TYPE_CANCEL, id)
```

```rust
fn main() {
    let id = 123;
    // 下单类型买入，价格999，数量 0.1
    exchange.Log(LOG_TYPE_BUY, 999, 0.1);
    // 取消订单，orderType为LOG_TYPE_CANCEL时price参数为撤单的订单Id（Rust中amount参数必传，可传0）
    exchange.Log(LOG_TYPE_CANCEL, id, 0);
}
```

当```orderType```参数为```LOG_TYPE_CANCEL```时，```price```参数表示撤单的订单Id，用于在直接调用```exchange.IO()```函数撤单时打印撤单日志。```exchange.Log()```函数是`exchange`交易所对象的成员函数，需与全局函数`Log`区分。

See also: `Log`, `exchange`, `LOG_TYPE_BUY`, `LOG_TYPE_SELL`, `LOG_TYPE_CANCEL`

### Account

账户函数查询交易所对象绑定的账户和对象本身的信息：`exchange.GetAccount`返回资金账户信息（`Account`结构），`exchange.GetName`、`exchange.GetLabel`返回交易所名称与自定义标签，`exchange.GetCurrency`、`exchange.GetQuoteCurrency`返回当前交易对与计价币。

持仓用`exchange.GetPositions`查询。

#### exchange.GetAccount

```
exchange.GetAccount()
```

获取交易所账户信息。```GetAccount()```函数是交易所对象`exchange`的成员函数，```exchange```对象的成员函数（方法）的用途仅与```exchange```相关，后续文档不再赘述。

Returns (`Account` / 空值): 用于查询账户资产信息，查询成功时返回`Account`结构，查询失败时返回空值。

获取当前账户信息。

```javascript
function main(){
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while (!exchange.IO("status")) {
        Sleep(1000)
    }

    // 获取账户资产信息，可以不用设置合约
    var account = exchange.GetAccount()
    Log("账户信息，Balance:", account.Balance, "FrozenBalance:", account.FrozenBalance, "Equity:", account.Equity, "UPnL:", account.UPnL)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    account = exchange.GetAccount()
    Log("账户信息，Balance", account["Balance"], "FrozenBalance:", account["FrozenBalance"], "Equity:", account["Equity"], "UPnL:", account["UPnL"])
```

```rust
fn main() {
    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数，判断连接期货公司前置机成功后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 获取账户资产信息，可以不用设置合约
    let account = exchange.GetAccount().unwrap();
    Log!("账户信息，Balance:", account.Balance, "FrozenBalance:", account.FrozenBalance, "Equity:", account.Equity, "UPnL:", account.UPnL);
}
```

See also: `Account`

#### exchange.GetName

```
exchange.GetName()
```

获取当前交易所对象所绑定的交易所名称。

Returns (string): 优宽量化交易平台所定义的交易所名称。

判断交易所对象是否为商品期货CTP。

```javascript
function main() {
    Log("判断交易所对象exchange为商品期货-CTP协议，判断结果为：", exchange.GetName() == "Futures_CTP")
}
```

```python
def main():
    Log("判断交易所对象exchange为商品期货-CTP协议，判断结果为：", exchange.GetName() == "Futures_CTP")
```

```rust
fn main() {
    Log!("判断交易所对象exchange为商品期货-CTP协议，判断结果为：", exchange.GetName() == "Futures_CTP");
}
```

```exchange.GetName()```函数通常用于识别策略代码中的```exchange```、```exchanges[1]```、```exchanges[2]```等交易所对象。

- 股票证券
  实盘：对于富途证券交易所对象，```exchange.GetName()```函数返回```Futures_Futu```；对于中泰XTP交易所对象，```exchange.GetName()```函数返回```Futures_XTP```。
  回测系统：由于回测系统不区分协议，因此```exchange.GetName()```函数返回```Futures_XTP```。

- 商品期货
  实盘：对于CTP协议的交易所对象，```exchange.GetName()```函数返回```Futures_CTP```；对于易盛协议的交易所对象，```exchange.GetName()```函数返回```Futures_Esunny```。
  回测系统：由于回测系统不区分协议，因此```exchange.GetName()```函数返回```Futures_CTP```。

See also: `exchange.GetLabel`

#### exchange.GetLabel

```
exchange.GetLabel()
```

获取配置交易所对象时设置的自定义标签。

Returns (string): 配置交易所对象时设置的自定义标签。

输出交易所对象的自定义标签。

```javascript
function main() {
    Log("exchange label:", exchange.GetLabel())
}
```

```python
def main():
    Log("exchange label:", exchange.GetLabel())
```

```rust
fn main() {
    Log!("exchange label:", exchange.GetLabel());
}
```

可通过设置的标签来识别策略代码中的```exchange```或```exchanges[1]```、```exchanges[2]```等交易所对象。

See also: `exchange`

#### exchange.GetCurrency

```
exchange.GetCurrency()
```

获取当前已设置的交易对。

Returns (string): 当前`exchange`交易所对象所设置的交易对。

输出交易所对象当前的交易对。

```javascript
function main() {
    Log("exchange 当前交易对为：", exchange.GetCurrency())
}
```

```python
def main():
    Log("exchange 当前交易对为：", exchange.GetCurrency())
```

```rust
fn main() {
    Log!("exchange 当前交易对为：", exchange.GetCurrency());
}
```

对于商品期货、股票证券等品种，该函数返回固定的字符串：
- 股票证券
  实盘：当交易所对象为富途证券时，```exchange.GetCurrency()```函数返回```STOCK```。
  回测系统：```exchange.GetCurrency()```函数返回```STOCK_CNY```。

- 商品期货
  实盘：```exchange.GetCurrency()```函数返回```FUTURES```。
  回测系统：```exchange.GetCurrency()```函数返回```FUTURES_CNY```。

#### exchange.GetQuoteCurrency

```
exchange.GetQuoteCurrency()
```

获取当前交易对的计价币名称，即```quoteCurrency```。

Returns (string): 当前交易对的计价币名称。

例如：国内商品期货交易所对象返回```CNY```。

See also: `exchange.GetCurrency`

### Futures

期货函数设置合约与开平仓方向，并查询持仓。

先用`exchange.SetContractType`订阅并选定合约（例如```rb2610```，主力连续```rb888```），再查询行情、下单；用`exchange.Buy`、`exchange.Sell`下单前，用`exchange.SetDirection`设置开平仓方向。商品期货、股票证券不支持`exchange.SetMarginLevel`；CTP接口返回的GBK编码文字用`StrDecode`解码。

#### exchange.GetPositions

```
exchange.GetPositions()
exchange.GetPositions(symbol)
```

获取所有合约的当前持仓信息。```GetPositions()```函数是交易所对象`exchange`的成员函数。

```GetPositions()```函数获取交易所对象```exchange```所绑定的交易所账户的持仓信息。```exchange```对象的成员函数（方法）的用途仅与```exchange```相关，文档之后不再赘述。

Parameters:

- `symbol` (string, optional): 请求持仓数据的合约代码。不传该参数时，默认请求所有合约的持仓数据。

Returns (`Position`数组 / 空值): 成功时返回`Position`结构数组；失败时返回空值。若没有持仓，则返回空数组，即```[]```。

开多仓后查询持仓。

```javascript
/*
    注意：GetPositions 函数获取的是所有持仓品种的持仓信息，如果没有持仓则返回空数组，因此在使用该接口返回的数据前，需先判断返回的数据是否为空数组
*/
function main(){
    // 由于是测试代码，不使用商品期货策略的一般架构，这里仅判断 exchange.IO("status") 函数，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    var info = exchange.SetContractType("rb888")
    var ticker = exchange.GetTicker()
    exchange.SetDirection("buy")
    exchange.Buy(ticker.Last + info.PriceTick * 20, 2)
    var position = exchange.GetPositions()
    if(position.length>0){
        Log("Amount:", position[0].Amount, "FrozenAmount:", position[0].FrozenAmount, "Price:",
            position[0].Price, "Profit:", position[0].Profit, "Type:", position[0].Type,
            "ContractType:", position[0].ContractType, "Symbol:", position[0].Symbol)
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    info = exchange.SetContractType("rb888")
    ticker = exchange.GetTicker()
    exchange.SetDirection("buy")
    exchange.Buy(ticker["Last"] + info["PriceTick"] * 20, 2)
    position = exchange.GetPositions()
    if len(position) > 0:
        Log("Amount:", position[0]["Amount"], "FrozenAmount:", position[0]["FrozenAmount"], "Price:",
            position[0]["Price"], "Profit:", position[0]["Profit"], "Type:", position[0]["Type"],
            "ContractType:", position[0]["ContractType"], "Symbol:", position[0]["Symbol"])
```

```rust
fn main() {
    // 由于是测试代码，不使用商品期货策略的一般架构，这里仅判断 exchange.IO("status") 函数，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    let info = exchange.SetContractType("rb888").unwrap();
    let ticker = exchange.GetTicker(None).unwrap();
    // 注意：Rust 中不推荐使用 SetDirection，优先使用 CreateOrder 直接指定方向
    exchange.SetDirection("buy").unwrap();
    exchange.Buy(ticker.Last + info["PriceTick"].as_f64().unwrap_or(0.0) * 20.0, 2).unwrap();
    let position = exchange.GetPositions(None).unwrap();
    if position.len() > 0 {
        Log!("Amount:", position[0].Amount, "FrozenAmount:", position[0].FrozenAmount, "Price:",
            position[0].Price, "Profit:", position[0].Profit, "Type:", position[0].Type,
            "ContractType:", position[0].ContractType, "Symbol:", position[0].Symbol);
    }
}
```

商品期货的持仓需要注意以下几点：
- 回测系统
  回测系统不区分今仓、昨仓。```GetPositions```函数返回的持仓数据`Position`结构数组中，```Position```结构的```Type```属性仅为```PD_LONG```或者```PD_SHORT```。
- 实盘
  有些交易所区分今仓、昨仓，例如上期所。
  有些交易所虽然也区分，但是不能指定平今仓还是平昨仓，存在今仓时优先平今仓。例如```IF```等一些品种只能先平今仓，因此今仓、昨仓的仓位信息合并为一个并且不予区分。

兼容```exchange.GetPosition()```调用。

```exchange.GetPositions()```函数不依赖于当前设置的合约代码。不传```symbol```参数时获取所有合约的当前持仓信息；传入```symbol```参数时获取指定合约的持仓信息。

See also: `Position`, `exchange.SetContractType`

#### exchange.SetMarginLevel

```
exchange.SetMarginLevel(marginLevel)
```

设置`exchange`交易所对象当前交易对或合约的杠杆倍数。商品期货和股票证券不支持此功能。

Parameters:

- `marginLevel` (number, required): 杠杆倍数，交易所的杠杆倍数通常为整数值。

See also: `exchange`

#### exchange.SetDirection

```
exchange.SetDirection(direction)
exchange.SetDirection(direction, type)
```

设置`exchange.Buy`函数、`exchange.Sell`函数在进行期货合约下单时的订单方向。

Parameters:

- `direction` (string, required): 期货合约下单时的方向，可选值为：```buy```、```closesell```、```sell```、```closebuy```、```closesell_today```、```closebuy_today```。其中```closebuy_today```、```closesell_today```表示平今仓；```closebuy```、```closesell```表示平昨仓。
- `type` (string, optional): 对于采用CTP协议的传统期货，可将第二个参数```type```设置为```"1"```、```"2"```或```"3"```，分别表示“投机”、“套利”、“套保”；若不设置，则默认为投机。

设置开多、平多方向并下单。

```javascript
function main(){
    // 鉴于此为测试代码，未采用商品期货策略的一般架构，这里仅通过exchange.IO("status")函数判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    // 举例设置为螺纹钢主力合约
    exchange.SetContractType("rb888")
    // 设置下单类型为做多
    exchange.SetDirection("buy")
    // 以10000的价格，合约数量为2张下单。注意，这里的下单价格仅为举例，具体测试时可自行设置、改动
    exchange.Buy(10000, 2)
    // 设置下单类型为平多
    exchange.SetDirection("closebuy")
    exchange.Sell(1000, 2)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    exchange.SetContractType("rb888")
    exchange.SetDirection("buy")
    exchange.Buy(10000, 2)
    exchange.SetDirection("closebuy")
    exchange.Sell(1000, 2)
```

```rust
fn main() {
    // 鉴于此为测试代码，未采用商品期货策略的一般架构，这里仅通过exchange.IO("status")函数判断，在成功连接期货公司前置机后立即执行测试代码。股票证券无需使用exchange.IO("status")判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    // 举例设置为螺纹钢主力合约
    exchange.SetContractType("rb888").unwrap();
    // 设置下单类型为做多。注意：Rust 中 SetDirection 不推荐使用，优先使用 CreateOrder 直接指定 side（"buy"/"sell"/"closebuy"/"closesell"），无需先 SetDirection
    exchange.SetDirection("buy").unwrap();
    // 以10000的价格，合约数量为2张下单。注意，这里的下单价格仅为举例，具体测试时可自行设置、改动
    exchange.Buy(10000, 2).unwrap();
    // 设置下单类型为平多
    exchange.SetDirection("closebuy").unwrap();
    exchange.Sell(1000, 2).unwrap();
}
```

```exchange.SetDirection()```函数设置了期货合约交易方向与下单函数之间的对应关系：

  | 下单函数 | SetDirection函数的参数设置的方向 | 备注 |
  | - | - | - |
  | exchange.Buy | "buy" | 买入开多仓 |
  | exchange.Buy | "closesell" | 买入平空仓 |
  | exchange.Buy | "closesell_today" | 买入平空仓（今仓） |
  | exchange.Sell | "sell" | 卖出开空仓 |
  | exchange.Sell | "closebuy" | 卖出平多仓 |
  | exchange.Sell | "closebuy_today" | 卖出平多仓（今仓） |

See also: `exchange.Buy`, `exchange.Sell`

#### exchange.SetContractType

```
exchange.SetContractType(symbol)
```

设置`exchange`交易所对象当前的合约代码。

期货支持传统商品期货的CTP协议与易盛协议。在进行任何操作之前，需要先使用```exchange.SetContractType()```函数设置合约代码。

Parameters:

- `symbol` (string, required): 例如：```exchange.SetContractType("rb2310")```，作用是将当前操作的合约设置为螺纹钢2023年10月交割的合约。

主力连续合约的代码为```888```，例如```MA888```；次主力连续合约的代码为```889```，例如```MA889```；连续指数合约的代码为```000```，例如```MA000```。```888```、```889```与```000```虚拟合约仅支持回测交易，实盘中只支持获取行情。

Returns (object): 合约详细信息（CTP合约字段，例如最小下单量```MinLimitOrderVolume```、合约乘数```VolumeMultiple```、最小变动价位```PriceTick```、交割日期```StartDelivDate```），返回示例见备注。

使用```exchange.SetContractType()```函数设置（订阅）合约。

```javascript
function main(){
    while(true) {
        if (exchange.IO("status")) {
            var ret = exchange.SetContractType("MA888")
            Log("订阅合约的详细信息：", ret)
            break
        } else {
            LogStatus(_D(), "未连接")
            Sleep(1000)
        }
    }
}
```

```python
def main():
    while True:
        if exchange.IO("status"):
            ret = exchange.SetContractType("MA888")
            Log("订阅合约的详细信息：", ret)
            break
        else:
            LogStatus(_D(), "未连接")
            Sleep(1000)
```

```rust
fn main() {
    loop {
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            let ret = exchange.SetContractType("MA888");
            Log!("订阅合约的详细信息：", ret);
            break;
        } else {
            LogStatus!(_D(None), "未连接");
            Sleep(1000);
        }
    }
}
```

商品期货仅在回测中支持虚拟合约交易；在实盘交易中，虚拟合约只能用于获取行情数据。实盘时，我们可以使用虚拟合约所映射的真实合约进行下单，示例代码如下：

```javascript
function main(){
    var n = 0
    while(true){
        // 需要在判断exchange.IO("status")函数返回1（真值）时才可调用行情、交易等函数
        if(exchange.IO("status")){
            // 设置合约为虚拟合约，MA888，即甲醇主力合约
            var ret = _C(exchange.SetContractType, "MA888")
            var ticker = exchange.GetTicker()
            // 当到达交易条件时
            if(n == 100) {
                exchange.SetContractType(ret.InstrumentID)
                Log("设置映射的实际合约：", ret.InstrumentID)
                exchange.SetDirection("buy")
                var id = exchange.Buy(ticker.Buy - 10, 1)
                Log("id:", id)
                Sleep(1000)
                Log(exchange.GetOrder(id))
                Sleep(1000)
                Log(exchange.GetPositions())
                Sleep(1000)
                exchange.CancelOrder(id)
                Sleep(1000)
                Log(exchange.GetOrders())
            }
            n++
            LogStatus(_D(), "已经连接CTP ！")
        } else {
            LogStatus(_D(), "未连接CTP ！")
            Sleep(1000)
        }
    }
}
```

```python
def main():
    n = 0
    while True:
        if exchange.IO("status"):
            ret = _C(exchange.SetContractType, "MA888")
            ticker = exchange.GetTicker()
            if n == 100:
                exchange.SetContractType(ret["InstrumentID"])
                Log("设置映射的实际合约：", ret["InstrumentID"])
                exchange.SetDirection("buy")
                id = exchange.Buy(ticker["Buy"] - 10, 1)
                Log("id:", id)
                Sleep(1000)
                Log(exchange.GetOrder(id))
                Sleep(1000)
                Log(exchange.GetPositions())
                Sleep(1000)
                exchange.CancelOrder(id)
                Sleep(1000)
                Log(exchange.GetOrders())
            n += 1
            LogStatus(_D(), "已经连接CTP ！")
        else:
            LogStatus(_D(), "未连接CTP ！")
            Sleep(1000)
```

```rust
fn main() {
    let mut n = 0;
    loop {
        // 需要在判断exchange.IO("status")函数返回1（真值）时才可调用行情、交易等函数
        if exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
            // 设置合约为虚拟合约，MA888，即甲醇主力合约
            let ret = _C!(exchange.SetContractType("MA888"));
            let ticker = exchange.GetTicker(None).unwrap();
            // 当到达交易条件时
            if n == 100 {
                let instrument_id = ret["InstrumentID"].as_str().unwrap_or("");
                exchange.SetContractType(instrument_id).unwrap();
                Log!("设置映射的实际合约：", instrument_id);
                // 注意：Rust 中 SetDirection 不推荐使用，优先使用 CreateOrder 直接指定方向
                exchange.SetDirection("buy").unwrap();
                let id = exchange.Buy(ticker.Buy - 10.0, 1).unwrap();
                Log!("id:", id);
                Sleep(1000);
                Log!(exchange.GetOrder(&id));
                Sleep(1000);
                Log!(exchange.GetPositions(None));
                Sleep(1000);
                exchange.CancelOrder(&id).unwrap();
                Sleep(1000);
                Log!(exchange.GetOrders(None));
            }
            n += 1;
            LogStatus!(_D(None), "已经连接CTP ！");
        } else {
            LogStatus!(_D(None), "未连接CTP ！");
            Sleep(1000);
        }
    }
}
```

- 主力连续合约（例如rb888）：
  由该期货品种不同时期的主力合约（价格和成交量）直接拼接而成，代码以888结尾，例如rb888。合约首次上市时，以当日收盘时同品种持仓量最大者作为下一交易日起的主力合约。若同品种其他合约在收盘后持仓量超过当前主力合约的1.1倍，则在下一交易日进行主力合约切换。
- 次主力连续合约（例如rb889）：
  由该期货品种不同时期的次主力合约直接拼接而成，代码以889结尾，例如rb889。次主力合约为同品种中持仓量排名第二的合约。
- 指数合约（例如rb000）：
  由该期货品种所有正在交易的合约，按持仓量加权平均计算。

在商品期货策略中调用```exchange.SetContractType(ContractType)```函数时，无论是实盘还是**simnow**模拟盘，都可能出现订阅失败的情况，例如连接期货公司前置机失败，或设置了不存在的合约代码。虚拟合约订阅成功后，返回字段中的```InstrumentID```即为主力合约（会在订阅的同时获取），便于策略在实盘下单交易时进行合约映射。

对于不熟悉商品期货合约代码的用户，可以使用如下```JavaScript```语言的代码进行查询：

```javascript
function main(){
    while(true){
        if(exchange.IO("status")){
            var products_CZCE_Tbl = {
                "type" : "table",
                "title" : "郑商所 CZCE",
                "cols" : ["商品名称(ProductName)", "合约代码短名(ProductID)" , "一跳价格(PriceTick)", "一手合约乘数(VolumeMultiple)", "交易所代码(ExchangeID)"],
                "rows" : []
            }
            var products_DCE_Tbl = {
                "type" : "table",
                "title" : "大商所 DCE",
                "cols" : ["商品名称(ProductName)", "合约代码短名(ProductID)" , "一跳价格(PriceTick)", "一手合约乘数(VolumeMultiple)", "交易所代码(ExchangeID)"],
                "rows" : []
            }
            var products_SHFE_Tbl = {
                "type" : "table",
                "title" : "上期所 SHFE",
                "cols" : ["商品名称(ProductName)", "合约代码短名(ProductID)" , "一跳价格(PriceTick)", "一手合约乘数(VolumeMultiple)", "交易所代码(ExchangeID)"],
                "rows" : []
            }
            var products_other_Tbl = {
                "type" : "table",
                "title" : "其它",
                "cols" : ["商品名称(ProductName)", "合约代码短名(ProductID)" , "一跳价格(PriceTick)", "一手合约乘数(VolumeMultiple)", "交易所代码(ExchangeID)"],
                "rows" : []
            }
            exchange.IO("products").forEach(function(product) {
                if (product.ExchangeID == "CZCE") {
                    products_CZCE_Tbl.rows.push([product.ProductName, product.ProductID, product.PriceTick, product.VolumeMultiple, product.ExchangeID])
                } else if (product.ExchangeID == "DCE") {
                    products_DCE_Tbl.rows.push([product.ProductName, product.ProductID, product.PriceTick, product.VolumeMultiple, product.ExchangeID])
                } else if (product.ExchangeID == "SHFE") {
                    products_SHFE_Tbl.rows.push([product.ProductName, product.ProductID, product.PriceTick, product.VolumeMultiple, product.ExchangeID])
                } else {
                    products_other_Tbl.rows.push([product.ProductName, product.ProductID, product.PriceTick, product.VolumeMultiple, product.ExchangeID])
                }
            })
            LogStatus(_D(), "已经连接CTP", "\n`" + JSON.stringify([products_CZCE_Tbl, products_DCE_Tbl, products_SHFE_Tbl, products_other_Tbl]) + "`")
            Sleep(1000 * 60 * 5)
        } else {
            LogStatus(_D(), "未连接CTP ！")
            Sleep(1000)
        }
        Sleep(1000)
    }
}
```

查询结果将显示各个交易所的合约信息。

商品期货合约的命名规则如下：

前面的字母代表品种名称（合约代码短名），后面的数字代表合约到期日。

| 交易所 | 合约命名规则 |
| - | - |
| 上期 / 能源所： | 小写 + 4个数字 |
| 大商所： | 小写 + 4个数字 |
| 中金所： | 大写 + 4个数字 |
| 郑商所： | 大写 + 3个数字 |

##### 返回示例

打印```exchange.SetContractType("MA888")```函数返回的数据，可查看合约详细信息，示例如下：
```json
{
    "InstrumentName": "甲醇连续",
    "MinLimitOrderVolume": 1,
    "OpenDate": "20190116",
    "PositionType": 50,
    "LongMarginRatio": 0.06999999999999999,
    "DeliveryYear": 2020,
    "MaxMarketOrderVolume": 1000,
    "ExpireDate": "20200114",
    "PositionDateType": 50,
    "InstLifePhase": 49,
    "UnderlyingMultiple": 1,
    "CombinationType": 48,
    "InstrumentID": "MA001",
    "ExchangeInstID": "MA001",
    "ProductClass": 49,
    "MinMarketOrderVolume": 1,
    "VolumeMultiple": 10,
    "CreateDate": "20190116",
    "ShortMarginRatio": 0.06999999999999999,
    "UnderlyingInstrID": "",
    "ProductID": "MA",
    "PriceTick": 1,
    "StartDelivDate": "20200114",
    "EndDelivDate": "20200114",
    "ExchangeID": "CZCE",
    "MaxLimitOrderVolume": 1000,
    "MaxMarginSideAlgorithm": 48,
    "DeliveryMonth": 1,
    "IsTrading": 1,
    "StrikePrice": 0,
    "OptionsType": 0
}
```

See also: `exchange.GetContractType`

#### exchange.GetContractType

```
exchange.GetContractType()
```

获取`exchange`交易所对象当前设置的合约代码。

Returns (string): `exchange`交易所对象当前设置的合约代码。

设置螺纹钢主力连续合约后读取当前合约代码。

```javascript
function main () {
    // 鉴于此为测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断，在确认成功连接期货公司前置机后立即执行测试代码。股票证券交易无需使用 exchange.IO("status") 判断连接状态
    while(!exchange.IO("status")) {
        Sleep(1000)
    }

    Log(exchange.SetContractType("rb888"))
    Log(exchange.GetContractType())
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)

    Log(exchange.SetContractType("rb888"))
    Log(exchange.GetContractType())
```

```rust
fn main() {
    // 鉴于此为测试代码，未采用商品期货策略的通用架构，这里仅通过 exchange.IO("status") 函数判断，在确认成功连接期货公司前置机后立即执行测试代码。股票证券交易无需使用 exchange.IO("status") 判断连接状态
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }

    Log!(exchange.SetContractType("rb888"));
    Log!(exchange.GetContractType());
}
```

See also: `exchange.SetContractType`

#### StrDecode

```
StrDecode(gbkString)
```

商品期货CTP协议中的汉字采用GBK编码，可使用```StrDecode()```函数进行解码。

Parameters:

- `gbkString` (string, required): 需要解码的GBK编码字符串。

Returns (string): 解码后的字符串内容。

See also: `Encode`

### Threads

`ctx.subscribe`、`ctx.poll`是托管者提供的推送接口：```ctx.subscribe()```用于订阅合约行情或账户私有流（订单回报、成交回报），返回`Subscription`对象（一次订阅多个合约时返回订阅对象数组）；```ctx.poll()```用于取出推送事件。`ctx.order`、`ctx.cancel`分别用于下单和撤单，订单的后续状态变化和成交信息通过私有流推送；`ctx.submit`用于异步下单、撤单（支持批量），请求发出后立即返回，结果以应答事件的形式交给```ctx.poll()```，目前仅模拟交易账户支持。```JavaScript```、```Python```策略使用全局```ctx```对象，```Rust```策略使用```ctx```模块中的同名函数。订阅归属于调用它的线程：主线程和各个子线程分别订阅、分别取出事件，并且都可以下单。推送接口支持商品期货CTP，与```exchange.GetTicker()```等函数互不影响。

优宽量化交易平台在系统底层原生支持```JavaScript```策略的多线程功能，并实现了以下对象：

| 对象 | 说明 | 备注 |
| - | - | - |
| threading | 多线程全局对象 | 成员函数：```Thread```、```getThread```、```mainThread```等。 |
| Thread | 线程对象 | 成员函数：```peekMessage```、```postMessage```、```join```等。 |
| ThreadLock | 线程锁对象 | 成员函数：```acquire```、```release```。可作为线程执行函数的参数传入线程环境。 |
| ThreadEvent | 事件对象 | 成员函数：```set```、```clear```、```wait```、```isSet```。可作为线程执行函数的参数传入线程环境。 |
| ThreadCondition | 条件对象 | 成员函数：```notify```、```notifyAll```、```wait```、```acquire```、```release```。可作为线程执行函数的参数传入线程环境。 |
| ThreadDict | 字典对象 | 成员函数：```get```、```set```。可作为线程执行函数的参数传入线程环境。 |
| Server | 服务对象 | 由```threading.Serve()```返回。成员函数：```addr```、```close```、```stop```、```join```、```pending```。可作为线程执行函数的参数传入线程环境。 |

#### threading

全局多线程管理工具，提供了创建并发线程、线程锁、条件对象等功能。本章节介绍```threading```对象的成员函数。仅```JavaScript```语言策略支持该对象。

##### threading.Thread

```
Thread(func, ...args)
Thread(...items)
```

创建并发线程。

Parameters:

- `func` (function, required): 用于并发执行的函数（通过引用传递），支持传入匿名函数。```func```可接受多个参数，这些参数在并发执行时通过```...args```传入，因此```func```的参数列表需要与```...args```保持一致。
- `arg` (string / number / bool / object / array / function / any, optional): 回调执行时传递给```func```（即并发线程执行函数）的实际参数。参数```arg```可以有多个，```func```的参数列表需要与```...args```保持一致。
- `item` (array, required): 一个数组，包含待并发执行的函数引用及其参数。调用```Thread```函数时，可以传入多组参数```item```。

Returns (`Thread`对象): ```Thread```对象，用于管理所创建的并发线程、进行线程间通信等。

同时为一个自定义函数和一个匿名函数创建并发线程。

```javascript
function test1(a, b, c) {
    Log("test1:", a, b, c)
}

function main() {
    var t1 = threading.Thread(test1, 1, 2, 3)
    var t2 = threading.Thread(function (msg) {
        Log("msg:", msg)
    }, "Hello thread2")

    t1.join()
    t2.join()
}
```

使用```Thread(...items)```形式创建并发线程，并顺序执行多个函数。

```javascript
function test1(msg) {
    Log("msg:", msg)
    test2("Hello test2")
}

function main() {
    var t1 = threading.Thread(
        [function(a, b, c) {Log(a, b, c)}, 1, 2, 3],
        [test1, "Hello test1"],
        [`function test2(msg) {Log("msg:", msg)}`])

    t1.join()
}
```

支持将函数作为参数传入并发执行函数。

```javascript
function testFunc1(p) {
    Log("testFunc1 p:", p)
}

function main() {
    threading.Thread(function(pfn) {
        var threadName = threading.currentThread().name()
        var threadId = threading.currentThread().id()
        pfn(`in thread threadName: ${threadName}, threadId: ${threadId}`)
    }, testFunc1).join()
}
```

支持传入函数字符串，可动态导入外部库进行并发计算。

```javascript
function ml(input) {
    const net = new brain.NeuralNetwork()
    net.train([
        { input: [0, 0], output: [0] },
        { input: [0, 1], output: [1] },
        { input: [1, 0], output: [1] },
        { input: [1, 1], output: [0] },
    ])
    return net.run(input)
}

function main() {
    var ret = threading.Thread([ml, [1, 0]], [HttpQuery("https://unpkg.com/brain.js")]).join()

    // ret: {"id":1,"terminated":false,"elapsed":337636000,"ret":{"0":0.9339330196380615}}
    Log(ret)
}
```

传入```Thread()```函数用于并发执行的线程函数```func```运行在隔离环境中，因此无法直接引用线程外部的变量，否则会导致编译失败。同时，线程内不支持引用其他闭包函数。线程内部可以调用平台提供的所有API，但不能调用用户自定义的其他函数。

当线程执行完毕且未被持续引用时，系统底层会自动回收线程相关资源，无需显式调用```join()```函数来释放资源。如果因持续引用导致资源无法释放，当并发数量超过2000个时会报错：```InternalError: too many routine wait, max is 2000```。

支持回测系统和实盘环境。所有并发线程相关的函数在回测系统中仅用于代码兼容，实际不会真正并发执行线程，本章不再赘述。

线程函数中未捕获的异常会输出错误日志（```thread #线程Id exit abnormally 异常信息```）并停止整个策略：主线程随之中断，执行```onerror()```函数后以错误状态结束。线程内部可以使用```try...catch```自行处理异常，以避免策略停止。被```terminate()```终止的线程不视为异常。

See also: `getThread`, `mainThread`, `currentThread`, `Lock`,  `Condition`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.getThread

```
getThread(threadId)
```

根据指定的线程ID获取线程对象。

Parameters:

- `threadId` (number, required): 线程对象ID，通过指定该参数获取对应的线程对象。

Returns (`Thread`对象): 由参数threadId指定的```Thread```对象

通过```threadId```获取指定的线程对象。

```javascript
function main() {
    var t1 = threading.Thread(function () {
        // Thread 对象有方法：id()，用于获取线程的Id，可以查看文档对应Thread对象的章节
        var id = threading.currentThread().id()
        var thread1 = threading.getThread(id)

        Log("id:", id, ", thread1.id():", thread1.id())
        Log(`id == thread1.id():`, id == thread1.id())
    })
    t1.join()
}
```

支持回测系统、实盘环境。

如果目标线程已经执行完毕并被释放，则无法通过```threading.getThread(threadId)```获取该线程的线程对象。

See also: `Thread`, `mainThread`, `currentThread`, `Lock`,  `Condition`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.mainThread

```
mainThread()
```

获取主线程的线程对象，即策略中```main()```函数所在的线程。

Returns (`Thread`对象): 主线程的线程对象。

获取主线程的```Thread```对象，输出主线程的```threadId```。

```javascript
function main() {
    Log("主线程的threadId：", threading.mainThread().id())
}
```

在并发线程中获取主线程的线程对象。

```javascript
function test() {
    Log("test函数中输出主线程Id：", threading.mainThread().id())
}

function main() {
    var t1 = threading.Thread(test)
    t1.join()
}
```

支持回测系统、实盘环境。

See also: `getThread`, `Thread`, `currentThread`, `Lock`,  `Condition`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.currentThread

```
currentThread()
```

获取当前线程的线程对象。

Returns (`Thread`对象): 当前线程的线程对象。

获取当前线程的```Thread```对象，输出当前线程的```threadId```。

```javascript
function test() {
    Log("当前线程的Id：", threading.currentThread().id())
}

function main() {
    var t1 = threading.Thread(test)
    t1.join()
}
```

支持回测系统、实盘环境。

See also: `Thread`, `mainThread`, `Thread`, `Lock`,  `Condition`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.Lock

```
Lock()
```

创建线程锁对象。

Returns (`ThreadLock`对象): 线程锁对象。

两个并发线程访问共享资源。

```javascript
function consumer(productionQuantity, dict, lock) {
    for (var i = 0; i < productionQuantity; i++) {
        lock.acquire()
        var count = dict.get("count")
        Log("consumer:", count)
        Sleep(1000)
        lock.release()
    }
}

function producer(productionQuantity, dict, lock) {
    for (var i = 0; i < productionQuantity; i++) {
        lock.acquire()
        dict.set("count", i)
        Log("producer:", i)
        Sleep(1000)
        lock.release()
    }
}

function main() {
    var dict = threading.Dict()
    dict.set("count", -1)
    var lock = threading.Lock()
    var productionQuantity = 10
    var producerThread = threading.Thread(producer, productionQuantity, dict, lock)
    var consumerThread = threading.Thread(consumer, productionQuantity, dict, lock)

    consumerThread.join()
    producerThread.join()
}
```

支持回测系统、实盘环境。

See also: `getThread`, `mainThread`, `currentThread`, `Thread`,  `Condition`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.Condition

```
Condition()
```

创建条件变量对象，该对象在多线程并发环境中实现线程间的同步与通信。通过```Condition()```，线程可以在特定条件未满足时进入等待状态，直到其他线程发出条件满足的通知。

Returns (`ThreadCondition`对象): ```ThreadCondition```对象。

两个并发线程访问共享资源。

```javascript
function consumer(productionQuantity, dict, condition) {
    for (var i = 0; i < productionQuantity; i++) {
        condition.acquire()
        while (dict.get("array").length == 0) {
            condition.wait()
        }
        var arr = dict.get("array")
        var count = arr.shift()
        dict.set("array", arr)
        Log("consumer:", count, ", array:", arr)
        condition.release()
        Sleep(1000)
    }
}

function producer(productionQuantity, dict, condition) {
    for (var i = 0; i < productionQuantity; i++) {
        condition.acquire()
        var arr = dict.get("array")
        arr.push(i)
        dict.set("array", arr)
        Log("producer:", i, ", array:", arr)
        condition.notify()
        condition.release()
        Sleep(1000)
    }
}

function main() {
    var dict = threading.Dict()
    dict.set("array", [])
    var condition = threading.Condition()
    var productionQuantity = 10
    var producerThread = threading.Thread(producer, productionQuantity, dict, condition)
    var consumerThread = threading.Thread(consumer, productionQuantity, dict, condition)
    consumerThread.join()
    producerThread.join()
}
```

回测系统暂不支持此功能，仅提供接口定义。

See also: `getThread`, `mainThread`, `currentThread`, `Lock`,  `Thread`, `Event`, `Dict`, `pending`,  `eventLoop`

##### threading.Event

```
Event()
```

创建一个*线程事件*对象，该对象用于线程间的同步，允许一个线程等待另一个线程的通知或信号。

Returns (`ThreadEvent`对象): ```ThreadEvent```对象。

两个并发线程访问共享资源。

```javascript
function consumer(productionQuantity, dict, pEvent, cEvent) {
    for (var i = 0; i < productionQuantity; i++) {
        while (dict.get("array").length == 0) {
            pEvent.wait()
        }
        if (pEvent.isSet()) {
            pEvent.clear()
        }

        var arr = dict.get("array")
        var count = arr.shift()
        dict.set("array", arr)
        Log("consumer:", count, ", array:", arr)
        cEvent.set()
        Sleep(1000)
    }
}

function producer(productionQuantity, dict, pEvent, cEvent) {
    for (var i = 0; i < productionQuantity; i++) {
        while (dict.get("array").length != 0) {
            cEvent.wait()
        }
        if (cEvent.isSet()) {
            cEvent.clear()
        }

        var arr = dict.get("array")
        arr.push(i)
        dict.set("array", arr)
        Log("producer:", i, ", array:", arr)
        pEvent.set()
        Sleep(1000)
    }
}

function main() {
    var dict = threading.Dict()
    dict.set("array", [])
    var pEvent = threading.Event()
    var cEvent = threading.Event()
    var productionQuantity = 10
    var producerThread = threading.Thread(producer, productionQuantity, dict, pEvent, cEvent)
    var consumerThread = threading.Thread(consumer, productionQuantity, dict, pEvent, cEvent)

    consumerThread.join()
    producerThread.join()
}
```

支持回测系统、实盘环境。

See also: `getThread`, `mainThread`, `currentThread`, `Lock`,  `Condition`, `Thread`, `Dict`, `pending`,  `eventLoop`

##### threading.Dict

```
Dict()
```

创建一个字典对象，用于在并发线程间传递数据。

Returns (`ThreadDict`对象): ```ThreadDict```对象。

向并发线程执行函数传入普通对象，测试修改对象键值后是否会影响其他线程中的对象键值。

```javascript
function threadFun1(obj) {
    obj["age"] = 100
    while (true) {
        Log("threadFun1 obj:", obj)
        Sleep(5000)
    }
}

function threadFun2(obj) {
    while (true) {
        Log("threadFun2 obj:", obj)
        Sleep(5000)
    }
}

function main() {
    var obj = {"age": 10}
    var t1 = threading.Thread(threadFun1, obj)
    var t2 = threading.Thread(threadFun2, obj)
    t1.join()
    t2.join()
}
```

向并发线程执行函数传入```Dict()```函数创建的```ThreadDict```对象，测试修改对象键值后是否会影响其他线程中的对象键值。

```javascript
function threadFun1(threadDict) {
    threadDict.set("age", 100)
    while (true) {
        Log(`threadFun1 threadDict.get("age"):`, threadDict.get("age"))
        Sleep(5000)
    }
}

function threadFun2(threadDict) {
    while (true) {
        Log(`threadFun2 threadDict.get("age"):`, threadDict.get("age"))
        Sleep(5000)
    }
}

function main() {
    var threadDict = threading.Dict()
    threadDict.set("age", 10)
    var t1 = threading.Thread(threadFun1, threadDict)
    var t2 = threading.Thread(threadFun2, threadDict)

    t1.join()
    t2.join()
}
```

向并发线程函数传入普通对象时采用深拷贝方式传递，在并发线程中修改键值不会影响其他线程中的字典。

支持回测系统、实盘环境。

See also: `getThread`, `mainThread`, `currentThread`, `Lock`,  `Condition`, `Event`, `Thread`, `pending`,  `eventLoop`

##### threading.Serve

```
Serve(serveURI, handler)
Serve(serveURI, handler, ...args)
```

在策略进程内创建Http服务、TCP服务、Websocket服务（基于Http协议），返回`Server`对象。

Parameters:

- `serveURI` (string, required): 服务的协议、绑定地址、端口和可选设置，例如```http://0.0.0.0:8088?gzip=true```；协议前缀只支持```tcp://```和```http://```（Websocket、Https也写成```http://```），格式与可选设置见备注。
- `handler` (function, required): 路由处理函数（Http协议）、消息处理函数（TCP协议）、Stream处理函数（Websocket）。每个TCP连接、每个Http请求都在独立的线程中调用一次该函数。
参数```handler```传入的回调函数可以定义多个参数，第一个参数为ctx对象（上下文对象）。
- `arg` (string / number / bool / object / array / function / any, optional): 作为参数```handler```传入的**回调函数**的参数的实参，参数```arg```可能有多个，例如：
```javascript
threading.Serve("http://:8088", function(ctx, a, b, c) {
    Log(`ctx.host():`, ctx.host(), ", a=", a, ", b=", b, ", c=", c)
}, 1, 2, 3)
```
调用```Serve()```函数时传入的参数```1```, ```2```, ```3```对应传入回调函数的参数```a```, ```b```, ```c```。

Returns (`Server`对象): 返回`Server`对象。用```addr()```获取实际监听的IP地址、端口，例如：```127.0.0.1:8088```、```[::]:8089```；用```close()```、```stop()```关闭服务。

启动一个HTTP服务，按请求路径返回不同的数据。

```javascript
function main() {
    let httpServer = threading.Serve("http://:8088?gzip=true", function (ctx) {
        Log("http connect from: ", ctx.remoteAddr(), "->", ctx.localAddr())
        let path = ctx.path()
        if (path == "/") {
            ctx.write(JSON.stringify({
                path: ctx.path(),
                method: ctx.method(),
                headers: ctx.headers(),
                cookie: ctx.header("Cookie"),
                remote: ctx.remoteAddr(),
                query: ctx.rawQuery()
            }))
        } else if (path == "/tickers") {
            let ret = exchange.GetTickers()
            if (!ret) {
                ctx.setStatus(500)
                ctx.write(GetLastError())
            } else {
                ctx.write(JSON.stringify(ret))
            }
        } else if (path == "/wss") {
            if (ctx.upgrade("websocket")) { // upgrade to websocket
                while (true) {
                    let r = ctx.read(10)
                    if (r == "") {
                        break
                    } else if (r) {
                        if (r == "ticker") {
                            ctx.write(JSON.stringify(exchange.GetTicker()))
                        } else {
                            ctx.write("not support")
                        }
                    }
                }
                Log("websocket closed", ctx.remoteAddr())
            }
        } else {
            ctx.setStatus(404)
        }
    })
    let echoServer = threading.Serve("tcp://:8089", function (ctx) {
        Log("tcp connect from: ", ctx.remoteAddr(), "->", ctx.localAddr())
        while (true) {
            let d = ctx.read()
            if (!d) {
                break
            }
            ctx.write(d)
        }
        Log("connect closed")
    })
    Log("http serve on", httpServer.addr(), "tcp serve on", echoServer.addr())

    for (var i = 0; i < 5; i++) {
        if (i == 2) {
            // test Http
            var retHttp = HttpQuery("http://127.0.0.1:8088?num=123&limit=100", {"debug": true})
            Log("retHttp:", retHttp)
        } else if (i == 3) {
            // test TCP
            var tcpConn = Dial("tcp://127.0.0.1:8089")
            tcpConn.write("Hello TCP Server")
            var retTCP = tcpConn.read()
            Log("retTCP:", retTCP)
        } else if (i == 4) {
            // test Websocket
            var wsConn = Dial("ws://127.0.0.1:8088/wss|compress=gzip")
            wsConn.write("ticker")
            var retWS = wsConn.read(1000)
            Log("retWS:", retWS)
            // no depth
            wsConn.write("depth")
            retWS = wsConn.read(1000)
            Log("retWS:", retWS)
        }
        Sleep(1000)
    }
    httpServer.close()
    echoServer.close()
}
```

```python
# 不支持
```

- 该函数仅支持JavaScript语言策略。
- 处理函数与`Thread`创建的线程一样运行在隔离环境中，不能引用外部变量、闭包或自定义函数，需要的数据通过```...args```传入；可以调用平台所有的API函数。`ThreadDict`、`ThreadLock`等对象也可以作为参数传入，与其它线程共享数据。
- Http服务每个连接只处理一个请求，处理函数中```ctx.write()```写入的内容在函数返回后一次性发送。
- 每个服务同时执行的处理函数最多64个，超出时Http请求返回```503```，TCP连接直接断开。
- 策略停止时服务自动关闭；需要提前关闭时调用返回对象的```close()```或```stop()```。
- ```Websocket```服务基于Http协议实现，可以在path中设置一个路由分支，设计```Websocket```消息订阅/推送的实现代码，可以参考本节范例代码。
- 旧的全局函数```__Serve()```仍然可以使用，参数相同，返回值是监听地址字符串，相当于```threading.Serve(...).addr()```；新代码请使用```threading.Serve()```。

参数```handler```传入的回调处理函数接收一个```ctx```参数。```ctx```参数为一个上下文对象，用于获取数据和写入数据，有以下方法：
- ctx.proto()
  应用于Http/TCP协议，调用时返回协议名称。例如：```HTTP/1.1```、```tcp```。
- ctx.host()
  应用于Http协议，调用时返回主机信息：IP地址、端口。
- ctx.path()
  应用于Http协议，调用时返回请求路径。
- ctx.query(key)
  应用于Http协议，调用时返回请求中query查询中key对应的值。例如发送的请求为：```http://127.0.0.1:8088?num=123```，参数```handler```传入的回调处理函数中```ctx.query("num")```调用时返回```"123"```。
- ctx.rawQuery()
  应用于Http协议，调用时返回请求中的原始查询（Http请求的query）。
- ctx.headers()
  应用于Http协议，调用时返回请求中的请求头信息。
- ctx.header(key)
  应用于Http协议，调用时返回指定的请求头中的某个key对应的值。例如获取当前请求的headers中的```User-Agent```：```ctx.header("User-Agent")```。
- ctx.method()
  应用于Http协议，调用时返回请求方法，例如```GET```、```POST```等。
- ctx.body()
  应用于Http协议的POST请求，调用时返回请求的正文。
- ctx.setHeader(key, value)
  应用于Http协议，设置应答报文的请求头信息。
- ctx.setStatus(code)
  应用于Http协议，设置Http报文状态码，通常在路由分支最后设置Http状态码，默认为200。
- ctx.remoteAddr()
  应用于Http/TCP协议，调用时返回请求中的远程客户端地址、端口。
- ctx.localAddr()
  应用于Http/TCP协议，调用时返回服务本地地址、端口。
- ctx.upgrade("websocket")
  应用于基于Http协议的Websocket协议实现，切换```ctx```上下文对象为Websocket协议；切换成功返回布尔值（真），失败返回布尔值（假）。
- ctx.read(timeout_ms)
  应用于基于Http协议的Websocket协议实现/TCP协议，读取Websocket连接的数据，TCP连接的数据，普通Http协议中不支持使用该```read```方法；可以指定超时时间参数```timeout_ms```，单位毫秒。超时返回```null```，对方关闭连接返回空字符串```""```。
- ctx.write(s)
  应用于Http/TCP协议，用于写入字符串数据，可以使用```JSON.stringify()```编码JSON对象为字符串之后写入。对于```WebSocket```协议，可以使用该方法将编码后的字符串传递给客户端。

###### ```serveURI```格式

配置服务的协议、绑定地址、端口以及可选的设置，例如：```http://0.0.0.0:8088?gzip=true```，可以省略IP写成```http://:8088?gzip=true```（监听所有网卡）；端口写```0```时随机分配空闲端口，实际地址用返回对象的```addr()```获取。
- TCP协议
  ```serveURI```参数设置例如：```tcp://127.0.0.1:6666```。
- Http协议
  ```serveURI```参数设置例如：```http://127.0.0.1:6666```。Websocket服务也使用Http协议，在处理函数中调用```ctx.upgrade("websocket")```切换。

可以在```?```后面加入以下设置：
- ```gzip=true```：启用gzip压缩。
- ```tls=true```：启用TLS加密（Https、wss、TLS加密的TCP），必须同时用```cert_pem```和```cert_key_pem```传入PEM格式的证书和私钥（内容需要URL编码），例如：```http://:8443?tls=true&cert_pem=xxxx&cert_key_pem=xxxx```。协议前缀只支持```tcp://```和```http://```，Https服务写成```http://```加```tls=true```。

See also: `Server`, `Dial`, `HttpQuery`, `Thread`

##### threading.pending

```
pending()
```

获取当前策略程序中正在运行的并发线程数量。

Returns (number): 当前策略程序中正在运行的并发线程数量。

创建两个并发运行的线程，并在不同时间点调用```pending()```函数。

```javascript
function threadFun1() {
    Log("threadFun1")
    Sleep(3000)
}

function threadFun2() {
    for (var i = 0; i < 3; i++) {
        LogStatus(_D(), "print from threadFun2")
        Sleep(3000)
    }
}

function main() {
    Log(`begin -- threading.pending():`, threading.pending())

    var t1 = threading.Thread(threadFun1)
    var t2 = threading.Thread(threadFun2)
    Log(`after threading.Thread -- threading.pending():`, threading.pending())

    t1.join()
    t2.join()
    Log(`after thread.join -- threading.pending():`, threading.pending())
}
```

当策略```main()```函数开始运行时直接调用```pending()```函数将返回1，这是因为策略```main()```函数所在的主线程本身也被计入正在运行的线程中。

支持回测系统和实盘环境。

See also: `getThread`, `mainThread`, `currentThread`, `Lock`,  `Condition`, `Event`, `Dict`, `Thread`,  `eventLoop`

#### Thread

线程对象，可以通过```threading.Thread()```、```threading.getThread()```、```threading.mainThread()```、```threading.currentThread()```创建或返回。

##### Thread.peekMessage

```
peekMessage()
peekMessage(timeout)
```

从线程接收消息。

Parameters:

- `timeout` (number, optional): 超时设置，按照该参数设置的毫秒数阻塞等待并返回数据；若无数据且超时则返回空值。如果```timeout```设置为0或不传```timeout```参数，则一直阻塞等待，直到接收到通道中的数据。如果```timeout```设置为-1，则不阻塞并立即返回数据，无数据时返回空值。

Returns (string / number / bool / object / array / any): 当前线程对象关联的线程接收到的消息。

并发线程向主线程发送消息。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        for (var i = 0; i < 10; i++) {
            Log("thread1 postMessage():", i)
            threading.mainThread().postMessage(i)
            Sleep(500)
        }
    })

    while (true) {
        var msg = threading.currentThread().peekMessage()
        Log("main peekMessage():", msg)
        if (msg == 9) {
            break
        }
        Sleep(1000)
    }

    t1.join()
}
```

编写程序时需注意避免线程死锁问题。

See also: `postMessage`, `join`, `terminate`, `getData`, `setData`, `id`, `name`, `eventLoop`

##### Thread.postMessage

```
postMessage(msg)
```

向线程发送消息。

Parameters:

- `msg` (string / number / bool / object / array / function / any, required): 要发送的消息。

在并发线程中发送消息，使用```eventLoop()```接收消息通知。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        for (var i = 0; i < 10; i++) {
            Log("thread1 postMessage():", i)
            threading.mainThread().postMessage(i)
            Sleep(500)
        }
    })
    for (var i = 0; i < 10; i++) {
        var event = threading.mainThread().eventLoop()
        Log("main event:", event)
        Sleep(500)
    }
    t1.join()
}
```

支持发送函数。

```javascript
function main() {
    threading.mainThread().postMessage(function(msg) {
        Log("func from mainThread, msg:", msg)
    })

    threading.Thread(function() {
        var func = threading.mainThread().peekMessage()
        func("in " + threading.currentThread().name())
    }).join()
}
```

当线程的执行函数中调用```postMessage()```函数发送信号或数据时，会产生消息事件。可以使用```eventLoop()```函数接收消息通知。

每个线程的消息队列最多保存10240条消息、合计32MB，任一上限到达时丢弃最旧的消息并输出一条警告。接收消息的线程应及时调用```peekMessage()```取走消息。

See also: `peekMessage`, `join`, `terminate`, `getData`, `setData`, `id`, `name`, `eventLoop`

##### Thread.join

```
join()
join(timeout)
```

等待线程退出并回收系统资源。

Parameters:

- `timeout` (number, optional): 等待线程结束的超时时间，单位为毫秒。当```timeout```参数设置为0或不设置```timeout```参数时，```join()```函数会阻塞等待，直到线程执行结束。当```timeout```参数设置为-1时，```join()```函数会立即返回。

Returns (`ThreadRet`对象): `ThreadRet对象`包含执行结果的相关数据，包含以下属性：

- id: 线程ID。
- terminated: 线程是否被强制终止。
- elapsed: 线程的运行时间（纳秒）。
- ret: 线程函数的返回值。

测试```join()```函数超时并输出返回值。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        Log("Hello thread1")
        Sleep(5000)
    })

    var ret = t1.join(1000)
    Log("ret:", ret)   // ret: undefined

    ret = t1.join()
    Log("ret:", ret)   // ret: {"id":1,"terminated":false,"elapsed":5003252000}
}
```

```join()```函数超时时返回```undefined```。

See also: `peekMessage`, `postMessage`, `terminate`, `getData`, `setData`, `id`, `name`, `eventLoop`

##### Thread.terminate

```
terminate()
```

强制终止线程，释放该线程占用的硬件资源。

强制终止一个线程的执行。线程被强制终止后，日志中将不再输出该线程的内容。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        for (var i = 0; i < 10; i++) {
            Log("thread1 i:", i)
            Sleep(1000)
        }
    })

    Sleep(3000)
    t1.terminate()
    Log("after t1.terminate()")

    while (true) {
        LogStatus(_D())
        Sleep(1000)
    }
}
```

对于使用```terminate()```函数强制终止的线程，无法再使用```join()```函数等待其结束。

See also: `peekMessage`, `postMessage`, `join`, `getData`, `setData`, `id`, `name`, `eventLoop`

##### Thread.getData

```
getData()
getData(key)
```

访问线程环境中记录的变量。数据在线程未执行```join()```函数（等待退出成功）且未执行```terminate()```函数（强制终止线程）的情况下有效。

Parameters:

- `key` (string, required): 存储的键值对的键名。

Returns (string / number / bool / object / array / any): 当前线程环境中存储的键值对中```key```参数对应的键值。

在并发线程的环境中记录键名为```count```的值，然后在主线程中读取```count```的键值。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        for (var i = 0; i < 5; i++) {
            threading.currentThread().setData("count", i)
            Log(`setData("count"):`, i)
            Sleep(1000)
        }
    })
    for (var i = 0; i < 5; i++) {
        var count = threading.getThread(t1.id()).getData("count")
        Log(`getData("count"):`, count)
        Sleep(1000)
    }
    t1.join()
}
```

See also: `peekMessage`, `postMessage`, `join`, `terminate`, `setData`, `id`, `name`, `eventLoop`

##### Thread.setData

```
setData(key, value)
```

在线程环境中存储变量。

Parameters:

- `key` (string, required): 存储的键值对的键名。
- `value` (string / number / bool / object / array / function / any, required): 存储的键值对的键值。

在并发线程中设置键值对，在主线程中读取该键值对。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        threading.currentThread().setData("data", 100)
    })
    Sleep(1000)
    Log(`t1.getData("data"):`, t1.getData("data"))
    t1.join()
}
```

支持将函数作为键值传入。

```javascript
function main() {
    threading.mainThread().setData("func2", function(p) {
        Log("func2 p:", p)
    })

    var t1 = threading.Thread(function() {
        threading.currentThread().setData("func1", function(p) {
            Log("func1 p:", p)
        })

        var func2 = threading.mainThread().getData("func2")
        func2("test2")
    })

    Sleep(1000)
    var func1 = t1.getData("func1")
    func1("test1")
    t1.join()
}
```

数据在线程未执行```join()```函数（等待退出成功）且未执行```terminate()```函数（强制终止线程）的情况下有效。参数```value```的值必须是可序列化的变量。

See also: `peekMessage`, `postMessage`, `join`, `terminate`, `getData`, `id`, `name`, `eventLoop`

##### Thread.id

```
id()
```

返回当前多线程对象实例的```threadId```。

Returns (number): 当前线程的```threadId```。

创建一个并发线程，在主线程中输出该并发线程的```threadId```。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        threading.currentThread().setData("data", 100)
    })
    Log(`t1.id():`, t1.id())
    t1.join()
}
```

See also: `peekMessage`, `postMessage`, `join`, `terminate`, `getData`, `setData`, `name`, `eventLoop`

##### Thread.name

```
name()
```

返回当前多线程对象实例的名称。

Returns (string): 并发线程的名称。

创建一个并发运行的线程，在主线程中输出该并发线程的名称。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        threading.currentThread().setData("data", 100)
    })
    Log(`t1.name():`, t1.name())  // t1.name(): Thread-1
    t1.join()
}
```

See also: `peekMessage`, `postMessage`, `join`, `terminate`, `getData`, `setData`, `id`, `eventLoop`

##### Thread.eventLoop

```
eventLoop()
eventLoop(timeout)
```

监听当前线程接收到的事件。

Parameters:

- `timeout` (number, optional): 超时时间，单位为毫秒。若 ```timeout``` 设置为 0，则阻塞等待，直到有事件发生才返回；若大于 0，则表示等待事件的超时时间；若小于 0，则立即返回最近的事件。

Returns (object / 空值): 当前线程接收到的事件信息，详见`事件信息结构`。

并发执行 3 个线程，输出接收到的事件信息；当超时或立即返回时，输出为空值。

```javascript
function main() {
    var t1 = threading.Thread(function() {
        while (true) {
            var eventMsg = threading.currentThread().eventLoop()     // 阻塞等待
            // 2024-11-14 10:14:18 thread1 eventMsg: {"Seq":1,"Event":"thread","ThreadId":0,"Index":1,"Queue":0,"Nano":1731550458699947000}
            Log(_D(), "thread1 eventMsg:", eventMsg)
        }
    })

    var t2 = threading.Thread(function() {
        while (true) {
            var eventMsg = threading.currentThread().eventLoop(-1)   // 立即返回
            Log(_D(), "thread2 eventMsg:", eventMsg)
            Sleep(5000)
        }
    })

    var t3 = threading.Thread(function() {
        while (true) {
            var eventMsg = threading.currentThread().eventLoop(3000) // 设置3秒超时
            Log(_D(), "thread3 eventMsg:", eventMsg)
        }
    })

    t1.postMessage("Hello " + t1.name())
    t2.postMessage("Hello " + t2.name())
    t3.postMessage("Hello " + t3.name())
    t1.join()
    t2.join()
    t3.join()
}
```

```eventLoop()``` 函数的处理机制与全局函数 ```EventLoop()``` 一致。

See also: `peekMessage`, `postMessage`, `join`, `terminate`, `getData`, `setData`, `id`, `name`

#### ThreadLock

线程锁对象，用于多线程同步处理。

##### ThreadLock.acquire

```
acquire()
```

请求线程锁（加锁）。

示例请参考```threading.Lock()```章节的内容。

```acquire()```函数用于请求线程锁。当线程调用某个线程锁对象的```acquire()```函数时，它会尝试获取该锁。如果锁当前未被其他线程占用，调用线程将成功获得锁并继续执行。如果锁已被其他线程持有，调用```acquire()```的线程将被阻塞，直到锁被释放。

See also: `Lock`, `release`

##### ThreadLock.release

```
release()
```

释放线程锁（解锁）。

测试死锁场景

```javascript
function consumer(productionQuantity, dict, pLock, cLock) {
    for (var i = 0; i < productionQuantity; i++) {
        pLock.acquire()
        cLock.acquire()
        var arr = dict.get("array")
        var count = arr.shift()
        dict.set("array", arr)
        Log("consumer:", count, ", array:", arr)
        cLock.release()
        Sleep(1000)
        pLock.release()
    }
}

function producer(productionQuantity, dict, pLock, cLock) {
    for (var i = 0; i < productionQuantity; i++) {
        cLock.acquire()   // cLock.acquire() 放在 pLock.acquire() 后不会产生死锁
        pLock.acquire()
        var arr = dict.get("array")
        arr.push(i)
        dict.set("array", arr)
        Log("producer:", i, ", array:", arr)
        pLock.release()
        Sleep(1000)
        cLock.release()
    }
}

function main() {
    var dict = threading.Dict()
    dict.set("array", [])
    var pLock = threading.Lock()
    var cLock = threading.Lock()
    var productionQuantity = 10
    var producerThread = threading.Thread(producer, productionQuantity, dict, pLock, cLock)
    var consumerThread = threading.Thread(consumer, productionQuantity, dict, pLock, cLock)

    consumerThread.join()
    producerThread.join()
}
```

需要注意，线程锁使用不当可能导致死锁。

See also: `Lock`, `acquire`

#### ThreadEvent

事件对象，用于多线程间的事件通知和信号传递。

##### ThreadEvent.set

```
set()
```

触发事件（设置信号）。

请参考```threading.Event()```章节中的示例。

如果信号已经通过```set()```设置，则不能重复设置，需要先清除信号后才能重新设置。

See also: `clear`, `wait`, `isSet`

##### ThreadEvent.clear

```
clear()
```

清除信号。

请参考```threading.Event()```章节中的示例。

See also: `set`, `wait`, `isSet`

##### ThreadEvent.wait

```
wait()
wait(timeout)
```

设置事件（信号）等待，在事件（信号）被设置之前会阻塞；支持设置超时参数。

Parameters:

- `timeout` (number, optional): 等待超时时间，单位为毫秒。

Returns (bool): 返回是否超时，如果发生超时则返回真值。

测试```wait()```函数的返回值。

```javascript
function main() {
    var event = threading.Event()
    var t1 = threading.Thread(function(event) {
        var ret = event.wait(100)
        Log(`event.wait(100):`, ret)
        ret = event.wait()
        Log(`event.wait():`, ret)
    }, event)

    Sleep(1000)
    event.set()
    t1.join()
}
```

See also: `set`, `clear`, `isSet`

##### ThreadEvent.isSet

```
isSet()
```

判断事件（信号）是否已被设置。

Returns (bool): 事件（信号）的设置状态；如果事件（信号）已被设置，则返回真值。

请参考```threading.Event()```章节中的示例。

See also: `set`, `clear`, `wait`

#### ThreadCondition

条件变量对象，用于实现多线程间的同步与通信。

##### ThreadCondition.notify

```
notify()
```

唤醒一个正在等待的线程（如果存在）。只有调用了```wait()```方法的线程才能被唤醒。

使用```notify()```函数唤醒等待中的线程。

```javascript
function consumer(dict, condition) {
    while (true) {
        condition.acquire()
        while (dict.get("array").length == 0) {
            Log(threading.currentThread().name(), "wait()...", ", array:", dict.get("array"))
            condition.wait()
        }
        var arr = dict.get("array")
        var num = arr.shift()
        Log(threading.currentThread().name(), ", num:", num, ", array:", arr, "#FF0000")
        dict.set("array", arr)
        Sleep(1000)
        condition.release()
    }
}

function main() {
    var condition = threading.Condition()
    var dict = threading.Dict()
    dict.set("array", [])
    var t1 = threading.Thread(consumer, dict, condition)
    var t2 = threading.Thread(consumer, dict, condition)
    var t3 = threading.Thread(consumer, dict, condition)
    Sleep(1000)
    var i = 0
    while (true) {
        condition.acquire()
        var msg = ""
        var arr = dict.get("array")
        var randomNum = Math.floor(Math.random() * 5) + 1
        if (arr.length >= 3) {
            condition.notifyAll()
            msg = "notifyAll"
        } else {
            arr.push(i)
            dict.set("array", arr)
            if (randomNum > 3 && arr.length > 0) {
                condition.notify()
                msg = "notify"
            } else {
                msg = "pass"
            }
            i++
        }

        Log(_D(), "randomNum:", randomNum, ", array:", arr, ", msg:", msg)
        condition.release()
        Sleep(1000)
    }
}
```

```notify()```函数会唤醒等待队列中的一个线程。

```notify()```函数唤醒线程时，该线程会重新获取线程锁。

See also: `notifyAll`, `wait`, `acquire`, `release`

##### ThreadCondition.notifyAll

```
notifyAll()
```

唤醒所有正在等待的线程。

示例请参考```ThreadCondition.notify()```章节的内容。

```notifyAll()```函数会逐个唤醒所有处于等待状态的线程，被唤醒的线程将重新尝试获取线程锁。

See also: `notify`, `wait`, `acquire`, `release`

##### ThreadCondition.wait

```
wait()
```

在特定条件下使线程进入等待状态。

示例请参考```ThreadCondition.notify()```章节的内容。

```wait()```函数会释放线程锁，当线程被唤醒时会重新获取线程锁。

See also: `notify`, `notifyAll`, `acquire`, `release`

##### ThreadCondition.acquire

```
acquire()
```

请求线程锁（加锁）。

示例请参考```ThreadCondition.notify()```章节的内容。

在调用```wait()```之前必须先请求当前条件对象的线程锁（加锁）。

See also: `notify`, `notifyAll`, `wait`, `release`

##### ThreadCondition.release

```
release()
```

释放线程锁（解锁）。

示例请参考```ThreadCondition.notify()```章节的内容。

在调用```wait()```之后需要释放当前条件对象的线程锁（解锁）。

See also: `notify`, `notifyAll`, `wait`, `acquire`

#### ThreadDict

线程安全的字典对象，用于在多线程环境中进行数据共享。

##### ThreadDict.get

```
get(key)
```

获取字典对象中记录的键值。

Parameters:

- `key` (string, required): 要获取的键名。

Returns (string / number / bool / object / array / any): 参数```key```指定的键对应的值。

使用事件对象通知线程读取和修改数据。

```javascript
function main() {
    var event = threading.Event()
    var dict = threading.Dict()
    dict.set("data", 100)

    var t1 = threading.Thread(function(dict, event) {
        Log(`thread1, dict.get("data"):`, dict.get("data"))

        event.set()
        event.clear()

        event.wait()
        Log(`after main change data, thread1 dict.get("data"):`, dict.get("data"))

        dict.set("data", 0)
    }, dict, event)

    event.wait()

    dict.set("data", 99)

    event.set()
    event.clear()

    t1.join()
    Log(`main thread, dict.get("data"):`, dict.get("data"))
}
```

See also: `set`

##### ThreadDict.set

```
set(key, value)
```

设置键值对。

Parameters:

- `key` (string, required): 需要设置的键名。
- `value` (string / number / bool / object / array / function / any, required): 需要设置的键值。

支持将函数作为键值传入。

```javascript
function main() {
    var dict1 = threading.Dict()
    dict1.set("func1", function(p) {
        Log("func1 p:", p)
    })

    threading.Thread(function(dict1) {
        var func1 = dict1.get("func1")
        func1("test")
    }, dict1).join()
}
```

See also: `get`

#### Server

由`threading.Serve()`返回的服务对象，代表一个正在运行的服务。可以作为线程执行函数的参数传入其它线程，在其它线程中查询或关闭服务。

##### Server.addr

```
addr()
```

返回服务实际监听的地址和端口。

Returns (string): 监听地址，例如```127.0.0.1:8088```、```[::]:8089```。端口写```0```时返回系统分配的端口。

启动HTTP服务，观察请求处理状态后关闭服务。

```javascript
function main() {
    // 端口写 0 表示随机分配空闲端口，实际地址用 addr() 获取
    var server = threading.Serve("http://127.0.0.1:0", function (ctx) {
        Sleep(1000)
        ctx.write("done")
    })
    Log("listen on", server.addr())

    // 在另一个线程里发起请求，主线程观察服务状态
    threading.Thread(function (addr) {
        Log("response:", HttpQuery("http://" + addr + "/"))
    }, server.addr())
    Sleep(200)
    Log("pending:", server.pending())  // 1：有一个请求正在处理

    server.close()                      // 不再接收新连接，正在处理的请求继续执行
    Log("idle:", server.join(5000))     // true：服务已关闭且请求都处理完了
}
```

See also: `close`, `stop`, `join`, `pending`, `Serve`

##### Server.close

```
close()
```

停止接收新连接，正在执行的处理函数继续执行完（优雅关闭）。

启动HTTP服务，观察请求处理状态后关闭服务。

```javascript
function main() {
    // 端口写 0 表示随机分配空闲端口，实际地址用 addr() 获取
    var server = threading.Serve("http://127.0.0.1:0", function (ctx) {
        Sleep(1000)
        ctx.write("done")
    })
    Log("listen on", server.addr())

    // 在另一个线程里发起请求，主线程观察服务状态
    threading.Thread(function (addr) {
        Log("response:", HttpQuery("http://" + addr + "/"))
    }, server.addr())
    Sleep(200)
    Log("pending:", server.pending())  // 1：有一个请求正在处理

    server.close()                      // 不再接收新连接，正在处理的请求继续执行
    Log("idle:", server.join(5000))     // true：服务已关闭且请求都处理完了
}
```

重复调用没有影响。需要等待正在执行的处理函数结束时，接着调用```join()```。

See also: `addr`, `stop`, `join`, `pending`, `Serve`

##### Server.stop

```
stop()
```

先关闭服务（同```close()```），再强制结束所有正在执行的处理函数线程。

启动HTTP服务，观察请求处理状态后关闭服务。

```javascript
function main() {
    // 端口写 0 表示随机分配空闲端口，实际地址用 addr() 获取
    var server = threading.Serve("http://127.0.0.1:0", function (ctx) {
        Sleep(1000)
        ctx.write("done")
    })
    Log("listen on", server.addr())

    // 在另一个线程里发起请求，主线程观察服务状态
    threading.Thread(function (addr) {
        Log("response:", HttpQuery("http://" + addr + "/"))
    }, server.addr())
    Sleep(200)
    Log("pending:", server.pending())  // 1：有一个请求正在处理

    server.close()                      // 不再接收新连接，正在处理的请求继续执行
    Log("idle:", server.join(5000))     // true：服务已关闭且请求都处理完了
}
```

强制结束的效果与`terminate`相同，处理函数中未发送的应答会丢失。

See also: `addr`, `close`, `join`, `pending`, `Serve`

##### Server.join

```
join()
join(timeout)
```

等待服务关闭且所有处理函数执行完毕。

Parameters:

- `timeout` (number, optional): 等待的超时时间，单位毫秒。省略或者为```0```时一直等待（策略停止时返回）。

Returns (bool): 服务已关闭且没有正在执行的处理函数时返回```true```，超时返回```false```。

启动HTTP服务，观察请求处理状态后关闭服务。

```javascript
function main() {
    // 端口写 0 表示随机分配空闲端口，实际地址用 addr() 获取
    var server = threading.Serve("http://127.0.0.1:0", function (ctx) {
        Sleep(1000)
        ctx.write("done")
    })
    Log("listen on", server.addr())

    // 在另一个线程里发起请求，主线程观察服务状态
    threading.Thread(function (addr) {
        Log("response:", HttpQuery("http://" + addr + "/"))
    }, server.addr())
    Sleep(200)
    Log("pending:", server.pending())  // 1：有一个请求正在处理

    server.close()                      // 不再接收新连接，正在处理的请求继续执行
    Log("idle:", server.join(5000))     // true：服务已关闭且请求都处理完了
}
```

服务没有关闭时```join()```会一直等到它被关闭，通常先调用```close()```再调用```join()```。

See also: `addr`, `close`, `stop`, `pending`, `Serve`

##### Server.pending

```
pending()
```

返回当前正在执行的处理函数数量，即正在处理的连接或请求数。

Returns (number): 正在执行的处理函数数量。

启动HTTP服务，观察请求处理状态后关闭服务。

```javascript
function main() {
    // 端口写 0 表示随机分配空闲端口，实际地址用 addr() 获取
    var server = threading.Serve("http://127.0.0.1:0", function (ctx) {
        Sleep(1000)
        ctx.write("done")
    })
    Log("listen on", server.addr())

    // 在另一个线程里发起请求，主线程观察服务状态
    threading.Thread(function (addr) {
        Log("response:", HttpQuery("http://" + addr + "/"))
    }, server.addr())
    Sleep(200)
    Log("pending:", server.pending())  // 1：有一个请求正在处理

    server.close()                      // 不再接收新连接，正在处理的请求继续执行
    Log("idle:", server.join(5000))     // true：服务已关闭且请求都处理完了
}
```

See also: `addr`, `close`, `stop`, `join`, `Serve`

#### ctx.subscribe

```
ctx.subscribe(ex, options)
```

订阅推送数据（合约行情或账户私有数据流），返回`Subscription`对象。可订阅单个合约的ticker、最优买卖价、订单簿、逐笔成交和K线，也可订阅整个账户的订单回报、成交回报、持仓和资金；```symbol```传入数组时可一次订阅多个合约，并返回订阅对象数组。事件通过`ctx.poll`取出，再按事件的```channel```分别处理。订阅归属于调用它的线程，主线程和```threading.Thread()```创建的线程均可订阅。

Parameters:

- `ex` (object / number, required): 要订阅的账户。可传入交易所对象（```exchange```、```exchanges[1]```等），也可传入该账户在```exchanges```数组中的下标（```0```即```exchanges[0]```，也可传入数字字符串```"0"```）。不支持传入账户标签。
- `options` (object, required): 订阅选项```{channel, symbol, depth, interval, mode, buffer, group, raw}```。仅支持这一种写法，合约也在此处指定；```symbol```传入数组时为批量订阅。各字段说明见下文。

Returns (`Subscription`对象 / `Subscription`数组): 订阅对象，包含属性```id```（事件流ID，即该路订阅所产生事件的```ev.stream```）、```ex```、```channel```、```symbol```、```depth```、```interval```、```group```，以及方法```book()```、```positions()```、```balances()```、```unsubscribe()```。订阅对象可直接传给```ctx.poll()```，只获取该路订阅的事件。```options.symbol```为数组时，返回与其顺序一致的订阅对象数组。

连接CTP后设置合约，以交易所对象订阅当前合约的ticker行情和五档订单簿，同时订阅账户私有流，并按```channel```分别处理各类事件。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    exchange.SetContractType("rb888")
    // 第一个参数传入交易所对象；行情频道未指定symbol时，使用该交易所对象当前设置的合约
    var tk = ctx.subscribe(exchange, {channel: "ticker"})
    var book = ctx.subscribe(exchange, {channel: "depth", depth: 5})
    // 私有流不指定symbol，覆盖整个账户：订单回报、成交回报、持仓和资金均通过这一路推送
    var acct = ctx.subscribe(exchange, {channel: "private"})
    Log("subscribed:", JSON.stringify(tk), JSON.stringify(book), JSON.stringify(acct))
    while (true) {
        var ev = ctx.poll([], 1000)    // []表示本线程订阅的全部事件流，最多等待1秒
        if (!ev) {
            continue
        }
        if (ev.type === "status") {    // 网关状态、初始化状态事件需优先判断，其channel可能与数据事件相同
            if (ev.kind === "status" && ev.channel === "private") {
                Log("account snapshot ready:", ev.status.prefillStatus === 1, ev.status.message)
            }
            continue
        }
        if (ev.channel === "ticker") {
            Log("ticker", ev.symbol, "bid:", ev.ticker.bid, "ask:", ev.ticker.ask, "last:", ev.ticker.last)
        } else if (ev.channel === "depth") {
            var b = book.book(1)       // 与ev.book(1)读取的是同一份订单簿
            if (b.bids.length > 0 && b.asks.length > 0) {
                Log("bid1:", b.bids[0][0], "ask1:", b.asks[0][0])
            }
        } else if (ev.channel === "fills") {
            Log("fill", ev.fill.orderId, ev.fill.side, ev.fill.px, ev.fill.qty)
        } else if (ev.channel === "orders") {
            Log("order", ev.order.id, ev.order.state, "filled:", ev.order.filledQty, "/", ev.order.qty)
        }
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    # 第一个参数传入交易所对象；行情频道未指定symbol时，使用该交易所对象当前设置的合约
    tk = ctx.subscribe(exchange, {"channel": "ticker"})
    book = ctx.subscribe(exchange, {"channel": "depth", "depth": 5})
    # 私有流不指定symbol，覆盖整个账户：订单回报、成交回报、持仓和资金均通过这一路推送
    acct = ctx.subscribe(exchange, {"channel": "private"})
    Log("subscribed:", tk.info(), book.info(), acct.info())
    while True:
        ev = ctx.poll([], 1000)        # []表示本线程订阅的全部事件流，最多等待1秒
        if ev is None:
            continue
        if ev.type == "status":        # 网关状态、初始化状态事件需优先判断
            if ev.kind == "status" and ev.channel == "private":
                Log("account snapshot ready:", ev.status.prefillStatus == 1, ev.status.message)
            continue
        if ev.channel == "ticker":
            Log("ticker", ev.symbol, "bid:", ev.ticker.bid, "ask:", ev.ticker.ask, "last:", ev.ticker.last)
        elif ev.channel == "depth":
            b = book.book(1)           # 与ev.book(1)读取的是同一份订单簿
            if b["bids"] and b["asks"]:
                Log("bid1:", b["bids"][0][0], "ask1:", b["asks"][0][0])
        elif ev.channel == "fills":
            Log("fill", ev.fill.orderId, ev.fill.side, ev.fill.px, ev.fill.qty)
        elif ev.channel == "orders":
            Log("order", ev.order.id, ev.order.state, "filled:", ev.order.filledQty, "/", ev.order.qty)
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    Log!(exchange.SetContractType("rb888"));
    // 交易所对象作为第一个参数：行情频道未指定symbol时，使用其当前设置的合约
    let book = ctx::subscribe(exchange, ctx::SubOpts::depth(5)).unwrap();
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    loop {
        match ctx::poll(&[], Some(1000)) {
            ctx::Polled::Event(ev) => match ev.channel() {
                "depth" => {
                    if let Ok(b) = book.book(1) {
                        if !b.bids.is_empty() && !b.asks.is_empty() {
                            Log!("bid1:", b.bids[0].0, "ask1:", b.asks[0].0);
                        }
                    }
                }
                "fills" => {
                    if let Some(f) = ev.fill() {
                        Log!("fill", f.order_id, f.side, f.px, f.qty);
                    }
                }
                "positions" | "balance" => {
                    Log!("positions:", format!("{:?}", acct.positions()));
                }
                channel => Log!("event:", channel, "kind:", ev.kind_str()),
            },
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

批量订阅三个合约的成交数据：返回订阅对象数组，可将整个数组直接传给```ctx.poll()```；统计1分钟内各合约的成交事件数后，一次性全部退订。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    // symbol传入数组时，返回与其顺序一致的订阅对象数组；只要有一个合约不合法，整批均不订阅
    var symbols = ["rb2705", "hc2705", "i2705"]
    var subs = ctx.subscribe(exchange, {channel: "trade", symbol: symbols})
    subs.forEach(function(s) {
        Log(s.symbol, "stream:", s.id)
    })
    var count = {}
    var t0 = Date.now()
    while (Date.now() - t0 < 60000) {
        var ev = ctx.poll(subs, 1000)    // 数组可直接传给ctx.poll
        if (!ev) {
            continue
        }
        if (ev.kind === "status" && ev.status.prefillStatus === 2) {
            Log("subscription failed:", ev.symbol, ev.status.message)   // 仅该路订阅失败
        } else if (ev.kind === "trade") {
            count[ev.symbol] = (count[ev.symbol] || 0) + 1
        }
    }
    Log("trade events in 60 seconds:", count)
    subs.unsubscribe()                   // 一次性退订全部订阅
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    # symbol传入列表时，返回顺序一致的SubscriptionList；只要有一个合约不合法，整批均不订阅
    symbols = ["rb2705", "hc2705", "i2705"]
    subs = ctx.subscribe(exchange, {"channel": "trade", "symbol": symbols})
    for s in subs:
        Log(s.symbol, "stream:", s.id)
    count = {}
    t0 = time.time()
    while time.time() - t0 < 60:
        ev = ctx.poll(subs, 1000)          # SubscriptionList可直接传给ctx.poll
        if ev is None:
            continue
        if ev.kind == "status" and ev.status.prefillStatus == 2:
            Log("subscription failed:", ev.symbol, ev.status.message)
        elif ev.kind == "trade":
            count[ev.symbol] = count.get(ev.symbol, 0) + 1
    Log("trade events in 60 seconds:", count)
    subs.unsubscribe()                     # 一次性退订全部订阅
```

```rust
use sdk::ctx::{EventExt, Kind};
use std::collections::HashMap;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let symbols = ["rb2705", "hc2705" , "i2705"];
    // 返回与symbols顺序一致的句柄；只要有一个合约不合法，整批返回Err
    let subs = ctx::subscribe_many(exchange, ctx::SubOpts::trade(), &symbols).unwrap();
    let ids: Vec<u32> = subs.iter().map(|s| s.id()).collect();
    let mut count: HashMap<u32, u64> = HashMap::new();
    let t0 = Unix();
    while Unix() - t0 < 60 {
        match ctx::poll(&ids, Some(1000)) {
            ctx::Polled::Event(ev) if ev.event_kind() == Kind::Trade => {
                *count.entry(ev.stream()).or_insert(0) += 1;
            }
            ctx::Polled::Stopped => return,
            _ => {}
        }
    }
    for (s, symbol) in subs.iter().zip(symbols) {
        Log!(symbol, "trade events in 60 seconds:", count.get(&s.id()).copied().unwrap_or(0));
        s.unsubscribe().unwrap();
    }
}
```

在线程中订阅：子线程自行订阅两个合约的订单簿，相关事件仅投递给该线程；主线程订阅自己的ticker，两者互不干扰。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var t = threading.Thread(function(symbols, ms) {
        // 在线程中订阅，这两路订阅的事件仅投递给本线程
        var subs = ctx.subscribe(0, {channel: "depth", symbol: symbols, depth: 5})
        var n = 0
        var t0 = Date.now()
        while (Date.now() - t0 < ms) {
            var ev = ctx.poll([], 1000)          // 仅获取本线程订阅的事件
            if (ev && ev.kind === "depth") {
                var b = ev.book(1)
                if (b.bids.length > 0 && b.asks.length > 0) {
                    Log("thread", ev.symbol, "bid1:", b.bids[0][0], "ask1:", b.asks[0][0])
                }
                n++
            }
        }
        subs.unsubscribe()                       // 只能在发起订阅的线程中退订
        return n
    }, ["hc2705", "MA705"], 30000)

    var tk = ctx.subscribe(0, {channel: "ticker", symbol: "rb2705"})
    var t0 = Date.now()
    while (Date.now() - t0 < 30000) {
        var ev = ctx.poll([], 1000)              // 获取不到子线程订阅的深度事件
        if (ev && ev.kind === "ticker") {
            Log("main", ev.symbol, "last:", ev.ticker.last)
        }
    }
    tk.unsubscribe()
    Log("depth updates in the thread:", t.join().ret)
}
```

```python
import threading
import time

def depth_worker(symbols, seconds):
    # 在线程中订阅，这两路订阅的事件仅投递给本线程
    subs = ctx.subscribe(0, {"channel": "depth", "symbol": symbols, "depth": 5})
    t0 = time.time()
    while time.time() - t0 < seconds:
        ev = ctx.poll([], 1000)              # 仅获取本线程订阅的事件
        if ev is not None and ev.kind == "depth":
            b = ev.book(1)
            if b["bids"] and b["asks"]:
                Log("thread", ev.symbol, "bid1:", b["bids"][0][0], "ask1:", b["asks"][0][0])
    subs.unsubscribe()                       # 线程退出时也会自动退订

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    t = threading.Thread(target=depth_worker, args=(["hc2705", "MA705"], 30))
    t.start()
    tk = ctx.subscribe(0, {"channel": "ticker", "symbol": "rb2705"})
    t0 = time.time()
    while time.time() - t0 < 30:
        ev = ctx.poll([], 1000)              # 获取不到子线程订阅的深度事件
        if ev is not None and ev.kind == "ticker":
            Log("main", ev.symbol, "last:", ev.ticker.last)
    tk.unsubscribe()
    t.join()
```

```rust
use sdk::ctx::{EventExt, Kind};

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let worker = std::thread::spawn(|| {
        // 在线程中订阅，这两路订阅的事件仅投递给本线程
        let symbols = ["hc2705", "MA705"];
        let subs = ctx::subscribe_many(0u16, ctx::SubOpts::depth(5), &symbols).unwrap();
        let mut n = 0u64;
        let t0 = Unix();
        while Unix() - t0 < 30 {
            match ctx::poll(&[], Some(1000)) {           // 仅获取本线程订阅的事件
                ctx::Polled::Event(ev) if ev.event_kind() == Kind::Depth => n += 1,
                ctx::Polled::Stopped => break,
                _ => {}
            }
        }
        for s in subs {
            let _ = s.unsubscribe();                     // 只能在发起订阅的线程中退订
        }
        n
    });
    let tk = ctx::subscribe(0u16, ctx::SubOpts::ticker().symbol("rb2705")).unwrap();
    let t0 = Unix();
    while Unix() - t0 < 30 {
        match ctx::poll(&[tk.id()], Some(1000)) {
            ctx::Polled::Event(ev) => Log!("main ticker event, seq:", ev.seq),
            ctx::Polled::Stopped => return,
            _ => {}
        }
    }
    let _ = tk.unsubscribe();
    Log!("depth updates in the thread:", worker.join().unwrap_or(0));
}
```

同一路订阅共享同一个事件流：两个订阅对象的```id```相同，其中一个退订后，另一个仍能继续收到事件。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var a = ctx.subscribe(0, {channel: "trade", symbol: "rb2705"})
    var b = ctx.subscribe(0, {channel: "trade", symbol: "rb2705"})
    var c = ctx.subscribe(0, {channel: "ticker", symbol: "rb2705"})
    Log("a.id:", a.id, "b.id:", b.id, "c.id:", c.id)   // a.id与b.id相同，c.id不同

    a.unsubscribe()    // 仍有b的引用，这一路成交推送不会中断
    var n = 0
    while (n < 10) {
        var ev = ctx.poll(b, 5000)
        if (!ev) {
            Log("no trade in 5 seconds")
            continue
        }
        if (ev.kind === "trade") {
            Log("trade", ev.trade.tradeId, ev.trade.side, ev.trade.px, ev.trade.qty)
            n++
        }
    }
    b.unsubscribe()    // b是最后一个引用，此时才真正退订
    c.unsubscribe()
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    a = ctx.subscribe(0, {"channel": "trade", "symbol": "rb2705"})
    b = ctx.subscribe(0, {"channel": "trade", "symbol": "rb2705"})
    c = ctx.subscribe(0, {"channel": "ticker", "symbol": "rb2705"})
    Log("a.id:", a.id, "b.id:", b.id, "c.id:", c.id)   # a.id与b.id相同，c.id不同

    a.unsubscribe()    # 仍有b的引用，这一路成交推送不会中断
    n = 0
    while n < 10:
        ev = ctx.poll(b, 5000)
        if ev is None:
            Log("no trade in 5 seconds")
            continue
        if ev.kind == "trade":
            Log("trade", ev.trade.tradeId, ev.trade.side, ev.trade.px, ev.trade.qty)
            n += 1
    b.unsubscribe()    # b是最后一个引用，此时才真正退订
    c.unsubscribe()
```

处理被拒绝的订阅：商品期货CTP不支持全市场```tickers```频道，此时订阅调用不会抛出异常，失败原因会通过该路订阅自身的事件流上报。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var all = ctx.subscribe(exchange, {channel: "tickers"})
    while (true) {
        var ev = ctx.poll(all, 3000)
        if (!ev) {
            continue
        }
        if (ev.kind === "status" && ev.status.prefillStatus === 2) {
            Log("tickers subscription failed:", ev.status.message)   // unsupported channel: tickers ...
            break
        }
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    all_tickers = ctx.subscribe(exchange, {"channel": "tickers"})
    while True:
        ev = ctx.poll(all_tickers, 3000)
        if ev is None:
            continue
        if ev.kind == "status" and ev.status.prefillStatus == 2:
            Log("tickers subscription failed:", ev.status.message)  # unsupported channel: tickers ...
            break
```

深度档数：订阅五档订单簿，并用```book(3)```读取前3档；在该路订阅上请求其他档数会收到表示失败的状态事件，档数超过```255```时则直接抛出异常。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var d5 = ctx.subscribe(0, {channel: "depth", symbol: "rb2705", depth: 5})
    var d3 = ctx.subscribe(0, {channel: "depth", symbol: "rb2705", depth: 3})     // CTP仅支持五档，将收到失败的状态事件
    try {
        ctx.subscribe(0, {channel: "depth", symbol: "rb2705", depth: 300})        // 超过255档，直接抛出异常
    } catch (e) {
        Log("depth 300 rejected:", String(e))
    }
    var n = 0
    while (n < 10) {
        var ev = ctx.poll([d5, d3], 3000)
        if (!ev) {
            continue
        }
        if (ev.kind === "status" && ev.status.prefillStatus === 2) {
            Log("depth subscription failed:", ev.status.message)
        } else if (ev.kind === "depth" && ev.stream === d5.id) {
            var b = ev.book(3)         // 仅读取前3档
            Log("levels:", b.bids.length, b.asks.length)
            n++
        }
    }
    d5.unsubscribe()
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    d5 = ctx.subscribe(0, {"channel": "depth", "symbol": "rb2705", "depth": 5})
    d3 = ctx.subscribe(0, {"channel": "depth", "symbol": "rb2705", "depth": 3})    # CTP仅支持五档，将收到失败的状态事件
    try:
        ctx.subscribe(0, {"channel": "depth", "symbol": "rb2705", "depth": 300})   # 超过255档，直接抛出异常
    except Exception as e:
        Log("depth 300 rejected:", e)
    n = 0
    while n < 10:
        ev = ctx.poll([d5, d3], 3000)
        if ev is None:
            continue
        if ev.kind == "status" and ev.status.prefillStatus == 2:
            Log("depth subscription failed:", ev.status.message)
        elif ev.kind == "depth" and ev.stream == d5.id:
            b = ev.book(3)             # 仅读取前3档
            Log("levels:", len(b["bids"]), len(b["asks"]))
            n += 1
    d5.unsubscribe()
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let d5 = ctx::subscribe(0u16, ctx::SubOpts::depth(5).symbol("rb2705")).unwrap();
    if let Err(e) = ctx::subscribe(0u16, ctx::SubOpts::depth(300).symbol("rb2705")) {
        Log!("depth 300 rejected:", e);                          // 超过255档，返回Err
    }
    let mut n = 0;
    while n < 10 {
        match ctx::poll(&[d5.id()], Some(3000)) {
            ctx::Polled::Event(ev) => {
                if let Some(st) = ev.feed_status() {
                    if st.failed() {
                        Log!("depth subscription failed:", st.message);
                        break;
                    }
                } else if let Ok(b) = ev.book(3) {         // 仅读取前3档
                    Log!("levels:", b.bids.len(), b.asks.len());
                    n += 1;
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
    let _ = d5.unsubscribe();
}
```

获取原始行情：除事件字段外，还可解析```ev.raw```中本次Tick的完整行情JSON，读取涨跌停价。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var tk = ctx.subscribe(0, {channel: "ticker", symbol: "rb2705", raw: true})
    var n = 0
    while (n < 5) {
        var ev = ctx.poll(tk, 3000)
        if (!ev || ev.kind !== "ticker" || typeof ev.raw !== "string") {
            continue
        }
        var md = JSON.parse(ev.raw)
        Log("last:", ev.ticker.last, "upper limit:", md.UpperLimitPrice, "lower limit:", md.LowerLimitPrice)
        n++
    }
    tk.unsubscribe()
}
```

```python
import json

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    tk = ctx.subscribe(0, {"channel": "ticker", "symbol": "rb2705", "raw": True})
    n = 0
    while n < 5:
        ev = ctx.poll(tk, 3000)
        if ev is None or ev.kind != "ticker" or not isinstance(ev.get("raw"), str):
            continue
        md = json.loads(ev["raw"])
        Log("last:", ev.ticker.last, "upper limit:", md["UpperLimitPrice"], "lower limit:", md["LowerLimitPrice"])
        n += 1
    tk.unsubscribe()
```

```rust
use sdk::ctx::{EventExt, Raw};

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let tk = ctx::subscribe(0u16, ctx::SubOpts::ticker().symbol("rb2705").raw()).unwrap();
    let mut n = 0;
    while n < 5 {
        match ctx::poll(&[tk.id()], Some(3000)) {
            ctx::Polled::Event(ev) => {
                if ev.ticker().is_none() {
                    continue;
                }
                if let Some(Raw::Text(text)) = ev.raw() {
                    Log!("raw:", text);                  // 本次Tick的完整行情JSON
                    n += 1;
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
    let _ = tk.unsubscribe();
}
```

```options```的字段：

| 字段 | 说明 |
| - | - |
| channel | 频道：```ticker```（默认）、```bbo```（最优买卖价）、```depth```（订单簿）、```trade```（逐笔成交）、```kline```（K线）、```private```（账户私有流） |
| symbol | 合约代码，例如```rb2705```、```MA705```，也可以是合约代码数组（批量订阅）。行情频道必填；```ex```传入交易所对象时可以省略，此时使用该交易所对象当前设置的合约。```private```频道不传此字段 |
| depth | ```depth```频道的档数：商品期货CTP为五档，可不传，或传```0```、```5```，见下文 |
| interval | ```kline```频道的K线周期，单位为秒，例如```60``` |
| mode | 设为```latest```时只保留最新一条事件，未及时取走的旧事件会被覆盖 |
| buffer | 有界缓冲区的容量（事件条数，正整数），溢出时丢弃最旧的事件 |
| group | 分组名（字符串，最多32字节）。商品期货CTP只有一条行情连接，```group```会被忽略，见下文 |
| raw | 设为```true```时事件携带原始行情数据```ev.raw```，见下文 |

合约代码即CTP的合约代码，例如```rb2705```、```MA705```。行情频道还可以订阅虚拟合约：```rb888```（主力连续）、```rb889```（次主力连续）、```rb000```（指数）；虚拟合约只有行情，不能下单。```ex```传入交易所对象且行情频道未传```symbol```时，使用该交易所对象在调用```ctx.subscribe()```那一刻的合约（即`exchange.SetContractType`设置的合约）；之后再调用```exchange.SetContractType()```不会改变已有的订阅。```ex```传入下标时不会自动补全```symbol```；```private```（整个账户）频道始终不带```symbol```。

支持推送的是商品期货CTP，富途证券不支持推送订阅。商品期货CTP不支持全市场```tickers```频道：订阅时不会抛出异常，但该路订阅会收到一条失败的状态事件，其```message```以```unsupported channel: tickers```开头；需要多个合约的行情时，请使用```symbol```数组批量订阅。

```symbol```传入数组时为批量订阅，一次调用即可订阅多个合约：

- 返回与数组顺序一致的订阅对象数组，即使数组只有一个元素也返回数组；```symbol```为字符串时仍返回单个订阅对象。
- 整批先校验：任何一个合约或选项不合法，整批抛出异常，不会订阅任何合约。
- 校验通过后，每个元素都是独立的一路订阅，拥有各自的```id```、订单簿和引用计数；柜台拒绝其中某个合约时（例如合约不存在），只有该路订阅收到失败的状态事件，其他订阅照常推送。
- 返回的数组带有```unsubscribe()```方法（不可枚举），可一次退订全部元素；该数组也可以直接传给```ctx.poll()```。

订阅的身份由账户、```symbol```、```channel```、```depth```、```interval```共同决定：

- 同一线程中身份完全相同的订阅共用一路事件流，返回的订阅对象```id```相同。托管者按引用计数管理：每调用一次```ctx.subscribe()```增加一个引用，每个订阅对象每调用一次```unsubscribe()```减少一个引用，最后一个引用释放时才真正退订，因此一处退订不会中断其他地方仍在使用的同一路订阅。
- 任何一项不同即为另一路订阅、另一个事件流：同一合约的```ticker```与```bbo```是两路订阅；```kline```的```interval```不同也是两路订阅，各自维护自己的K线。
- 事件流ID在一次运行中只增不减、不会复用，全部退订后再次订阅会得到新的ID。

订阅归属于调用```ctx.subscribe()```的线程。主线程和```threading.Thread()```创建的线程（```Python```为标准库的```threading.Thread```，```Rust```为任意线程）都可以订阅和获取事件：

- 某路订阅的事件只投递给订阅它的线程，```ctx.poll()```只获取本线程自己订阅的事件。若要让多个线程分别接收各自的事件，应在每个线程中分别订阅所需的几路。
- 不同线程订阅身份相同的内容时，只向柜台订阅一次，订单簿、K线缓存和账户状态也只有一份；但每个线程会得到自己的订阅对象（```id```不同）和自己的一份事件，投递模式相互独立，一个线程取得慢不会影响其他线程。所有线程都退订后才真正退订。
- 后订阅的线程订阅一路已在推送的K线时，会先补收已缓存的K线（```prefill```为```true```）和最近一条初始化状态事件；私有流同理，账户快照已就绪时会立即补收全部快照和就绪事件，```positions()```、```balances()```可立即读取。其他频道从下一条推送开始接收。
- 只有订阅它的线程能退订：其他线程调用该订阅对象的```unsubscribe()```会抛出异常，订阅仍保持有效。线程结束时，其订阅会自动全部退订，其他线程共用的同一路订阅不受影响。
- 网关状态事件会发送给在该交易所有订阅的每个线程。

```private```频道是账户的私有流：不传```symbol```，覆盖整个账户，每个账户只有一路。订单回报、成交回报、持仓和资金都在这一路事件流上推送，对应事件的```channel```分别为```orders```、```fills```、```positions```、```balance```：

- 订阅生效后（以及与柜台重连后），先推送一份通过查询得到的账户快照（持仓、资金，此时```ev.position.snapshot```、```ev.balance.snapshot```为```true```），再推送一条```kind```为```status```、```channel```为```private```的状态事件：```ev.status.prefillStatus```为```1```表示快照就绪，为```2```表示快照失败（```ev.status.message```为失败原因，托管者会自动退避重试）。
- 此后实时推送的只有订单回报和成交回报：CTP柜台不推送持仓和资金的变动，快照之后持仓、资金不再推送，订阅对象的```positions()```、```balances()```保持快照时的内容。需要最新的持仓、资金时，请调用`exchange.GetPositions`、`exchange.GetAccount`。
- 成交回报（```kind```为```fill```，```channel```为```fills```）对应自身订单的每一笔成交，包含订单号、柜台成交编号、该笔成交的价格与手数、买卖方向和成交时间；CTP的成交回报不含手续费，也不区分挂单或吃单，这两项为空。柜台先推送成交量已增加的订单回报，再推送对应的成交回报。订阅生效时不补发此前已发生的成交；与柜台连接断开期间产生的订单回报和成交回报会在重连后补发，字段说明见`ctx.poll`。
- 订阅对象的`positions`、`balances`方法返回托管者维护的持仓、资金数据。

订阅是惰性的：```ctx.subscribe()```会立即返回并登记订阅，直到第一次调用```ctx.poll()```时才向柜台发送订阅请求。连接状态的变化通过网关状态事件（```kind```为```gateway```，```channel```为```gateway```）通知。

订阅分组（```group```）：在其他交易所中，不同分组使用不同的连接；商品期货CTP只有一条行情连接，不支持分组，```group```参数会被忽略，各分组中相同的订阅合并为一路。```private```频道不分组（每个账户只有一路私有订阅），传入```group```时抛出异常。

连接与重连：

- 与柜台的连接断开时推送```ev.gateway.status```为```2```，重新连接且全部订阅恢复后推送```1```；私有流登录柜台失败（账户、密码、授权码等问题）时推送```3```，行情订阅不受影响。
- 连接断开后会自动重连，无需在策略中重新订阅：重连后托管者重新提交全部订阅，订单簿取最新一跳行情，K线补齐断线期间的数据，私有流补发断线期间的订单回报和成交回报；若断线期间订单、成交可能发生变化，会重新推送账户快照（见上文）。
- 被柜台拒绝的订阅（例如合约不存在）会收到失败的状态事件（```ev.status.prefillStatus```为```2```），之后该订阅作废，如有需要，由策略重新调用```ctx.subscribe()```。

```depth```频道的档数：

- 商品期货CTP的行情为五档：```depth```不传、传```0```或传```5```均为五档订单簿。只需要前几档时仍按五档订阅，用```book(n)```读取前```n```档。对于交易所只提供一档行情的合约，订单簿只有一档。
- 传```1```到```4```或大于```5```的值时不抛出异常，但该路订阅会收到一条失败的状态事件，```message```说明CTP最多支持五档；超过```255```或不是整数时，```ctx.subscribe()```抛出异常。

```trade```频道：CTP行情没有逐笔成交，成交事件由相邻两跳行情推算得出：每跳行情（约500毫秒一跳）最多产生一条，价格为该跳的最新价，数量为两跳之间的成交量差值，即这段时间内全部成交的汇总，而非真实的逐笔成交。

订阅失败的两种情况：

- 参数有误时抛出异常，例如：参数个数不是2个、第二个参数不是对象、```depth```超过```255```、```options```中有未知字段（例如拼错的```intervel```）、未知的```channel```、行情频道未传```symbol```、```private```频道传了```symbol```、同时传入```mode```与```buffer```、```symbol```数组中有不合法的元素（整批均不订阅）、```group```不是字符串或超过32字节、```private```频道传了```group```。
- 柜台或托管者拒绝订阅时（例如合约不存在、频道不支持、深度超过五档），```ctx.subscribe()```不抛出异常，而是在该路订阅自身的事件流上收到一条```kind```为```status```、```ev.status.prefillStatus```为```2```的状态事件，```ev.status.message```为失败原因。此后该路订阅作废，调用```unsubscribe()```不执行任何操作。

取事件不及时时的处理（投递模式）：```ticker```、```bbo```、```depth```默认只保留最新一条；```trade```、```kline```默认缓存最近```1024```条，溢出时丢弃最旧的事件；可通过```mode```或```buffer```修改（二者只能选其一）。订单回报、成交回报、持仓、资金、网关状态和初始化状态事件在每个线程中最多积压```10240```条，正常取事件时不会丢失；若长时间不调用```ctx.poll()```导致积压超出上限，将丢弃最旧的事件，并在对应的事件流上先推送一条```kind```为```status```、```ev.status.prefillStatus```为```2```、```ev.status.message```以```event queue overflow```开头的事件（```ev.status.detail```为丢弃的条数）。此时应重新查询订单、持仓和资金，订阅本身仍然有效。因此，订阅后需要持续调用```ctx.poll()```。订单簿在托管者内持续更新，不受取事件快慢的影响，任何时候通过```book()```读取到的都是最新的订单簿。

原始行情（```raw```）：当事件字段无法满足需求时（例如需要涨跌停价、结算价等字段），可在订阅时传入```raw: true```，行情事件会多出一个```raw```字段。商品期货CTP的```raw```为字符串，内容是这一跳行情的完整JSON，字段与```exchange.IO("snapshot", symbol)```相同（见`exchange.IO`）。
- ```Rust```订阅时使用```SubOpts::ticker().raw()```，在事件上调用```ev.raw()```，返回```Option<Raw>```（CTP为```Raw::Text```）；仅当该事件是本线程最近一次```poll```返回的事件时才能取到，如需保留，请保存返回值。
- 只有柜台推送的行情事件带有```raw```字段。补齐的K线（```ev.kline.prefill```为```true```）、按时间收盘的K线、账户快照、网关状态和初始化状态事件均不含该字段。
- 未传入```mode```或```buffer```时，投递模式为```buffer: 4096```（每路订阅最多缓存4096条），不合并、不覆盖；如需更大的缓存，请传入```buffer```。传入```mode: "latest"```时只保留最新一条。
- 缓冲区已满时丢弃最旧的事件，该路订阅会收到一条状态事件（```kind```为```status```），其```ev.status.message```以```event queue overflow```开头；同时日志中会记录一条警告（每分钟至多一条）。
- ```raw```不属于订阅身份的一部分：身份相同的订阅共用同一路事件流，只要其中一次传入了```raw: true```，该事件流此后的事件都会带有```raw```。
- 回测不提供原始行情：该选项照常接受，但事件不含```raw```字段。

推送与`exchange.GetTicker`等函数相互独立：订阅只影响```ctx.poll()```收到的事件。`exchange.GetTicker`、`exchange.GetDepth`、`exchange.GetRecords`读取托管者缓存的行情，`exchange.GetAccount`、`exchange.GetPositions`查询柜台；是否订阅以及订阅了哪些内容，都不会改变它们的返回结果。

在```JavaScript```、```Rust```策略中，同一线程内的```ctx.poll()```与`EventLoop`从同一个事件队列中取事件，因此一个线程只应使用其中一种方式取事件。```Python```的```EventLoop()```拥有独立的队列（仅包含自动订阅的行情、订单回报，以及```exchange.Go()```等并发任务的完成通知），与```ctx.poll()```互不争抢。

```Python```策略的写法与```JavaScript```相同：```ctx.subscribe(ex, options)```只接受这两个位置参数（多传、少传或使用关键字参数均会抛出```TypeError```）；```options```为字典，字段与校验规则相同，传入的字典不会被修改。```options["symbol"]```为列表（或元组）时返回```SubscriptionList```（```list```的子类，顺序与输入一致），调用其```unsubscribe()```可一次性退订全部元素。订阅对象的属性为只读，```info()```返回包含相同字段的字典。通过```threading.Thread```创建的线程结束时会自动退订其订阅；通过```_thread.start_new_thread()```等方式绕过```threading.Thread```创建的线程也可以订阅，但结束时不会自动退订，需要手动调用```unsubscribe()```。

```Rust```策略使用```ctx```模块中的同名函数：```ctx::subscribe(ex, opts: ctx::SubOpts) -> Result<ctx::Sub, String>```。其中```ex```可以是交易所对象（```exchange```、```exchanges[i]```），也可以是```u16```类型的下标；调用失败时返回```Err```，不会触发panic。订阅选项通过```ctx::SubOpts::ticker()```、```bbo()```、```trade()```、```depth(n)```、```kline(秒数)```、```private()```构造，再链式调用```.symbol("rb2705")```、```.latest()```、```.buffer(n)```进行设置。批量订阅使用```ctx::subscribe_many(ex, opts, &["rb2705", "hc2705"]) -> Result<Vec<ctx::Sub>, String>```，同样会先对整批参数进行校验。返回的```ctx::Sub```可以复制，提供的方法包括```id()```（用于传入```ctx::poll(&[sub.id()], ...)```）、```book(n)```、```positions()```、```balances()```和```unsubscribe()```。引用计数按```ctx::subscribe()```的调用次数累计，每次调用都需要对应一次```unsubscribe()```。```Rust```中任意线程均可发起订阅，订阅同样归属于发起该订阅的线程。

See also: `ctx.poll`, `Subscription`, `EventLoop`, `exchange.GetTicker`, `exchange.SetContractType`

#### ctx.poll

```
ctx.poll()
ctx.poll(streams)
ctx.poll(streams, timeout)
ctx.poll(options, timeout)
```

取出本线程所订阅的下一条推送事件，可设置等待超时。事件来自本线程通过`ctx.subscribe`创建的订阅，策略可根据事件的```kind```、```channel```、```stream```字段分别处理。

Parameters:

- `streams` (object / number / array, optional): 要读取的事件流，可以是`Subscription`对象或事件流ID，也可以是由它们组成的数组（支持混用和嵌套，批量订阅返回的数组可直接传入）。省略或传入```[]```表示读取本线程订阅的全部事件流，这是最常见的用法。内置事件流```ctx.STREAM_STATUS```用于接收网关状态，```ctx.STREAM_ORDER_ACK```用于接收`ctx.submit`的应答。
- `timeout` (number, optional): 等待超时时间，单位为毫秒，必须为非负整数。省略时会一直阻塞，直到有事件到达；传入```0```表示不等待，立即返回；传入正数表示最多等待该时长，超时后返回空值。
- `options` (object, optional): 对象形式```{streams, sources}```，仅```JavaScript```支持。其中```streams```含义同上；```sources```为要等待的事件来源数组，可选值包括```engine```（推送事件，默认值）、```thread```（线程消息）、```go```（```exchange.Go()```等并发任务完成）、```dial```（```Dial()```连接可读）、```task```，或用```all```表示全部来源。使用此形式时，返回值会包装为```{source, event, seq, nano, queue}```，其中```event```为对应来源的事件内容；外层的```nano```是该通知进入本线程事件队列的时间（纳秒，数值类型），与```event.nano```并非同一时刻。

Returns (object / 空值): 事件对象，字段说明见下文；超时且无事件时返回空值。

订阅1分钟K线，仅在K线收盘时进行处理，同时记录网关状态的变化。

```javascript
function onKline(ev) {
    if (ev.kline.prefill) {
        return                        // 跳过首次订阅时推送的历史K线
    }
    if (ev.kline.closed) {
        Log("closed bar", _D(ev.kline.openTimeMs), "close:", ev.kline.close, "volume:", ev.kline.volume)
    }
}

function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var k1m = ctx.subscribe(exchange, {channel: "kline", symbol: "rb888", interval: 60})
    while (true) {
        var ev = ctx.poll([], 5000)
        if (!ev) {
            Log("no event in 5 seconds")
            continue
        }
        if (ev.stream === k1m.id && ev.kind === "kline") {
            onKline(ev)
        } else if (ev.stream === k1m.id && ev.kind === "status") {
            if (ev.status.prefillStatus === 2) {
                throw new Error("kline subscription failed: " + ev.status.message)
            }
            Log("kline history ready")
        } else if (ev.kind === "gateway") {
            Log("gateway status:", ev.gateway.status)
        }
    }
}
```

```python
def on_kline(ev):
    if ev.kline.prefill:
        return                        # 跳过首次订阅时推送的历史K线
    if ev.kline.closed:
        Log("closed bar", _D(ev.kline.openTimeMs), "close:", ev.kline.close, "volume:", ev.kline.volume)

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    k1m = ctx.subscribe(exchange, {"channel": "kline", "symbol": "rb888", "interval": 60})
    while True:
        ev = ctx.poll([], 5000)
        if ev is None:
            Log("no event in 5 seconds")
            continue
        if ev.stream == k1m.id and ev.kind == "kline":
            on_kline(ev)
        elif ev.stream == k1m.id and ev.kind == "status":
            if ev.status.prefillStatus == 2:
                raise Exception("kline subscription failed: " + ev.status.message)
            Log("kline history ready")
        elif ev.kind == "gateway":
            Log("gateway status:", ev.gateway.status)
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let k1m = ctx::subscribe(exchange, ctx::SubOpts::kline(60).symbol("rb888")).unwrap();
    loop {
        match ctx::poll(&[], Some(5000)) {
            ctx::Polled::Event(ev) if ev.stream() == k1m.id() => {
                if let Some(k) = ev.kline() {
                    if !k.prefill && k.closed {        // 跳过首次订阅时推送的历史K线
                        Log!("closed bar", _D(k.open_time), "close:", k.close, "volume:", k.volume);
                    }
                } else if let Some(st) = ev.feed_status() {
                    if st.failed() {
                        panic!("kline subscription failed: {}", st.message);
                    }
                    Log!("kline history ready");
                }
            }
            ctx::Polled::Event(ev) => {
                if let Some(g) = ev.gateway() {
                    Log!("gateway status:", g.status);
                }
            }
            ctx::Polled::Empty => Log!("no event in 5 seconds"),
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

订阅账户私有流：待账户快照就绪后读取持仓和资金，随后逐条输出订单回报和成交回报。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var acct = ctx.subscribe(exchange, {channel: "private"})
    while (true) {
        var ev = ctx.poll([], 1000)
        if (!ev || ev.stream !== acct.id) {
            continue
        }
        if (ev.kind === "status") {
            if (ev.status.prefillStatus === 1) {
                // 快照：仅在订阅生效时和与柜台重连后各推送一次，此后持仓、资金不再推送
                Log("balances:", acct.balances(), "positions:", acct.positions())
            } else {
                Log("account snapshot failed:", ev.status.message)
            }
        } else if (ev.kind === "fill") {
            Log("fill", ev.fill.orderId, ev.fill.tradeId, ev.fill.side, ev.fill.px, ev.fill.qty)
        } else if (ev.kind === "order") {
            Log("order", ev.symbol, ev.order.id, ev.order.state, "filled:", ev.order.filledQty, "/", ev.order.qty, ev.order.reasonText)
        }
    }
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    acct = ctx.subscribe(exchange, {"channel": "private"})
    while True:
        ev = ctx.poll([], 1000)
        if ev is None or ev.stream != acct.id:
            continue
        if ev.kind == "status":
            if ev.status.prefillStatus == 1:
                # 快照：仅在订阅生效时和与柜台重连后各推送一次，此后持仓、资金不再推送
                Log("balances:", acct.balances(), "positions:", acct.positions())
            else:
                Log("account snapshot failed:", ev.status.message)
        elif ev.kind == "fill":
            Log("fill", ev.fill.orderId, ev.fill.tradeId, ev.fill.side, ev.fill.px, ev.fill.qty)
        elif ev.kind == "order":
            Log("order", ev.symbol, ev.order.id, ev.order.state, "filled:", ev.order.filledQty, "/", ev.order.qty, ev.order.reasonText)
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    loop {
        match ctx::poll(&[], Some(1000)) {
            ctx::Polled::Event(ev) if ev.stream() == acct.id() => {
                if let Some(st) = ev.feed_status() {
                    if st.ready() {
                        // 快照：仅在订阅生效时和与柜台重连后各推送一次，此后持仓、资金不再推送
                        Log!("balances:", format!("{:?}", acct.balances()),
                             "positions:", format!("{:?}", acct.positions()));
                    } else {
                        Log!("account snapshot failed:", st.message);
                    }
                } else if let Some(f) = ev.fill() {
                    Log!("fill", f.order_id, f.trade_id, f.side, f.px, f.qty);
                } else if let Some(o) = ev.order() {
                    Log!("order", o.id, o.state, "filled:", o.filled_qty, "/", o.qty);
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

批量订阅多个合约的ticker，每分钟输出一次收到的事件数以及```ctx.connectors()```返回的接收缓冲计数，用于判断策略的处理速度是否跟得上行情推送。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var subs = ctx.subscribe(exchange, {channel: "ticker", symbol: ["rb2705", "hc2705", "i2705", "MA705", "rb888"]})
    var n = 0
    var last = Date.now()
    while (true) {
        var ev = ctx.poll(subs, 1000)
        if (ev && ev.kind === "ticker") {
            n++
        } else if (ev && ev.kind === "status" && ev.status.prefillStatus === 2) {
            Log("subscription failed:", ev.symbol, ev.status.message)
        }
        if (Date.now() - last >= 60000) {
            var feed = ctx.connectors()[subs[0].ex].feed
            Log("tickers/min:", n, "dropped:", feed.ticksDropped,
                "backpressure:", feed.backpressure, "ring:", feed.ringCapacity)
            n = 0
            last = Date.now()
        }
    }
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    subs = ctx.subscribe(exchange, {"channel": "ticker", "symbol": ["rb2705", "hc2705", "i2705", "MA705", "rb888"]})
    n = 0
    last = time.time()
    while True:
        ev = ctx.poll(subs, 1000)
        if ev is not None and ev.kind == "ticker":
            n += 1
        elif ev is not None and ev.kind == "status" and ev.status.prefillStatus == 2:
            Log("subscription failed:", ev.symbol, ev.status.message)
        if time.time() - last >= 60:
            feed = ctx.connectors()[subs[0].ex].feed
            Log("tickers/min:", n, "dropped:", feed.ticksDropped,
                "backpressure:", feed.backpressure, "ring:", feed.ringCapacity)
            n = 0
            last = time.time()
```

```rust
use sdk::ctx::{EventExt, Kind};

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let symbols = ["rb2705", "hc2705", "i2705", "MA705", "rb888"];
    let subs = ctx::subscribe_many(exchange, ctx::SubOpts::ticker(), &symbols).unwrap();
    let ids: Vec<u32> = subs.iter().map(|s| s.id()).collect();
    let mut n = 0u64;
    let mut last = Unix();
    loop {
        match ctx::poll(&ids, Some(1000)) {
            ctx::Polled::Event(ev) => match ev.event_kind() {
                Kind::Ticker => n += 1,
                Kind::Status => {
                    if let Some(st) = ev.feed_status().filter(|st| st.failed()) {
                        Log!("subscription failed:", st.message);
                    }
                }
                _ => {}
            },
            ctx::Polled::Stopped => break,
            _ => {}
        }
        if Unix() - last >= 60 {
            // 返回JSON数组，每个交易所对应一项，其feed字段为接收缓冲计数
            Log!("tickers/min:", n, "connectors:", ctx::connectors());
            n = 0;
            last = Unix();
        }
    }
}
```

所有事件均包含以下公共字段：

| 字段 | 类型 | 说明 |
| - | - | - |
| kind | string | 事件类型：```ticker```（ticker和bbo共用）、```depth```、```trade```、```kline```、```order```（订单回报）、```position```、```balance```、```fill```（成交回报）、```ack```（```ctx.submit()```的应答）、```gateway```（网关状态）、```status```（初始化状态） |
| stream | number | 投递该事件的事件流：由订阅产生的事件，取值为本线程中对应订阅对象的```id```；网关状态事件取值为内置事件流```ctx.STREAM_STATUS```（```2```），```ctx.submit()```的应答事件取值为```ctx.STREAM_ORDER_ACK```（```4```） |
| type | string | ```data```（行情数据，以及私有流中的订单回报、成交回报、持仓和资金）、```status```（网关状态、初始化状态）或```ack```（```ctx.submit()```的应答） |
| channel | string | 所属订阅的频道：行情为```ticker```、```bbo```、```depth```、```trade```、```kline```；私有流为```orders```、```fills```、```positions```、```balance```；网关状态为```gateway```，```ctx.submit()```的应答为```ack```；初始化状态的取值见下文 |
| depth | number | 仅深度事件包含：所属订阅的档位数（```0```表示默认五档） |
| interval | number | 仅K线事件及K线订阅的初始化状态事件包含：K线周期，单位为秒 |
| ex | number | 账户在```exchanges```数组中的下标，可直接作为```ctx.subscribe()```的第一个参数；不属于任何账户的事件为```-1``` |
| symbol | string | 合约代码，例如```rb2705```；资金事件和私有流的状态事件为空字符串 |
| seq | number | 事件序号，单调递增 |
| time | number | 托管者收到该事件的时间（毫秒级时间戳，含小数部分）；```Date.now() - ev.time```为托管者内部处理及取事件的延迟，不含柜台到托管者的网络延迟 |
| nano | string / int | 与```time```对应同一时刻的纳秒级时间戳。其数值超出```JavaScript```的安全整数范围，因此在```JavaScript```中为字符串，参与运算时需使用```BigInt(ev.nano)```转换；在```Python```中为整数，可直接运算 |
| raw | string | 仅在订阅时传入```raw: true```才包含：该笔行情完整数据的JSON字符串；```Rust```中使用```ev.raw()```读取。非柜台推送的行情事件不含此字段，详见`ctx.subscribe` |

各类事件自身的数据存放在与```kind```同名的子对象中，例如ticker事件的买一价为```ev.ticker.bid```，订单回报的状态为```ev.order.state```：

```json
{
    "kind": "ticker", "stream": 3, "type": "data", "channel" : "ticker", "ex": 0,
    "symbol": "rb2705", "seq": 1024, "time": 1761380000123.456, "nano": "1761380000123456000",
    "ticker": {"bid": 3125, "ask": 3126, "last": 3125, "bidQty": 312, "askQty": 85, "volume": 412863, "openInterest" : 1803254, "exchTime": 1761380000000}
}
```

| kind | 子对象字段 |
| - | - |
| ```ticker```（ticker、bbo）：```ev.ticker``` | ```bid```、```ask```、```last```、```bidQty```、```askQty```、```volume```、```openInterest```、```open```、```high```、```low```、```exchTime```。```bbo```无最新价时，```last```为```0``` |
| ```depth```（深度） | 没有子对象，仅表示订单簿已更新；各档位通过```ev.book(n)```读取，见下文 |
| ```trade```（成交）：```ev.trade``` | ```px```（价格）、```qty```（数量）、```side```（主动成交方向```buy```/```sell```，无法判断时为空字符串）、```tradeId```、```exchTime```。商品期货CTP的成交事件由相邻两笔行情推算得出，详见`ctx.subscribe` |
| ```kline```（K线）：```ev.kline``` | ```open```、```high```、```low```、```close```、```volume```、```openInterest```、```intervalSec```、```openTimeMs```、```closed```（该根K线是否已收盘）、```prefill```（是否为首次订阅时推送的历史K线） |
| ```order```（订单回报）：```ev.order``` | ```id```（订单号）、```clientId```（客户端订单号，无则为空字符串）、```state```（```acked```、```partial```、```filled```、```canceled```、```rejected```）、```px```、```qty```（委托价格、委托数量）、```filledQty```（累计成交数量，部分成交时随每笔成交累加）、```avgPx```（成交均价）、```reason```（拒单原因码，```0```表示无）、```reasonText```（拒单原因说明） |
| ```position```（持仓）：```ev.position``` | ```side```（```buy```为多、```sell```为空）、```posSide```（```long```、```short```）、```qty```、```avgPx```、```profit```、```margin```、```exchTime```、```snapshot``` |
| ```balance```（资金）：```ev.balance``` | ```asset```（资产名称）、```free```（可用）、```frozen```（冻结）、```equity```、```upnl```、```margin```、```exchTime```、```snapshot``` |
| ```fill```（成交回报）：```ev.fill``` | ```orderId```（订单号）、```clientId```（所属订单的客户端订单号）、```tradeId```（柜台成交编号）、```px```、```qty```（该笔成交的价格、手数）、```side```（订单方向）、```exchTime```；CTP的成交回报不含手续费，也不区分挂单与吃单，因此```fee```、```feeCcy```、```liquidity```为空，见下文 |
| ```ack```（```ctx.submit()```的应答）：```ev.ack``` | ```reqId```、```op```、```status```、```ok```、```id```、```clientId```、```error```、```reason```、```reasonText```、```exchTime```、```latencyMs```，见`ctx.submit` |
| ```gateway```（网关状态）：```ev.gateway``` | ```status```（```1```为连接正常，```2```为断开，```3```为降级）、```detail```、```group```（订阅分组，商品期货CTP为空字符串） |
| ```status```（初始化状态）：```ev.status``` | ```channelCode```（频道的数字代码）、```intervalSec```、```prefillStatus```（```1```为就绪，```2```为失败）、```detail```、```message```（失败原因） |

公共字段与子对象分属两层：```ev.symbol```、```ev.time```位于外层，直接使用```ev.bid```、```ev.px```这类写法读取不到数据。价格和数量均为实数。

##### 区分事件：kind、channel、stream

一条事件可以从三个维度区分，可按需组合使用：

- ```ev.kind```：事件的类别，例如```depth```、```order```、```fill```、```status```。按事件类型分别处理时判断此字段。```kind```是类型名称字符串，后续可能新增类型，因此策略中不要按数字编码判断，遇到无法识别的```kind```直接跳过即可（托管者无法识别的类型为```unknown```）。
- ```ev.channel```：同一类事件中的具体数据种类。```ticker```、```bbo```两个频道的事件```kind```均为```ticker```，需用```channel```区分；```private```订阅的订单回报、成交回报、持仓、资金位于同一事件流中，```channel```分别为```orders```、```fills```、```positions```、```balance```。初始化状态事件的```channel```为其所属订阅的频道，会与数据事件同名，因此应先判断```kind```。
- ```ev.stream```：事件来自哪一路订阅，可与订阅对象的```id```比较（```ev.stream === sub.id```），也可以用```ctx.poll([sub])```只获取这一路的事件。同一频道订阅了多路时（例如```rb2705```与```hc2705```的深度，或同一合约的1档与5档深度），只能通过此字段区分。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var rb = ctx.subscribe(exchange, {channel: "depth", symbol: "rb2705", depth: 1})
    var hc = ctx.subscribe(exchange, {channel: "depth", symbol: "hc2705", depth: 5})
    var acct = ctx.subscribe(exchange, {channel: "private"})
    while (true) {
        var ev = ctx.poll([], 1000)
        if (!ev) {
            continue
        }
        if (ev.kind === "status") {                   // 先判断kind：初始化状态事件的channel与数据事件同名
            if (ev.status.prefillStatus === 2) {
                Log("subscription failed:", ev.channel, ev.status.message)
            }
        } else if (ev.kind === "depth") {
            if (ev.stream === rb.id) {                // 同为深度事件，用stream区分来自哪一路订阅
                Log("rb2705 bid1:", rb.book(1).bids[0])
            } else if (ev.stream === hc.id) {
                Log("hc2705 levels:", hc.book().asks.length)
            }
        } else if (ev.stream === acct.id && ev.channel === "fills") {
            Log("fill", ev.fill.orderId, ev.fill.px, ev.fill.qty)    // 私有流用channel区分订单回报、成交回报、持仓、资金
        }
    }
}
```

时间字段（回测中均为回测的模拟时间）：
- ```time```、```nano```：托管者收到该事件的时间，所有事件中含义相同。同一笔行情更新产生的多条事件时间可能相同，排序时请使用```seq```。
- ```exchTime```：柜台提供的时间，位于子对象中。ticker、bbo、成交、成交回报、持仓、资金事件包含该字段，柜台未提供时为空值；深度、订单回报、K线、网关状态、初始化状态事件不包含该字段。通过```ev.time - ev.ticker.exchTime```可以估算行情到达托管者的延迟（包含双方的时钟误差）。
- ```ev.kline.openTimeMs```：该根K线的开始时间，与`exchange.GetRecords`返回的K线```Time```口径一致。

成交事件的```tradeId```始终为字符串；行情未提供成交编号时，使用以```syn:```开头的合成编号，空字符串表示没有成交编号。

深度事件带有```ev.book(n)```方法，用于读取该事件所属订阅自身订单簿的前```n```档（不传```n```时为订阅的档数），返回```{bids: [[price, qty], ...], asks: [[price, qty], ...]}```，其中```bids```按价格从高到低排列，```asks```按价格从低到高排列，与订阅对象的`book`方法相同。```ev.book```不可枚举，```JSON.stringify(ev)```的结果中不包含它；所属订阅已退订时调用该方法会抛出异常。

持仓（```kind```为```position```）、资金（```kind```为```balance```）事件来自```private```订阅。商品期货CTP柜台不推送持仓与资金，这两类事件仅在订阅生效时（以及与柜台重连后）推送一份查询快照，其```snapshot```均为```true```，快照之后同一事件流上会有一条```channel```为```private```的初始化状态事件；此后不再推送持仓、资金事件，需要获取最新值时请调用`exchange.GetPositions`、`exchange.GetAccount`。每条事件都是该持仓或该资产当时的完整状态；没有对应数据的字段不会出现（而不是为```0```）。

成交回报（```kind```为```fill```，```channel```为```fills```）来自```private```订阅，与订单回报处于同一个事件流，表示自己订单的一笔成交：
- 柜台先推送成交量已增加的订单回报，再推送成交回报，随后推送一条带成交均价的订单回报；订单全部成交时，其各笔成交的```qty```之和等于订单的```filledQty```。
- ```orderId```与订单回报的```id```及`ctx.order`的返回值相同；```tradeId```是柜台的成交编号。```side```是订单方向，而非主动成交方向。
- CTP的成交回报不含手续费，也不区分挂单或吃单，因此```fee```、```feeCcy```、```liquidity```为空。
- 无快照：订阅生效时不会补发此前已有的成交。与柜台连接断开期间发生的成交会在重连后补发，断开期间的订单回报同样会补发。同一笔成交只推送一次。

应答事件（```kind```为```ack```，```type```与```channel```均为```ack```）是`ctx.submit`每一笔请求的结果，位于内置事件流```ctx.STREAM_ORDER_ACK```，只投递给发起请求的线程，无需订阅：```ctx.poll([ctx.STREAM_ORDER_ACK], timeout)```只取应答，```ctx.poll([], timeout)```也能取到。每个线程最多积压1024条应答，超出时丢弃最旧的一条，丢弃数量见```ctx.connectors()```的```acksDropped```。

初始化状态事件（```kind```为```status```）与其所属订阅共用一个事件流（```stream```相同），```channel```为所属订阅的频道（私有流的快照状态为```private```）。该事件用于：K线订阅推送完首批历史K线、```private```订阅推送完账户快照（```prefillStatus```为```1```），以及订阅被柜台或托管者拒绝（```prefillStatus```为```2```，```message```为失败原因，频道可以是任意频道）。当```prefillStatus```为```2```且```message```以```event queue overflow```开头时，并非订阅被拒绝，而是该线程取事件过慢、积压超出上限，部分事件已被丢弃（```detail```为丢弃的条数）：订阅仍然有效，但丢失的订单、持仓、资金变化需要重新查询（见`ctx.subscribe`的投递模式）。在收到就绪状态之前，不要把已收到的少量实时K线当作完整的历史数据。

```ctx.poll()```只获取本线程订阅的事件：主线程与```threading.Thread()```创建的线程（```Python```中为标准库的```threading.Thread```）各自订阅、各自获取，若过滤条件中使用其他线程的订阅对象或事件流ID，将永远取不到事件。这种写法不会报错：传入```timeout```时，到期返回空值；未传入时，会一直等待直到策略停止。不同线程订阅相同内容时，各自收到一份。网关状态事件会发送给在该交易所有订阅的每个线程。

使用```streams```过滤仅表示本次只获取指定的这几路事件流：未指定的事件仍留在本线程的队列中，之后必须有一次不带过滤条件（```[]```）的调用将其取走。订单回报、成交回报、持仓、资金、网关状态、初始化状态事件不会因为获取较慢而被覆盖，无人获取时会持续积压；每个线程最多积压10240条，超出时丢弃最旧的事件。

等待期间仍会执行```Promise```、```setTimeout```回调以及WebSocket、TCP连接的读写；```timeout```为```0```时也会处理一轮这些任务。

在```JavaScript```、```Rust```中，同一线程内的```ctx.poll()```与`EventLoop`从同一个事件队列获取事件，一个线程应只使用其中一种方式；```JavaScript```的线程可使用```options```形式同时等待推送事件与线程消息等其他来源。```Python```的```EventLoop()```拥有独立的队列，与```ctx.poll()```互不争抢。

消费速度诊断：托管者为每个交易所设置的推送接收缓冲区会随积压自动扩容，达到上限后会丢弃行情事件，并让行情暂缓推送。```ctx.connectors()```返回已加载的交易所列表（顺序即```ev.ex```），每一项包含```ex```、```label```、```name```、```symbol```、```interval```、```feed```、```acksDropped```等字段；```feed```是进程启动以来的累计计数```{ticksDropped, backpressure, ringCapacity}```，依次为：缓冲区满时丢弃的行情条数、暂缓推送的次数、缓冲区当前容量（条）。这些数值增长较快说明策略处理事件过慢，应先检查每条事件的处理耗时；订阅大量合约的行情时，请保持默认的仅保留最新模式。

```Python```中为```ctx.poll(streams=None, timeout_ms=None)```：```streams```为```None```或```[]```时表示本线程订阅的全部事件流，否则为订阅对象、事件流ID、```SubscriptionList```或它们的（嵌套）列表；```timeout_ms```为```None```时一直等待，为```0```时不等待，为正整数时表示最长等待的毫秒数，超时返回```None```。事件为字典（```dict```的子类），字段与```JavaScript```的事件相同（```kind```同样为类型名字符串），支持```ev["kind"]```与```ev.kind```两种写法，子对象同样适用（```ev.ticker.bid```、```ev["ticker"]["bid"]```）；深度事件提供```ev.book(n)```方法。实盘停止后（包括```onexit()```执行期间）调用会抛出```StopError```，正在等待的调用也会立即抛出。不支持```options```形式（传入字典会抛出```TypeError```）：线程消息、```exchange.Go()```的完成通知分别由```EventLoop()```和各自的对象获取。```ctx.connectors()```与```JavaScript```相同，也可以使用```ctx.STREAM_STATUS```、```ctx.STREAM_ORDER_ACK```。

```Rust```中的签名为```ctx::poll(streams: &[u32], timeout_ms: Option<u64>) -> ctx::Polled```：```streams```传入```sub.id()```或内置的```ctx::STREAM_STATUS```、```ctx::STREAM_ORDER_ACK```，传入空切片表示本线程订阅的全部数据流；```timeout_ms```为```None```表示一直等待。返回值为```Polled::Event(ev)```、```Polled::Empty```（超时）、```Polled::Stopped```（实盘已停止）或```Polled::Error(rc)```。```Rust```的事件是原始结构，引入```sdk::ctx::EventExt```后即可按事件类型读取，无需编写```unsafe```代码：```ev.event_kind()```（事件类型，枚举```ctx::Kind```）、```ev.kind_str()```（类型名，与```JavaScript```事件的```kind```相同，如```fill```）、```ev.stream()```、```ev.channel()```、```ev.book(n)```（深度事件），以及已换算为实数的```ev.ticker()```、```ev.trade()```、```ev.kline()```、```ev.order()```（订单回报，```OrderView```包含```client_id```）、```ev.position()```、```ev.balance()```、```ev.fill()```（成交回报，```FillView```：```order_id```、```client_id```、```trade_id```、```px```、```qty```、```fee```（```Option<f64>```）、```fee_ccy```、```side```、```liquidity```、```time```、```exch_time```）、```ev.gateway()```（网关状态）、```ev.feed_status()```（初始化状态，```failed()```时```message```为失败原因）。事件类型不匹配时返回```None```，各字段与```JavaScript```事件中同名子对象的字段一一对应。区分事件类型的三种写法各有适用场景：只处理某一种事件时，直接调用类型化方法，如```if let Some(f) = ev.fill() { ... }```，类型判断与字段读取一步完成；需要按类型分别处理多种事件时，使用```match ev.event_kind() { Kind::Fill => ..., Kind::Order => ..., _ => {} }```（需```use sdk::ctx::{EventExt, Kind};```）。```ctx::Kind```的取值包括```Ticker```、```Depth```、```Trade```、```Kline```、```Order```、```Position```、```Balance```、```Fill```、```Gateway```、```Status```、```Unknown```（托管者发来当前SDK无法识别的事件类型）等，今后可能新增取值，因此```match```必须包含```_```分支；```ev.kind_str()```用于输出日志，或与```JavaScript```、```Python```的类型名对照，其结果与```ev.event_kind().as_str()```相同。事件结构中数字形式的```kind```字段是底层接口的类型代码，请勿用它进行比较。```ev.time()```（```f64```，毫秒）、```ev.nano()```（```u64```，纳秒）与```JavaScript```事件的```time```、```nano```相同，所有事件均可调用；各类型化结果中的```time```字段即```ev.time()```，```exch_time```（```Option<i64>```）对应```exchTime```，```ev.kline()```的```open_time```对应```openTimeMs```。```Rust```的任意线程均可订阅并调用```poll```，每个线程只获取本线程订阅的事件。```ctx::connectors()```返回内容相同的JSON字符串。

See also: `ctx.subscribe`, `Subscription`, `ctx.order`, `EventLoop`

#### ctx.order

```
ctx.order(ex, symbol, side, px, qty)
ctx.order(ex, symbol, side, px, qty, options)
```

下单并返回订单号。报单发出后立即返回，不等待交易所回报；订单后续的状态变化和成交由`ctx.subscribe`订阅的```private```私有流推送。调用前无需订阅；主线程和```threading.Thread()```创建的线程均可调用。

Parameters:

- `ex` (object / number, required): 下单账户：交易所对象（```exchange```、```exchanges[1]```等），或该账户在```exchanges```数组中的索引（也可传入数字字符串```"0"```）。不支持传入账户标签。
- `symbol` (string, required): 合约代码，例如```rb2705```、```MA705```。```rb888```等虚拟合约仅提供行情，不能用于下单。
- `side` (string, required): 交易方向：```buy```为买入，```sell```为卖出。不带开平选项时为开仓，平仓用法见下文。
- `px` (number, required): 委托价格。
- `qty` (number, required): 委托数量（手），必须大于```0```。
- `options` (object, optional): 下单选项```{type, tif, reduceOnly, postOnly, extra}```，各字段均可省略，详见下文。

Returns (string / object): 成功时返回订单号，该订单号与`exchange.CreateOrder`返回的订单号、私有流订单回报中的```id```以及成交回报中的```orderId```一致。失败时不抛出异常，而是返回```Error```对象，其```message```为失败原因。

在买一价下方 10 个价位挂 1 手开多限价单，5 秒后撤单；下单或撤单失败时均返回错误对象，不会抛出异常。

```javascript
function main() {
    while (!exchange.IO("status")) {        // 等待连接CTP
        LogStatus(_D(), "未连接CTP")
        Sleep(1000)
    }
    var t = exchange.GetTicker("rb2705")
    if (!t) {
        return
    }
    var id = ctx.order(exchange, "rb2705", "buy", t.Buy - 10, 1)
    if (id instanceof Error) {
        Log("下单失败:", id.message)
        return
    }
    Log("订单号:", id)
    Sleep(5000)
    var r = ctx.cancel(exchange, "rb2705", id)
    if (r instanceof Error) {
        Log("撤单失败:", r.message)
    }
}
```

```python
def main():
    while not exchange.IO("status"):         # 等待连接CTP
        LogStatus(_D(), "未连接CTP")
        Sleep(1000)
    t = exchange.GetTicker("rb2705")
    if not t:
        return
    oid = ctx.order(exchange, "rb2705", "buy", t["Buy"] - 10, 1)
    if isinstance(oid, CtxError):
        Log("下单失败:", oid)
        return
    Log("订单号:", oid)
    Sleep(5000)
    r = ctx.cancel(exchange, "rb2705", oid)
    if isinstance(r, CtxError):
        Log("撤单失败:", r)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {      // 等待连接CTP
        LogStatus!(_D(None), "未连接CTP");
        Sleep(1000);
    }
    let Ok(t) = exchange.GetTicker("rb2705") else { return };
    let id = match ctx::order(exchange, "rb2705", "buy", t.Buy - 10.0, 1.0, "{}") {
        Ok(id) => id,
        Err(e) => {
            Log!("下单失败:", e);
            return;
        }
    };
    Log!("订单号:", id);
    Sleep(5000);
    if let Err(e) = ctx::cancel(exchange, "rb2705", &id) {
        Log!("撤单失败:", e);
    }
}
```

订阅私有流后，以 FAK 方式开 1 手多单，并通过私有流接收成交回报和订单最终状态；成交后，再按平今方向平掉该持仓。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var acct = ctx.subscribe(exchange, {channel: "private"})
    var t = exchange.GetTicker("rb2705")
    if (!t) {
        return
    }
    var id = ctx.order(exchange, "rb2705", "buy", t.Sell, 1, {tif: "fak"})
    if (id instanceof Error) {
        Log("下单失败:", id.message)
        return
    }
    var filled = 0
    var t0 = Date.now()
    while (Date.now() - t0 < 10000) {
        var ev = ctx.poll([acct], 1000)
        if (!ev) {
            continue
        }
        if (ev.kind === "fill" && ev.fill.orderId === id) {
            Log("成交", ev.fill.tradeId, ev.fill.px, ev.fill.qty)
        } else if (ev.kind === "order" && ev.order.id === id) {
            if (ev.order.state === "filled" || ev.order.state === "canceled" || ev.order.state === "rejected") {
                Log("订单结束:", ev.order.state, "成交数量:", ev.order.filledQty, "均价:", ev.order.avgPx)
                filled = ev.order.filledQty
                break
            }
        }
    }
    if (filled > 0) {
        // 平今仓：side 填 sell（卖出平多），开平方向由 direction 字符串决定
        var cid = ctx.order(exchange, "rb2705", "sell", t.Buy - 5, filled, {tif: "fak", extra: {direction: "closebuy_today"}})
        Log("平仓:", cid instanceof Error ? cid.message : cid)
    }
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    acct = ctx.subscribe(exchange, {"channel": "private"})
    t = exchange.GetTicker("rb2705")
    if not t:
        return
    oid = ctx.order(exchange, "rb2705", "buy", t["Sell"], 1, {"tif": "fak"})
    if isinstance(oid, CtxError):
        Log("下单失败:", oid)
        return
    filled = 0
    t0 = time.time()
    while time.time() - t0 < 10:
        ev = ctx.poll([acct], 1000)
        if ev is None:
            continue
        if ev.kind == "fill" and ev.fill.orderId == oid:
            Log("成交", ev.fill.tradeId, ev.fill.px, ev.fill.qty)
        elif ev.kind == "order" and ev.order.id == oid and ev.order.state in ("filled", "canceled", "rejected"):
            Log("订单结束:", ev.order.state, "成交数量:", ev.order.filledQty, "均价:", ev.order.avgPx)
            filled = ev.order.filledQty
            break
    if filled > 0:
        # 平今仓：side 填 sell（卖出平多），开平方向由 direction 字符串决定
        cid = ctx.order(exchange, "rb2705", "sell", t["Buy"] - 5, filled, {"tif": "fak", "extra": {"direction": "closebuy_today"}})
        Log("平仓:", cid)
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    let Ok(t) = exchange.GetTicker("rb2705") else { return };
    let id = match ctx::order(exchange, "rb2705", "buy", t.Sell, 1.0, r#"{"tif":"fak"}"#) {
        Ok(id) => id,
        Err(e) => {
            Log!("下单失败:", e);
            return;
        }
    };
    let mut filled = 0.0;
    let t0 = Unix();
    while Unix() - t0 < 10 {
        match ctx::poll(&[acct.id()], Some(1000)) {
            ctx::Polled::Event(ev) => {
                if let Some(f) = ev.fill().filter(|f| f.order_id == id) {
                    Log!("成交", f.trade_id, f.px, f.qty);
                } else if let Some(o) = ev.order().filter(|o| o.id == id) {
                    if o.state == "filled" || o.state == "canceled" || o.state == "rejected" {
                        Log!("订单结束:", o.state, "成交数量:", o.filled_qty, "均价:", o.avg_px);
                        filled = o.filled_qty;
                        break;
                    }
                }
            }
            ctx::Polled::Stopped => return,
            _ => {}
        }
    }
    if filled > 0.0 {
        // 平今仓：side 填 sell（卖出平多），开平方向由 direction 字符串决定
        let opts = r#"{"tif":"fak","extra":{"direction":"closebuy_today"}}"#;
        match ctx::order(exchange, "rb2705", "sell", t.Buy - 5.0, filled, opts) {
            Ok(cid) => Log!("平仓:", cid),
            Err(e) => Log!("平仓失败:", e),
        }
    }
}
```

```options```的字段：

| 字段 | 说明 |
| - | - |
| type | 订单类型：```limit```（默认，限价单）、```market```（市价单） |
| tif | 有效期类型：```gfd```（默认，当日有效）、```ioc```或```fak```（立即成交剩余撤销）、```fok```（全部成交否则撤销）、```gtc```等，需交易所支持 |
| reduceOnly | 设为```true```时为平仓（不区分平今、平昨），默认```false```（开仓） |
| postOnly | 国内期货没有只挂单的委托类型，该选项不起作用 |
| extra | 开平方向、平今/平昨、市价方式等，见下文 |

开平方向：

- 开仓：```side```为```buy```时开多，为```sell```时开空，不带其他选项。
- 平仓：在```extra.direction```中填写方向字符串，取值与`exchange.SetDirection`相同：```closebuy```平多、```closesell```平空，```closebuy_today```、```closesell_today```平今，```closebuy_yesterday```、```closesell_yesterday```平昨。```side```填写对应的买卖方向：平多为```sell```，平空为```buy```。买卖方向与开平类型以方向字符串为准。
- 也可以通过```reduceOnly: true```发出普通平仓，或在```extra```中设置```closeToday: true```、```closeYesterday: true```来平今、平昨。上期所、能源中心的普通平仓按平昨处理，平今仓须使用平今指令。

市价单：```type```为```market```时，默认以涨跌停价发出限价单来模拟市价单；```extra.priceType```为```any```时，发送交易所的市价委托（需交易所支持）。

```options```仅接受上表所列字段：若包含未知字段（例如拼错的```reduceonly```），则不会下单并返回错误，而不会忽略该字段。

失败时不抛出异常，统一通过返回值报告：参数有误、手数超出合约允许的下单量范围、价格不符合最小变动价位、未连接CTP时，均返回```Error```对象。使用返回值前，请先用```instanceof Error```判断。报单发出后交易所的拒单不体现在返回值中，而是以订单回报（```state```为拒单）的形式送达，拒单原因为可读的中文说明。

下单前无需订阅；如需接收订单状态变化和成交，请用`ctx.subscribe`订阅```private```频道，订单回报（```kind```为```order```）和成交回报（```kind```为```fill```）的字段见`ctx.poll`。成交回报不含手续费，也不区分挂单与吃单。

```Python```中为```ctx.order(ex, symbol, side, px, qty, opts=None)```，```opts```为字典，字段相同；成功时返回订单号字符串，失败时返回```CtxError```对象（不抛出异常），可用```isinstance(r, CtxError)```判断。```Rust```中为```ctx::order(ex, symbol: &str, side: &str, px: f64, qty: f64, opts_json: &str) -> Result<String, String>```，选项以JSON字符串传入（例如```r#"{"tif":"fak"}"#```），无选项时传```"{}"```；失败时返回```Err```，不会panic。

See also: `ctx.cancel`, `ctx.subscribe`, `ctx.poll`, `exchange.CreateOrder`, `exchange.SetDirection`

#### ctx.cancel

```
ctx.cancel(ex, symbol, id)
```

撤销一个订单。撤单请求发出后立即返回，撤单结果以订单回报的形式送达（订单状态变为已撤销），可通过`ctx.subscribe`订阅的```private```私有流接收。主线程和```threading.Thread()```创建的线程均可调用。

Parameters:

- `ex` (object / number, required): 订单所在的账户：交易所对象，或该账户在```exchanges```数组中的索引，与`ctx.order`相同。
- `symbol` (string, required): 订单的合约代码，例如```rb2705```。
- `id` (string, required): 要撤销的订单号：`ctx.order`、`exchange.CreateOrder`的返回值，或订单回报中的```id```；也可以是本次运行中`ctx.submit`下单返回的localId。

Returns (undefined / object): 撤单请求成功发出时无返回值；失败时不抛出异常，而是返回```Error```对象，其```message```为失败原因。

挂一手限价单后将其撤销，并通过私有流确认订单已撤销；撤单请求失败时输出失败原因。

```javascript
function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var acct = ctx.subscribe(exchange, {channel: "private"})
    var t = exchange.GetTicker("rb2705")
    if (!t) {
        return
    }
    var id = ctx.order(exchange, "rb2705", "buy", t.Buy - 20, 1)
    if (id instanceof Error) {
        Log("下单失败:", id.message)
        return
    }
    var r = ctx.cancel(exchange, "rb2705", id)
    if (r instanceof Error) {
        Log("撤单失败:", r.message)
        return
    }
    var t0 = Date.now()
    while (Date.now() - t0 < 5000) {
        var ev = ctx.poll([acct], 1000)
        if (ev && ev.kind === "order" && ev.order.id === id && ["filled", "canceled", "rejected"].indexOf(ev.order.state) >= 0) {
            Log("订单最终状态:", ev.order.state)    // canceled，或先一步成交时为filled
            break
        }
    }
}
```

```python
import time

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    acct = ctx.subscribe(exchange, {"channel": "private"})
    t = exchange.GetTicker("rb2705")
    if not t:
        return
    oid = ctx.order(exchange, "rb2705", "buy", t["Buy"] - 20, 1)
    if isinstance(oid, CtxError):
        Log("下单失败:", oid)
        return
    r = ctx.cancel(exchange, "rb2705", oid)
    if isinstance(r, CtxError):
        Log("撤单失败:", r)
        return
    t0 = time.time()
    while time.time() - t0 < 5:
        ev = ctx.poll([acct], 1000)
        if ev is not None and ev.kind == "order" and ev.order.id == oid and ev.order.state in ("filled", "canceled", "rejected"):
            Log("订单最终状态:", ev.order.state)    # canceled，或先一步成交时为filled
            break
```

```rust
use sdk::ctx::EventExt;

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    let Ok(t) = exchange.GetTicker("rb2705") else { return };
    let id = match ctx::order(exchange, "rb2705", "buy", t.Buy - 20.0, 1.0, "{}") {
        Ok(id) => id,
        Err(e) => {
            Log!("下单失败:", e);
            return;
        }
    };
    if let Err(e) = ctx::cancel(exchange, "rb2705", &id) {
        Log!("撤单失败:", e);
        return;
    }
    let t0 = Unix();
    while Unix() - t0 < 5 {
        match ctx::poll(&[acct.id()], Some(1000)) {
            ctx::Polled::Event(ev) => {
                if let Some(o) = ev.order().filter(|o| o.id == id && ["filled", "canceled", "rejected"].contains(&o.state)) {
                    Log!("订单最终状态:", o.state);       // canceled，或先一步成交时为filled
                    break;
                }
            }
            ctx::Polled::Stopped => return,
            _ => {}
        }
    }
}
```

返回成功仅表示撤单请求已发送至柜台。若订单已先一步成交，或交易所拒绝撤单，订单不会变为已撤销状态，应以订单回报中的最终状态为准。订单号格式错误、未连接CTP、超出当日撤单次数上限等情况会直接返回```Error```对象。

```Python```中为```ctx.cancel(ex, symbol, id)```，成功返回```None```，失败返回```CtxError```对象（不抛出异常）。```Rust```中为```ctx::cancel(ex, symbol: &str, id: &str) -> Result<(), String>```。

See also: `ctx.order`, `exchange.CancelOrder`

#### ctx.submit

```
ctx.submit(ex, req)
```

异步下单、撤单：请求发出后立即返回请求号，不等待结果；每一笔的结果以一条应答事件（```kind```为```ack```）投给调用它的线程，用`ctx.poll`取出。可以一次发出一笔，也可以用```orders```数组一次发出多笔。目前只有商品期货CTP的模拟交易账户（添加交易所时「交易模式」选「模拟交易」）支持，请求在模拟账户中按发出顺序撮合。实盘交易账户（CTP柜台没有WebSocket交易接口）调用时返回错误，请使用`ctx.order`。

Parameters:

- `ex` (object / number, required): 下单的账户：交易所对象（```exchange```、```exchanges[1]```等），或账户在```exchanges```数组中的下标（也可以传数字字符串```"0"```），同`ctx.order`。
- `req` (object, required): 请求对象：```op```为操作（```order```下单，```cancel```撤单），其余字段写这一笔的内容；批量时把各笔写进```orders```数组。字段见下文。

Returns (string / array / object): 单笔请求返回请求号（字符串），批量请求返回与```orders```同序的请求号数组。下单的请求号就是这张订单的客户端订单号（下文称localId），之后这张订单的订单回报、成交回报的```clientId```也是它；撤单的请求号是一个新的编号。请求没有发出时（参数有误、账户不支持）不抛出异常，返回```Error```对象，这种情况不会有应答事件。

在模拟交易账户上挂一手开多限价单，等到应答后按localId撤单。

```javascript
function waitAck(reqId) {
    var t0 = Date.now()
    while (Date.now() - t0 < 10000) {
        var ev = ctx.poll([ctx.STREAM_ORDER_ACK], 1000)
        if (ev && ev.kind === "ack" && ev.ack.reqId === reqId) {
            return ev.ack
        }
    }
    return null
}

function main() {
    while (!exchange.IO("status")) {        // 等待连接CTP
        LogStatus(_D(), "未连接CTP")
        Sleep(1000)
    }
    var t = exchange.GetTicker("rb2705")
    if (!t) {
        return
    }
    var lid = ctx.submit(exchange, {op: "order", symbol: "rb2705", side: "buy", price: t.Buy - 10, amount: 1})
    if (lid instanceof Error) {
        Log("没有发出:", lid.message)            // 不会有应答
        return
    }
    var ack = waitAck(lid)
    if (!ack) {
        Log("10秒内没有应答")
        return
    }
    if (!ack.ok) {
        Log("下单失败:", ack.error)
        return
    }
    Log("订单号:", ack.id, "localId:", lid, "耗时:", ack.latencyMs, "ms")
    Sleep(5000)
    var creq = ctx.submit(exchange, {op: "cancel", symbol: "rb2705", id: lid})
    if (creq instanceof Error) {
        Log("撤单没有发出:", creq.message)
        return
    }
    var cack = waitAck(creq)
    Log("撤单:", cack ? cack.status : "没有应答", cack ? cack.error : "")
}
```

```python
import time

def wait_ack(req_id):
    t0 = time.time()
    while time.time() - t0 < 10:
        ev = ctx.poll([ctx.STREAM_ORDER_ACK], 1000)
        if ev is not None and ev.kind == "ack" and ev.ack.reqId == req_id:
            return ev.ack
    return None

def main():
    while not exchange.IO("status"):         # 等待连接CTP
        LogStatus(_D(), "未连接CTP")
        Sleep(1000)
    t = exchange.GetTicker("rb2705")
    if not t:
        return
    lid = ctx.submit(exchange, {"op": "order", "symbol": "rb2705", "side": "buy",
                                "price": t["Buy"] - 10, "amount": 1})
    if isinstance(lid, CtxError):
        Log("没有发出:", lid)                    # 不会有应答
        return
    ack = wait_ack(lid)
    if ack is None:
        Log("10秒内没有应答")
        return
    if not ack.ok:
        Log("下单失败:", ack.error)
        return
    Log("订单号:", ack.id, "localId:", lid, "耗时:", ack.latencyMs, "ms")
    Sleep(5000)
    creq = ctx.submit(exchange, {"op": "cancel", "symbol": "rb2705", "id": lid})
    if isinstance(creq, CtxError):
        Log("撤单没有发出:", creq)
        return
    cack = wait_ack(creq)
    if cack is None:
        Log("撤单: 没有应答")
    else:
        Log("撤单:", cack.status, cack.error)
```

```rust
use sdk::ctx::{EventExt, OrderAckView};

fn wait_ack(req_id: &str) -> Option<OrderAckView> {
    let t0 = Unix();
    while Unix() - t0 < 10 {
        match ctx::poll(&[ctx::STREAM_ORDER_ACK], Some(1000)) {
            ctx::Polled::Event(ev) => {
                if let Some(ack) = ev.order_ack().filter(|a| a.req_id == req_id) {
                    return Some(ack);
                }
            }
            ctx::Polled::Stopped => return None,
            _ => {}
        }
    }
    None
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {      // 等待连接CTP
        LogStatus!(_D(None), "未连接CTP");
        Sleep(1000);
    }
    let Ok(t) = exchange.GetTicker("rb2705") else { return };
    let req = format!(
        r#"{{"op":"order","symbol":"rb2705","side":"buy","price":{},"amount":1}}"#,
        t.Buy - 10.0
    );
    let lid = match ctx::submit(exchange, &req) {
        Ok(lid) => lid,
        Err(e) => {
            Log!("没有发出:", e);                 // 不会有应答
            return;
        }
    };
    let Some(ack) = wait_ack(&lid) else {
        Log!("10秒内没有应答");
        return;
    };
    if !ack.ok {
        Log!("下单失败:", ack.error);
        return;
    }
    Log!("订单号:", ack.id, "localId:", lid, "耗时:", ack.latency_ms, "ms");
    Sleep(5000);
    let creq = format!(r#"{{"op":"cancel","symbol":"rb2705","id":"{}"}}"#, lid);
    match ctx::submit(exchange, &creq) {
        Ok(req_id) => match wait_ack(&req_id) {
            Some(c) => Log!("撤单:", c.status, c.error),
            None => Log!("撤单: 没有应答"),
        },
        Err(e) => Log!("撤单没有发出:", e),
    }
}
```

批量挂出三档开多限价单，按请求号收集每一笔的应答，再把挂上的订单批量撤销。

```javascript
function collectAcks(reqIds) {
    var acks = {}
    var left = reqIds.length
    var t0 = Date.now()
    while (left > 0 && Date.now() - t0 < 10000) {
        var ev = ctx.poll([ctx.STREAM_ORDER_ACK], 1000)
        if (ev && ev.kind === "ack" && reqIds.indexOf(ev.ack.reqId) >= 0 && !acks[ev.ack.reqId]) {
            acks[ev.ack.reqId] = ev.ack
            left--
        }
    }
    return acks
}

function main() {
    while (!exchange.IO("status")) {
        Sleep(1000)
    }
    var t = exchange.GetTicker("rb2705")
    if (!t) {
        return
    }
    var ids = ctx.submit(exchange, {op: "order", orders: [
        {symbol: "rb2705", side: "buy", price: t.Buy - 10, amount: 1},
        {symbol: "rb2705", side: "buy", price: t.Buy - 20, amount: 1},
        {symbol: "rb2705", side: "buy", price: t.Buy - 30, amount: 1}
    ]})
    if (ids instanceof Error) {
        Log("整批没有发出:", ids.message)
        return
    }
    var acks = collectAcks(ids)
    var placed = []
    ids.forEach(function (lid) {
        var a = acks[lid]
        if (!a) {
            Log(lid, "没有应答")
        } else if (a.ok) {
            placed.push(lid)
            Log(lid, "订单号", a.id)
        } else {
            Log(lid, "失败", a.error)
        }
    })
    if (placed.length === 0) {
        return
    }
    Sleep(5000)
    var cids = ctx.submit(exchange, {op: "cancel", orders: placed.map(function (lid) {
        return {symbol: "rb2705", id: lid}
    })})
    if (cids instanceof Error) {
        Log("撤单没有发出:", cids.message)
        return
    }
    var cacks = collectAcks(cids)
    cids.forEach(function (r) {
        Log("撤单", r, cacks[r] ? cacks[r].status : "没有应答")
    })
}
```

```python
import time

def collect_acks(req_ids):
    acks = {}
    t0 = time.time()
    while len(acks) < len(req_ids) and time.time() - t0 < 10:
        ev = ctx.poll([ctx.STREAM_ORDER_ACK], 1000)
        if ev is not None and ev.kind == "ack" and ev.ack.reqId in req_ids:
            acks[ev.ack.reqId] = ev.ack
    return acks

def main():
    while not exchange.IO("status"):
        Sleep(1000)
    t = exchange.GetTicker("rb2705")
    if not t:
        return
    ids = ctx.submit(exchange, {"op": "order", "orders": [
        {"symbol": "rb2705", "side": "buy", "price": t["Buy"] - 10, "amount": 1},
        {"symbol": "rb2705", "side": "buy", "price": t["Buy"] - 20, "amount": 1},
        {"symbol": "rb2705", "side": "buy", "price": t["Buy"] - 30, "amount": 1}
    ]})
    if isinstance(ids, CtxError):
        Log("整批没有发出:", ids)
        return
    acks = collect_acks(ids)
    placed = []
    for lid in ids:
        a = acks.get(lid)
        if a is None:
            Log(lid, "没有应答")
        elif a.ok:
            placed.append(lid)
            Log(lid, "订单号", a.id)
        else:
            Log(lid, "失败", a.error)
    if not placed:
        return
    Sleep(5000)
    items = [{"symbol": "rb2705", "id": lid} for lid in placed]
    cids = ctx.submit(exchange, {"op": "cancel", "orders": items})
    if isinstance(cids, CtxError):
        Log("撤单没有发出:", cids)
        return
    cacks = collect_acks(cids)
    for r in cids:
        Log("撤单", r, cacks[r].status if r in cacks else "没有应答")
```

```rust
use sdk::ctx::{EventExt, OrderAckView};
use std::collections::HashMap;

fn collect_acks(req_ids: &[String]) -> HashMap<String, OrderAckView> {
    let mut acks = HashMap::new();
    let t0 = Unix();
    while acks.len() < req_ids.len() && Unix() - t0 < 10 {
        match ctx::poll(&[ctx::STREAM_ORDER_ACK], Some(1000)) {
            ctx::Polled::Event(ev) => {
                if let Some(a) = ev.order_ack().filter(|a| req_ids.contains(&a.req_id)) {
                    acks.insert(a.req_id.clone(), a);
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
    acks
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    let Ok(t) = exchange.GetTicker("rb2705") else { return };
    let items: Vec<String> = (1..=3)
        .map(|i| {
            format!(
                r#"{{"symbol":"rb2705","side":"buy","price":{},"amount":1}}"#,
                t.Buy - 10.0 * i as f64
            )
        })
        .collect();
    let req = format!(r#"{{"op":"order","orders":[{}]}}"#, items.join(","));
    let ids = match ctx::submit_batch(exchange, &req) {
        Ok(ids) => ids,
        Err(e) => {
            Log!("整批没有发出:", e);
            return;
        }
    };
    let acks = collect_acks(&ids);
    let mut placed = Vec::new();
    for lid in &ids {
        match acks.get(lid) {
            None => Log!(lid, "没有应答"),
            Some(a) if a.ok => {
                placed.push(lid.clone());
                Log!(lid, "订单号", a.id);
            }
            Some(a) => Log!(lid, "失败", a.error),
        }
    }
    if placed.is_empty() {
        return;
    }
    Sleep(5000);
    let items: Vec<String> = placed
        .iter()
        .map(|lid| format!(r#"{{"symbol":"rb2705","id":"{}"}}"#, lid))
        .collect();
    let creq = format!(r#"{{"op":"cancel","orders":[{}]}}"#, items.join(","));
    match ctx::submit_batch(exchange, &creq) {
        Ok(cids) => {
            let cacks = collect_acks(&cids);
            for r in &cids {
                let st = cacks.get(r).map(|a| a.status).unwrap_or("没有应答");
                Log!("撤单", r, st);
            }
        }
        Err(e) => Log!("撤单没有发出:", e),
    }
}
```

```req```的字段：

| 字段 | 说明 |
| - | - |
| op | ```order```下单，```cancel```撤单，必填 |
| symbol | 合约代码，例如```rb2705```，必填 |
| side | 下单方向：```buy```买入，```sell```卖出。不带开平选项时为开仓 |
| price | 委托价格；市价单可以不传 |
| amount | 委托手数，必须大于```0``` |
| type | 订单类型：```limit```（默认，限价单）、```market```（市价单） |
| tif | 有效期：省略为当日有效，```ioc```或```fak```（立即成交剩余撤销）、```fok```（全部成交否则撤销） |
| reduceOnly、extra | 平仓选项，与`ctx.order`的```options```相同：```extra.direction```写开平方向串（```closebuy_today```等），或用```reduceOnly: true```发普通平仓 |
| id | 撤单的目标订单：订单号，或本次运行中```ctx.submit()```返回的localId |
| orders | 批量请求的数组，每一项写一笔的字段（不写```op```），全部与外层的```op```相同，一批最多100笔 |

下单需要```symbol```、```side```、```amount```（限价单还需要```price```），撤单需要```symbol```、```id```。只接受上表中的字段：有未知字段、字段类型不对时不发出请求，返回错误。客户端订单号只能由托管者生成，传```clientId```字段返回错误。

调用过程：

- 整批先校验：任何一笔不合法时整批返回```Error```对象，一笔也不发出。
- 校验通过后立即返回请求号，不等撮合；各笔随后按发出顺序、按`ctx.order`同样的规则在模拟账户中撮合，先发的下单一定先于后发的撤单处理。一批中的各笔互不影响，可能部分成功，每一笔各自有一条应答事件。
- 订单之后的状态变化和成交照常由```private```私有流推送，见`ctx.subscribe`。
- ```exchange.IO("wsTrade", "connect")```、```exchange.IO("wsTrade", "status")```在模拟交易账户上始终返回就绪的连接状态```{state: "ready", inFlight: 0, lastError: null, connectedForMs: null, usage: []}```（```inFlight```为已发出、还没撮合的请求数），不需要提前调用。

应答事件（```kind```为```ack```，```type```、```channel```都为```ack```）在内置事件流```ctx.STREAM_ORDER_ACK```（值为```4```）上，每一笔请求一条，只投给调用```ctx.submit()```的线程，不需要订阅：```ctx.poll([ctx.STREAM_ORDER_ACK], timeout)```只取应答，```ctx.poll([], timeout)```与订阅的事件一起取，其它线程取不到。除公共字段外，应答的内容在```ev.ack```子对象里，有以下字段：

| 字段 | 类型 | 说明 |
| - | - | - |
| reqId | string | 请求号，即```ctx.submit()```的返回值（批量时为数组中对应的一项） |
| op | string | ```order```（下单）或```cancel```（撤单） |
| status | string | ```ok```成功（下单得到订单号，或撤单成功），```failed```失败（资金不足、价格或手数不合规则、撤单时订单已经成交或撤销等）。模拟交易账户在本地撮合，不会出现```unknown```（状态未知） |
| ok | bool | ```status```为```ok```时为```true``` |
| id | string | 订单号：下单成功时为新订单号，撤单时为目标订单号；下单失败时为空字符串 |
| clientId | string | 目标订单的客户端订单号：下单时为localId；按localId撤单时为该localId，按订单号撤单时为空字符串 |
| error | string | 失败原因；成功时为空字符串，最长127字节 |
| reason | number | 统一原因码：```0```无，```4```拒绝 |
| reasonText | string | ```reason```的说明 |
| exchTime | number | 应答时间（毫秒）；下单失败时为空值 |
| latencyMs | number | 往返耗时（毫秒）：从请求发出前一刻到托管者拿到结果 |

```symbol```、```ex```是这一笔的合约与账户下标；```time```、```nano```为托管者收到应答的时间，见`ctx.poll`。

localId由托管者生成，重启后也不会重复。本次运行中发出的localId会被记住，可以直接作为`ctx.cancel`或```ctx.submit()```撤单的```id```；重新启动之后请用订单号撤单。

每个线程的应答队列最多保存1024条，满了丢弃最旧的一条，丢弃的累计数在```ctx.connectors()[i].acksDropped```中；从不取应答的策略内存不会增长，但会丢失应答，要持续调用```ctx.poll()```取走。线程结束之后才到达的应答被丢弃。

```Python```中为```ctx.submit(ex, req)```，```req```是字典，字段相同；单笔返回请求号字符串，批量返回列表，失败返回```CtxError```对象（不抛出异常），用```isinstance(r, CtxError)```判断；应答事件是字典，字段同上。```Rust```中单笔为```ctx::submit(ex, req_json: &str) -> Result<String, String>```，批量为```ctx::submit_batch(ex, req_json: &str) -> Result<Vec<String>, String>```，请求写成JSON字符串；应答事件用```ev.order_ack()```读取（```OrderAckView```：```req_id```、```op```、```status```、```ok```、```id```、```client_id```、```symbol```、```error```、```reason```、```reason_text```、```exch_time```（```Option<i64>```）、```latency_ms```、```time```），事件流ID为```ctx::STREAM_ORDER_ACK```。

See also: `ctx.order`, `ctx.cancel`, `ctx.poll`, `ctx.subscribe`

#### Subscription

订阅对象，由`ctx.subscribe`返回，代表一路推送订阅，可直接传给`ctx.poll`，只获取这一路的事件。订阅对象归属于创建它的线程：该订阅的事件只投递给这个线程，也只有这个线程能退订。批量订阅（```symbol```传入数组）返回订阅对象数组，调用数组的```unsubscribe()```可一次退订全部元素，该数组也可以直接传给```ctx.poll()```。
订阅对象具有以下只读属性，```JSON.stringify(sub)```的结果仅包含这些属性：
| 属性 | 类型 | 说明 |
| - | - | - |
| id | number | 事件流ID，该订阅产生的事件的```ev.stream```等于此值。同一线程中身份相同的订阅，其```id```相同 |
| ex | number | 账户在```exchanges```数组中的索引 |
| channel | string | 频道：```ticker```、```bbo```、```depth```、```trade```、```kline```、```private``` |
| symbol | string | 合约代码；```private```订阅为空字符串 |
| depth | number | ```depth```订阅时传入的档位数（国内期货为```0```或```5```，均为五档），其他订阅为```0``` |
| interval | number | ```kline```订阅的周期（秒），其他订阅为```0``` |
| group | string | 订阅分组名，默认分组为空字符串（国内期货CTP仅有一条连接，分组不生效） |
方法：`book`读取该深度订阅的订单簿；`positions`、`balances`读取私有订阅维护的最新持仓和余额；`unsubscribe`用于退订。
在```Python```中为```Subscription```对象，属性相同且只读，```info()```返回由这些属性组成的字典；批量订阅返回```SubscriptionList```（```list```的子类），其```unsubscribe()```可退订全部元素。在```Rust```中对应```ctx::subscribe()```（批量订阅为```ctx::subscribe_many()```）返回的```ctx::Sub```，属性以方法形式提供：```id()```、```ex()```、```channel()```、```depth()```、```interval()```。

##### Subscription.book

```
book()
book(n)
```

读取该深度订阅自身维护的订单簿，仅适用于```channel```为```depth```的订阅。

Parameters:

- `n` (number, optional): 每一侧返回的档位数。不传时为订阅时指定的档位数（订阅时未指定档位数则为```5```）。

Returns (object): ```{bids: [[价格, 数量], ...], asks: [[价格, 数量], ...]}```，其中```bids```按价格从高到低排列，```asks```按价格从低到高排列，价格和数量均为实数。尚未收到完整的订单簿时，两侧均为空数组。

订阅5档订单簿，每次更新时读取买一价、卖一价及前5档的挂单总量。

```javascript
function main() {
    var sub = ctx.subscribe(exchange, {channel: "depth", symbol: "rb2705", depth: 5})
    while (true) {
        var ev = ctx.poll(sub, 1000)
        if (!ev || ev.kind !== "depth") {
            continue
        }
        var book = sub.book(5)          // 也可以写ev.book(5)
        if (book.bids.length === 0 || book.asks.length === 0) {
            continue                    // 还没有收到完整的订单簿
        }
        var bidQty = 0
        var askQty = 0
        book.bids.forEach(function(level) { bidQty += level[1] })
        book.asks.forEach(function(level) { askQty += level[1] })
        Log("bid1:", book.bids[0][0], "ask1:", book.asks[0][0])
        Log("top 5 bidQty:", bidQty, "askQty:", askQty)
    }
}
```

```python
def main():
    sub = ctx.subscribe(exchange, {"channel": "depth", "symbol": "rb2705", "depth": 5})
    while True:
        ev = ctx.poll(sub, 1000)
        if ev is None or ev.kind != "depth":
            continue
        book = sub.book(5)              # 也可以写ev.book(5)
        if not book["bids"] or not book["asks"]:
            continue                    # 还没有收到完整的订单簿
        bid_qty = sum(level[1] for level in book["bids"])
        ask_qty = sum(level[1] for level in book["asks"])
        Log("bid1:", book["bids"][0][0], "ask1:", book["asks"][0][0])
        Log("top 5 bidQty:", bid_qty, "askQty:", ask_qty)
```

```rust
fn main() {
    let sub = ctx::subscribe(exchange, ctx::SubOpts::depth(5).symbol("rb2705")).unwrap();
    loop {
        match ctx::poll(&[sub.id()], Some(1000)) {
            ctx::Polled::Event(_) => {
                let book = match sub.book(5) {
                    Ok(b) => b,
                    Err(e) => panic!("book failed: {e}"),
                };
                if book.bids.is_empty() || book.asks.is_empty() {
                    continue;
                }
                let bid_qty: f64 = book.bids.iter().map(|l| l.1).sum();
                let ask_qty: f64 = book.asks.iter().map(|l| l.1).sum();
                Log!("bid1:", book.bids[0].0, "ask1:", book.asks[0].0);
                Log!("top 5 bidQty:", bid_qty, "askQty:", ask_qty);
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

深度事件（```kind```为```depth```）仅表示订单簿已更新，不携带档位数据。订单簿在托管者内根据交易所推送持续更新，与策略获取事件的快慢无关，任何时候读取到的都是最新的完整订单簿。深度事件的```ev.book(n)```读取的是同一个订单簿。

国内期货CTP的深度订阅为五档行情，只需要前几档时，可用```book(n)```读取前```n```档。对于交易所只提供一档行情的合约，订单簿中只有买一和卖一。

对非深度订阅调用，或在订阅对象已退订后调用，都会抛出异常。

```Python```中为```sub.book(n=None)```，返回```{"bids": [[价格, 数量], ...], "asks": [...]}```字典（也可以写作```b.bids```），深度事件同样提供```ev.book(n)```。```Rust```中为```sub.book(n: usize) -> Result<ctx::Book, String>```，```ctx::Book```的```bids```、```asks```类型为```Vec<(f64, f64)>```（价格、数量）；引入```sdk::ctx::EventExt```后，深度事件也可以使用```ev.book(n)```。```ctx::Sub```可以复制，传入其他线程后同样能读取该订单簿（但退订仍只能在创建该订阅的线程中进行）。

See also: `positions`, `balances`, `unsubscribe`, `ctx.subscribe`, `exchange.GetDepth`

##### Subscription.positions

```
positions()
```

读取私有订阅根据推送维护的最新持仓，仅适用于```channel```为```private```的订阅。

Returns (array / 空值): 持仓数组，每个元素为某个持仓槽当前的完整状态，按品种和持仓槽排序；账户快照尚未就绪时返回空值。

订阅私有流，在账户快照就绪时输出全部持仓。

```javascript
function main() {
    var acct = ctx.subscribe(exchange, {channel: "private"})
    while (true) {
        var ev = ctx.poll([], 1000)
        if (!ev || ev.stream !== acct.id) {
            continue
        }
        var ready = ev.kind === "status" && ev.status.prefillStatus === 1
        if (ready || (ev.channel === "positions" && !ev.position.snapshot)) {
            var positions = acct.positions()
            if (positions === null) {
                continue                    // 账户快照尚未就绪
            }
            positions.forEach(function(p) {
                Log(p.symbol, p.posSide, "qty:", p.qty, "avgPx:", p.avgPx, "profit:", p.profit)
            })
        }
    }
}
```

```python
def main():
    acct = ctx.subscribe(exchange, {"channel": "private"})
    while True:
        ev = ctx.poll([], 1000)
        if ev is None or ev.stream != acct.id:
            continue
        ready = ev.kind == "status" and ev.status.prefillStatus == 1
        if ready or (ev.channel == "positions" and not ev.position.snapshot):
            positions = acct.positions()
            if positions is None:
                continue                    # 账户快照尚未就绪
            for p in positions:
                # 交易所未推送的金额字段不在字典中，需用get读取
                profit = p.get("profit")
                Log(p.symbol, p.posSide, "qty:", p.qty, "avgPx:", p.avgPx, "profit:", profit)
```

```rust
use sdk::ctx::EventExt;

fn main() {
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    loop {
        match ctx::poll(&[], Some(1000)) {
            ctx::Polled::Event(ev) if ev.stream() == acct.id() => {
                if ev.channel() != "private" && ev.channel() != "positions" {
                    continue;
                }
                match acct.positions() {
                    Ok(Some(rows)) => {
                        for p in rows {
                            Log!(p.symbol, p.pos_side, "qty:", p.qty, "avgPx:", p.avg_px);
                        }
                    }
                    Ok(None) => {}          // 账户快照尚未就绪
                    Err(e) => panic!("positions failed: {e}"),
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

数组元素的字段：

| 字段 | 类型 | 说明 |
| - | - | - |
| symbol | string | 合约代码，例如```rb2705``` |
| side | string | ```buy```（多）或```sell```（空） |
| posSide | string | 持仓槽：```long```（多头）、```short```（空头） |
| qty | number | 持仓数量，单位与`exchange.GetPositions`相同 |
| avgPx | number | 持仓均价 |
| profit、margin | number | 持仓盈亏、保证金；无数据时不包含该字段 |
| time | number | 交易所更新时间（毫秒）；交易所未提供时不包含该字段 |

每个合约的多头、空头各占一行，今仓与昨仓合并（数量相加，均价按数量加权平均）。已平仓（数量为```0```）的持仓不会出现在数组中。

返回空值表示状态未知，而非没有持仓：订阅后，需等到该事件流上收到```channel```为```private```、```ev.status.prefillStatus```为```1```的初始化状态事件后才有数据；最近一次快照失败（例如重连后查询失败）时同样返回空值，直到下一次快照就绪。

国内期货CTP柜台不推送持仓：该持仓数据仅在私有订阅生效时以及与柜台重连后各查询一次（快照），此后的开平仓操作不会更新它。需要获取当前持仓时，请使用`exchange.GetPositions`查询，该函数直接向柜台查询，与推送无关。

非私有订阅或订阅对象已退订时，调用会抛出异常。

```Rust```中为```sub.positions() -> Result<Option<Vec<ctx::PositionRow>>, String>```，```Ok(None)```表示快照尚未就绪；```PositionRow```的字段为```symbol```、```side```、```pos_side```、```qty```、```avg_px```、```profit```、```margin```、```liq_px```、```mark_px```、```leverage```、```time```（金额与时间字段为```Option```类型）。```Python```中为```sub.positions()```，返回字典列表（字段同上，也支持属性访问写法），快照尚未就绪时返回```None```。

See also: `balances`, `book`, `unsubscribe`, `ctx.subscribe`, `exchange.GetPositions`

##### Subscription.balances

```
balances()
```

读取私有订阅根据推送维护的最新余额，仅适用于```channel```为```private```的订阅。

Returns (array / 空值): 余额数组，每个元素表示一种资产当前的完整余额，按资产名称排序；账户快照尚未就绪时返回空值。

订阅私有流，在账户快照就绪时输出可用资金与冻结资金。

```javascript
function main() {
    var acct = ctx.subscribe(exchange, {channel: "private"})
    while (true) {
        var ev = ctx.poll([], 1000)
        if (!ev || ev.stream !== acct.id) {
            continue
        }
        var ready = ev.kind === "status" && ev.status.prefillStatus === 1
        if (!ready && ev.channel !== "balance") {
            continue
        }
        var balances = acct.balances()
        if (balances === null) {
            continue                        // 账户快照还没有就绪
        }
        balances.forEach(function(b) {
            Log(b.asset, "可用:", b.free, "冻结:", b.frozen, "权益:", b.equity)
        })
    }
}
```

```python
def main():
    acct = ctx.subscribe(exchange, {"channel": "private"})
    while True:
        ev = ctx.poll([], 1000)
        if ev is None or ev.stream != acct.id:
            continue
        ready = ev.kind == "status" and ev.status.prefillStatus == 1
        if not ready and ev.channel != "balance":
            continue
        balances = acct.balances()
        if balances is None:
            continue                        # 账户快照还没有就绪
        for b in balances:
            Log(b.asset, "可用:", b.free, "冻结:", b.frozen, "权益:", b.get("equity"))
```

```rust
use sdk::ctx::EventExt;

fn main() {
    let acct = ctx::subscribe(exchange, ctx::SubOpts::private()).unwrap();
    loop {
        match ctx::poll(&[], Some(1000)) {
            ctx::Polled::Event(ev) if ev.stream() == acct.id() => {
                if ev.channel() != "private" && ev.channel() != "balance" {
                    continue;
                }
                if let Ok(Some(rows)) = acct.balances() {
                    for b in rows {
                        Log!(b.asset, "可用:", format!("{:?}", b.free), "冻结:", format!("{:?}", b.frozen));
                    }
                }
            }
            ctx::Polled::Stopped => break,
            _ => {}
        }
    }
}
```

数组元素的字段：

| 字段 | 类型 | 说明 |
| - | - | - |
| asset | string | 账户币种，通常为```CNY``` |
| free | number | 可用数量；交易所推送中没有同口径的值时为```null``` |
| frozen | number | 冻结数量；规则同```free``` |
| equity、upnl、margin | number | 动态权益、持仓盈亏、占用保证金；无对应值时不出现该字段 |
| time | number | 交易所更新时间（毫秒）；交易所未提供时不出现该字段 |

期货账户为单币种保证金账户，数组只有一个元素。

返回空值表示状态未知，而不是没有余额：订阅后，需等到该事件流上收到```channel```为```private```、```ev.status.prefillStatus```为```1```的初始化状态事件后才有数据；最近一次快照失败时也返回空值，直到下一次快照就绪。

国内期货CTP柜台不推送资金变动：该余额仅在私有订阅生效时以及与柜台重连后各查询一次（快照），之后的下单、成交都不会更新它。需要获取当前资金时，请使用`exchange.GetAccount`，它直接向柜台查询，与推送无关。

对非私有订阅或已退订的订阅对象调用时会抛出异常。

```Rust```中为```sub.balances() -> Result<Option<Vec<ctx::BalanceRow>>, String>```，```Ok(None)```表示快照尚未就绪；```BalanceRow```的字段为```asset```、```free```、```frozen```、```equity```、```upnl```、```margin```、```time```（除```asset```外均为```Option```）。```Python```中为```sub.balances()```，返回字典列表（字段同上，也支持属性访问写法），快照尚未就绪时返回```None```。

See also: `positions`, `book`, `unsubscribe`, `ctx.subscribe`, `exchange.GetAccount`

##### Subscription.unsubscribe

```
unsubscribe()
```

退订：释放该订阅对象持有的引用。只有当最后一个引用被释放时，才会真正向交易所发送退订请求。

订阅ticker，收到10条后退订，改为订阅成交推送。

```javascript
function main() {
    var tk = ctx.subscribe(exchange, {channel: "ticker", symbol: "rb2705"})
    var n = 0
    while (n < 10) {
        var ev = ctx.poll(tk, 1000)
        if (ev && ev.kind === "ticker") {
            Log("ticker", ev.ticker.last)
            n++
        }
    }
    tk.unsubscribe()

    // 国内期货的逐笔成交由相邻两次行情推算，每次行情最多一条
    var trades = ctx.subscribe(exchange, {channel: "trade", symbol: "rb2705"})
    while (true) {
        var t = ctx.poll(trades, 1000)
        if (t && t.kind === "trade") {
            Log("trade", t.trade.tradeId, t.trade.side, t.trade.px, t.trade.qty)
        }
    }
}
```

```python
def main():
    tk = ctx.subscribe(exchange, {"channel": "ticker", "symbol": "rb2705"})
    n = 0
    while n < 10:
        ev = ctx.poll(tk, 1000)
        if ev is not None and ev.kind == "ticker":
            Log("ticker", ev.ticker.last)
            n += 1
    tk.unsubscribe()

    # 国内期货的逐笔成交由相邻两次行情推算，每次行情最多一条
    trades = ctx.subscribe(exchange, {"channel": "trade", "symbol": "rb2705"})
    while True:
        t = ctx.poll(trades, 1000)
        if t is not None and t.kind == "trade":
            Log("trade", t.trade.tradeId, t.trade.side, t.trade.px, t.trade.qty)
```

```rust
fn main() {
    let tk = ctx::subscribe(exchange, ctx::SubOpts::ticker().symbol("rb2705")).unwrap();
    let mut n = 0;
    while n < 10 {
        match ctx::poll(&[tk.id()], Some(1000)) {
            ctx::Polled::Event(_) => n += 1,
            ctx::Polled::Stopped => return,
            _ => {}
        }
    }
    tk.unsubscribe().unwrap();
    Log!("ticker unsubscribed after", n, "events");
}
```

订阅归属于创建它的线程：在线程中订阅相同的内容会得到独立的事件流，且只能退订自己创建的订阅；主线程通过批量订阅返回的数组一次性退订两路订阅。

```javascript
function main() {
    var subs = ctx.subscribe(0, {channel: "ticker", symbol: ["rb2705", "hc2705"]})
    var t = threading.Thread(function() {
        // 线程里订阅同样的内容：得到自己的事件流，id与主线程的不同
        var mine = ctx.subscribe(0, {channel: "ticker", symbol: "rb2705"})
        var id = mine.id
        mine.unsubscribe()       // 自己的订阅可以退订
        return id
    })
    Log("main stream:", subs[0].id, "thread stream:", t.join().ret)
    subs.unsubscribe()           // 主线程退订自己的两路
}
```

```python
import threading

def main():
    subs = ctx.subscribe(0, {"channel": "ticker", "symbol": ["rb2705", "hc2705"]})

    def worker():
        # 线程里订阅同样的内容：得到自己的事件流，id与主线程的不同
        mine = ctx.subscribe(0, {"channel": "ticker", "symbol": "rb2705"})
        Log("main stream:", subs[0].id, "thread stream:", mine.id)
        mine.unsubscribe()               # 自己的订阅可以退订
        try:
            subs[0].unsubscribe()        # 订阅属于主线程，这里会抛出异常
        except Exception as e:
            Log("cannot unsubscribe here:", e)

    t = threading.Thread(target=worker)
    t.start()
    t.join()
    subs.unsubscribe()                   # 主线程退订自己的两路
```

在同一个线程中，身份相同（账户、品种、频道、档数、周期均相同）的订阅共享同一路事件流，每调用一次`ctx.subscribe`，引用计数加一。```unsubscribe()```只释放本对象持有的那一个引用，同一路订阅中的其他订阅对象不受影响，仍会正常收到事件；其他线程订阅的相同内容也各自持有独立的引用。所有引用都释放后，托管者才会向交易所退订，此后迟到的事件将被丢弃。

只有创建该订阅的线程才能退订：在其他线程中调用会抛出异常（错误信息包含```belongs to another thread```），订阅仍保持有效。线程结束时，其持有的全部订阅会自动退订。

批量订阅返回的数组同样提供```unsubscribe()```方法，可一次性退订数组中的全部元素（每个元素各释放一个引用）。

对同一个订阅对象重复调用```unsubscribe()```不会产生任何效果；订阅被交易所拒绝（收到```ev.status.prefillStatus```为```2```的初始化状态事件）后调用，同样不会产生任何效果。退订后不能再调用该对象的```book()```、```positions()```、```balances()```方法。

退订后再次订阅相同的内容，将获得新的事件流ID。

```Python```中为```sub.unsubscribe()```，批量订阅返回的```SubscriptionList```同样提供```unsubscribe()```方法。```Rust```中为```sub.unsubscribe() -> Result<(), String>```，在其他线程中调用会返回```Err```。```ctx::Sub```可以复制，引用数按```ctx::subscribe()```的调用次数计算：每调用一次```ctx::subscribe()```，对应调用一次```unsubscribe()```，不要对复制出来的同一个句柄重复退订。

See also: `book`, `positions`, `balances`, `ctx.subscribe`

### TA

平台内置的常用技术指标函数，传入K线数据（`Record`数组）或数值数组，返回指标数值数组。

支持JavaScript、Python、Rust。更多指标见`talib`库。

#### TA.MACD

```
TA.MACD(inReal)
TA.MACD(inReal, optInFastPeriod, optInSlowPeriod, optInSignalPeriod)
```

计算**指数平滑异同移动平均线（MACD）指标**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快周期。
- `optInSlowPeriod` (number, optional): 慢周期。
- `optInSignalPeriod` (number, optional): 信号周期。

Returns (array): 二维数组，其结构为```[DIF, DEA, MACD]```。

测试```TA.MACD()```函数：

```javascript
function main(){
    // 可以填入不同k线周期，比如PERIOD_M1,PERIOD_M30,PERIOD_H1......
    var records = exchange.GetRecords(PERIOD_M15)
    var macd = TA.MACD(records, 12, 26, 9)
    // 观看日志可得知返回三个数组，分别对应DIF，DEA，MACD
    Log("DIF:", macd[0], "DEA:", macd[1], "MACD:", macd[2])
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M15)
    macd = TA.MACD(r, 12, 26, 9)
    Log("DIF:", macd[0], "DEA:", macd[1], "MACD:", macd[2])
```

```rust
fn main() {
    // 可以填入不同k线周期，比如PERIOD_M1,PERIOD_M30,PERIOD_H1......
    let records = exchange.GetRecords(None, PERIOD_M15, None).unwrap();
    let macd = TA.MACD(&records, 12, 26, 9);
    // 观看日志可得知返回三个数组，分别对应DIF，DEA，MACD
    Log!("DIF:", macd[0], "DEA:", macd[1], "MACD:", macd[2]);
}
```

优宽量化的```TA```指标库对常用指标算法进行了优化，支持```JavaScript```、```Python```、```Rust```语言策略调用，详见[开源TA库代码](https://www.youquant.com/bbs-topic/8293)。

```TA.MACD()```函数的```optInFastPeriod```、```optInSlowPeriod```、```optInSignalPeriod```参数默认值分别为```12```、```26```、```9```。

See also: `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.KDJ

```
TA.KDJ(inReal)
TA.KDJ(inReal, period, kPeriod, dPeriod)
```

计算**随机指标（KDJ）**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K 线数据。
- `period` (number, optional): 第一个周期参数。
- `kPeriod` (number, optional): 第二个周期参数。
- `dPeriod` (number, optional): 第三个周期参数。

Returns (array): 二维数组，其结构为：```[K, D, J]```。

测试```TA.KDJ()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M15)
    var kdj = TA.KDJ(records, 9, 3, 3)
    Log("k:", kdj[0], "d:", kdj[1], "j:", kdj[2])
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M15)
    kdj = TA.KDJ(r, 9, 3, 3)
    Log("k:", kdj[0], "d:", kdj[1], "j:", kdj[2])
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M15, None).unwrap();
    let kdj = TA.KDJ(&records, 9, 3, 3);
    Log!("k:", kdj[0], "d:", kdj[1], "j:", kdj[2]);
}
```

```TA.KDJ()```函数的```period```、```kPeriod```、```dPeriod```参数的默认值分别为：```9```、```3```、```3```。

See also: `TA.MACD`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.RSI

```
TA.RSI(inReal)
TA.RSI(inReal, optInTimePeriod)
```

计算**相对强弱指标**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K 线数据。
- `optInTimePeriod` (number, optional): 计算周期。

Returns (array): 一维数组。

测试```TA.RSI()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30)
    var rsi = TA.RSI(records, 14)
    Log(rsi)
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M30)
    rsi = TA.RSI(r, 14)
    Log(rsi)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M30, None).unwrap();
    let rsi = TA.RSI(&records, 14);
    Log!(rsi);
}
```

```TA.RSI()```函数中```optInTimePeriod```参数的默认值为```14```。

See also: `TA.MACD`, `TA.KDJ`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.ATR

```
TA.ATR(inPriceHLC)
TA.ATR(inPriceHLC, optInTimePeriod)
```

计算**平均真实波幅指标**。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 计算周期。

Returns (array): 一维数组。

测试```TA.ATR()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30)
    var atr = TA.ATR(records, 14)
    Log(atr)
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M30)
    atr = TA.ATR(r, 14)
    Log(atr)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M30, None).unwrap();
    let atr = TA.ATR(&records, 14);
    Log!(atr);
}
```

```TA.ATR()```函数的```optInTimePeriod```参数默认值为```14```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.OBV

```
TA.OBV(inReal)
```

计算**能量潮指标（OBV）**。

Parameters:

- `inReal` ({@struct/Record Record}数组, required): K线数据（计算时使用K线数据中的收盘价与成交量）。

Returns (array): 一维数组。

测试```TA.OBV()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30)
    var obv = TA.OBV(records)
    Log(obv)
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M30)
    obv = TA.OBV(r)
    Log(obv)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M30, None).unwrap();
    let obv = TA.OBV(&records);
    Log!(obv);
}
```

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.MA

```
TA.MA(inReal)
TA.MA(inReal, optInTimePeriod)
```

计算**移动平均线（MA）指标**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K 线数据。
- `optInTimePeriod` (number, optional): 计算周期。

Returns (array): 一维数组。

测试```TA.MA()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30)
    var ma = TA.MA(records, 14)
    Log(ma)
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M30)
    ma = TA.MA(r, 14)
    Log(ma)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M30, None).unwrap();
    let ma = TA.MA(&records, 14);
    Log!(ma);
}
```

```TA.MA()```函数中```optInTimePeriod```参数的默认值为```9```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.EMA

```
TA.EMA(inReal)
TA.EMA(inReal, optInTimePeriod)
```

计算**指数移动平均线指标（EMA）**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): 计算所依据的K线数据。
- `optInTimePeriod` (number, optional): 指标的计算周期。

Returns (array): 一维数组。

测试```TA.EMA()```函数：

```javascript
function main(){
    var records = exchange.GetRecords()
    // 判断K线Bar数量是否满足指标计算周期
    if (records && records.length > 9) {
        var ema = TA.EMA(records, 9)
        Log(ema)
    }
}
```

```python
def main():
    r = exchange.GetRecords()
    if r and len(r) > 9:
        ema = TA.EMA(r, 9)
        Log(ema)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    // 判断K线Bar数量是否满足指标计算周期
    if records.len() > 9 {
        let ema = TA.EMA(&records, 9);
        Log!(ema);
    }
}
```

```TA.EMA()```函数的```optInTimePeriod```参数默认值为：```9```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.BOLL

```
TA.BOLL(inReal)
TA.BOLL(inReal, period, multiplier)
```

计算**布林带指标（Bollinger Bands）**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `period` (number, optional): 计算周期。
- `multiplier` (number, optional): 标准差乘数。

Returns (array): 二维数组，其结构为：```[upLine, midLine, downLine]```。

测试```TA.BOLL()```函数：

```javascript
function main() {
    var records = exchange.GetRecords()
    if(records && records.length > 20) {
        var boll = TA.BOLL(records, 20, 2)
        var upLine = boll[0]
        var midLine = boll[1]
        var downLine = boll[2]
        Log(upLine)
        Log(midLine)
        Log(downLine)
    }
}
```

```python
def main():
    r = exchange.GetRecords()
    if r and len(r) > 20:
        boll = TA.BOLL(r, 20, 2)
        upLine = boll[0]
        midLine = boll[1]
        downLine = boll[2]
        Log(upLine)
        Log(midLine)
        Log(downLine)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    if records.len() > 20 {
        let [upLine, midLine, downLine] = TA.BOLL(&records, 20, 2.0);
        Log!(upLine);
        Log!(midLine);
        Log!(downLine);
    }
}
```

```TA.BOLL()```函数的```period```、```multiplier```参数的默认值分别为：```20```、```2```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.Alligator

```
TA.Alligator(inReal)
TA.Alligator(inReal, jawLength, teethLength, lipsLength)
```

计算**鳄鱼线指标**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `jawLength` (number, optional): 下颚线周期。
- `teethLength` (number, optional): 牙齿线周期。
- `lipsLength` (number, optional): 上唇线周期。

Returns (array): 二维数组，其结构为：```[jawLine, teethLine, lipsLine]```。

测试```TA.Alligator()```函数：

```javascript
function main(){
    var records = exchange.GetRecords()
    var alligator = TA.Alligator(records)
    Log("jawLine:", alligator[0])
    Log("teethLine:", alligator[1])
    Log("lipsLine:", alligator[2])
}
```

```python
def main():
    records = exchange.GetRecords()
    alligator = TA.Alligator(records)
    Log("jawLine:", alligator[0])
    Log("teethLine:", alligator[1])
    Log("lipsLine:", alligator[2])
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    let alligator = TA.Alligator(&records, None, None, None);
    Log!("jawLine:", alligator[0]);
    Log!("teethLine:", alligator[1]);
    Log!("lipsLine:", alligator[2]);
}
```

```TA.Alligator()```函数的```jawLength```、```teethLength```、```lipsLength```参数的默认值分别为：```13```、```8```、```5```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

#### TA.CMF

```
TA.CMF(inReal)
TA.CMF(inReal, periods)
```

计算**蔡金资金流量指标**。

Parameters:

- `inReal` ({@struct/Record Record}数组, required): K线数据（计算时使用K线数据中的最高价、最低价、收盘价和成交量）。
- `periods` (number, optional): 计算周期，默认值为20。

Returns (array): 一维数组。

测试```TA.CMF()```函数：

```javascript
function main() {
    var records = exchange.GetRecords()
    var cmf = TA.CMF(records)
    Log(cmf)
}
```

```python
def main():
    records = exchange.GetRecords()
    cmf = TA.CMF(records)
    Log(cmf)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    let cmf = TA.CMF(&records, None);
    Log!(cmf);
}
```

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.Highest`, `TA.Lowest`

#### TA.Highest

```
TA.Highest(inReal)
TA.Highest(inReal, period, attr)
```

计算**周期最高价**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `period` (number, optional): 周期。
- `attr` (string, optional): 属性，可选值：```Open```、```Close```、```Low```、```High```、```Volume```、```OpenInterest```。

Returns (number): 最近指定周期内某个属性的最大值，不包含当前Bar。

测试```TA.Highest()```函数：

```javascript
function main() {
    var records = exchange.GetRecords()
    var highestForOpen = TA.Highest(records, 10, "Open")
    Log(highestForOpen)
}
```

```python
def main():
    records = exchange.GetRecords()
    highestForOpen = TA.Highest(records, 10, "Open")
    Log(highestForOpen)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    // 传入开盘价数值序列，计算最近10个周期的最高开盘价（不包含当前Bar）
    let opens: Vec<f64> = records.iter().map(|r| r.Open).collect();
    let highestForOpen = TA.Highest(&opens, 10);
    Log!(highestForOpen);
}
```

例如调用```TA.Highest(records, 30, "High")```函数。如果周期参数```period```设置为```0```，则计算```inReal```参数传入的K线数据的所有```Bar```；如果不指定属性参数```attr```，则将```inReal```参数传入的K线数据视为普通数组。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Lowest`

#### TA.Lowest

```
TA.Lowest(inReal)
TA.Lowest(inReal, period, attr)
```

计算**周期最低价**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `period` (number, optional): 计算周期。
- `attr` (string, optional): 属性，可选值为：```Open```、```Close```、```Low```、```High```、```Volume```、```OpenInterest```。

Returns (number): 最近一定周期内某个属性的最小值，不包含当前Bar。

测试```TA.Lowest()```函数：

```javascript
function main() {
    var records = exchange.GetRecords()
    var lowestForOpen = TA.Lowest(records, 10, "Open")
    Log(lowestForOpen)
}
```

```python
def main():
    records = exchange.GetRecords()
    lowestForOpen = TA.Lowest(records, 10, "Open")
    Log(lowestForOpen)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, None, None).unwrap();
    // 传入开盘价数值序列，计算最近10个周期的最低开盘价（不包含当前Bar）
    let opens: Vec<f64> = records.iter().map(|r| r.Open).collect();
    let lowestForOpen = TA.Lowest(&opens, 10);
    Log!(lowestForOpen);
}
```

例如调用```TA.Lowest(records, 30, "Low")```函数时，如果周期参数```period```设置为```0```，则表示对```inReal```参数传入的K线数据的所有```Bar```进行计算；如果未指定属性参数```attr```，则将```inReal```参数传入的K线数据视为普通数组。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`

#### TA.SMA

```
TA.SMA(inReal)
TA.SMA(inReal, optInTimePeriod)
```

计算**简单移动平均指标（SMA）**。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 计算周期。

Returns (array): 一维数组。

测试```TA.SMA()```函数：

```javascript
function main(){
    var records = exchange.GetRecords(PERIOD_M30)
    var sma = TA.SMA(records, 14)
    Log(sma)
}
```

```python
def main():
    r = exchange.GetRecords(PERIOD_M30)
    sma = TA.SMA(r, 14)
    Log(sma)
```

```rust
fn main() {
    let records = exchange.GetRecords(None, PERIOD_M30, None).unwrap();
    let sma = TA.SMA(&records, 14);
    Log!(sma);
}
```

```TA.SMA()```函数的```optInTimePeriod```参数默认值为：```9```。

See also: `TA.MACD`, `TA.KDJ`, `TA.RSI`, `TA.ATR`, `TA.OBV`,  `TA.MA`, `TA.EMA`, `TA.BOLL`, `TA.Alligator`, `TA.CMF`, `TA.Highest`, `TA.Lowest`

### Talib

TA-Lib的指标函数，传入K线数据（`Record`数组）或数值数组，参数与返回值的形式与TA-Lib一致。

仅支持JavaScript、Python；Rust策略使用`TA`库。各函数页的备注给出TA-Lib文档中的原型与默认参数。

#### talib.CDL2CROWS

```
talib.CDL2CROWS(inPriceOHLC)
```

识别两只乌鸦（Two Crows）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别两只乌鸦形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL2CROWS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL2CROWS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL2CROWS()```函数在talib库文档中的描述为：```CDL2CROWS(Records[Open,High,Low,Close]) = Array(outInteger)```

对于```Python```语言的调用，传参方式有所不同，需要根据上述描述中的```Records[Open,High,Low,Close]```进行传参。

例如，将变量```records```（即参数```inPriceOHLC```，类型为`Record`结构数组）拆分为：
```Open```列表：在Python中写作```records.Open```。
```High```列表：在Python中写作```records.High```。
```Low```列表：在Python中写作```records.Low```。
```Close```列表：在Python中写作```records.Close```。

Python策略代码中的调用方式：

```python

talib.CDL2CROWS(records.Open, records.High, records.Low, records.Close)

```

其他```talib```指标的调用方式与此类似，不再赘述。

#### talib.CDL3BLACKCROWS

```
talib.CDL3BLACKCROWS(inPriceOHLC)
```

识别三只乌鸦（Three Black Crows）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别3只黑乌鸦形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3BLACKCROWS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3BLACKCROWS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3BLACKCROWS()```函数在talib库文档中的描述为：```CDL3BLACKCROWS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDL3INSIDE

```
talib.CDL3INSIDE(inPriceOHLC)
```

识别三内部上涨和下跌（Three Inside Up/Down）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别3内上下震荡形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3INSIDE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3INSIDE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3INSIDE()```函数在talib库文档中的描述为：```CDL3INSIDE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDL3LINESTRIKE

```
talib.CDL3LINESTRIKE(inPriceOHLC)
```

识别三线打击（Three-Line Strike）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别3线震荡形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3LINESTRIKE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3LINESTRIKE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3LINESTRIKE()```函数在talib库文档中的描述为：```CDL3LINESTRIKE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDL3OUTSIDE

```
talib.CDL3OUTSIDE(inPriceOHLC)
```

识别三外部上涨和下跌（Three Outside Up/Down）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别3外下震荡形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3OUTSIDE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3OUTSIDE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3OUTSIDE()```函数在talib库文档中的描述为：```CDL3OUTSIDE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDL3STARSINSOUTH

```
talib.CDL3STARSINSOUTH(inPriceOHLC)
```

识别南方三星（Three Stars In The South）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别南方三星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3STARSINSOUTH(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3STARSINSOUTH(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3STARSINSOUTH()```函数在talib库文档中的描述为：```CDL3STARSINSOUTH(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDL3WHITESOLDIERS

```
talib.CDL3WHITESOLDIERS(inPriceOHLC)
```

识别三个白兵（Three Advancing White Soldiers）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别三白兵形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDL3WHITESOLDIERS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDL3WHITESOLDIERS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDL3WHITESOLDIERS()```函数在talib库文档中的描述为：```CDL3WHITESOLDIERS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLABANDONEDBABY

```
talib.CDLABANDONEDBABY(inPriceOHLC)
talib.CDLABANDONEDBABY(inPriceOHLC, optInPenetration)
```

识别弃婴（Abandoned Baby）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 穿透系数，默认值为0.3。

Returns (array): 一维数组。

用K线数据识别弃婴形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLABANDONEDBABY(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLABANDONEDBABY(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLABANDONEDBABY()```函数在talib库文档中的描述为：```CDLABANDONEDBABY(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)```

#### talib.CDLADVANCEBLOCK

```
talib.CDLADVANCEBLOCK(inPriceOHLC)
```

识别前进受阻（Advance Block）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别推进形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLADVANCEBLOCK(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLADVANCEBLOCK(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLADVANCEBLOCK()```函数在talib库文档中的描述为：```CDLADVANCEBLOCK(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLBELTHOLD

```
talib.CDLBELTHOLD(inPriceOHLC)
```

识别捉腰带线（Belt-hold）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别带住形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLBELTHOLD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLBELTHOLD(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLBELTHOLD()```函数在talib库文档中的描述为：```CDLBELTHOLD(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLBREAKAWAY

```
talib.CDLBREAKAWAY(inPriceOHLC)
```

识别脱离（Breakaway）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别分离形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLBREAKAWAY(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLBREAKAWAY(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLBREAKAWAY()```函数在talib库文档中的描述为：```CDLBREAKAWAY(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLCLOSINGMARUBOZU

```
talib.CDLCLOSINGMARUBOZU(inPriceOHLC)
```

识别收盘光头光脚线（Closing Marubozu）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别收盘光头光脚形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLCLOSINGMARUBOZU(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLCLOSINGMARUBOZU(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLCLOSINGMARUBOZU()```函数在talib库文档中的描述为：```CDLCLOSINGMARUBOZU(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLCONCEALBABYSWALL

```
talib.CDLCONCEALBABYSWALL(inPriceOHLC)
```

识别藏婴吞没（Concealing Baby Swallow）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别藏婴吞没形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLCONCEALBABYSWALL(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLCONCEALBABYSWALL(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLCONCEALBABYSWALL()```函数在talib库文档中的描述为：```CDLCONCEALBABYSWALL(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLCOUNTERATTACK

```
talib.CDLCOUNTERATTACK(inPriceOHLC)
```

识别反击线（Counterattack）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别反击形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLCOUNTERATTACK(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLCOUNTERATTACK(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLCOUNTERATTACK()```函数在talib库文档中的描述为：```CDLCOUNTERATTACK(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLDARKCLOUDCOVER

```
talib.CDLDARKCLOUDCOVER(inPriceOHLC)
talib.CDLDARKCLOUDCOVER(inPriceOHLC, optInPenetration)
```

识别乌云压顶（Dark Cloud Cover）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 穿透度，默认值为0.5。

Returns (array): 一维数组。

用K线数据识别乌云盖形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLDARKCLOUDCOVER(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLDARKCLOUDCOVER(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLDARKCLOUDCOVER()```函数在talib库文档中的描述为：```CDLDARKCLOUDCOVER(Records[Open,High,Low,Close],Penetration = 0.5) = Array(outInteger)```

#### talib.CDLDOJI

```
talib.CDLDOJI(inPriceOHLC)
```

识别十字星（Doji）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别十字星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLDOJI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLDOJI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLDOJI()```函数在talib库文档中的描述为：```CDLDOJI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLDOJISTAR

```
talib.CDLDOJISTAR(inPriceOHLC)
```

识别跳空十字星（Doji Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别十字星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLDOJISTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLDOJISTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLDOJISTAR()```函数在talib库文档中的描述为：```CDLDOJISTAR(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLDRAGONFLYDOJI

```
talib.CDLDRAGONFLYDOJI(inPriceOHLC)
```

识别蜻蜓十字（Dragonfly Doji）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别蜻蜓十字星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLDRAGONFLYDOJI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLDRAGONFLYDOJI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLDRAGONFLYDOJI()```函数在talib库文档中的描述为：```CDLDRAGONFLYDOJI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLENGULFING

```
talib.CDLENGULFING(inPriceOHLC)
```

识别吞没（Engulfing Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别吞没形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLENGULFING(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLENGULFING(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLENGULFING()```函数在talib库文档中的描述为：```CDLENGULFING(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLEVENINGDOJISTAR

```
talib.CDLEVENINGDOJISTAR(inPriceOHLC)
talib.CDLEVENINGDOJISTAR(inPriceOHLC, optInPenetration)
```

识别黄昏十字星（Evening Doji Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 穿透度，默认值为0.3。

Returns (array): 一维数组。

用K线数据识别黄昏十字星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLEVENINGDOJISTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLEVENINGDOJISTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLEVENINGDOJISTAR()```函数在talib库文档中的描述为：```CDLEVENINGDOJISTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)```

#### talib.CDLEVENINGSTAR

```
talib.CDLEVENINGSTAR(inPriceOHLC)
talib.CDLEVENINGSTAR(inPriceOHLC, optInPenetration)
```

识别黄昏之星（Evening Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 穿透度，默认值为0.3。

Returns (array): 一维数组。

用K线数据识别黄昏之星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLEVENINGSTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLEVENINGSTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLEVENINGSTAR()```函数在talib库文档中的描述为：```CDLEVENINGSTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)```

#### talib.CDLGAPSIDESIDEWHITE

```
talib.CDLGAPSIDESIDEWHITE(inPriceOHLC)
```

识别向上/向下跳空并列阳线（Up/Down-gap side-by-side white lines）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别上/下间隙并排的白色线条形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLGAPSIDESIDEWHITE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLGAPSIDESIDEWHITE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLGAPSIDESIDEWHITE()```函数在talib库文档中的描述为：```CDLGAPSIDESIDEWHITE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLGRAVESTONEDOJI

```
talib.CDLGRAVESTONEDOJI(inPriceOHLC)
```

计算**墓碑十字线（Gravestone Doji）**K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别墓碑十字线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLGRAVESTONEDOJI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLGRAVESTONEDOJI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLGRAVESTONEDOJI()```函数在talib库文档中的描述为：```CDLGRAVESTONEDOJI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHAMMER

```
talib.CDLHAMMER(inPriceOHLC)
```

识别锤头线（Hammer）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别锤形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHAMMER(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHAMMER(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHAMMER()```函数在talib库文档中的描述为：```CDLHAMMER(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHANGINGMAN

```
talib.CDLHANGINGMAN(inPriceOHLC)
```

识别上吊线（Hanging Man）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别吊人形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHANGINGMAN(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHANGINGMAN(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHANGINGMAN()```函数在talib库文档中的描述为：```CDLHANGINGMAN(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHARAMI

```
talib.CDLHARAMI(inPriceOHLC)
```

识别母子线（Harami Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别阴阳线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHARAMI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHARAMI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHARAMI()```函数在talib库文档中的描述为：```CDLHARAMI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHARAMICROSS

```
talib.CDLHARAMICROSS(inPriceOHLC)
```

识别十字孕线（Harami Cross Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别交叉阴阳线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHARAMICROSS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHARAMICROSS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHARAMICROSS()```函数在talib库文档中的描述为：```CDLHARAMICROSS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHIGHWAVE

```
talib.CDLHIGHWAVE(inPriceOHLC)
```

识别风高浪大线（High-Wave Candle）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别长脚十字线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHIGHWAVE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHIGHWAVE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHIGHWAVE()```函数在talib库文档中的描述为：```CDLHIGHWAVE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHIKKAKE

```
talib.CDLHIKKAKE(inPriceOHLC)
```

识别陷阱（Hikkake Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别陷阱形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHIKKAKE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHIKKAKE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHIKKAKE()```函数在talib库文档中的描述为：```CDLHIKKAKE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHIKKAKEMOD

```
talib.CDLHIKKAKEMOD(inPriceOHLC)
```

识别修正陷阱（Modified Hikkake Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别改良的陷阱形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHIKKAKEMOD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHIKKAKEMOD(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHIKKAKEMOD()```函数在talib库文档中的描述为：```CDLHIKKAKEMOD(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLHOMINGPIGEON

```
talib.CDLHOMINGPIGEON(inPriceOHLC)
```

识别家鸽（Homing Pigeon）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别信鸽形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLHOMINGPIGEON(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLHOMINGPIGEON(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLHOMINGPIGEON()```函数在talib库文档中的描述为：```CDLHOMINGPIGEON(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLIDENTICAL3CROWS

```
talib.CDLIDENTICAL3CROWS(inPriceOHLC)
```

识别三胞胎乌鸦（Identical Three Crows）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别相同的三只乌鸦形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLIDENTICAL3CROWS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLIDENTICAL3CROWS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLIDENTICAL3CROWS()```函数在talib库文档中的描述为：```CDLIDENTICAL3CROWS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLINNECK

```
talib.CDLINNECK(inPriceOHLC)
```

识别颈内线（In-Neck Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别颈纹形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLINNECK(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLINNECK(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLINNECK()```函数在talib库文档中的描述为：```CDLINNECK(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLINVERTEDHAMMER

```
talib.CDLINVERTEDHAMMER(inPriceOHLC)
```

识别倒锤头线（Inverted Hammer）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别倒锤形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLINVERTEDHAMMER(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLINVERTEDHAMMER(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLINVERTEDHAMMER()```函数在talib库文档中的描述为：```CDLINVERTEDHAMMER(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLKICKING

```
talib.CDLKICKING(inPriceOHLC)
```

识别反冲（Kicking）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别踢形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLKICKING(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLKICKING(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLKICKING()```函数在talib库文档中的描述为：```CDLKICKING(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLKICKINGBYLENGTH

```
talib.CDLKICKINGBYLENGTH(inPriceOHLC)
```

识别按较长光头光脚线定方向的反冲（Kicking - bull/bear determined by the longer marubozu）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别踢牛/踢熊形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLKICKINGBYLENGTH(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLKICKINGBYLENGTH(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLKICKINGBYLENGTH()```函数在talib库文档中的描述为：```CDLKICKINGBYLENGTH(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLLADDERBOTTOM

```
talib.CDLLADDERBOTTOM(inPriceOHLC)
```

识别梯底（Ladder Bottom）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别梯底形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLLADDERBOTTOM(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLLADDERBOTTOM(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLLADDERBOTTOM()```函数在talib库文档中的描述为：```CDLLADDERBOTTOM(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLLONGLEGGEDDOJI

```
talib.CDLLONGLEGGEDDOJI(inPriceOHLC)
```

识别长脚十字（Long Legged Doji）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别长腿十字线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLLONGLEGGEDDOJI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLLONGLEGGEDDOJI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLLONGLEGGEDDOJI()```函数在talib库文档中的描述为：```CDLLONGLEGGEDDOJI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLLONGLINE

```
talib.CDLLONGLINE(inPriceOHLC)
```

识别长蜡烛线（Long Line Candle）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别长线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLLONGLINE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLLONGLINE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLLONGLINE()```函数在talib库文档中的描述为：```CDLLONGLINE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLMARUBOZU

```
talib.CDLMARUBOZU(inPriceOHLC)
```

识别光头光脚线（Marubozu）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别光头光脚形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLMARUBOZU(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLMARUBOZU(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLMARUBOZU()```函数在talib库文档中的描述为：```CDLMARUBOZU(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLMATCHINGLOW

```
talib.CDLMATCHINGLOW(inPriceOHLC)
```

识别相同低价（Matching Low）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别匹配低形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLMATCHINGLOW(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLMATCHINGLOW(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLMATCHINGLOW()```函数在talib库文档中的描述为：```CDLMATCHINGLOW(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLMATHOLD

```
talib.CDLMATHOLD(inPriceOHLC)
talib.CDLMATHOLD(inPriceOHLC, optInPenetration)
```

识别铺垫（Mat Hold）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 可选参数，用于指定穿透度的百分比，默认值为0.5。

Returns (array): 一维数组。

用K线数据识别垫住形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLMATHOLD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLMATHOLD(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLMATHOLD()```函数在talib库文档中的描述为：```CDLMATHOLD(Records[Open,High,Low,Close],Penetration = 0.5) = Array(outInteger)```

#### talib.CDLMORNINGDOJISTAR

```
talib.CDLMORNINGDOJISTAR(inPriceOHLC)
talib.CDLMORNINGDOJISTAR(inPriceOHLC, optInPenetration)
```

识别十字晨星（Morning Doji Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 验证开盘价与实体部分重叠的程度，默认值为0.3。

Returns (array): 一维数组。

用K线数据识别早晨十字星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLMORNINGDOJISTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLMORNINGDOJISTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLMORNINGDOJISTAR()```函数在talib库文档中的描述为：```CDLMORNINGDOJISTAR(Records[Open,High,Low,Close],Penetration = 0.3) = Array(outInteger)```

#### talib.CDLMORNINGSTAR

```
talib.CDLMORNINGSTAR(inPriceOHLC)
talib.CDLMORNINGSTAR(inPriceOHLC, optInPenetration)
```

识别晨星（Morning Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInPenetration` (number, optional): 形态确认所需的穿透系数，取值范围为[0,1]，默认值为0.3。

Returns (array): 一维数组。

用K线数据识别晨星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLMORNINGSTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLMORNINGSTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLMORNINGSTAR()```函数在talib库文档中的描述为：```CDLMORNINGSTAR(Records[Open,High,Low,Close],Penetration=0.3) = Array(outInteger)```

#### talib.CDLONNECK

```
talib.CDLONNECK(inPriceOHLC)
```

识别颈上线（On-Neck Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别颈型形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLONNECK(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLONNECK(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLONNECK()```函数在talib库文档中的描述为：```CDLONNECK(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLPIERCING

```
talib.CDLPIERCING(inPriceOHLC)
```

识别刺透（Piercing Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别穿孔模式形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLPIERCING(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLPIERCING(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLPIERCING()```函数在talib库文档中的描述为：```CDLPIERCING(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLRICKSHAWMAN

```
talib.CDLRICKSHAWMAN(inPriceOHLC)
```

识别黄包车夫（Rickshaw Man）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别车夫形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLRICKSHAWMAN(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLRICKSHAWMAN(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLRICKSHAWMAN()```函数在talib库文档中的描述为：```CDLRICKSHAWMAN(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLRISEFALL3METHODS

```
talib.CDLRISEFALL3METHODS(inPriceOHLC)
```

识别上升/下降三法（Rising/Falling Three Methods）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别上升/下降三法形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLRISEFALL3METHODS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLRISEFALL3METHODS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLRISEFALL3METHODS()```函数在talib库文档中的描述为：```CDLRISEFALL3METHODS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSEPARATINGLINES

```
talib.CDLSEPARATINGLINES(inPriceOHLC)
```

识别分离线（Separating Lines）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别分割线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSEPARATINGLINES(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSEPARATINGLINES(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSEPARATINGLINES()```函数在talib库文档中的描述为：```CDLSEPARATINGLINES(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSHOOTINGSTAR

```
talib.CDLSHOOTINGSTAR(inPriceOHLC)
```

识别射击之星（Shooting Star）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别流星形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSHOOTINGSTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSHOOTINGSTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSHOOTINGSTAR()```函数在talib库文档中的描述为：```CDLSHOOTINGSTAR(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSHORTLINE

```
talib.CDLSHORTLINE(inPriceOHLC)
```

识别短蜡烛线（Short Line Candle）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别短线形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSHORTLINE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSHORTLINE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSHORTLINE()```函数在talib库文档中的描述为：```CDLSHORTLINE(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSPINNINGTOP

```
talib.CDLSPINNINGTOP(inPriceOHLC)
```

识别纺锤线（Spinning Top）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别陀螺形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSPINNINGTOP(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSPINNINGTOP(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSPINNINGTOP()```函数在talib库文档中的描述为：```CDLSPINNINGTOP(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSTALLEDPATTERN

```
talib.CDLSTALLEDPATTERN(inPriceOHLC)
```

识别停顿（Stalled Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别停滞模式形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSTALLEDPATTERN(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSTALLEDPATTERN(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSTALLEDPATTERN()```函数在talib库文档中的描述为：```CDLSTALLEDPATTERN(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLSTICKSANDWICH

```
talib.CDLSTICKSANDWICH(inPriceOHLC)
```

识别条形三明治（Stick Sandwich）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别棍子三明治形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLSTICKSANDWICH(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLSTICKSANDWICH(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLSTICKSANDWICH()```函数在talib库文档中的描述为：```CDLSTICKSANDWICH(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLTAKURI

```
talib.CDLTAKURI(inPriceOHLC)
```

识别探水竿（Takuri (Dragonfly Doji with very long lower shadow)）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别托里形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLTAKURI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLTAKURI(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLTAKURI()```函数在talib库文档中的描述为：```CDLTAKURI(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLTASUKIGAP

```
talib.CDLTASUKIGAP(inPriceOHLC)
```

识别跳空并列阴阳线（Tasuki Gap）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别翼隙形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLTASUKIGAP(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLTASUKIGAP(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLTASUKIGAP()```函数在talib库文档中的描述为：```CDLTASUKIGAP(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLTHRUSTING

```
talib.CDLTHRUSTING(inPriceOHLC)
```

识别插入线（Thrusting Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别推模式形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLTHRUSTING(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLTHRUSTING(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLTHRUSTING()```函数在talib库文档中的描述为：```CDLTHRUSTING(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLTRISTAR

```
talib.CDLTRISTAR(inPriceOHLC)
```

识别三星（Tristar Pattern）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别三星模式形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLTRISTAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLTRISTAR(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLTRISTAR()```函数在talib库文档中的描述为：```CDLTRISTAR(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLUNIQUE3RIVER

```
talib.CDLUNIQUE3RIVER(inPriceOHLC)
```

识别奇特三河床（Unique 3 River）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别独特的3河形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLUNIQUE3RIVER(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLUNIQUE3RIVER(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLUNIQUE3RIVER()```函数在talib库文档中的描述为：```CDLUNIQUE3RIVER(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLUPSIDEGAP2CROWS

```
talib.CDLUPSIDEGAP2CROWS(inPriceOHLC)
```

计算**Upside Gap Two Crows（向上跳空两只乌鸦）**K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别双飞乌鸦形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLUPSIDEGAP2CROWS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLUPSIDEGAP2CROWS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLUPSIDEGAP2CROWS()```函数在talib库文档中的描述为：```CDLUPSIDEGAP2CROWS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.CDLXSIDEGAP3METHODS

```
talib.CDLXSIDEGAP3METHODS(inPriceOHLC)
```

识别上升/下降跳空三法（Upside/Downside Gap Three Methods）K线形态。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据识别上行/下行缺口三方法形态。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CDLXSIDEGAP3METHODS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CDLXSIDEGAP3METHODS(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```CDLXSIDEGAP3METHODS()```函数在talib库文档中的描述为：```CDLXSIDEGAP3METHODS(Records[Open,High,Low,Close]) = Array(outInteger)```

#### talib.AD

```
talib.AD(inPriceHLCV)
```

计算蔡金累积/派发线（Chaikin A/D Line）。

Parameters:

- `inPriceHLCV` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算线随机指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.AD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.AD(records.High, records.Low, records.Close, records.Volume)
    Log(ret)
```

```AD()```函数在talib库文档中的描述为：```AD(Records[High,Low,Close,Volume]) = Array(outReal)```

#### talib.ADOSC

```
talib.ADOSC(inPriceHLCV)
talib.ADOSC(inPriceHLCV, optInFastPeriod, optInSlowPeriod)
```

计算佳庆指标（Chaikin A/D Oscillator）。

Parameters:

- `inPriceHLCV` ({@struct/Record Record}数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快速周期。
- `optInSlowPeriod` (number, optional): 慢速周期。

Returns (array): 一维数组。

用K线数据计算佳庆指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ADOSC(records, 3, 10)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ADOSC(records.High, records.Low, records.Close, records.Volume, 3, 10)
    Log(ret)
```

```ADOSC()```函数在talib库文档中的描述为：```ADOSC(Records[High,Low,Close,Volume],Fast Period = 3,Slow Period = 10) = Array(outReal)```

#### talib.OBV

```
talib.OBV(inReal)
talib.OBV(inReal, inPriceV)
```

计算能量潮（On Balance Volume）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `inPriceV` ({@struct/Record Record}数组, optional): 成交量数据。

Returns (array): 一维数组。

用K线数据计算能量潮。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.OBV(records, records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.OBV(records.Close, records.Volume)
    Log(ret)
```

```OBV()```函数在talib库文档中的描述为：```OBV(Records[Close],Records[Volume]) = Array(outReal)```

#### talib.ACOS

```
talib.ACOS(inReal)
```

逐个元素计算反余弦（Vector Trigonometric ACos）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算反余弦函数。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.ACOS(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.ACOS(np.array(data))
    Log(ret)
```

```ACOS()```函数在talib库文档中的描述为：```ACOS(Records[Close]) = Array(outReal)```

#### talib.ASIN

```
talib.ASIN(inReal)
```

逐个元素计算反正弦（Vector Trigonometric ASin）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算反正弦函数。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.ASIN(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.ASIN(np.array(data))
    Log(ret)
```

```ASIN()```函数在talib库文档中的描述为：```ASIN(Records[Close]) = Array(outReal)```

#### talib.ATAN

```
talib.ATAN(inReal)
```

逐个元素计算反正切（Vector Trigonometric ATan）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算反正切函数。

```javascript
function main() {
    var data = [-3.14/2, 0, 3.14/2]
    var ret = talib.ATAN(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-3.14/2, 0, 3.14/2]
    ret = talib.ATAN(np.array(data))
    Log(ret)
```

```ATAN()```函数在talib库文档中的描述为：```ATAN(Records[Close]) = Array(outReal)```

#### talib.CEIL

```
talib.CEIL(inReal)
```

把每个元素向上取整（Vector Ceil）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算取整函数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CEIL(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CEIL(records.Close)
    Log(ret)
```

```CEIL()```函数在talib库文档中的描述为：```CEIL(Records[Close]) = Array(outReal)```

#### talib.COS

```
talib.COS(inReal)
```

逐个元素计算余弦（Vector Trigonometric Cos）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算余弦函数。

```javascript
function main() {
    var data = [-3.14, 0, 3.14]
    var ret = talib.COS(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-3.14, 0, 3.14]
    ret = talib.COS(np.array(data))
    Log(ret)
```

```COS()```函数在talib库文档中的描述为：```COS(Records[Close]) = Array(outReal)```

#### talib.COSH

```
talib.COSH(inReal)
```

逐个元素计算双曲余弦（Vector Trigonometric Cosh）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算双曲余弦值。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.COSH(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.COSH(np.array(data))
    Log(ret)
```

```COSH()```函数在talib库文档中的描述为：```COSH(Records[Close]) = Array(outReal)```

#### talib.EXP

```
talib.EXP(inReal)
```

逐个元素计算以e为底的指数（Vector Arithmetic Exp）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算指数函数。

```javascript
function main() {
    var data = [0, 1, 2]
    var ret = talib.EXP(data)    // e^0, e^1, e^2
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [0, 1.0, 2.0]
    ret = talib.EXP(np.array(data))
    Log(ret)
```

```EXP()```函数在talib库文档中的描述为：```EXP(Records[Close]) = Array(outReal)```

#### talib.FLOOR

```
talib.FLOOR(inReal)
```

把每个元素向下取整（Vector Floor）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算向下取整。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.FLOOR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.FLOOR(records.Close)
    Log(ret)
```

```FLOOR()```函数在talib库文档中的描述为：```FLOOR(Records[Close]) = Array(outReal)```

#### talib.LN

```
talib.LN(inReal)
```

逐个元素计算自然对数（Vector Log Natural）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算自然对数。

```javascript
function main() {
    var data = [1, 2, 3]
    var ret = talib.LN(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [1.0, 2.0, 3.0]
    ret = talib.LN(np.array(data))
    Log(ret)
```

```LN()```函数在talib库文档中的描述为：```LN(Records[Close]) = Array(outReal)```

#### talib.LOG10

```
talib.LOG10(inReal)
```

逐个元素计算常用对数（Vector Log10）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): 输入数据。

Returns (array): 一维数组。

对数值数组计算对数函数。

```javascript
function main() {
    var data = [10, 100, 1000]
    var ret = talib.LOG10(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [10.0, 100.0, 1000.0]
    ret = talib.LOG10(np.array(data))
    Log(ret)
```

```LOG10()```函数在talib库文档中的描述为：```LOG10(Records[Close]) = Array(outReal)```

#### talib.SIN

```
talib.SIN(inReal)
```

逐个元素计算正弦（Vector Trigonometric Sin）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算正弦值。

```javascript
function main() {
    var data = [-3.14/2, 0, 3.14/2]
    var ret = talib.SIN(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-3.14/2, 0, 3.14/2]
    ret = talib.SIN(np.array(data))
    Log(ret)
```

```SIN()```函数在talib库文档中的描述为：```SIN(Records[Close]) = Array(outReal)```

#### talib.SINH

```
talib.SINH(inReal)
```

逐个元素计算双曲正弦（Vector Trigonometric Sinh）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算双曲正弦函数。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.SINH(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.SINH(np.array(data))
    Log(ret)
```

```SINH()```函数在talib库文档中的描述为：```SINH(Records[Close]) = Array(outReal)```

#### talib.SQRT

```
talib.SQRT(inReal)
```

逐个元素计算平方根（Vector Square Root）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算平方根。

```javascript
function main() {
    var data = [4, 64, 100]
    var ret = talib.SQRT(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [4.0, 64.0, 100.0]
    ret = talib.SQRT(np.array(data))
    Log(ret)
```

```SQRT()```函数在talib库文档中的描述为：```SQRT(Records[Close]) = Array(outReal)```

#### talib.TAN

```
talib.TAN(inReal)
```

逐个元素计算正切（Vector Trigonometric Tan）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算正切。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.TAN(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.TAN(np.array(data))
    Log(ret)
```

```TAN()```函数在talib库文档中的描述为：```TAN(Records[Close]) = Array(outReal)```

#### talib.TANH

```
talib.TANH(inReal)
```

逐个元素计算双曲正切（Vector Trigonometric Tanh）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

对数值数组计算双曲正切函数。

```javascript
function main() {
    var data = [-1, 0, 1]
    var ret = talib.TANH(data)
    Log(ret)
}
```

```python
import talib
import numpy as np
def main():
    data = [-1.0, 0, 1.0]
    ret = talib.TANH(np.array(data))
    Log(ret)
```

```TANH()```函数在talib库文档中的描述为：```TANH(Records[Close]) = Array(outReal)```

#### talib.MAX

```
talib.MAX(inReal)
talib.MAX(inReal, optInTimePeriod)
```

计算周期最大值（Highest Value over a Specified Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算最大值。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MAX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MAX(records.Close)
    Log(ret)
```

```MAX()```函数在talib库文档中的描述为：```MAX(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.MAXINDEX

```
talib.MAXINDEX(inReal)
talib.MAXINDEX(inReal, optInTimePeriod)
```

计算周期最大值索引（Index of Highest Value over a Specified Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算最大值索引。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MAXINDEX(records, 5)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MAXINDEX(records.Close, 5)
    Log(ret)
```

```MAXINDEX()```函数在talib库文档中的描述为：```MAXINDEX(Records[Close],Time Period = 30) = Array(outInteger)```

#### talib.MIN

```
talib.MIN(inReal)
talib.MIN(inReal, optInTimePeriod)
```

计算周期最小值（Lowest Value over a Specified Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算最小值。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MIN(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MIN(records.Close)
    Log(ret)
```

```MIN()```函数在talib库文档中的描述为：```MIN(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.MININDEX

```
talib.MININDEX(inReal)
talib.MININDEX(inReal, optInTimePeriod)
```

计算周期最小值索引（Index of Lowest Value over a Specified Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算最小值索引。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MININDEX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MININDEX(records.Close)
    Log(ret)
```

```MININDEX()```函数在talib库文档中的描述为：```MININDEX(Records[Close],Time Period = 30) = Array(outInteger)```

#### talib.MINMAX

```
talib.MINMAX(inReal)
talib.MINMAX(inReal, optInTimePeriod)
```

计算周期最小值和最大值（Lowest and Highest Values over a Specified Period），返回最小值、最大值。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 二维数组。该二维数组的第一个元素为最小值数组，第二个元素为最大值数组。

用K线数据计算最小最大值。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MINMAX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MINMAX(records.Close)
    Log(ret)
```

```MINMAX()```函数在talib库文档中的描述为：```MINMAX(Records[Close],Time Period = 30) = [Array(outMin),Array(outMax)]```

#### talib.MINMAXINDEX

```
talib.MINMAXINDEX(inReal)
talib.MINMAXINDEX(inReal, optInTimePeriod)
```

计算周期最小值和最大值索引（Indexes of Lowest and Highest Values over a Specified Period），返回最小值索引、最大值索引。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为30。

Returns (array): 二维数组。该二维数组的第一个元素为最小值索引数组，第二个元素为最大值索引数组。

用K线数据计算最小最大值索引。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MINMAXINDEX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MINMAXINDEX(records.Close)
    Log(ret)
```

```MINMAXINDEX()```函数在talib库文档中的描述为：```MINMAXINDEX(Records[Close],Time Period = 30) = [Array(outMinIdx),Array(outMaxIdx)]```

#### talib.SUM

```
talib.SUM(inReal)
talib.SUM(inReal, optInTimePeriod)
```

计算周期求和（Summation）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算求和。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.SUM(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.SUM(records.Close)
    Log(ret)
```

```SUM()```函数在talib库文档中的描述为：```SUM(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.HT_DCPERIOD

```
talib.HT_DCPERIOD(inReal)
```

计算希尔伯特变换主导周期（Hilbert Transform - Dominant Cycle Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算希尔伯特变换，主周期。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_DCPERIOD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_DCPERIOD(records.Close)
    Log(ret)
```

```HT_DCPERIOD()```函数在talib库文档中的描述为：```HT_DCPERIOD(Records[Close]) = Array(outReal)```

#### talib.HT_DCPHASE

```
talib.HT_DCPHASE(inReal)
```

计算希尔伯特变换主导周期相位（Hilbert Transform - Dominant Cycle Phase）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算希尔伯特变换，主阶段。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_DCPHASE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_DCPHASE(records.Close)
    Log(ret)
```

```HT_DCPHASE()```函数在talib库文档中的描述为：```HT_DCPHASE(Records[Close]) = Array(outReal)```

#### talib.HT_PHASOR

```
talib.HT_PHASOR(inReal)
```

计算希尔伯特变换相量分量（Hilbert Transform - Phasor Components），返回同相分量、正交分量。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 二维数组。

用K线数据计算希尔伯特变换，相成分。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_PHASOR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_PHASOR(records.Close)
    Log(ret)
```

```HT_PHASOR()```函数在talib库文档中的描述为：```HT_PHASOR(Records[Close]) = [Array(outInPhase),Array(outQuadrature)]```

#### talib.HT_SINE

```
talib.HT_SINE(inReal)
```

计算希尔伯特变换正弦波（Hilbert Transform - SineWave），返回正弦线、超前正弦线。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 二维数组。

用K线数据计算希尔伯特变换，正弦波。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_SINE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_SINE(records.Close)
    Log(ret)
```

```HT_SINE()```函数在talib库文档中的描述为：```HT_SINE(Records[Close]) = [Array(outSine),Array(outLeadSine)]```

#### talib.HT_TRENDMODE

```
talib.HT_TRENDMODE(inReal)
```

计算希尔伯特变换趋势与周期模式（Hilbert Transform - Trend vs Cycle Mode）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算希尔伯特变换-趋势与周期模式。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_TRENDMODE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_TRENDMODE(records.Close)
    Log(ret)
```

```HT_TRENDMODE()```函数在talib库文档中的描述为：```HT_TRENDMODE(Records[Close]) = Array(outInteger)```

#### talib.ATR

```
talib.ATR(inPriceHLC)
talib.ATR(inPriceHLC, optInTimePeriod)
```

计算平均真实波幅（Average True Range）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算平均真实波幅。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ATR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ATR(records.High, records.Low, records.Close)
    Log(ret)
```

```ATR()```函数在talib库文档中的描述为：```ATR(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.NATR

```
talib.NATR(inPriceHLC)
talib.NATR(inPriceHLC, optInTimePeriod)
```

计算归一化平均真实波幅（Normalized Average True Range）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算归一化平均值范围。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.NATR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.NATR(records.High, records.Low, records.Close)
    Log(ret)
```

```NATR()```函数在talib库文档中的描述为：```NATR(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.TRANGE

```
talib.TRANGE(inPriceHLC)
```

计算真实波幅（True Range）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算真实范围。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TRANGE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TRANGE(records.High, records.Low, records.Close)
    Log(ret)
```

```TRANGE()```函数在talib库文档中的描述为：```TRANGE(Records[High,Low,Close]) = Array(outReal)```

#### talib.BBANDS

```
talib.BBANDS(inReal)
talib.BBANDS(inReal, optInTimePeriod)
talib.BBANDS(inReal, optInTimePeriod, optInNbDevUp)
talib.BBANDS(inReal, optInTimePeriod, optInNbDevUp, optInNbDevDn)
talib.BBANDS(inReal, optInTimePeriod, optInNbDevUp, optInNbDevDn, optInMAType)
```

计算布林带（Bollinger Bands），返回上轨、中轨、下轨。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为5。
- `optInNbDevUp` (number, optional): 上轨标准差倍数，默认值为2。
- `optInNbDevDn` (number, optional): 下轨标准差倍数，默认值为2。
- `optInMAType` (number, optional): 移动平均线类型，默认值为0。

Returns (array): 二维数组。该数组包含三个元素，分别是：上轨数组、中轨数组、下轨数组。

用K线数据计算布林带。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.BBANDS(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.BBANDS(records.Close)
    Log(ret)
```

```BBANDS()```函数在talib库文档中的描述为：```BBANDS(Records[Close],Time Period = 5,Deviations up = 2,Deviations down = 2,MA Type = 0) = [Array(outRealUpperBand),Array(outRealMiddleBand),Array(outRealLowerBand)]```

#### talib.DEMA

```
talib.DEMA(inReal)
talib.DEMA(inReal, optInTimePeriod)
```

计算双重指数移动平均线（Double Exponential Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算双指数移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.DEMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.DEMA(records.Close)
    Log(ret)
```

```DEMA()```函数在talib库文档中的描述为：```DEMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.EMA

```
talib.EMA(inReal)
talib.EMA(inReal, optInTimePeriod)
```

计算指数移动平均线（Exponential Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算指数移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.EMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.EMA(records.Close)
    Log(ret)
```

```EMA()```函数在talib库文档中的描述为：```EMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.HT_TRENDLINE

```
talib.HT_TRENDLINE(inReal)
```

计算希尔伯特变换瞬时趋势线（Hilbert Transform - Instantaneous Trendline）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算希尔伯特变换，瞬时趋势。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.HT_TRENDLINE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.HT_TRENDLINE(records.Close)
    Log(ret)
```

```HT_TRENDLINE()```函数在talib库文档中的描述为：```HT_TRENDLINE(Records[Close]) = Array(outReal)```

#### talib.KAMA

```
talib.KAMA(inReal)
talib.KAMA(inReal, optInTimePeriod)
```

计算考夫曼自适应移动平均线（Kaufman Adaptive Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算适应性移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.KAMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.KAMA(records.Close)
    Log(ret)
```

```KAMA()```函数在talib库文档中的描述为：```KAMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.MA

```
talib.MA(inReal)
talib.MA(inReal, optInTimePeriod)
talib.MA(inReal, optInTimePeriod, optInMAType)
```

计算移动平均线（Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为30。
- `optInMAType` (number, optional): 均线类型，默认值为0。

Returns (array): 一维数组。

用K线数据计算移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MA(records.Close)
    Log(ret)
```

```MA()```函数在talib库文档中的描述为：```MA(Records[Close],Time Period = 30,MA Type = 0) = Array(outReal)```

#### talib.MAMA

```
talib.MAMA(inReal)
talib.MAMA(inReal, optInFastLimit)
talib.MAMA(inReal, optInFastLimit, optInSlowLimit)
```

计算MESA自适应移动平均线（MESA Adaptive Moving Average），返回MAMA、FAMA。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastLimit` (number, optional): 快速限制值，默认值为0.5。
- `optInSlowLimit` (number, optional): 慢速限制值，默认值为0.05。

Returns (array): 二维数组。

用K线数据计算MESA 移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MAMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MAMA(records.Close)
    Log(ret)
```

```MAMA()```函数在talib库文档中的描述为：```MAMA(Records[Close],Fast Limit = 0.5,Slow Limit = 0.05) = [Array(outMAMA),Array(outFAMA)]```

#### talib.MIDPOINT

```
talib.MIDPOINT(inReal)
talib.MIDPOINT(inReal, optInTimePeriod)
```

计算周期中点（MidPoint over Period）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 计算周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算中点。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MIDPOINT(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MIDPOINT(records.Close)
    Log(ret)
```

```MIDPOINT()```函数在talib库文档中的描述为：```MIDPOINT(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.MIDPRICE

```
talib.MIDPRICE(inPriceHL)
talib.MIDPRICE(inPriceHL, optInTimePeriod)
```

计算周期中点价格（Midpoint Price over Period）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算中点价格。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MIDPRICE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MIDPRICE(records.High, records.Low)
    Log(ret)
```

```MIDPRICE()```函数在talib库文档中的描述为：```MIDPRICE(Records[High,Low],Time Period = 14) = Array(outReal)```

#### talib.SAR

```
talib.SAR(inPriceHL)
talib.SAR(inPriceHL, optInAcceleration)
talib.SAR(inPriceHL, optInAcceleration, optInMaximum)
```

计算抛物线转向指标（Parabolic SAR）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInAcceleration` (number, optional): 加速因子（Acceleration Factor），默认值为0.02。
- `optInMaximum` (number, optional): 加速因子最大值（AF Maximum），默认值为0.2。

Returns (array): 一维数组。

用K线数据计算抛物线转向。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.SAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.SAR(records.High, records.Low)
    Log(ret)
```

```SAR()```函数在talib库文档中的描述为：```SAR(Records[High,Low],Acceleration Factor = 0.02,AF Maximum = 0.2) = Array(outReal)```

#### talib.SAREXT

```
talib.SAREXT(inPriceHL)
talib.SAREXT(inPriceHL, optInStartValue)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong, optInAccelerationLong)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong, optInAccelerationLong, optInAccelerationMaxLong)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong, optInAccelerationLong, optInAccelerationMaxLong, optInAccelerationInitShort)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong, optInAccelerationLong, optInAccelerationMaxLong, optInAccelerationInitShort, optInAccelerationShort)
talib.SAREXT(inPriceHL, optInStartValue, optInOffsetOnReverse, optInAccelerationInitLong, optInAccelerationLong, optInAccelerationMaxLong, optInAccelerationInitShort, optInAccelerationShort, optInAccelerationMaxShort)
```

计算扩展抛物线转向指标（Parabolic SAR - Extended）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInStartValue` (number, optional): 起始值，默认值为0。
- `optInOffsetOnReverse` (number, optional): 反转时的偏移量，默认值为0。
- `optInAccelerationInitLong` (number, optional): 多头初始加速因子，默认值为0.02。
- `optInAccelerationLong` (number, optional): 多头加速因子，默认值为0.02。
- `optInAccelerationMaxLong` (number, optional): 多头最大加速因子，默认值为0.2。
- `optInAccelerationInitShort` (number, optional): 空头初始加速因子，默认值为0.02。
- `optInAccelerationShort` (number, optional): 空头加速因子，默认值为0.02。
- `optInAccelerationMaxShort` (number, optional): 空头最大加速因子，默认值为0.2。

Returns (array): 一维数组。

用K线数据计算增强型抛物线转向。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.SAREXT(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.SAREXT(records.High, records.Low)
    Log(ret)
```

```SAREXT()```函数在talib库文档中的描述为：```SAREXT(Records[High,Low],Start Value = 0,Offset on Reverse = 0,AF Init Long = 0.02,AF Long = 0.02,AF Max Long = 0.2,AF Init Short = 0.02,AF Short = 0.02,AF Max Short = 0.2) = Array(outReal)```

#### talib.SMA

```
talib.SMA(inReal)
talib.SMA(inReal, optInTimePeriod)
```

计算简单移动平均线（Simple Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算简单移动平均。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.SMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.SMA(records.Close)
    Log(ret)
```

```SMA()```函数在talib库文档中的描述为：```SMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.T3

```
talib.T3(inReal)
talib.T3(inReal, optInTimePeriod)
talib.T3(inReal, optInTimePeriod, optInVFactor)
```

计算T3三重指数移动平均线（Triple Exponential Moving Average (T3)）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为5。
- `optInVFactor` (number, optional): 成交量因子，默认值为0.7。

Returns (array): 一维数组。

用K线数据计算三指数移动平均。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.T3(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.T3(records.Close)
    Log(ret)
```

```T3()```函数在talib库文档中的描述为：```T3(Records[Close],Time Period = 5,Volume Factor = 0.7) = Array(outReal)```

#### talib.TEMA

```
talib.TEMA(inReal)
talib.TEMA(inReal, optInTimePeriod)
```

计算三重指数移动平均线（Triple Exponential Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为30。

Returns (array): 一维数组。

用K线数据计算三指数移动平均。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TEMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TEMA(records.Close)
    Log(ret)
```

```TEMA()```函数在talib库文档中的描述为：```TEMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.TRIMA

```
talib.TRIMA(inReal)
talib.TRIMA(inReal, optInTimePeriod)
```

计算三角移动平均线（Triangular Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算三指数移动平均。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TRIMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TRIMA(records.Close)
    Log(ret)
```

```TRIMA()```函数在talib库文档中的描述为：```TRIMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.WMA

```
talib.WMA(inReal)
talib.WMA(inReal, optInTimePeriod)
```

计算加权移动平均线（Weighted Moving Average）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算加权移动平均。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.WMA(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.WMA(records.Close)
    Log(ret)
```

```WMA()```函数在talib库文档中的描述为：```WMA(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.LINEARREG

```
talib.LINEARREG(inReal)
talib.LINEARREG(inReal, optInTimePeriod)
```

计算线性回归（Linear Regression）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算线性回归。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.LINEARREG(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.LINEARREG(records.Close)
    Log(ret)
```

```LINEARREG()```函数在talib库文档中的描述为：```LINEARREG(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.LINEARREG_ANGLE

```
talib.LINEARREG_ANGLE(inReal)
talib.LINEARREG_ANGLE(inReal, optInTimePeriod)
```

计算线性回归角度（Linear Regression Angle）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算线性回归的角度。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.LINEARREG_ANGLE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.LINEARREG_ANGLE(records.Close)
    Log(ret)
```

```LINEARREG_ANGLE()```函数在talib库文档中的描述为：```LINEARREG_ANGLE(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.LINEARREG_INTERCEPT

```
talib.LINEARREG_INTERCEPT(inReal)
talib.LINEARREG_INTERCEPT(inReal, optInTimePeriod)
```

计算线性回归截距（Linear Regression Intercept）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算线性回归截距。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.LINEARREG_INTERCEPT(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.LINEARREG_INTERCEPT(records.Close)
    Log(ret)
```

```LINEARREG_INTERCEPT()```函数在talib库文档中的描述为：```LINEARREG_INTERCEPT(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.LINEARREG_SLOPE

```
talib.LINEARREG_SLOPE(inReal)
talib.LINEARREG_SLOPE(inReal, optInTimePeriod)
```

计算线性回归斜率（Linear Regression Slope）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算线性回归斜率。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.LINEARREG_SLOPE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.LINEARREG_SLOPE(records.Close)
    Log(ret)
```

```LINEARREG_SLOPE()```函数在talib库文档中的描述为：```LINEARREG_SLOPE(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.STDDEV

```
talib.STDDEV(inReal)
talib.STDDEV(inReal, optInTimePeriod)
talib.STDDEV(inReal, optInTimePeriod, optInNbDev)
```

计算标准差（Standard Deviation）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为5。
- `optInNbDev` (number, optional): 偏差倍数，默认值为1。

Returns (array): 一维数组。

用K线数据计算标准偏差。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.STDDEV(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.STDDEV(records.Close)
    Log(ret)
```

```STDDEV()```函数在talib库文档中的描述为：```STDDEV(Records[Close],Time Period = 5,Deviations = 1) = Array(outReal)```

#### talib.TSF

```
talib.TSF(inReal)
talib.TSF(inReal, optInTimePeriod)
```

计算时间序列预测（Time Series Forecast）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算时间序列预测。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TSF(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TSF(records.Close)
    Log(ret)
```

```TSF()```函数在talib库文档中的描述为：```TSF(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.VAR

```
talib.VAR(inReal)
talib.VAR(inReal, optInTimePeriod)
talib.VAR(inReal, optInTimePeriod, optInNbDev)
```

计算方差（Variance）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为5。
- `optInNbDev` (number, optional): 偏差倍数，默认值为1。

Returns (array): 一维数组。

用K线数据计算方差。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.VAR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.VAR(records.Close)
    Log(ret)
```

```VAR()```函数在talib库文档中的描述为：```VAR(Records[Close],Time Period = 5,Deviations = 1) = Array(outReal)```

#### talib.ADX

```
talib.ADX(inPriceHLC)
talib.ADX(inPriceHLC, optInTimePeriod)
```

计算平均趋向指数（Average Directional Movement Index）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算平均趋向指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ADX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ADX(records.High, records.Low, records.Close)
    Log(ret)
```

```ADX()```函数在talib库文档中的描述为：```ADX(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.ADXR

```
talib.ADXR(inPriceHLC)
talib.ADXR(inPriceHLC, optInTimePeriod)
```

计算平均趋向指数评估（Average Directional Movement Index Rating）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算评估指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ADXR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ADXR(records.High, records.Low, records.Close)
    Log(ret)
```

```ADXR()```函数在talib库文档中的描述为：```ADXR(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.APO

```
talib.APO(inReal)
talib.APO(inReal, optInFastPeriod)
talib.APO(inReal, optInFastPeriod, optInSlowPeriod)
talib.APO(inReal, optInFastPeriod, optInSlowPeriod, optInMAType)
```

计算绝对价格振荡指标（Absolute Price Oscillator）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快速周期，默认值为12。
- `optInSlowPeriod` (number, optional): 慢速周期，默认值为26。
- `optInMAType` (number, optional): 移动平均线类型，默认值为0。

Returns (array): 一维数组。

用K线数据计算绝对价格振荡指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.APO(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.APO(records.Close)
    Log(ret)
```

```APO()```函数在talib库文档中的描述为：```APO(Records[Close],Fast Period = 12,Slow Period = 26,MA Type = 0) = Array(outReal)```

#### talib.AROON

```
talib.AROON(inPriceHL)
talib.AROON(inPriceHL, optInTimePeriod)
```

计算阿隆指标（Aroon），返回阿隆下降线、阿隆上升线。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 二维数组。

用K线数据计算阿隆指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.AROON(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.AROON(records.High, records.Low)
    Log(ret)
```

```AROON()```函数在talib库文档中的描述为：```AROON(Records[High,Low],Time Period = 14) = [Array(outAroonDown),Array(outAroonUp)]```

#### talib.AROONOSC

```
talib.AROONOSC(inPriceHL)
talib.AROONOSC(inPriceHL, optInTimePeriod)
```

计算阿隆振荡指标（Aroon Oscillator）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算阿隆震荡线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.AROONOSC(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.AROONOSC(records.High, records.Low)
    Log(ret)
```

```AROONOSC()```函数在talib库文档中的描述为：```AROONOSC(Records[High,Low],Time Period = 14) = Array(outReal)```

#### talib.BOP

```
talib.BOP(inPriceOHLC)
```

计算均势指标（Balance Of Power）。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算均势指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.BOP(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.BOP(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```BOP()```函数在talib库文档中的描述为：```BOP(Records[Open,High,Low,Close]) = Array(outReal)```

#### talib.CCI

```
talib.CCI(inPriceHLC)
talib.CCI(inPriceHLC, optInTimePeriod)
```

计算顺势指标（Commodity Channel Index）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算顺势指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CCI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CCI(records.High, records.Low, records.Close)
    Log(ret)
```

```CCI()```函数在talib库文档中的描述为：```CCI(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.CMO

```
talib.CMO(inReal)
talib.CMO(inReal, optInTimePeriod)
```

计算钱德动量摆动指标（Chande Momentum Oscillator）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算钱德动量摆动指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.CMO(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.CMO(records.Close)
    Log(ret)
```

```CMO()```函数在talib库文档中的描述为：```CMO(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.DX

```
talib.DX(inPriceHLC)
talib.DX(inPriceHLC, optInTimePeriod)
```

计算动向指数（Directional Movement Index）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算动向指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.DX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.DX(records.High, records.Low, records.Close)
    Log(ret)
```

```DX()```函数在talib库文档中的描述为：```DX(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.MACD

```
talib.MACD(inReal)
talib.MACD(inReal, optInFastPeriod)
talib.MACD(inReal, optInFastPeriod, optInSlowPeriod)
talib.MACD(inReal, optInFastPeriod, optInSlowPeriod, optInSignalPeriod)
```

计算指数平滑异同移动平均线（Moving Average Convergence/Divergence），返回MACD线、信号线、柱状线。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快速周期，默认值为12。
- `optInSlowPeriod` (number, optional): 慢速周期，默认值为26。
- `optInSignalPeriod` (number, optional): 信号线周期，默认值为9。

Returns (array): 二维数组。

用K线数据计算指数平滑移动平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MACD(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MACD(records.Close)
    Log(ret)
```

```MACD()```函数在talib库文档中的描述为：```MACD(Records[Close],Fast Period = 12,Slow Period = 26,Signal Period = 9) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]```

#### talib.MACDEXT

```
talib.MACDEXT(inReal)
talib.MACDEXT(inReal, optInFastPeriod)
talib.MACDEXT(inReal, optInFastPeriod, optInFastMAType)
talib.MACDEXT(inReal, optInFastPeriod, optInFastMAType, optInSlowPeriod)
talib.MACDEXT(inReal, optInFastPeriod, optInFastMAType, optInSlowPeriod, optInSlowMAType)
talib.MACDEXT(inReal, optInFastPeriod, optInFastMAType, optInSlowPeriod, optInSlowMAType, optInSignalPeriod)
talib.MACDEXT(inReal, optInFastPeriod, optInFastMAType, optInSlowPeriod, optInSlowMAType, optInSignalPeriod, optInSignalMAType)
```

计算可指定均线类型的MACD（MACD with Controllable MA Type），返回MACD线、信号线、柱状线。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快速周期，默认值为12。
- `optInFastMAType` (number, optional): 快速移动平均线类型，默认值为0。
- `optInSlowPeriod` (number, optional): 慢速周期，默认值为26。
- `optInSlowMAType` (number, optional): 慢速移动平均线类型，默认值为0。
- `optInSignalPeriod` (number, optional): 信号线周期，默认值为9。
- `optInSignalMAType` (number, optional): 信号线移动平均类型，默认值为0。

Returns (array): 二维数组。

用K线数据计算MA型可控 MACD。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MACDEXT(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MACDEXT(records.Close)
    Log(ret)
```

```MACDEXT()```函数在talib库文档中的描述为：```MACDEXT(Records[Close],Fast Period = 12,Fast MA = 0,Slow Period = 26,Slow MA = 0,Signal Period = 9,Signal MA = 0) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]```

#### talib.MACDFIX

```
talib.MACDFIX(inReal)
talib.MACDFIX(inReal, optInSignalPeriod)
```

计算快慢周期固定为12/26的MACD（Moving Average Convergence/Divergence Fix 12/26），返回MACD线、信号线、柱状线。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInSignalPeriod` (number, optional): 信号线周期，默认值为9。

Returns (array): 二维数组。

用K线数据计算移动平均收敛/发散修复12/26。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MACDFIX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MACDFIX(records.Close)
    Log(ret)
```

```MACDFIX()```函数在talib库文档中的描述为：```MACDFIX(Records[Close],Signal Period = 9) = [Array(outMACD),Array(outMACDSignal),Array(outMACDHist)]```

#### talib.MFI

```
talib.MFI(inPriceHLCV)
talib.MFI(inPriceHLCV, optInTimePeriod)
```

计算资金流量指标（Money Flow Index）。

Parameters:

- `inPriceHLCV` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算货币流量指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MFI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MFI(records.High, records.Low, records.Close, records.Volume)
    Log(ret)
```

```MFI()```函数在talib库文档中的描述为：```MFI(Records[High,Low,Close,Volume],Time Period = 14) = Array(outReal)```

#### talib.MINUS_DI

```
talib.MINUS_DI(inPriceHLC)
talib.MINUS_DI(inPriceHLC, optInTimePeriod)
```

计算下降方向线（Minus Directional Indicator）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算负向指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MINUS_DI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MINUS_DI(records.High, records.Low, records.Close)
    Log(ret)
```

```MINUS_DI()```函数在talib库文档中的描述为：```MINUS_DI(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.MINUS_DM

```
talib.MINUS_DM(inPriceHL)
talib.MINUS_DM(inPriceHL, optInTimePeriod)
```

计算下降动向值（Minus Directional Movement）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算负向运动。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MINUS_DM(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MINUS_DM(records.High, records.Low)
    Log(ret)
```

```MINUS_DM()```函数在talib库文档中的描述为：```MINUS_DM(Records[High,Low],Time Period = 14) = Array(outReal)```

#### talib.MOM

```
talib.MOM(inReal)
talib.MOM(inReal, optInTimePeriod)
```

计算动量（Momentum）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为10。

Returns (array): 一维数组。

用K线数据计算动量。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MOM(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MOM(records.Close)
    Log(ret)
```

```MOM()```函数在talib库文档中的描述为：```MOM(Records[Close],Time Period = 10) = Array(outReal)```

#### talib.PLUS_DI

```
talib.PLUS_DI(inPriceHLC)
talib.PLUS_DI(inPriceHLC, optInTimePeriod)
```

计算上升方向线（Plus Directional Indicator）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算更向指示器。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.PLUS_DI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.PLUS_DI(records.High, records.Low, records.Close)
    Log(ret)
```

```PLUS_DI()```函数在talib库文档中的描述为：```PLUS_DI(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.PLUS_DM

```
talib.PLUS_DM(inPriceHL)
talib.PLUS_DM(inPriceHL, optInTimePeriod)
```

计算上升动向值（Plus Directional Movement）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算定向运动。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.PLUS_DM(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.PLUS_DM(records.High, records.Low)
    Log(ret)
```

```PLUS_DM()```函数在talib库文档中的描述为：```PLUS_DM(Records[High,Low],Time Period = 14) = Array(outReal)```

#### talib.PPO

```
talib.PPO(inReal)
talib.PPO(inReal, optInFastPeriod)
talib.PPO(inReal, optInFastPeriod, optInSlowPeriod)
talib.PPO(inReal, optInFastPeriod, optInSlowPeriod, optInMAType)
```

计算价格振荡百分比（Percentage Price Oscillator）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInFastPeriod` (number, optional): 快速周期，默认值为12。
- `optInSlowPeriod` (number, optional): 慢速周期，默认值为26。
- `optInMAType` (number, optional): 移动平均线类型，默认值为0。

Returns (array): 一维数组。

用K线数据计算价格振荡百分比。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.PPO(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.PPO(records.Close)
    Log(ret)
```

```PPO()```函数在talib库文档中的描述为：```PPO(Records[Close],Fast Period = 12,Slow Period = 26,MA Type = 0) = Array(outReal)```

#### talib.ROC

```
talib.ROC(inReal)
talib.ROC(inReal, optInTimePeriod)
```

计算变动率指标（Rate of change），公式为```((price/prevPrice)-1)*100```。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为10。

Returns (array): 一维数组。

用K线数据计算变动率指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ROC(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ROC(records.Close)
    Log(ret)
```

```ROC()```函数在talib库文档中的描述为：```ROC(Records[Close],Time Period = 10) = Array(outReal)```

#### talib.ROCP

```
talib.ROCP(inReal)
talib.ROCP(inReal, optInTimePeriod)
```

计算变动率百分比（Rate of Change Percentage），公式为`(price-prevPrice)/prevPrice`。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为10。

Returns (array): 一维数组。

用K线数据计算价格变化率。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ROCP(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ROCP(records.Close)
    Log(ret)
```

```ROCP()```函数在talib库文档中的描述为：```ROCP(Records[Close],Time Period = 10) = Array(outReal)```

#### talib.ROCR

```
talib.ROCR(inReal)
talib.ROCR(inReal, optInTimePeriod)
```

计算变动率比值（Rate of Change Ratio），公式为`price/prevPrice`。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为10。

Returns (array): 一维数组。

用K线数据计算价格变化率。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ROCR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ROCR(records.Close)
    Log(ret)
```

```ROCR()```函数在talib库文档中的描述为：```ROCR(Records[Close],Time Period = 10) = Array(outReal)```

#### talib.ROCR100

```
talib.ROCR100(inReal)
talib.ROCR100(inReal, optInTimePeriod)
```

计算价格变化率（100倍比例），公式为```(price/prevPrice)*100```。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为10。

Returns (array): 一维数组。

用K线数据计算价格变化率。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ROCR100(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ROCR100(records.Close)
    Log(ret)
```

```ROCR100()```函数在talib库文档中的描述为：```ROCR100(Records[Close],Time Period = 10) = Array(outReal)```

#### talib.RSI

```
talib.RSI(inReal)
talib.RSI(inReal, optInTimePeriod)
```

计算相对强弱指标（Relative Strength Index）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期长度，默认值为14。

Returns (array): 一维数组。

用K线数据计算相对强弱指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.RSI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.RSI(records.Close)
    Log(ret)
```

```RSI()```函数在talib库文档中的描述为：```RSI(Records[Close],Time Period = 14) = Array(outReal)```

#### talib.STOCH

```
talib.STOCH(inPriceHLC)
talib.STOCH(inPriceHLC, optInFastK_Period)
talib.STOCH(inPriceHLC, optInFastK_Period, optInSlowK_Period)
talib.STOCH(inPriceHLC, optInFastK_Period, optInSlowK_Period, optInSlowK_MAType)
talib.STOCH(inPriceHLC, optInFastK_Period, optInSlowK_Period, optInSlowK_MAType, optInSlowD_Period)
talib.STOCH(inPriceHLC, optInFastK_Period, optInSlowK_Period, optInSlowK_MAType, optInSlowD_Period, optInSlowD_MAType)
```

计算随机指标（Stochastic），返回慢速K、慢速D。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInFastK_Period` (number, optional): 快速K线周期，默认值为5。
- `optInSlowK_Period` (number, optional): 慢速K线周期，默认值为3。
- `optInSlowK_MAType` (number, optional): 慢速K线移动平均类型，默认值为0。
- `optInSlowD_Period` (number, optional): 慢速D线周期，默认值为3。
- `optInSlowD_MAType` (number, optional): 慢速D线移动平均类型，默认值为0。

Returns (array): 二维数组。

用K线数据计算STOCH指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.STOCH(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.STOCH(records.High, records.Low, records.Close)
    Log(ret)
```

```STOCH()```函数在talib库文档中的描述为：```STOCH(Records[High,Low,Close],Fast-K Period = 5,Slow-K Period = 3,Slow-K MA = 0,Slow-D Period = 3,Slow-D MA = 0) = [Array(outSlowK),Array(outSlowD)]```

#### talib.STOCHF

```
talib.STOCHF(inPriceHLC)
talib.STOCHF(inPriceHLC, optInFastK_Period)
talib.STOCHF(inPriceHLC, optInFastK_Period, optInFastD_Period)
talib.STOCHF(inPriceHLC, optInFastK_Period, optInFastD_Period, optInFastD_MAType)
```

计算快速随机指标（Stochastic Fast），返回快速K、快速D。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInFastK_Period` (number, optional): Fast-K周期，默认值为5。
- `optInFastD_Period` (number, optional): Fast-D周期，默认值为3。
- `optInFastD_MAType` (number, optional): Fast-D移动平均类型，默认值为0。

Returns (array): 二维数组。

用K线数据计算快速STOCH指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.STOCHF(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.STOCHF(records.High, records.Low, records.Close)
    Log(ret)
```

```STOCHF()```函数在talib库文档中的描述为：```STOCHF(Records[High,Low,Close],Fast-K Period = 5,Fast-D Period = 3,Fast-D MA = 0) = [Array(outFastK),Array(outFastD)]```

#### talib.STOCHRSI

```
talib.STOCHRSI(inReal)
talib.STOCHRSI(inReal, optInTimePeriod)
talib.STOCHRSI(inReal, optInTimePeriod, optInFastK_Period)
talib.STOCHRSI(inReal, optInTimePeriod, optInFastK_Period, optInFastD_Period)
talib.STOCHRSI(inReal, optInTimePeriod, optInFastK_Period, optInFastD_Period, optInFastD_MAType)
```

计算随机相对强弱指标（Stochastic Relative Strength Index），返回快速K、快速D。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为14。
- `optInFastK_Period` (number, optional): Fast-K周期，默认值为5。
- `optInFastD_Period` (number, optional): Fast-D周期，默认值为3。
- `optInFastD_MAType` (number, optional): Fast-D移动平均类型，默认值为0。

Returns (array): 二维数组。

用K线数据计算随机强弱指数。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.STOCHRSI(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.STOCHRSI(records.Close)
    Log(ret)
```

```STOCHRSI()```函数在talib库文档中的描述为：```STOCHRSI(Records[Close],Time Period = 14,Fast-K Period = 5,Fast-D Period = 3,Fast-D MA = 0) = [Array(outFastK),Array(outFastD)]```

#### talib.TRIX

```
talib.TRIX(inReal)
talib.TRIX(inReal, optInTimePeriod)
```

计算三重指数平滑平均线变动率（1-day Rate-Of-Change (ROC) of a Triple Smooth EMA）。

Parameters:

- `inReal` ({@struct/Record Record}数组 / 数值数组, required): K线数据。
- `optInTimePeriod` (number, optional): 时间周期，默认值为30。

Returns (array): 一维数组。

用K线数据计算三重指数平滑平均线。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TRIX(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TRIX(records.Close)
    Log(ret)
```

```TRIX()```函数在talib库文档中的描述为：```TRIX(Records[Close],Time Period = 30) = Array(outReal)```

#### talib.ULTOSC

```
talib.ULTOSC(inPriceHLC)
talib.ULTOSC(inPriceHLC, optInTimePeriod1)
talib.ULTOSC(inPriceHLC, optInTimePeriod1, optInTimePeriod2)
talib.ULTOSC(inPriceHLC, optInTimePeriod1, optInTimePeriod2, optInTimePeriod3)
```

计算终极振荡指标（Ultimate Oscillator）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod1` (number, optional): 第一个周期，默认值为7。
- `optInTimePeriod2` (number, optional): 第二个周期，默认值为14。
- `optInTimePeriod3` (number, optional): 第三个周期，默认值为28。

Returns (array): 一维数组。

用K线数据计算极限振子。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.ULTOSC(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.ULTOSC(records.High, records.Low, records.Close)
    Log(ret)
```

```ULTOSC()```函数在talib库文档中的描述为：```ULTOSC(Records[High,Low,Close],First Period = 7,Second Period = 14,Third Period = 28) = Array(outReal)```

#### talib.WILLR

```
talib.WILLR(inPriceHLC)
talib.WILLR(inPriceHLC, optInTimePeriod)
```

计算威廉指标（Williams' %R）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。
- `optInTimePeriod` (number, optional): 周期，默认值为14。

Returns (array): 一维数组。

用K线数据计算威廉指标。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.WILLR(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.WILLR(records.High, records.Low, records.Close)
    Log(ret)
```

```WILLR()```函数在talib库文档中的描述为：```WILLR(Records[High,Low,Close],Time Period = 14) = Array(outReal)```

#### talib.AVGPRICE

```
talib.AVGPRICE(inPriceOHLC)
```

计算平均价格（Average Price）。

Parameters:

- `inPriceOHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算平均价格。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.AVGPRICE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.AVGPRICE(records.Open, records.High, records.Low, records.Close)
    Log(ret)
```

```AVGPRICE()```函数在talib库文档中的描述为：```AVGPRICE(Records[Open,High,Low,Close]) = Array(outReal)```

#### talib.MEDPRICE

```
talib.MEDPRICE(inPriceHL)
```

计算中间价（Median Price）。

Parameters:

- `inPriceHL` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算中位数价格。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.MEDPRICE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.MEDPRICE(records.High, records.Low)
    Log(ret)
```

```MEDPRICE()```函数在talib库文档中的描述为：```MEDPRICE(Records[High,Low]) = Array(outReal)```

#### talib.TYPPRICE

```
talib.TYPPRICE(inPriceHLC)
```

计算典型价格（Typical Price）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算典型价格。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.TYPPRICE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.TYPPRICE(records.High, records.Low, records.Close)
    Log(ret)
```

```TYPPRICE()```函数在talib库文档中的描述为：```TYPPRICE(Records[High,Low,Close]) = Array(outReal)```

#### talib.WCLPRICE

```
talib.WCLPRICE(inPriceHLC)
```

计算加权收盘价（Weighted Close Price）。

Parameters:

- `inPriceHLC` ({@struct/Record Record}数组, required): K线数据。

Returns (array): 一维数组。

用K线数据计算加权收盘价。

```javascript
function main() {
    var records = exchange.GetRecords()
    var ret = talib.WCLPRICE(records)
    Log(ret)
}
```

```python
import talib
def main():
    records = exchange.GetRecords()
    ret = talib.WCLPRICE(records.High, records.Low, records.Close)
    Log(ret)
```

```WCLPRICE()```函数在talib库文档中的描述为：```WCLPRICE(Records[High,Low,Close]) = Array(outReal)```

### OS

优宽量化交易平台支持文件读写操作，os库提供了完整的文件系统操作接口，帮助用户在策略开发中进行数据持久化、配置管理和日志记录等操作。
需要注意的是，该功能仅支持```JavaScript```语言策略。

os库支持：文件对象、文件列表对象、文件信息对象。
| 对象 | 说明 | 备注 |
| - | - | - |
| 文件对象：File | 提供文件读写、定位等操作。 | 通过```os.open()```获取，使用完毕需调用```close()```释放资源。 |
| 文件列表对象：ListFilesResult | 用于记录目录列表信息。 | 支持通配符匹配模式，由```os.listFiles()```函数返回。 |
| 文件信息对象：FileStat | 文件统计信息。 | 由```os.stat()```函数返回。 |

支持实盘、回测系统。
- 实盘环境：
  实盘默认目录为托管者目录下实盘数据库文件同级目录的```files```文件夹中，即：```/logs/storage/xxx/files```，其中```xxx```为实盘Id，托管者程序（robot）与```logs```在同一级目录。
- 回测系统环境：
  回测系统是一个沙盒环境，系统模拟一个文件目录，默认目录为：```/logs/storage/1/files```。
  当回测结束时，创建的文件内容将被清除。

#### os

为策略提供完整的文件系统操作接口。

##### os.open

```
open(filename)
open(filename, mode)
```

以指定模式打开文件。

Parameters:

- `filename` (string, required): 文件名称。参数```filename```是包含文件名的路径。由于托管者与回测系统都支持```os```操作，需要注意在**非回测环境**下，文件操作被限制在托管者目录下实盘数据库文件同级目录的```files```文件夹中，因此不支持使用绝对路径操作任何文件。关于参数```filename```的这个注意事项后续不再赘述。
- `mode` (string, optional): 指定文件的打开模式。

Returns (`File`对象): ```File```对象，用于操作文件。

创建文件，写入数据后再读取。

```javascript
function main() {
    let fileHandle = os.open("output.txt", "w+")
    if (!fileHandle) {
        Log("Failed to open file")
        return
    }
    let bytesWritten = fileHandle.write("Hello YouQuant!")
    Log("Bytes written:", bytesWritten)     // Bytes written: 15
    fileHandle.seek(0, 0)
    let fileContent = fileHandle.read()
    Log("File content read:", fileContent)  // File content read: Hello YouQuant!
    fileHandle.close()
}
```

文件打开模式：

  - ```r``` : read（只读，文件必须存在）

  - ```w``` : write（只写，文件不存在则创建，存在则清空内容）

  - ```a``` : append（追加写入，文件不存在则创建，存在则写入到末尾）

  - ```+``` : 在 r/w/a 后加 + 表示既可以读也可以写（例如 "r+", "w+", "a+"）

  - ```b``` : binary（二进制模式，常用于 Windows 区分文本/二进制文件，例如 "rb", "wb"）

文件的打开/创建位于实盘数据库文件目录（xxx.db3，其中xxx为实盘Id）下的```files```文件夹中。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.fgets

```
fgets(filename)
```

一次性读取整个文件的内容。

Parameters:

- `filename` (string, required): 文件路径，包含要读取的文件名。

Returns (string): 返回文件的完整内容。

读取配置文件的内容。

```javascript
function main() {
    // 先创建、写入文件
    // let fileHandle = os.open("config.json", "w+")
    // if (!fileHandle) {
    //     Log("Failed to open file")
    //     return
    // }
    // let objJson = {"name": "tom", "age": 18}
    // fileHandle.write(JSON.stringify(objJson))
    // fileHandle.close()

    let content = os.fgets("config.json")
    Log("Config content:", content)  // Config content: {"name":"tom","age":18}
}
```

适用于小文件的快速读取，将整个文件内容一次性加载到内存中。

如果文件不存在，```fgets()```函数会抛出错误：```InternalError: failed to open file: openat config.json: no such file or directory at main```。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.fputs

```
fputs(filename, content)
fputs(filename, content, append)
```

向文件写入内容。

Parameters:

- `filename` (string, required): 文件路径。
- `content` (string, required): 要写入的内容。
- `append` (bool, optional): 是否以追加模式写入，默认为 false（覆盖模式）。

Returns (number): 返回实际写入的字节数。

保存策略配置到文件。

```javascript
function main() {
    let config = '{"strategy": "MA", "period": 20}'
    let bytesWritten = os.fputs("strategy_config.json", config)
    Log("Bytes written:", bytesWritten)                                          // Bytes written: 32
    Log(`os.fgets("strategy_config.json"):`, os.fgets("strategy_config.json"))   // os.fgets("strategy_config.json"): {"strategy": "MA", "period": 20}

    // 追加日志信息
    let logInfo = "\n[" + new Date().toISOString() + "] Config saved"
    os.fputs("strategy_config.json", logInfo, true)
    Log(`os.fgets("strategy_config.json"):`, os.fgets("strategy_config.json"))   // os.fgets("strategy_config.json"): {"strategy": "MA", "period": 20} [2025-09-08T07:20:30.563Z] Config saved
}
```

便捷的文件写入方法，默认覆盖文件内容。设置 append 为 true 可追加到文件末尾。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.mmap

```
mmap(filename)
```

内存映射文件，返回文件的二进制数据。

Parameters:

- `filename` (string, required): 文件路径。

Returns (ArrayBuffer): 返回文件内容的二进制数据。

映射文件的二进制数据。

```javascript
function ab2str(buf) {
    let arr = new Uint8Array(buf)
    return String.fromCharCode.apply(null, arr)
}

function main() {
    let buffer = os.mmap("strategyConfig/testData.txt")
    Log("File size in bytes:", buffer.byteLength)
    let arr = Array.from(new Uint8Array(buffer))
    Log("arr:",  arr)
    Log("ab2str(buffer):", ab2str(buffer))   // ab2str(buffer): Hello YouQuant!
}
```

适用于大文件的高效读取和处理，将文件映射到内存中并以ArrayBuffer形式返回。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.getRootDir

```
getRootDir()
```

获取文件操作的根目录路径。

Returns (string): 返回根目录的路径。

获取并显示根目录路径。

```javascript
function main() {
    let rootDir = os.getRootDir()
    Log("Root directory:", rootDir)
}
```

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.listFiles

```
listFiles()
listFiles(pattern)
```

列出指定目录中的文件和子目录。

Parameters:

- `pattern` (string, optional): 可选的匹配模式，支持通配符（如 *.txt、data_*.json），可以指定目录路径。

Returns (`ListFilesResult`对象): 返回包含 ```files``` 和 ```dirs``` 数组的对象。

    - files：匹配到的文件名数组。

    - dirs：当前目录下的子目录名数组。

列出匹配的文件和目录。

```javascript
function main() {
    // 列出所有json文件
    let result = os.listFiles("*.json")
    Log("result:", result)

    // 列出所有内容
    let allFiles = os.listFiles()
    Log("allFiles:", allFiles)
}
```

不指定 ```pattern``` 参数时，列出当前目录（```../files```）下的所有文件和子目录。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.exists

```
exists(filename)
```

检查文件或目录是否存在。

Parameters:

- `filename` (string, required): 文件或目录的路径。

Returns (bool): 如果存在则返回true，否则返回false。

检查文件或路径是否存在。

```javascript
function main() {
    Log(`os.exists("./strategyConfig"):`, os.exists("./strategyConfig"))    // os.exists("./strategyConfig"): true
    Log(`os.exists("./strategyConfig/testData.txt"):`, os.exists("./strategyConfig/testData.txt"))  // os.exists("./strategyConfig/testData.txt"): true
    // Log(`os.exists("/strategyConfig"):`, os.exists("/strategyConfig"))   // InternalError: invalid filename: path traversal or absolute path not allowed at main
    Log(`os.exists("test_1.txt"):`, os.exists("test_1.txt"))                // os.exists("test_1.txt"): true
    Log(`os.exists("test_2.txt"):`, os.exists("test_2.txt"))                // os.exists("test_2.txt"): false
}
```

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.remove

```
remove(filename)
```

删除指定文件。

Parameters:

- `filename` (string, required): 要删除的文件路径。

Returns (bool): 删除成功返回true，失败返回false。

删除文件示例。

```javascript
function main() {
    let tempFile = "test_1.txt"
    if (os.exists(tempFile)) {
        let success = os.remove(tempFile)
        Log("Temp file deleted:", success)
    }
}
```

此函数仅支持删除文件，不支持删除目录。如需删除目录，请使用```rmdir()```函数。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.mkdir

```
mkdir(dirname)
```

创建目录。

Parameters:

- `dirname` (string, required): 要创建的目录路径。

Returns (bool): 创建成功返回true，失败返回false。

创建数据存储目录，创建文件并写入数据。

```javascript
function main() {
    let success = os.mkdir("data/backtest/results")
    Log("Directory created:", success)

    if (success) {
        os.fputs("data/backtest/results/summary.txt", "Backtest completed")
    }
}
```

支持递归创建多级目录。如果父目录不存在，会自动创建。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.rmdir

```
rmdir(dirname)
```

删除指定目录及其包含的所有内容。

Parameters:

- `dirname` (string, required): 需要删除的目录路径。

Returns (bool): 删除成功返回 true，失败返回 false。

删除指定目录及其所有内容。

```javascript
function main() {
    let tempDir = "data"
    if (os.exists(tempDir)) {
        let success = os.rmdir(tempDir)
        Log("directory removed:", success)
    }
}
```

此操作将永久删除目录及其所有内容，请谨慎使用。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.rename

```
rename(oldName, newName)
```

重命名文件，或将文件移动到其他位置。

Parameters:

- `oldName` (string, required): 原文件名或文件路径。
- `newName` (string, required): 新文件名或文件路径。

Returns (bool): 操作成功时返回 true，否则返回 false。

重命名文件并将其移动到其他目录。

```javascript
function main() {
    let oldFileName = "output.txt"
    let newFileName = "outputFiles/" + new Date().getTime() + "output.txt"
    // let retRename = os.rename(oldFileName, newFileName)
    // Log("retRename:", retRename)  // InternalError: failed to rename file: renameat output.txt outputFiles/1757322073139output.txt: no such file or directory at main

    os.mkdir("outputFiles")
    let retRename = os.rename(oldFileName, newFileName)
    Log("retRename:", retRename)     // retRename: true
}
```

该函数可用于重命名文件，或将文件移动到其他目录。若新路径所在的目录不存在，则操作会失败。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.stat

```
stat(filename)
```

获取文件的详细统计信息。

Parameters:

- `filename` (string, required): 文件路径。

Returns (`FileStat`对象): 返回包含文件统计信息的对象。

获取文件信息并检查文件大小。

```javascript
function main() {
    if (os.exists("strategyConfig/testData.txt")) {
        let stat = os.stat("strategyConfig/testData.txt")  // stat: {"size":10,"mode":420,"mtime":1757312981796,"atime":1757312981796,"ctime":1757312981796}
        Log("stat:", stat)
    }
}
```

返回的```FileStat```对象包含以下字段：

  - size: 文件大小（字节）。

  - mode: 文件权限模式。

  - mtime: 最后修改时间（时间戳）。

  - atime: 最后访问时间（时间戳）。

  - ctime: 创建时间（时间戳）。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

##### os.exit

```
exit()
exit(status)
```

退出程序。

Parameters:

- `status` (number, optional): 可选的退出状态码，默认值为0。

Returns (never): 此函数不会返回值，程序将直接终止执行。

检查条件后退出程序。

```javascript
function main() {
    if (!os.exists("required_config.json")) {
        Log("Required configuration file not found!")
        os.exit(1)  // 异常退出
    }
    Log("Configuration found, continuing...")
    // 正常的策略逻辑...
}
```

立即终止程序执行。状态码0表示正常退出，非零值表示异常退出（实盘中将显示为错误）。

See also: `File`, `ListFilesResult`, `FileStat`,  `open`, `fgets`, `fputs`, `mmap`, `getRootDir`, `listFiles`, `exists`, `remove`, `mkdir`, `rmdir`, `rename`, `stat`, `exit`,

#### File

文件对象，提供文件读写、定位等操作。

##### File.close

```
close()
```

关闭文件并释放相关资源。

标准的文件操作流程示例。

```javascript
function main() {
    let file = os.open("data.txt", "w")
    file.write("Hello YouQuant!")
    file.close()  // 必须关闭文件
}
```

使用完文件对象后必须调用此方法以释放系统资源。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.puts

```
puts(data1, data2, ...dataN)
```

向文件写入一个或多个字符串。

Parameters:

- `data` (string, required): 要写入的字符串数据，可传入多个参数。

Returns (number): 返回实际写入的字节数。

向文件写入多个字符串。

```javascript
function main() {
    let file = os.open("output.txt", "w+")
    let bytes = file.puts("Hello", " ", "World", "!")
    Log("Bytes written:", bytes)  // Bytes written: 12

    file.seek(0, 0)
    let data = file.read()
    Log("data:", data)            // If using os.open("output.txt", "w") may result in data being undefined
                                  // data: Hello World!

    // file.puts()                // error: puts requires at least 1 argument at main
    file.puts(", Hello YouQuant!")

    file.seek(0, 0)
    data = file.read()
    Log("data:", data)            // data: Hello World!, Hello YouQuant!
    file.close()
}
```

可一次写入多个字符串参数，将按顺序连接后写入。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.printf

```
printf(format)
printf(format, arg1, arg2, ...argN)
```

格式化写入数据到文件。

Parameters:

- `format` (string, required): 格式化字符串。
- `args` (any, optional): 格式化参数。

Returns (number): 返回实际写入的字节数。

格式化写入交易数据。

```javascript
function main() {
    let file = os.open("trade_log.txt", "w+")
    let price = 100.25
    let volume = 1000
    let bytes = file.printf("Price: %.2f, Volume: %d\n", price, volume)
    Log("Formatted bytes written:", bytes)

    file.seek(0, 0)
    let data = file.read()
    Log("data:", data)                              // data: Price: 100.25, Volume: 1000

    // file.printf("| Price: %.2f, Volume: %d\n")   // "| Price: %!f(MISSING), Volume: %!d(MISSING)"
    // file.seek(0, 0)
    // data = file.read()
    // Log("data:", data)

    file.close()
}
```

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.flush

```
flush()
```

刷新文件缓冲区，确保数据立即写入磁盘。

实时写入关键日志数据。

```javascript
function main() {
    let logFile = os.open("critical.log", "a")
    logFile.printf("[%s] Critical event occurred\n", new Date().toISOString())   // [2025-09-09T03:15:43.895Z] Critical event occurred
    logFile.flush()  // 立即刷新缓冲区并写入磁盘
    // 继续其他操作...
    logFile.close()
}
```

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.tell

```
tell()
```

获取文件指针的当前位置。

Returns (number): 返回文件指针的当前位置（以字节为单位的偏移量）。

记录文件操作过程中的位置。

```javascript
function main() {
    let file = os.open("data.txt", "r+")
    Log("Initial position:", file.tell())      // Initial position: 0

    file.write("Hello")
    Log("After write position:", file.tell())  // After write position: 5
    file.close()
}
```

返回文件指针相对于文件起始位置的字节偏移量。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.seek

```
seek(offset, whence)
```

将文件指针移动到指定位置。

Parameters:

- `offset` (number, required): 偏移量（以字节为单位）。
- `whence` (number, required): 基准位置：0=文件开头，1=当前位置，2=文件末尾。

Returns (number): 返回文件指针的新位置。

倒序读取字符。

```javascript
function main() {
    let str = "Hello YouQuant!"
    let file = os.open("data.txt", "w+")
    file.write(str)

    // If i > str.length: will throw InternalError: seek .../xxx/data.txt: invalid argument at main
    for (let i = 1; i <= str.length; i++) {
        file.seek(-i, 2)
        let data = file.read(1)
        Log("i:", i, ", data:", data)
    }

    file.close()
}
```

用于定位文件指针，```offset```参数可以为负数（表示向前移动）。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.eof

```
eof()
```

检查文件指针是否已到达文件末尾。

Returns (bool): 如果已到达文件末尾返回true，否则返回false。

逐行读取文件直至结束。

```javascript
function main() {
    let file = os.open("data.txt", "r")
    let lineCount = 0

    while (!file.eof()) {
        let line = file.getline()
        if (line) {
            lineCount++
            Log("Line", lineCount + ":", line)
        }
    }

    Log("Total lines:", lineCount)
    file.close()
}
```

用于在读取文件时判断是否已读取完所有内容。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.read

```
read()
read(size)
```

从文件中读取数据。

Parameters:

- `size` (number, optional): 要读取的字节数。如果不指定，则读取文件中剩余的所有内容。

Returns (string / ArrayBuffer / undefined): 返回读取的内容。当到达文件末尾时返回```undefined```。

分块读取文件内容。

```javascript
function main() {
    let file = os.open("data.txt", "r")

    // data.txt
    // This is a test line: Line 1.
    // This is a test line: Line 2.
    // ...

    let chunkSize = 29
    let totalBytes = 0

    while (!file.eof()) {
        let chunk = file.read(chunkSize)
        if (chunk) {
            totalBytes += chunk.length || chunk.byteLength
            Log("Read chunk, total bytes so far:", totalBytes, ", chunk:", chunk)
        }
    }

    file.close()
}
```

可以读取指定字节数的内容或文件中剩余的全部内容。返回类型可能是**字符串**或```ArrayBuffer```。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.write

```
write(data)
```

向文件写入字符串数据。

Parameters:

- `data` (string, required): 要写入的字符串数据。

Returns (number): 返回实际写入的字节数。

写入交易记录

```javascript
function main() {
    let file = os.open("trades.log", "a")
    let timestamp = new Date().toISOString()
    let tradeInfo = `${timestamp},BUY,50000,1\n`
    let bytes = file.write(tradeInfo)
    Log("Trade record written, bytes:", bytes)
    file.close()
}
```

将字符串数据写入文件的当前位置。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.getline

```
getline()
```

从文件中读取下一行内容。

Returns (string / undefined): 返回下一行内容，到达文件末尾时返回```undefined```。

逐行读取文件直至结束。

```javascript
function main() {
    let file = os.open("data.txt", "r")
    let lineCount = 0

    while (!file.eof()) {
        let line = file.getline()
        if (line) {
            lineCount++
            Log("Line", lineCount + ":", line)
        }
    }

    Log("Total lines:", lineCount)
    file.close()
}
```

按行顺序读取文件内容。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

##### File.toString

```
toString()
```

获取文件对象的字符串表示形式。

Returns (string): 返回文件对象的字符串表示形式。

获取文件对象的字符串表示。

```javascript
function main() {
    let file = os.open("data/data.txt", "r")
    Log("File info:", file.toString())           // File info: File(data/data.txt)
    file.close()
}
```

返回文件对象的描述信息。

See also: `close`, `puts`, `printf`, `flush`, `tell`, `seek`,  `eof`, `read`, `write`, `getline`, `toString`

#### ListFilesResult

文件列表对象，用于记录目录列表信息。该对象包含两个数组属性：```files```（文件列表）和```dirs```（目录列表）。

ListFilesResult对象结构：

```javascript
{
    files: string[],  // 搜索到的文件名数组
    dirs: string[]    // 当前目录下的子目录名数组
}
```

此对象由```os.listFiles()```函数返回。

See also: `File`, `os`, `FileStat`

#### FileStat

文件统计信息。

FileStat对象结构：

```javascript
{
    size: number,   // 文件大小（字节）
    mode: number,   // 文件权限模式
    mtime: number,  // 修改时间（毫秒时间戳）
    atime: number,  // 访问时间（毫秒时间戳）
    ctime: number   // 创建时间（毫秒时间戳）
}
```

此对象由```os.stat()```函数返回。

See also: `File`, `os`, `ListFilesResult`

## 结构体

API函数返回的数据结构：成交、行情、K线、订单、订单薄、深度、账户、持仓和品种信息，以及函数的选项与返回对象（`OtherStruct`）。

各结构的```Info```字段是交易所接口返回的原始数据（回测中没有），标准字段缺失时可以从这里读取。返回结构的函数调用失败时返回空值。

### Trade

```exchange.GetTrades()```返回的市场成交记录：成交Id、时间、价格、数量与方向。

Fields:

- `Id` (string): 市场成交记录的唯一标识符。
- `Time` (number): 成交时间的毫秒级时间戳。
- `Price` (number): 成交价格。
- `Amount` (number): 成交数量。
- `Type` (number): 订单类型，请参考`ORDER_TYPE_BUY`、`ORDER_TYPE_SELL`。

```exchange.GetTrades()```函数返回Trade数组或空数组。

See also: `exchange.GetTrades`

### Ticker

```exchange.GetTicker()```返回的行情（tick数据）：最高价、最低价、卖一价、买一价、最新成交价、开盘价、成交量与持仓量。

Fields:

- `Info` (object): 交易所接口返回的原始数据，回测时无此属性。
- `Symbol` (string): 合约代码。
- `High` (number): 最高价。
- `Low` (number): 最低价。
- `Sell` (number): 当前时刻的卖一价。
- `Buy` (number): 当前时刻的买一价。
- `Last` (number): 最新成交价。
- `Open` (number): 当前交易日的开盘价。
- `Volume` (number): 成交量。
- `Time` (number): 毫秒级时间戳。
- `OpenInterest` (number): 持仓量。

```exchange.GetTicker()```函数返回一个Ticker结构。

See also: `exchange.GetTicker`

### Record

K线柱的数据结构，采用标准OHLC格式，用于绘制K线图和技术指标计算分析。

Fields:

- `Time` (number): 毫秒级时间戳，表示该K线柱周期的起始时间。
- `Open` (number): 开盘价。
- `High` (number): 最高价。
- `Low` (number): 最低价。
- `Close` (number): 收盘价。
- `OpenInterest` (number): 持仓量。
- `Volume` (number): 成交量。

```exchange.GetRecords()```函数返回Record数组或空数组。每个Record结构代表一根K线柱。

对于Python语言，不同版本的pandas包处理方式可能有所差异，例如：

```python
pandas.DataFrame(records)  // 可能需要调整为：pandas.DataFrame(list(records))
```

相关报错信息：```in getattr KeyError: 'dtype'```。

See also: `exchange.GetRecords`

### Order

```exchange.GetOrder()```、```exchange.GetOrders()```等返回的订单：订单Id、价格、数量、成交数量、成交均价、状态、方向、开平仓与合约代码。

Fields:

- `Info` (object): 交易所接口返回的原始数据，回测时无此属性。
- `Symbol` (string): 合约代码。
- `Id` (string): 订单ID。
- `Price` (number): 下单价格。
- `Amount` (number): 下单数量。
- `DealAmount` (number): 已成交数量。
- `AvgPrice` (number): 成交均价。
- `Status` (number): 订单状态，参考`ORDER_STATE_PENDING`、`ORDER_STATE_CLOSED`、`ORDER_STATE_CANCELED`、`ORDER_STATE_UNKNOWN`。
- `Type` (number): 订单类型，参考`ORDER_TYPE_BUY`、`ORDER_TYPE_SELL`。
- `Offset` (number): 合约订单的开平仓方向，参考`ORDER_OFFSET_OPEN`、`ORDER_OFFSET_CLOSE`。
- `ContractType` (string): 合约订单中该属性为具体的合约代码。
- `Time` (number): 订单创建时间，毫秒级时间戳。

Order订单结构可由exchange.GetOrder()、```exchange.GetOrders()```函数返回。```exchange.GetOrders()```函数返回的是Order结构数组或空数组，如果当前没有未完成的订单，则返回```[]```即空数组。Order订单结构的Status属性可以直接与ORDER_STATE_PENDING等常量进行比较，判断是否相等从而确定订单状态。

商品期货CTP协议/易盛协议中```Order```结构字段```AvgPrice```数据由成交回报计算得出。一旦策略实盘停止，成交回报数据将会丢失，之后无法计算出该字段数据，该字段值将为0。如果策略一直处于运行状态，订单```Order```结构字段```AvgPrice```会正常显示。

See also: `exchange.GetOrder`, `exchange.GetOrders`

### OrderBook

市场深度（`Depth`）里卖盘、买盘的一档：价格与数量。

Fields:

- `Price` (number): 订单价格。
- `Amount` (number): 订单数量。

```exchange.GetDepth()```函数返回的数据结构中，Bids、Asks属性值为OrderBook数组。

See also: `exchange.GetDepth`, `Depth`

### Depth

```exchange.GetDepth()```返回的市场深度：卖盘```Asks```、买盘```Bids```（`OrderBook`数组）与时间戳。

Fields:

- `Info` (object): 交易所接口返回的原始数据，回测时无此属性。
- `Asks` (array): 卖单数组，即OrderBook数组，按价格从低到高排序，数组中第一个OrderBook结构的Price最低。
- `Bids` (array): 买单数组，即OrderBook数组，按价格从高到低排序，数组中第一个OrderBook结构的Price最高。
- `Time` (number): 毫秒级时间戳。

```exchange.GetDepth()```函数返回一个Depth结构。

See also: `exchange.GetDepth`, `OrderBook`

### Account

```exchange.GetAccount()```返回的账户信息：可用资产、冻结资产、账户权益与持仓盈亏。

Fields:

- `Info` (object): 交易所接口返回的原始数据，回测时无此属性。
- `Balance` (number): 账户可用资产余额。
- `FrozenBalance` (number): 未成交订单冻结的资产数值。
- `Equity` (number): 账户权益，包含可用资产余额、持仓保证金、持仓盈亏等。
- `UPnL` (number): 所有持仓的未实现盈亏。

```exchange.GetAccount()```函数返回Account结构体。

See also: `exchange.GetAccount`

### Position

```exchange.GetPositions()```返回的持仓：品种、杠杆、持仓量与冻结量、持仓均价、浮动盈亏、持仓方向、合约代码与保证金。

Fields:

- `Info` (object): 交易所接口返回的原始数据，回测时不包含此属性。
- `Symbol` (string): 合约代码。
- `MarginLevel` (number): 持仓杠杆大小，商品期货无法修改杠杆值。
- `Amount` (number): 持仓量。
- `FrozenAmount` (number): 仓位冻结量，即平仓订单未成交时临时冻结的仓位数量。
- `Price` (number): 持仓均价。
- `Profit` (number): 股票不支持此字段，商品期货显示盯市盈亏。
- `Type` (number): 仓位类型，参考`PD_LONG`, `PD_SHORT`, `PD_LONG_YD`, `PD_SHORT_YD`。
- `ContractType` (string): 合约代码或股票代码，具体请参考`exchange.SetContractType`函数的描述内容。
- `Margin` (number): 仓位占用的保证金。

```exchange.GetPositions()```函数返回Position数组或空数组。

See also: `exchange.GetPositions`

### Market

```exchange.GetMarkets()```返回的品种信息：品种代码、价格一跳与下单量最小变动、价格与下单量精度、下单数量与金额的上下限、合约乘数

Fields:

- `Symbol` (string): 合约代码、股票代码或交易品种代码。
- `BaseAsset` (string): 基础资产标识，商品期货固定为：FUTURES。
- `QuoteAsset` (string): 交易所的计价货币代码，商品期货为：CNY。
- `TickSize` (number): 最小价格变动单位，即价格的最小变动量。
- `AmountSize` (number): 下单数量的最小变动单位。
- `PricePrecision` (number): 订单价格的小数位精度。
- `AmountPrecision` (number): 订单数量的小数位精度。
- `MinQty` (number): 订单的最小下单数量。
- `MaxQty` (number): 订单的最大下单数量。
- `MinNotional` (number): 订单的最小成交金额。
- `MaxNotional` (number): 订单的最大成交金额。
- `CtVal` (number): 合约乘数。
- `CtValCcy` (string): 合约价值的计价货币，商品期货固定为：FUTURES。
- `Info` (object): 协议返回的原始数据信息，回测时不包含此字段。

```exchange.GetMarkets()```函数返回包含此```Market```结构的字典。

See also: `exchange.GetMarkets`

### OtherStruct

函数的选项对象，以及函数返回的对象与结构（HTTP请求选项与返回、状态栏表格、组件与按钮、图表配置、自定义数据、事件与线程返回等）。

#### HttpQuery-options

该JSON结构用于配置HttpQuery函数、HttpQuery_Go函数发送HTTP请求的各项参数。

Fields:

- `method` (string): 请求方法，例如：```GET```、```POST```等。
- `body` (string): 请求体。例如在POST请求中，body可以包含表单数据、JSON、文本等。
- `charset` (string): 字符集编码。例如指定文本数据在body中的编码方式为：```UTF-8```。
- `cookie` (string): Cookie是一种用于在客户端（通常是浏览器）和服务器之间存储和交换状态信息的小型数据片段。
- `debug` (bool): 设置为true时，此次HttpQuery函数调用返回完整的响应报文。设置为false时仅返回响应报文Body中的数据。
- `headers` (object): 请求头信息，以键值对的形式存在（JSON结构），用于传递各种信息，如内容类型、认证信息、缓存控制等。
- `timeout` (number): 超时设置，设置1000表示1秒超时。

使用示例：
```javascript
function main() {
    var options = {
        method: "POST",
        body: "a=10&b=20&c=30",
        charset: "UTF-8",
        cookie: "session_id=12345; lang=en",
        debug: false,
        headers: {"TEST-HTTP-QUERY": "123"},
        timeout: 1000
    }
    var ret = HttpQuery("http://127.0.0.1:8080", options)
    Log(ret)
}
```

以上代码执行时发出的HTTP报文：

```log
POST / HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Cookie: session_id=12345; lang=en
Host: 127.0.0.1:8080
Test-Http-Query: 123
Transfer-Encoding: chunked
User-Agent: Mozilla/5.0 (Macintosh; ...
Accept-Encoding: gzip, deflate, br

e
a=10&b=20&c=30
0

```

See also: `HttpQuery`, `HttpQuery_Go`

#### HttpQuery-return

该JSON结构为HttpQuery函数调用时，在参数`options`结构中将debug字段设置为true后，HttpQuery函数在调试模式下返回的数据结构。

Fields:

- `StatusCode` (number): HTTP状态码
- `Header` (object): 请求头信息
- `Cookies` (array): Cookie信息
- `Trace` (object): 请求的完整路径信息
- `Length` (number): 响应报文长度
- `Body` (string): 响应报文内容

返回的JSON数据结构示例：
```json
{
    "StatusCode": 302,
    "Header": {
        "Content-Type": ["text/html"],
        // ...
    },
    "Cookies": [{
        // ...
    }],
    "Trace": {},
    "Length": 154,
    "Body": "..."
}
```

See also: `HttpQuery`, `HttpQuery_Go`

#### LogStatus-table

状态栏表格，用`LogStatus`输出：列可以设置数值格式、涨跌色和单位，单元格可以合并、放按钮，多个表格可以分页显示。

Fields:

- `type` (string): 必填，固定为 `table`。
- `title` (string): 表格标题。
- `cols` (array): 必填。列标题数组：每项是字符串，或带 `title` 的列定义对象。
- `rows` (array): 必填。二维数组，每行一个数组，元素与 `cols` 一一对应。单元格可以是文字（结尾 `#ff0000` 设置颜色）、数字、按钮对象（多个按钮写成数组）、合并单元格 `{body, colspan, rowspan}`，或格式化单元格 `{value, format, color, unit}`。
- `scroll` (string): 写 `auto` 时超过 20 行纵向滚动、列太多时横向滚动，数据量大时可以减少卡顿。
- `cols[].title` (string): 列标题。
- `cols[].format` (object): 本列数字的格式 `{precision, compact, percent}`，见`状态栏组件`。
- `cols[].color` (string): 本列数字的颜色：`sign` 按正负取涨跌色（`0` 不着色），或 `up`、`down`、`primary`、`warning`、`muted`。
- `cols[].unit` (string): 本列数字后面的单位。
- `cols[].align` (string): 对齐：`left`、`center`、`right`。
- `rows[][].value` (number / string): 格式化单元格的值。
- `rows[][].format` (object): 该单元格的数值格式，优先于本列的设置。
- `rows[][].color` (string): 该单元格的颜色，取值同 `cols[].color`。
- `rows[][].unit` (string): 该单元格的单位。

输出一个3行3列的表格。

```javascript
function main() {
    var tbl = {
        type: "table",
        title: "标题",
        cols: ["列1", "列2", "列3"],
        rows: [
            ["行1 列1", "行1 列2", "行1 列3"],
            ["行2 列1", "行2 列2", "行2 列3"],
            ["行3 列1", "行3 列2", "行3 列3"]
        ]
    }
    // 单独输出表格对象时自动加反引号
    LogStatus(tbl)
}
```

```python
def main():
    tbl = {
        "type": "table",
        "title": "标题",
        "cols": ["列1", "列2", "列3"],
        "rows": [
            ["行1 列1", "行1 列2", "行1 列3"],
            ["行2 列1", "行2 列2", "行2 列3"],
            ["行3 列1", "行3 列2", "行3 列3"]
        ]
    }
    # 单独输出表格字典时自动加反引号
    LogStatus(tbl)
```

```rust
fn main() {
    let tbl = r#"{"type": "table", "title": "标题", "cols": ["列1", "列2", "列3"],
        "rows": [["行1 列1", "行1 列2", "行1 列3"],
                 ["行2 列1", "行2 列2", "行2 列3"],
                 ["行3 列1", "行3 列2", "行3 列3"]]}"#;
    // Rust 的字符串不会自动加反引号；反引号里的 JSON 要在一行里
    LogStatus!(format!("`{}`", tbl.replace('\n', "")));
}
```

最近10根日K线：列设置格式与涨跌色，单元格对象单独设置颜色。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_D1)
    if (!r || r.length < 11) return
    var rows = []
    for (var i = r.length - 1; i >= r.length - 10; i--) {
        var chg = r[i].Close / r[i - 1].Close - 1
        var note = Math.abs(chg) > 0.05 ? {value: "大幅波动", color: "warning"} : ""
        rows.push([_D(r[i].Time, "yyyy-MM-dd"), r[i].Close, chg, r[i].Volume, note])
    }
    LogStatus({type: "table", title: "最近10天", rows: rows, cols: [
        "日期",
        {title: "收盘", format: {precision: 2}, align: "right"},
        {title: "涨跌幅", format: {percent: true, precision: 2}, color: "sign", align: "right"},
        {title: "成交量", format: {compact: true}, align: "right"},
        "备注"
    ]})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_D1)
    if not r or len(r) < 11:
        return
    rows = []
    for i in range(len(r) - 1, len(r) - 11, -1):
        chg = r[i]["Close"] / r[i - 1]["Close"] - 1
        note = {"value": "大幅波动", "color": "warning"} if abs(chg) > 0.05 else ""
        rows.append([_D(r[i]["Time"] / 1000, "%Y-%m-%d"), r[i]["Close"], chg, r[i]["Volume"], note])
    pct = {"percent": True, "precision": 2}
    LogStatus({"type": "table", "title": "最近10天", "rows": rows, "cols": [
        "日期",
        {"title": "收盘", "format": {"precision": 2}, "align": "right"},
        {"title": "涨跌幅", "format": pct, "color": "sign", "align": "right"},
        {"title": "成交量", "format": {"compact": True}, "align": "right"},
        "备注"
    ]})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_D1, None) else { return };
    if r.len() < 11 { return; }
    let rows: Vec<String> = (r.len() - 10..r.len()).rev().map(|i| {
        let chg = r[i].Close / r[i - 1].Close - 1.0;
        let big = r#"{"value": "大幅波动", "color": "warning"}"#;
        let note = if chg.abs() > 0.05 { big } else { r#""""# };
        let date = &_D(r[i].Time)[..10];
        format!(r#"["{}", {}, {}, {}, {}]"#, date, r[i].Close, chg, r[i].Volume, note)
    }).collect();
    let table = format!(r#"{{"type": "table", "title": "最近10天", "rows": [{}], "cols": [
        "日期", {{"title": "收盘", "format": {{"precision": 2}}, "align": "right"}},
        {{"title": "涨跌幅", "format": {{"percent": true, "precision": 2}},
          "color": "sign", "align": "right"}},
        {{"title": "成交量", "format": {{"compact": true}}, "align": "right"}},
        "备注"]}}"#, rows.join(","));
    // 反引号里的 JSON 要在一行里
    LogStatus!(format!("`{}`", table.replace('\n', "")));
}
```

横向合并```LogStatus()```函数画出的表格内的单元格：

```javascript
function main() {
    var table = {
        type: 'table',
        title: '持仓操作',
        cols: ['列1', '列2', 'Action'],
        rows: [
            ['abc', 'def', {'type':'button', 'cmd': 'coverAll', 'name': '平仓'}]
        ]
    }

    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    exchange.SetContractType("rb888")

    var ticker = exchange.GetTicker()
    // 添加一行数据，第一个和第二个单元格合并，并且输出ticker变量在合并后的单元格内
    table.rows.push([{body : JSON.stringify(ticker), colspan : 2}, "abc"])
    LogStatus('`' + JSON.stringify(table) + '`')
}
```

```python
import json
def main():
    table = {
        "type" : "table",
        "title" : "持仓操作",
        "cols" : ["列1", "列2", "Action"],
        "rows" : [
            ["abc", "def", {"type": "button", "cmd": "coverAll", "name": "平仓"}]
        ]
    }

    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")

    ticker = exchange.GetTicker()
    table["rows"].append([{"body": json.dumps(ticker), "colspan": 2}, "abc"])
    LogStatus("`" + json.dumps(table) + "`")
```

```rust
fn main() {
    let table_tpl = String::from(r#"{"type": "table", "title": "持仓操作", "cols": ["列1", "列2", "Action"], "rows": ["#)
        + r#"["abc", "def", {"type": "button", "cmd": "coverAll", "name": "平仓"}],"#
        + r#"__ROW2__"#
        + r#"]}"#;

    // 鉴于测试代码，不使用商品期货策略一般架构，这里仅仅判断exchange.IO("status")函数
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    exchange.SetContractType("rb888").unwrap();

    let ticker = exchange.GetTicker(None).unwrap();
    let json_ticker = format!(
        r#"{{"Buy": {}, "Sell": {}, "High": {}, "Low": {}, "Volume": {}, "Last": {}, "Time": {}}}"#,
        ticker.Buy, ticker.Sell, ticker.High, ticker.Low, ticker.Volume, ticker.Last, ticker.Time
    );
    // 添加一行数据，第一个和第二个单元格合并，并且输出ticker数据在合并后的单元格内
    let row2 = format!(r#"[{{"body": {}, "colspan": 2}}, "abc"]"#, json_ticker);
    let table = table_tpl.replace("__ROW2__", &row2);
    LogStatus!(format!("`{}`", table));
}
```

纵向合并```LogStatus()```函数画出的表格内的单元格：

```javascript
function main() {
    var table = {
        type: 'table',
        title: '表格演示',
        cols: ['列A', '列B', '列C'],
        rows: [
            ['A1', 'B1', {'type':'button', 'cmd': 'coverAll', 'name': 'C1'}]
        ]
    }

    // 鉴于测试代码，不使用商品期货策略一般架构
    while(!exchange.IO("status")) {
        Sleep(1000)
    }
    exchange.SetContractType("rb888")

    var ticker = exchange.GetTicker()
    var name = exchange.GetName()

    table.rows.push([{body : "A2 + B2:" + JSON.stringify(ticker), colspan : 2}, "C2"])
    table.rows.push([{body : "A3 + A4 + A5:" + name, rowspan : 3}, "B3", "C3"])
    // A3被上一行第一个单元格合并
    table.rows.push(["B4", "C4"])
    // A2被上一行第一个单元格合并
    table.rows.push(["B5", "C5"])
    table.rows.push(["A6", "B6", "C6"])
    LogStatus('`' + JSON.stringify(table) + '`')
}
```

```python
import json
def main():
    table = {
        "type" : "table",
        "title" : "表格演示",
        "cols" : ["列A", "列B", "列C"],
        "rows" : [
            ["A1", "B1", {"type": "button", "cmd": "coverAll", "name": "C1"}]
        ]
    }

    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")

    ticker = exchange.GetTicker()
    name = exchange.GetName()

    table["rows"].append([{"body": "A2 + B2:" + json.dumps(ticker), "colspan": 2}, "C2"])
    table["rows"].append([{"body": "A3 + A4 + A5:" + name, "rowspan": 3}, "B3", "C3"])
    table["rows"].append(["B4", "C4"])
    table["rows"].append(["B5", "C5"])
    table["rows"].append(["A6", "B6", "C6"])
    LogStatus("`" + json.dumps(table) + "`")
```

```rust
fn main() {
    // 为了测试，代码简短易读，这里使用构造的数据
    let json_ticker = r#"{"High": 0, "Low": 0, "Buy": 0, "Sell": 0, "Last": 0, "Time": 0, "Volume": 0}"#;
    let name = exchange.GetName();

    let mut rows: Vec<String> = Vec::new();
    rows.push(String::from(r#"["A1", "B1", {"type": "button", "cmd": "coverAll", "name": "C1"}]"#));
    // body为字符串，内部的引号需要转义后嵌入JSON
    let body = format!("A2 + B2:{}", json_ticker).replace('"', "\\\"");
    rows.push(format!(r#"[{{"body": "{}", "colspan": 2}}, "C2"]"#, body));
    rows.push(format!(r#"[{{"body": "A3 + A4 + A5:{}", "rowspan": 3}}, "B3", "C3"]"#, name));
    // A3被上一行第一个单元格合并
    rows.push(String::from(r#"["B4", "C4"]"#));
    // A4被合并
    rows.push(String::from(r#"["B5", "C5"]"#));
    rows.push(String::from(r#"["A6", "B6", "C6"]"#));

    let table = format!(r#"{{"type": "table", "title": "表格演示", "cols": ["列A", "列B", "列C"], "rows": [{}]}}"#, rows.join(","));
    LogStatus!(format!("`{}`", table));
}
```

状态栏表格分页显示：

```javascript
function main() {
    var table1 = {type: 'table', title: 'table1', cols: ['列1', '列2'], rows: [ ['abc', 'def'], ['ABC', 'support color #ff0000']]}
    var table2 = {type: 'table', title: 'table2', cols: ['列1', '列2'], rows: [ ['abc', 'def'], ['ABC', 'support color #ff0000']]}
    LogStatus('`' + JSON.stringify([table1, table2]) + '`')
}
```

```python
import json
def main():
    table1 = {"type": "table", "title": "table1", "cols": ["列1", "列2"], "rows": [ ["abc", "def"], ["ABC", "support color #ff0000"]]}
    table2 = {"type": "table", "title": "table2", "cols": ["列1", "列2"], "rows": [ ["abc", "def"], ["ABC", "support color #ff0000"]]}
    LogStatus("`" + json.dumps([table1, table2]) + "`")
```

```rust
fn main() {
    let table1 = r#"{"type": "table", "title": "table1", "cols": ["列1", "列2"], "rows": [["abc", "def"], ["ABC", "support color #ff0000"]]}"#;
    let table2 = r#"{"type": "table", "title": "table2", "cols": ["列1", "列2"], "rows": [["abc", "def"], ["ABC", "support color #ff0000"]]}"#;
    LogStatus!(format!("`[{},{}]`", table1, table2));
}
```

除了可以分页显示表格，也可以多个表格自上而下排列显示：

```javascript
function main(){
    var tab1 = {
        type : "table",
        title : "表格1",
        cols : ["1", "2"],
        rows : []
    }
    var tab2 = {
        type : "table",
        title : "表格2",
        cols : ["1", "2", "3"],
        rows : []
    }
    var tab3 = {
        type : "table",
        title : "表格3",
        cols : ["A", "B", "C"],
        rows : []
    }

    tab1.rows.push(["jack", "lucy"])
    tab2.rows.push(["A", "B", "C"])
    tab3.rows.push(["A", "B", "C"])

    LogStatus('`' + JSON.stringify(tab1) + '`\n' +
        '`' + JSON.stringify(tab2) + '`\n' +
        '`' + JSON.stringify(tab3) + '`')

    Log("exit")
}
```

```python
import json
def main():
    tab1 = {
        "type": "table",
        "title": "表格1",
        "cols": ["1", "2"],
        "rows": []
    }
    tab2 = {
        "type": "table",
        "title": "表格2",
        "cols": ["1", "2", "3"],
        "rows": []
    }
    tab3 = {
        "type": "table",
        "title": "表格3",
        "cols": ["A", "B", "C"],
        "rows": []
    }

    tab1["rows"].append(["jack", "lucy"])
    tab2["rows"].append(["A", "B", "C"])
    tab3["rows"].append(["A", "B", "C"])
    LogStatus("`" + json.dumps(tab1) + "`\n" +
        "`" + json.dumps(tab2) + "`\n" +
        "`" + json.dumps(tab3) + "`")
```

```rust
fn main() {
    // Rust 中直接把行数据写入JSON字符串中
    let tab1 = r#"{"type": "table", "title": "表格1", "cols": ["1", "2"], "rows": [["jack", "lucy"]]}"#;
    let tab2 = r#"{"type": "table", "title": "表格2", "cols": ["1", "2", "3"], "rows": [["A", "B", "C"]]}"#;
    let tab3 = r#"{"type": "table", "title": "表格3", "cols": ["A", "B", "C"], "rows": [["A", "B", "C"]]}"#;

    LogStatus!(format!("`{}`\n`{}`\n`{}`", tab1, tab2, tab3));
}
```

支持设置状态栏表格横向、纵向滚动模式。设置```scroll```属性为```auto```，当状态栏表格纵向的行数超过20行时内容进行滚动显示，当横向的列数超出页面显示范围时进行横向滚动显示，使用```scroll```属性可以缓解实盘时状态栏中大量写入数据的卡顿问题。参考以下测试例子：

```javascript
function main() {
    var tbl = {
        type : "table",
        title : "test scroll",
        scroll : "auto",
        cols : ["col 0", "col 1", "col 2", "col 3", "col 4", "col 5", "col 6", "col 7", "col 8", "col 9", "col 10",
            "col 11", "col 12", "col 13", "col 14", "col 15", "col 16", "col 17", "col 18", "col 19", "col 20"],
        rows : []
    }

    for (var i = 1 ; i < 100 ; i++) {
        tbl.rows.push([i, "1," + i, "2," + i, "3," + i, "4," + i, "5," + i, "6," + i, "7," + i, "8," + i, "9," + i, "10," + i,
            "11," + i, "12," + i, "13," + i, "14," + i, "15," + i, "16," + i, "17," + i, "18," + i, "19," + i, "20," + i])
    }

    LogStatus("`" + JSON.stringify(tbl) + "`")
}
```

```python
import json

def main():
    tbl = {
        "type" : "table",
        "title" : "test scroll",
        "scroll" : "auto",
        "cols" : ["col 0", "col 1", "col 2", "col 3", "col 4", "col 5", "col 6", "col 7", "col 8", "col 9", "col 10",
            "col 11", "col 12", "col 13", "col 14", "col 15", "col 16", "col 17", "col 18", "col 19", "col 20"],
        "rows" : []
    }

    for index in range(1, 100):
        i = str(index)
        tbl["rows"].append([i, "1," + i, "2," + i, "3," + i, "4," + i, "5," + i, "6," + i, "7," + i, "8," + i, "9," + i, "10," + i,
            "11," + i, "12," + i, "13," + i, "14," + i, "15," + i, "16," + i, "17," + i, "18," + i, "19," + i, "20," + i])

    LogStatus("`" + json.dumps(tbl) + "`")
```

```rust
fn main() {
    let tbl_tpl = String::from(r#"{"type": "table", "title": "test scroll", "scroll": "auto", "cols": ["#)
        + r#""col 0", "col 1", "col 2", "col 3", "col 4", "col 5", "col 6", "col 7", "col 8", "col 9", "col 10","#
        + r#""col 11", "col 12", "col 13", "col 14", "col 15", "col 16", "col 17", "col 18", "col 19", "col 20""#
        + r#"], "rows": [__ROWS__]}"#;

    let mut rows: Vec<String> = Vec::new();
    for index in 1..100 {
        let i = index.to_string();
        rows.push(format!(
            r#"["{}", "1,{}", "2,{}", "3,{}", "4,{}", "5,{}", "6,{}", "7,{}", "8,{}", "9,{}", "10,{}", "11,{}", "12,{}", "13,{}", "14,{}", "15,{}", "16,{}", "17,{}", "18,{}", "19,{}", "20,{}"]"#,
            i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i, i
        ));
    }

    let tbl = tbl_tpl.replace("__ROWS__", &rows.join(","));
    LogStatus!(format!("`{}`", tbl));
}
```

列定义只作用于该列的数字，字符串原样显示；单元格对象的设置优先于列定义。格式化后的文字仍按原始数值排序；表格里的搜索与导出CSV使用格式化后的文字。

单独输出表格时，JavaScript、Python直接传表格对象（自动加反引号），也可以写 ``LogStatus("`" + JSON.stringify(tbl) + "`")``；Rust写 ``format!("`{}`", table)``。放进 `grid`、`tabs` 或含组件的数组时不用加反引号。

多个表格组成数组、用反引号包裹输出时显示为标签页；分行输出时自上而下排列。按钮放进单元格的写法见`LogStatus-btnTypeTwo`。

See also: `LogStatus`, `状态栏组件`, `LogStatus-btnTypeTwo`

#### LogStatus-btnTypeOne

该JSON结构用于配置状态栏中的按钮控件，按钮控件JSON结构可以嵌入到状态栏表格JSON结构中。此结构为旧版本结构，平台目前仍然兼容，建议使用最新版本的按钮JSON结构。
状态栏按钮控件构造示例（按钮触发点击后，弹框中包含单个输入控件，通过input字段构造）：
```json
{
    "type": "button",
    "cmd": "open",
    "name": "开仓",
    "input": {
        "name": "开仓数量",
        "type": "number",
        "defValue": 1
    }
}
```
状态栏按钮控件点击触发后的弹框中的控件通过```input```或```group```字段设置。

Fields:

- `type` (string): 对于按钮控件，固定设置为：```button```。
- `class` (string): 按钮类型设置。
- `name` (string): 按钮控件上显示的文本，即按钮名称。
- `cmd` (string): 按钮控件触发点击操作时，发送给策略的交互命令内容。
- `description` (string): 按钮控件的描述信息。当鼠标悬停在状态栏中该按钮上时显示此描述信息。
- `disabled` (bool): 设置按钮为禁用（true）或启用（false）。
- `input` (object): 点击按钮后弹框中的输入控件，交互命令由```GetCommand()```读取；字段见备注中的「```input```字段」。
- `group` (array): 点击按钮后弹框中的一组控件，每个元素的结构与```input```相同，见备注中的「```input```字段」。

##### ```input```字段

例如：
```json
{
    "name": "开仓数量",
    "type": "number",
    "defValue": 1,
    "description": "test"
}
```

| 字段 | 说明 |
| - | - |
| ```name``` | 弹框中控件的标题 |
| ```description``` | 弹框中控件的描述信息 |
| ```type``` | 控件类型：```number```数值输入、```string```字符串输入、```selected```下拉框、```boolean```开关 |
| ```defValue``` | 控件的默认值；下拉框用它设置选项，见表后说明 |
| ```options``` | 下拉框选项，元素可以是字符串或```{text: "描述", value: "值"}```；此时用```defValue```设置默认选项，可以多选 |
| ```multiple``` | 为```true```时下拉框支持多选 |

下拉框（```selected```）的```defValue```可以直接设置选项，例如```"input": {"name": "开仓数量", "type": "selected", "defValue": "A|B|C"}```设置选项A、B、C。

状态栏中按钮JSON结构的```class```属性取值示例：
```javascript
function main() {
    var table = {
        type: "table",
        title: "状态栏按钮样式",
        cols: ["默认", "原始", "成功", "信息", "警告", "危险"],
        rows: [
            [
                {"type":"button", "class": "btn btn-xs btn-default", "name": "默认"},
                {"type":"button", "class": "btn btn-xs btn-primary", "name": "原始"},
                {"type":"button", "class": "btn btn-xs btn-success", "name": "成功"},
                {"type":"button", "class": "btn btn-xs btn-info", "name": "信息"},
                {"type":"button", "class": "btn btn-xs btn-warning", "name": "告警"},
                {"type":"button", "class": "btn btn-xs btn-danger", "name": "危险"}
            ]
        ]
    }
    LogStatus("`" + JSON.stringify(table) + "`")
}
```

```group```字段与```input```字段使用示例：

```javascript
function main() {
    // 状态栏按钮控件（通过设置input字段实现）testBtn1按钮触发的页面中的下拉框控件使用options字段设置选项，使用defValue字段设置默认选项。与本章其他示例中直接使用defValue设置选项的方式不同。
    var testBtn1 = {
        type: "button",
        name: "testBtn1",
        cmd: "cmdTestBtn1",
        input: {name: "testBtn1ComboBox", type: "selected", options: ["A", "B"], defValue: 1}
    }

    /*
      状态栏按钮控件（通过设置input字段实现）testBtn2按钮触发的页面中的下拉框控件使用options字段设置选项，options字段中的选项不仅支持字符串，
      还支持使用```{text: "描述", value: "值"}```结构。使用defValue字段设置默认选项，默认选项可以是多选（通过数组结构实现多选）。多选需要将额外的字段multiple设置为真值（true）。
    */
    var testBtn2 = {
        type: "button",
        name: "testBtn2",
        cmd: "cmdTestBtn2",
        input: {
            name: "testBtn2MultiComboBox",
            type: "selected",
            description: "实现下拉框多选",
            options: [{text: "选项A", value: "A"}, {text: "选项B", value: "B"}, {text: "选项C", value: "C"}],
            defValue: ["A", "C"],
            multiple: true
        }
    }

    // 状态栏分组按钮控件（通过设置group字段实现）testBtn3按钮触发的页面中的下拉框控件使用options字段设置选项，也支持直接使用defValue设置选项。
    var testBtn3 = {
        type: "button",
        name: "testBtn3",
        cmd: "cmdTestBtn3",
        group: [
            {name: "comboBox1", label: "labelComboBox1", description: "下拉框1", type: "selected", defValue: 1, options: ["A", "B"]},
            {name: "comboBox2", label: "labelComboBox2", description: "下拉框2", type: "selected", defValue: "A|B"},
            {name: "comboBox3", label: "labelComboBox3", description: "下拉框3", type: "selected", defValue: [0, 2], multiple: true, options: ["A", "B", "C"]},
            {
                name: "comboBox4",
                label: "labelComboBox4",
                description: "下拉框4",
                type: "selected",
                defValue: ["A", "C"],
                multiple: true,
                options: [{text: "选项A", value: "A"}, {text: "选项B", value: "B"}, {text: "选项C", value: "C"}, {text: "选项D", value: "D"}]
            }
        ]
    }
    while (true) {
        LogStatus("`" + JSON.stringify(testBtn1) + "`\n", "`" + JSON.stringify(testBtn2) + "`\n", "`" + JSON.stringify(testBtn3) + "`\n")
        var cmd = GetCommand()
        if (cmd) {
            Log(cmd)
        }
        Sleep(5000)
    }
}
```

See also: `LogStatus`

#### LogStatus-btnTypeTwo

该JSON结构用于配置状态栏中的按钮控件，按钮控件JSON结构可以嵌入到状态栏表格JSON结构中。这是目前最新版本的按钮JSON结构。
状态栏按钮控件构造示例（按钮触发点击后，弹出框中包含多个输入控件，通过group字段构造）：
```json
{
    "type": "button",
    "cmd": "open",
    "name": "开仓下单",
    "group": [{
        "type": "selected",
        "name": "tradeType",
        "label": "下单类型",
        "description": "市价单、限价单",
        "default": 0,
        "group": "交易设置",
        "settings": {
            "options": ["市价单", "限价单"],
            "required": true,
        }
    }, {
        "type": "selected",
        "name": "direction",
        "label": "交易方向",
        "description": "买入、卖出",
        "default": "buy",
        "group": "交易设置",
        "settings": {
            "render": "segment",
            "required": true,
            "options": [{"name": "买入", "value": "buy"}, {"name": "卖出", "value": "sell"}],
        }
    }, {
        "type": "number",
        "name": "price",
        "label": "价格",
        "description": "订单的价格",
        "group": "交易设置",
        "filter": "tradeType==1",
        "settings": {
            "required": true,
        }
    }, {
        "type": "number",
        "name": "amount",
        "label": "下单量",
        "description": "订单的下单量",
        "group": "交易设置",
        "settings": {
            "required": true,
        }
    }],
}
```
状态栏按钮控件点击触发后弹出框中的控件通过```input```或```group```字段进行设置。

Fields:

- `type` (string): 对于按钮控件，固定设置为：```button```。
- `name` (string): 按钮控件上显示的文本，即按钮名称。
- `cmd` (string): 按钮控件被点击时，发送给策略的交互命令内容。
- `input` (object): 点击按钮后弹框中的一个输入控件，交互命令由```GetCommand()```读取；字段见备注中的「```input```字段」。
- `group` (array): 点击按钮后弹框中的一组控件，每个元素的结构与```input```相同，见备注中的「```input```字段」。

##### ```input```字段

相对于旧版本的```input```结构（`LogStatus-btnTypeOne`），新版本的结构如下：
```json
{
    "type": "selected",
    "name": "test",
    "label": "topic",
    "description": "desc",
    "default": 1,
    "filter": "a>1",
    "group": "group1",
    "settings": { ... },    // 组件配置
}
```

| 字段 | 说明 |
| - | - |
| ```type``` | 控件类型（必填）：```number```数值输入框、```string```字符串输入框、```selected```下拉框、```boolean```开关 |
| ```name``` | 用于```input```时，没有设置```label```就作为弹框中控件的标题；用于```group```的元素时，是该控件的输入值在交互命令中的字段名 |
| ```label``` | 控件的标题 |
| ```description``` | 控件的描述信息；用于```group```的元素且没有设置```label```时，作为控件的标题 |
| ```default``` | 控件的默认值 |
| ```filter``` | 显示条件表达式：不设置时总是显示；表达式为真时显示，为假时隐藏 |
| ```group``` | 控件分组，可折叠 |
| ```settings``` | 组件配置，见下文 |

```group```示例（节选）：
```javascript
var testBtn3 = {
    type: "button",
    name: "testBtn3",
    cmd: "cmdTestBtn3",
    group: [
        {name: "comboBox1", label: "labelComboBox1", description: "下拉框1", type: "selected", defValue: 1, options: ["A", "B"]},
        {name: "comboBox2", label: "labelComboBox2", description: "下拉框2", type: "selected", defValue: "A|B"},
        {name: "comboBox3", label: "labelComboBox3", description: "下拉框3", type: "selected", defValue: [0, 2], multiple: true, options: ["A", "B", "C"]},
        {
            name: "comboBox4",
            label: "labelComboBox4",
            description: "下拉框4",
            type: "selected",
            defValue: ["A", "C"],
            multiple: true,
            options: [{text: "选项A", value: "A"}, {text: "选项B", value: "B"}, {text: "选项C", value: "C"}, {text: "选项D", value: "D"}]
        }
    ]
}
```

点击按钮后弹框中有4个下拉框控件，设置好选项并确定后，```GetCommand()```收到```cmdTestBtn3:{"comboBox1":1,"comboBox2":0,"comboBox3":[0,2],"comboBox4":["A","C"]}```，各控件的```name```（```comboBox1```等）就是命令中的字段名。

##### ```settings```组件配置

```settings```用于选择和设置控件的界面形式，例如：
```json
settings:{
    multiple:true,
    customizable:true,
    options:[{name:'xxx|yyy',value:0}]
}
```

| 字段 | 说明 |
| - | - |
| ```required``` | 是否必选 |
| ```disabled``` | 是否禁用 |
| ```min``` / ```max``` | 最小 / 最大值（```number```），或字符串的最小 / 最大长度 |
| ```step``` | ```type```为```number```且```render```为```slider```时有效，表示步长 |
| ```multiple``` | ```type```为```selected```时有效，支持多选 |
| ```customizable``` | ```type```为```selected```时有效，支持在下拉框中编辑添加新选项；选中新选项时，交互命令中使用选项的名称而不是值 |
| ```options``` | ```type```为```selected```时有效，选项数据：```["选项1", "选项2"]```或```[{name: "xxx", value: 0}, {name: "xxx", value: 1}]``` |
| ```render``` | 渲染的组件类型，见下表 |
| ```type``` | ```render```可选值（不设置时为默认组件） |
| - | - |
| ```number``` | 默认数字输入框；```slider```滑动条，```date```时间选择器（返回时间戳） |
| ```string``` | 默认单行输入框；```textarea```多行输入，```date```时间选择器（返回```yyyy-MM-dd hh:mm:ss```），```color```颜色选择器（返回```#FF00FF```） |
| ```selected``` | 默认下拉框；```segment```分段选择器 |
| ```boolean``` | 只有默认的复选框 |

支持双语设置：
```json
{
    type:'selected',
    name:'test',
    label:'选项｜options',
    description:'描述｜description',
    default:0,                            // 此处default默认值设置为0，表示{name:'xxx|yyy',value:0}选项中的value值
    filter:'a>1&&a<10',
    group:'分组|group',
    settings:{
        multiple:true,
        customizable:true,
        options:[{name:'xxx|yyy',value:0}]
    }
}
```

See also: `LogStatus`

#### 状态栏组件

`LogStatus`直接传带 `type` 的对象，状态栏按类型显示成指标卡、图表、标签页等组件。组件只用于展示，交互用状态栏按钮。

下表列出全部组件，表格与按钮也可以和组件放在一起。

| 组件 | 用途 |
| - | - |
| `grid` | 网格布局，按容器宽度自动减列 |
| `tabs` | 标签页 |
| `kpi` | 指标卡 |
| `stat` | 键值列表 |
| `progress` | 进度条 |
| `gauge` | 仪表盘 |
| `sparkline` | 迷你走势图 |
| `chart` | 折线、柱状、面积图，支持右轴与买卖点 |
| `heatmap` | 热力图 |
| `calendar` | 收益日历 |
| `histogram` | 分布图 |
| `pie` | 饼图 |
| `timeline` | 时间线 |
| `markdown` | Markdown文本 |
| `alert` | 提示条 |
| `badge` | 状态标签 |
| `LogStatus-table` | 表格（`type` 为 `table`），支持列格式与涨跌色 |
| `LogStatus-btnTypeTwo` | 按钮（`type` 为 `button`），点击后策略用`GetCommand`读取 |

##### 通用字段

各组件都可以设置下面的字段，取值写法相同。

| 字段 | 说明 |
| - | - |
| `id` | 稳定标识。组件的个数或顺序会变化时设置，刷新时组件不重建（标签页保持选中，图表不闪动） |
| `span` | 在所在 `grid` 中占几列，默认 `1` |
| `color` | `up` 涨色、`down` 跌色（跟随页面的涨跌色设置，优宽默认红涨绿跌）、`primary` 主题色、`warning` 警示色、`muted` 次要文字色；其它值被忽略 |
| `format` | 数值格式：`precision` 小数位数；`compact` 为 `true` 时用紧凑写法（1.2万、12.3K）；`percent` 为 `true` 时把比例显示为百分比（`0.12` 显示为 12%）。不设置时最多保留 8 位小数，千分位按页面语言 |

`title`、`label`、`text` 等文字与状态栏文字一样支持 `[trans]` 双语标记。配色随页面的明暗主题切换。写错的组件（缺少必填字段、类型不认识、超出上限）只在自己的位置显示一张错误卡片，写明出错的字段并附上原始 JSON 的前 200 个字符，其它组件照常显示。

##### grid

网格布局：把多个组件排成几列，容器变窄时自动减少列数。

Fields:

- `type` (string): 必填，固定为 `grid`。
- `items` (array): 必填。子组件数组：任意状态栏组件，也可以是表格、按钮对象。
- `cols` (number): 期望列数，`1`–`12`。默认等于子组件个数。
- `minColWidth` (number): 每列最小宽度（像素），放不下时减少列数。默认 `180`。
- `gap` (string): 间距：`sm`、`md`、`lg`。默认 `md`。
- `title` (string): 标题，显示在网格上方。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

一行三张指标卡，显示买一、卖一和最新价。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var ticker = exchange.GetTicker()
    if (!ticker) return
    LogStatus({
        type: "grid", cols: 3, minColWidth: 160, items: [
            {type: "kpi", title: "买一", value: ticker.Buy},
            {type: "kpi", title: "卖一", value: ticker.Sell},
            {type: "kpi", title: "最新价", value: ticker.Last}
        ]
    })
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    ticker = exchange.GetTicker()
    if not ticker:
        return
    LogStatus({
        "type": "grid", "cols": 3, "minColWidth": 160, "items": [
            {"type": "kpi", "title": "买一", "value": ticker["Buy"]},
            {"type": "kpi", "title": "卖一", "value": ticker["Sell"]},
            {"type": "kpi", "title": "最新价", "value": ticker["Last"]}
        ]
    })
```

```rust
fn kpi(title: &str, value: f64) -> String {
    format!(r#"{{"type": "kpi", "title": "{}", "value": {}}}"#, title, value)
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(t) = exchange.GetTicker(None) else { return };
    let items = [kpi("买一", t.Buy), kpi("卖一", t.Sell), kpi("最新价", t.Last)];
    // 组件是一段 JSON 文本，直接传给 LogStatus!，不用加反引号
    LogStatus!(format!(
        r#"{{"type": "grid", "cols": 3, "minColWidth": 160, "items": [{}]}}"#,
        items.join(",")
    ));
}
```

实际列数取「不超过 `cols`、每列不窄于 `minColWidth`」的最大值。子组件的 `span` 按比例缩放：4 列中占 2 列的组件，减到 2 列时占 1 列，减到 1 列时占满一行。

`grid` 与`tabs`可以互相嵌套，最多 6 层，更深的部分显示错误卡片。

直接传组件数组（如 `LogStatus([a, b])`）等同于单列 `grid`，组件从上到下排列。

See also: `LogStatus`, `状态栏组件`, `tabs`, `kpi`

##### tabs

标签页：每页放一组组件，点击切换；状态栏刷新时保持当前选中的页。

Fields:

- `type` (string): 必填，固定为 `tabs`。
- `items` (object数组): 必填。每项是一页。
- `items[].title` (string): 标签文字。
- `items[].items` (array): 该页的组件，按`grid`排列。
- `items[].cols` (number): 该页的列数。默认 `1`。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

两个标签页分别显示行情和账户。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var ticker = exchange.GetTicker()
    var account = exchange.GetAccount()
    if (!ticker || !account) return
    LogStatus({type: "tabs", items: [
        {title: "行情", cols: 2, items: [
            {type: "kpi", title: "最新价", value: ticker.Last},
            {type: "kpi", title: "24小时成交量", value: ticker.Volume, format: {compact: true}}
        ]},
        {title: "账户", items: [{type: "stat", items: [
            {label: "可用", value: account.Balance},
            {label: "冻结", value: account.FrozenBalance}
        ]}]}
    ]})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    ticker = exchange.GetTicker()
    account = exchange.GetAccount()
    if not ticker or not account:
        return
    LogStatus({"type": "tabs", "items": [
        {"title": "行情", "cols": 2, "items": [
            {"type": "kpi", "title": "最新价", "value": ticker["Last"]},
            {"type": "kpi", "title": "24小时成交量", "value": ticker["Volume"],
             "format": {"compact": True}}
        ]},
        {"title": "账户", "items": [{"type": "stat", "items": [
            {"label": "可用", "value": account["Balance"]},
            {"label": "冻结", "value": account["FrozenBalance"]}
        ]}]}
    ]})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(t) = exchange.GetTicker(None) else { return };
    let Ok(a) = exchange.GetAccount() else { return };
    let market = format!(
        r#"{{"title": "行情", "cols": 2, "items": [
            {{"type": "kpi", "title": "最新价", "value": {}}},
            {{"type": "kpi", "title": "24小时成交量", "value": {},
              "format": {{"compact": true}}}}]}}"#,
        t.Last, t.Volume
    );
    let account = format!(
        r#"{{"title": "账户", "items": [{{"type": "stat", "items": [
            {{"label": "可用", "value": {}}}, {{"label": "冻结", "value": {}}}]}}]}}"#,
        a.Balance, a.FrozenBalance
    );
    // 整个状态栏只有这一段组件 JSON 时，JSON 可以写成多行
    LogStatus!(format!(r#"{{"type": "tabs", "items": [{}, {}]}}"#, market, account));
}
```

`tabs` 没有自己的标题。各页内容与 `grid` 一样按容器宽度自动减列，嵌套最多 6 层。

只含表格的数组用反引号包裹输出时（旧写法）也显示为标签页，见`LogStatus-table`。

See also: `LogStatus`, `状态栏组件`, `grid`, `LogStatus-table`

##### kpi

指标卡：醒目显示一个数值，可带单位、涨跌幅和说明，适合权益、收益率、最新价。

Fields:

- `type` (string): 必填，固定为 `kpi`。
- `value` (number / string): 必填。显示的数值：数字按 `format` 格式化，字符串原样显示。
- `unit` (string): 单位，显示在数值后面。
- `delta` (number): 变化量：正数显示涨色 ▲，负数显示跌色 ▼，保留 2 位小数。
- `deltaUnit` (string): `delta` 的单位。默认 `%`。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `color` (string): 颜色：`up`、`down`、`primary`、`warning`、`muted`，见`状态栏组件`。
- `hint` (string): 数值下方的补充说明。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

用指标卡显示最新价，以及它相对开盘价的涨跌幅。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var ticker = exchange.GetTicker()
    if (!ticker) return
    var change = ticker.Open > 0 ? (ticker.Last / ticker.Open - 1) * 100 : 0
    LogStatus({type: "kpi", title: "最新价", value: ticker.Last,
        delta: change, hint: "相对开盘价"})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    ticker = exchange.GetTicker()
    if not ticker:
        return
    change = (ticker["Last"] / ticker["Open"] - 1) * 100 if ticker["Open"] > 0 else 0
    LogStatus({"type": "kpi", "title": "最新价", "value": ticker["Last"],
               "delta": change, "hint": "相对开盘价"})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(t) = exchange.GetTicker(None) else { return };
    let change = if t.Open > 0.0 { (t.Last / t.Open - 1.0) * 100.0 } else { 0.0 };
    LogStatus!(format!(
        r#"{{"type": "kpi", "title": "最新价", "value": {}, "delta": {}, "hint": "相对开盘价"}}"#,
        t.Last, change
    ));
}
```

`delta` 写变化量本身，不是比例：涨 3.2% 写 `3.2`。`value` 用 `format.percent` 显示百分比时传比例（`0.032`）。

See also: `LogStatus`, `状态栏组件`, `stat`, `sparkline`

##### stat

键值列表：一组「名称—数值」，适合账户余额、冻结资金、杠杆、强平价等明细。

Fields:

- `type` (string): 必填，固定为 `stat`。
- `items` (object数组): 必填。缺少 `label` 或 `value` 的项被跳过。
- `items[].label` (string): 必填。名称。
- `items[].value` (number / string): 必填。数值或文字。
- `items[].unit` (string): 单位。
- `items[].color` (string): 颜色：`up`、`down`、`primary`、`warning`、`muted`，见`状态栏组件`。
- `items[].format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `items[].hint` (string): 数值后的补充说明。
- `cols` (number): 并排几列，`1`–`4`。默认 `1`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

两列显示账户的可用资金、冻结资金和更新时间。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var account = exchange.GetAccount()
    if (!account) return
    var f2 = {precision: 2}
    LogStatus({type: "stat", title: "账户", cols: 2, items: [
        {label: "可用", value: account.Balance, unit: "元", format: f2},
        {label: "冻结", value: account.FrozenBalance, unit: "元", format: f2},
        {label: "更新时间", value: _D()}
    ]})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    account = exchange.GetAccount()
    if not account:
        return
    f2 = {"precision": 2}
    LogStatus({"type": "stat", "title": "账户", "cols": 2, "items": [
        {"label": "可用", "value": account["Balance"], "unit": "元", "format": f2},
        {"label": "冻结", "value": account["FrozenBalance"], "unit": "元", "format": f2},
        {"label": "更新时间", "value": _D()}
    ]})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(a) = exchange.GetAccount() else { return };
    let item = |label: &str, v: f64| format!(
        r#"{{"label": "{}", "value": {}, "unit": "元", "format": {{"precision": 2}}}}"#,
        label, v
    );
    let items = [
        item("可用", a.Balance),
        item("冻结", a.FrozenBalance),
        format!(r#"{{"label": "更新时间", "value": "{}"}}"#, _D(None)),
    ];
    LogStatus!(format!(
        r#"{{"type": "stat", "title": "账户", "cols": 2, "items": [{}]}}"#,
        items.join(",")
    ));
}
```

See also: `LogStatus`, `状态栏组件`, `kpi`, `Account`

##### progress

进度条：显示一个比例，或「当前值 / 总数」。

Fields:

- `type` (string): 必填，固定为 `progress`。
- `value` (number): 必填。当前值。
- `max` (number): 总数，给出时显示 `value / max`；不给时 `value` 是 `0`–`1` 的比例，显示为百分比。
- `color` (string): 进度条颜色，默认 `primary`。取值见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

显示冻结资金的占比，以及今日下单次数相对上限的进度。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var account = exchange.GetAccount()
    if (!account) return
    var total = account.Balance + account.FrozenBalance
    var frozen = total > 0 ? account.FrozenBalance / total : 0
    var orders = 3   // 策略自己统计的下单次数
    LogStatus([
        {type: "progress", title: "冻结资金占比", value: frozen},
        {type: "progress", title: "今日下单次数", value: orders, max: 20, color: "warning"}
    ])
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    account = exchange.GetAccount()
    if not account:
        return
    total = account["Balance"] + account["FrozenBalance"]
    frozen = account["FrozenBalance"] / total if total > 0 else 0
    orders = 3   # 策略自己统计的下单次数
    LogStatus([
        {"type": "progress", "title": "冻结资金占比", "value": frozen},
        {"type": "progress", "title": "今日下单次数", "value": orders, "max": 20,
         "color": "warning"}
    ])
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(a) = exchange.GetAccount() else { return };
    let total = a.Balance + a.FrozenBalance;
    let frozen = if total > 0.0 { a.FrozenBalance / total } else { 0.0 };
    let orders = 3; // 策略自己统计的下单次数
    LogStatus!(format!(
        r#"[{{"type": "progress", "title": "冻结资金占比", "value": {}}},
           {{"type": "progress", "title": "今日下单次数", "value": {}, "max": 20,
             "color": "warning"}}]"#,
        frozen, orders
    ));
}
```

See also: `LogStatus`, `状态栏组件`, `gauge`

##### gauge

仪表盘：用半圆刻度显示数值在区间中的位置，可按阈值变色，适合RSI、仓位、风险度。

Fields:

- `type` (string): 必填，固定为 `gauge`。
- `value` (number): 必填。当前值。
- `min` (number): 区间下限。默认 `0`。
- `max` (number): 区间上限，必须大于 `min`。默认 `1`。
- `unit` (string): 单位。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `color` (string): 没有命中阈值时的颜色，默认 `primary`。取值见`状态栏组件`。
- `thresholds` (object数组): 阈值：取 `value` 已达到的最大阈值的颜色。
- `thresholds[].value` (number): 达到这个值起使用 `color`。
- `thresholds[].color` (string): 颜色：`up`、`down`、`primary`、`warning`、`muted`，见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

显示最新价在最近24小时高低区间中的位置，靠近两端时变色。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    if (!r || r.length < 24) return
    var bars = r.slice(-24)
    var hi = Math.max.apply(null, bars.map(function (b) { return b.High }))
    var lo = Math.min.apply(null, bars.map(function (b) { return b.Low }))
    var pos = hi > lo ? (bars[23].Close - lo) / (hi - lo) : 0.5
    var levels = [{value: 0, color: "down"}, {value: 0.2, color: "primary"},
        {value: 0.8, color: "up"}]
    LogStatus({type: "gauge", title: "24小时区间位置", value: pos,
        format: {percent: true}, thresholds: levels})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    if not r or len(r) < 24:
        return
    bars = r[-24:]
    hi = max(b["High"] for b in bars)
    lo = min(b["Low"] for b in bars)
    pos = (bars[-1]["Close"] - lo) / (hi - lo) if hi > lo else 0.5
    levels = [{"value": 0, "color": "down"}, {"value": 0.2, "color": "primary"},
              {"value": 0.8, "color": "up"}]
    LogStatus({"type": "gauge", "title": "24小时区间位置", "value": pos,
               "format": {"percent": True}, "thresholds": levels})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    if r.len() < 24 { return; }
    let bars = &r[r.len() - 24..];
    let hi = bars.iter().map(|b| b.High).fold(f64::MIN, f64::max);
    let lo = bars.iter().map(|b| b.Low).fold(f64::MAX, f64::min);
    let pos = if hi > lo { (bars[23].Close - lo) / (hi - lo) } else { 0.5 };
    LogStatus!(format!(
        r#"{{"type": "gauge", "title": "24小时区间位置", "value": {},
            "format": {{"percent": true}},
            "thresholds": [{{"value": 0, "color": "down"}}, {{"value": 0.2, "color": "primary"}},
                           {{"value": 0.8, "color": "up"}}]}}"#,
        pos
    ));
}
```

`max` 不大于 `min` 时显示错误卡片。

See also: `LogStatus`, `状态栏组件`, `progress`, `kpi`

##### sparkline

迷你走势图：一个数值加一条小折线，默认按首尾涨跌着色。

Fields:

- `type` (string): 必填，固定为 `sparkline`。
- `data` (数值数组): 必填。至少 2 个数字，非数字项被忽略。
- `value` (number / string): 大字显示的数值。默认取 `data` 的最后一个。
- `unit` (string): 单位。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `color` (string): 折线颜色，默认按首尾比较取 `up`、`down`。取值见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

显示最近24根小时K线收盘价的走势。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    if (!r || r.length < 24) return
    var closes = r.slice(-24).map(function (b) { return b.Close })
    LogStatus({type: "sparkline", title: "最近24小时", data: closes})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    if not r or len(r) < 24:
        return
    closes = [b["Close"] for b in r[-24:]]
    LogStatus({"type": "sparkline", "title": "最近24小时", "data": closes})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    if r.len() < 24 { return; }
    let closes: Vec<String> = r[r.len() - 24..].iter().map(|b| b.Close.to_string()).collect();
    LogStatus!(format!(
        r#"{{"type": "sparkline", "title": "最近24小时", "data": [{}]}}"#,
        closes.join(",")
    ));
}
```

首尾两个数同号时，数值旁显示首尾变化的百分比；异号时（如资金费率由正转负）不显示。

See also: `LogStatus`, `状态栏组件`, `chart`, `kpi`

##### chart

简易图表：折线、柱状或面积，支持多条序列、右侧纵轴和买卖点标记；需要更多配置时用`Chart`。

Fields:

- `type` (string): 必填，固定为 `chart`。
- `series` (object数组): 必填。数据序列。
- `series[].data` (数值数组): 必填。与 `x` 一一对应；非数字处断开。
- `series[].name` (string): 图例名称。
- `series[].kind` (string): 该序列的类型，覆盖 `kind`。
- `series[].color` (string): 序列颜色，默认按顺序分配。取值见`状态栏组件`。
- `series[].axis` (string): 写 `right` 画在右侧纵轴，用于量级不同的数据（如价格与成交量）。
- `kind` (string): `line`、`bar` 或 `area`。默认 `line`。
- `x` (string数组 / 数值数组): 横轴刻度。全是毫秒时间戳时按时间轴显示；不给时按序号。
- `marks` (object数组): 标记点，如买卖点、调仓点。
- `marks[].x` (string / number): 必填。`x` 中的一个值；时间轴上取最近的点。
- `marks[].y` (number): 纵坐标。默认取第一条序列在该处的值。
- `marks[].text` (string): 标记文字。
- `marks[].color` (string): `up` 画 ▲（在线下方），`down` 画 ▼（在线上方），其它画圆点。
- `stacked` (bool): 堆叠显示。默认 `false`。
- `height` (number): 高度（像素），`120`–`600`。默认 `260`。
- `format` (object): 左轴数值格式，默认 `{"compact": true}`，见`状态栏组件`。
- `rightFormat` (object): 右轴数值格式。默认同 `format`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

收盘价折线叠加右轴成交量柱，并在最高收盘价处做标记。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    if (!r || r.length < 48) return
    r = r.slice(-48)
    var top = r.reduce(function (a, b) { return b.Close > a.Close ? b : a })
    LogStatus({
        type: "chart", title: "最近48小时",
        x: r.map(function (b) { return b.Time }),
        series: [
            {name: "收盘价", data: r.map(function (b) { return b.Close })},
            {name: "成交量", kind: "bar", axis: "right", color: "muted",
                data: r.map(function (b) { return b.Volume })}
        ],
        marks: [{x: top.Time, text: "最高", color: "up"}]
    })
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    if not r or len(r) < 48:
        return
    r = r[-48:]
    top = max(r, key=lambda b: b["Close"])
    LogStatus({
        "type": "chart", "title": "最近48小时",
        "x": [b["Time"] for b in r],
        "series": [
            {"name": "收盘价", "data": [b["Close"] for b in r]},
            {"name": "成交量", "kind": "bar", "axis": "right", "color": "muted",
             "data": [b["Volume"] for b in r]}
        ],
        "marks": [{"x": top["Time"], "text": "最高", "color": "up"}]
    })
```

```rust
fn join<T: ToString>(v: impl Iterator<Item = T>) -> String {
    v.map(|x| x.to_string()).collect::<Vec<_>>().join(",")
}

fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    if r.len() < 48 { return; }
    let r = &r[r.len() - 48..];
    let top = r.iter().fold(&r[0], |a, b| if b.Close > a.Close { b } else { a });
    LogStatus!(format!(
        r#"{{"type": "chart", "title": "最近48小时", "x": [{}], "series": [
            {{"name": "收盘价", "data": [{}]}},
            {{"name": "成交量", "kind": "bar", "axis": "right", "color": "muted", "data": [{}]}}],
            "marks": [{{"x": {}, "text": "最高", "color": "up"}}]}}"#,
        join(r.iter().map(|b| b.Time)),
        join(r.iter().map(|b| b.Close)),
        join(r.iter().map(|b| b.Volume)),
        top.Time
    ));
}
```

每条序列最多 5000 个点，超出时显示错误卡片。多条序列时显示图例；在图上拖动可以放大横轴区间。

See also: `LogStatus`, `状态栏组件`, `sparkline`, `Chart`, `KLineChart`

##### heatmap

热力图：二维网格按数值深浅着色，适合时段 × 品种的收益、相关性矩阵。

Fields:

- `type` (string): 必填，固定为 `heatmap`。
- `x` (string数组 / 数值数组): 必填。横轴刻度。
- `y` (string数组 / 数值数组): 必填。纵轴刻度，第一个在最下面。
- `z` (array): 必填。二维数值数组 `z[行][列]`：行数等于 `y` 的个数，每行的个数等于 `x` 的个数；非数字的格子留空。
- `min` (number): 颜色映射的下限。默认取数据最小值。
- `max` (number): 颜色映射的上限。默认取数据最大值。
- `color` (string): 单色深浅。不设置且数据有正有负时，正值涨色、负值跌色，深浅按绝对值。取值见`状态栏组件`。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `height` (number): 高度（像素），`120`–`600`。默认 `260`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

用小时K线画最近3天每个小时的涨跌幅。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    if (!r || r.length < 73) return
    var rets = r.slice(-73).map(function (b, i, a) { return i ? b.Close / a[i - 1].Close - 1 : 0 })
    var days = [1, 25, 49]   // 每天 24 根，第一行是最早的一天
    LogStatus({
        type: "heatmap", title: "最近3天逐小时涨跌", format: {percent: true, precision: 2},
        x: r.slice(-24).map(function (b) { return _D(b.Time, "hh:00") }),
        y: days.map(function (d) { return _D(r[r.length - 73 + d].Time, "MM-dd") }),
        z: days.map(function (d) { return rets.slice(d, d + 24) })
    })
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    if not r or len(r) < 73:
        return
    bars = r[-73:]
    rets = [0] + [bars[i]["Close"] / bars[i - 1]["Close"] - 1 for i in range(1, 73)]
    days = [1, 25, 49]   # 每天 24 根，第一行是最早的一天
    LogStatus({
        "type": "heatmap", "title": "最近3天逐小时涨跌",
        "format": {"percent": True, "precision": 2},
        "x": [_D(b["Time"] / 1000, "%H:00") for b in bars[-24:]],
        "y": [_D(bars[d]["Time"] / 1000, "%m-%d") for d in days],
        "z": [rets[d:d + 24] for d in days]
    })
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    if r.len() < 73 { return; }
    let bars = &r[r.len() - 73..];
    let days = [1usize, 25, 49]; // 每天 24 根，第一行是最早的一天
    // Rust 的 _D() 固定输出 UTC 时间
    let x: Vec<String> = bars[49..].iter()
        .map(|b| format!("\"{}:00\"", &_D(b.Time)[11..13]))
        .collect();
    let y: Vec<String> = days.iter()
        .map(|&d| format!("\"{}\"", &_D(bars[d].Time)[5..10]))
        .collect();
    let ret = |i: usize| (bars[i].Close / bars[i - 1].Close - 1.0).to_string();
    let row = |d: usize| format!("[{}]", (d..d + 24).map(ret).collect::<Vec<_>>().join(","));
    let z: Vec<String> = days.iter().map(|&d| row(d)).collect();
    LogStatus!(format!(
        r#"{{"type": "heatmap", "title": "最近3天逐小时涨跌",
            "format": {{"percent": true, "precision": 2}},
            "x": [{}], "y": [{}], "z": [{}]}}"#,
        x.join(","), y.join(","), z.join(",")
    ));
}
```

`x` 与 `y` 个数的乘积不超过 40000，超出或 `z` 的行列数对不上时显示错误卡片。鼠标悬停显示格子的数值。

See also: `LogStatus`, `状态栏组件`, `calendar`, `chart`

##### calendar

收益日历：按日的热力格（类似贡献图），或按年 × 月的收益表。

Fields:

- `type` (string): 必填，固定为 `calendar`。
- `data` (array): 必填。`[日期, 数值]` 数组：日期为毫秒时间戳，或 `YYYY-MM-DD`、`YYYY-MM` 字符串；同一天的值相加。
- `mode` (string): `day`：按日热力格，最多显示 53 周；`month`：年 × 月表格，带全年合计。默认 `day`。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

用日K线的每日涨跌幅画收益日历。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_D1)
    if (!r || r.length < 2) return
    var data = r.slice(1).map(function (b, i) { return [b.Time, b.Close / r[i].Close - 1] })
    LogStatus({type: "calendar", title: "每日涨跌", data: data,
        format: {percent: true, precision: 2}})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_D1)
    if not r or len(r) < 2:
        return
    data = [[r[i]["Time"], r[i]["Close"] / r[i - 1]["Close"] - 1] for i in range(1, len(r))]
    LogStatus({"type": "calendar", "title": "每日涨跌", "data": data,
               "format": {"percent": True, "precision": 2}})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_D1, None) else { return };
    if r.len() < 2 { return; }
    let data: Vec<String> = r.windows(2)
        .map(|w| format!("[{}, {}]", w[1].Time, w[1].Close / w[0].Close - 1.0))
        .collect();
    LogStatus!(format!(
        r#"{{"type": "calendar", "title": "每日涨跌", "data": [{}],
            "format": {{"percent": true, "precision": 2}}}}"#,
        data.join(",")
    ));
}
```

正值涨色、负值跌色，深浅按绝对值。`day` 模式只显示精确到日的数据；`month` 模式把同一个月的值相加。时间戳按浏览器所在时区换算成日期。

See also: `LogStatus`, `状态栏组件`, `heatmap`, `histogram`

##### histogram

分布图：传原始数据，自动分组统计次数，并显示样本数、均值、中位数和正值占比。

Fields:

- `type` (string): 必填，固定为 `histogram`。
- `data` (数值数组): 必填。原始数据，至少 2 个数字。
- `bins` (number): 组数，`1`–`100`。默认取样本数的平方根，限制在 `5`–`40`。
- `format` (object): 分组边界与统计值的格式，见`状态栏组件`。
- `color` (string): 柱子颜色。默认正值组涨色、负值组跌色。取值见`状态栏组件`。
- `height` (number): 高度（像素），`120`–`600`。默认 `220`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

显示最近200根小时K线涨跌幅的分布。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var r = exchange.GetRecords(PERIOD_H1)
    if (!r || r.length < 3) return
    r = r.slice(-201)
    var rets = r.slice(1).map(function (b, i) { return b.Close / r[i].Close - 1 })
    LogStatus({type: "histogram", title: "小时涨跌分布", data: rets,
        format: {percent: true, precision: 2}})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    r = exchange.GetRecords(PERIOD_H1)
    if not r or len(r) < 3:
        return
    r = r[-201:]
    rets = [r[i]["Close"] / r[i - 1]["Close"] - 1 for i in range(1, len(r))]
    LogStatus({"type": "histogram", "title": "小时涨跌分布", "data": rets,
               "format": {"percent": True, "precision": 2}})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(r) = exchange.GetRecords(None, PERIOD_H1, None) else { return };
    if r.len() < 3 { return; }
    let r = &r[r.len().saturating_sub(201)..];
    let rets: Vec<String> = r.windows(2)
        .map(|w| (w[1].Close / w[0].Close - 1.0).to_string())
        .collect();
    LogStatus!(format!(
        r#"{{"type": "histogram", "title": "小时涨跌分布", "data": [{}],
            "format": {{"percent": true, "precision": 2}}}}"#,
        rets.join(",")
    ));
}
```

数据有正有负时，`0` 落在分组边界上，盈利与亏损不会混在同一组。

See also: `LogStatus`, `状态栏组件`, `calendar`, `chart`

##### pie

饼图：各部分占总数的比例，默认环形，中心显示合计。

Fields:

- `type` (string): 必填，固定为 `pie`。
- `items` (object数组): 必填。各部分；缺少 `name`、`value` 或 `value` 为负的项被跳过。
- `items[].name` (string): 必填。名称。
- `items[].value` (number): 必填。数值，不小于 `0`。
- `items[].color` (string): 颜色，默认按顺序分配。取值见`状态栏组件`。
- `donut` (bool): 环形图；`false` 为实心饼图。默认 `true`。
- `legend` (bool): 在图旁列出各项。默认 `false`，鼠标悬停（手机上点按）时显示数值。
- `format` (object): 数值格式 `{precision, compact, percent}`，见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

显示各持仓占用保证金的比例。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var positions = exchange.GetPositions()
    if (!positions) return
    var items = positions.map(function (p) { return {name: p.Symbol, value: p.Margin} })
    LogStatus({type: "pie", title: "保证金占用", legend: true, items: items,
        format: {precision: 2}})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    positions = exchange.GetPositions()
    if positions is None:
        return
    items = [{"name": p["Symbol"], "value": p["Margin"]} for p in positions]
    LogStatus({"type": "pie", "title": "保证金占用", "legend": True, "items": items,
               "format": {"precision": 2}})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(positions) = exchange.GetPositions(None) else { return };
    let items: Vec<String> = positions.iter()
        .map(|p| format!(r#"{{"name": "{}", "value": {}}}"#, p.Symbol, p.Margin))
        .collect();
    LogStatus!(format!(
        r#"{{"type": "pie", "title": "保证金占用", "legend": true, "items": [{}],
            "format": {{"precision": 2}}}}"#,
        items.join(",")
    ));
}
```

See also: `LogStatus`, `状态栏组件`, `stat`, `Position`

##### timeline

时间线：按顺序列出事件，适合成交记录、交易信号、风控事件。

Fields:

- `type` (string): 必填，固定为 `timeline`。
- `items` (object数组): 必填。事件，按数组顺序从上到下显示；缺少 `text` 的项被跳过。
- `items[].text` (string): 必填。事件内容。
- `items[].time` (number / string): 毫秒时间戳或任意文字；时间戳为零点时只显示日期。
- `items[].color` (string): 圆点颜色，默认 `primary`。取值见`状态栏组件`。
- `title` (string): 标题，显示在组件左上角。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

列出策略自己记录的最近几条事件，新的在上面。

```javascript
function main() {
    var events = []
    var add = function (text, color) {
        events.unshift({time: Date.now(), text: text, color: color})
        if (events.length > 10) events.pop()
    }
    add("策略启动", "primary")
    add("价格突破", "up")
    add("风控检查通过", "muted")
    LogStatus({type: "timeline", title: "最近事件", items: events})
}
```

```python
import time

def main():
    events = []
    def add(text, color):
        events.insert(0, {"time": int(time.time() * 1000), "text": text, "color": color})
        del events[10:]
    add("策略启动", "primary")
    add("价格突破", "up")
    add("风控检查通过", "muted")
    LogStatus({"type": "timeline", "title": "最近事件", "items": events})
```

```rust
fn main() {
    let mut events: Vec<String> = Vec::new();
    let mut add = |text: &str, color: &str| {
        let ms = UnixNano() / 1_000_000;
        let e = format!(r#"{{"time": {}, "text": "{}", "color": "{}"}}"#, ms, text, color);
        events.insert(0, e);
        events.truncate(10);
    };
    add("策略启动", "primary");
    add("价格突破", "up");
    add("风控检查通过", "muted");
    LogStatus!(format!(
        r#"{{"type": "timeline", "title": "最近事件", "items": [{}]}}"#,
        events.join(",")
    ));
}
```

See also: `LogStatus`, `状态栏组件`, `alert`, `chart`

##### markdown

按Markdown排版显示文本：标题、列表、粗体、表格等，适合策略说明与行情解读。

Fields:

- `type` (string): 必填，固定为 `markdown`。
- `text` (string): 必填。Markdown 文本。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

根据账户数据生成一段带标题和列表的说明。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var account = exchange.GetAccount()
    if (!account) return
    var text = "#### 账户概况\n" +
        "- 可用资金：**" + _N(account.Balance, 2) + "** 元\n" +
        "- 冻结资金：" + _N(account.FrozenBalance, 2) + " 元\n" +
        "- 更新时间：" + _D()
    LogStatus({type: "markdown", text: text})
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    account = exchange.GetAccount()
    if not account:
        return
    text = ("#### 账户概况\n" +
        "- 可用资金：**" + str(_N(account["Balance"], 2)) + "** 元\n" +
        "- 冻结资金：" + str(_N(account["FrozenBalance"], 2)) + " 元\n" +
        "- 更新时间：" + _D())
    LogStatus({"type": "markdown", "text": text})
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(a) = exchange.GetAccount() else { return };
    let text = format!(
        "#### 账户概况\\n- 可用资金：**{}** 元\\n- 冻结资金：{} 元\\n- 更新时间：{}",
        _N(a.Balance, 2), _N(a.FrozenBalance, 2), _D(None)
    );
    // 换行写成 JSON 转义 \\n，放进 JSON 字符串里
    LogStatus!(format!(r#"{{"type": "markdown", "text": "{}"}}"#, text));
}
```

状态栏的普通文字不解析 Markdown，需要排版时用这个组件。

See also: `LogStatus`, `状态栏组件`, `alert`

##### alert

提示条：带图标的提示、成功、警告或错误信息，适合风控与异常提示。

Fields:

- `type` (string): 必填，固定为 `alert`。
- `level` (string): 级别：`info`、`success`、`warning`、`error`。默认 `info`。
- `title` (string): 标题。`title` 与 `text` 至少给一个。
- `text` (string): 说明文字；只给 `text` 时它作为标题显示。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

可用资金低于阈值时显示警告，否则显示检查通过。

```javascript
function main() {
    while (!exchange.IO("status")) Sleep(1000)
    exchange.SetContractType("rb888")
    var account = exchange.GetAccount()
    if (!account) return
    var alert = account.Balance < 100
        ? {type: "alert", level: "warning", title: "可用资金不足", text: "低于100，暂停开新仓"}
        : {type: "alert", level: "success", title: "资金检查通过"}
    LogStatus(alert)
}
```

```python
def main():
    while not exchange.IO("status"):
        Sleep(1000)
    exchange.SetContractType("rb888")
    account = exchange.GetAccount()
    if not account:
        return
    if account["Balance"] < 100:
        alert = {"type": "alert", "level": "warning", "title": "可用资金不足",
                 "text": "低于100，暂停开新仓"}
    else:
        alert = {"type": "alert", "level": "success", "title": "资金检查通过"}
    LogStatus(alert)
```

```rust
fn main() {
    while !exchange.IO("status").is_ok_and(|v| v.as_i64() == Some(1)) {
        Sleep(1000);
    }
    if exchange.SetContractType("rb888").is_err() { return; }
    let Ok(a) = exchange.GetAccount() else { return };
    let alert = if a.Balance < 100.0 {
        r#"{"type": "alert", "level": "warning",
            "title": "可用资金不足", "text": "低于100，暂停开新仓"}"#
    } else {
        r#"{"type": "alert", "level": "success", "title": "资金检查通过"}"#
    };
    // 整段状态栏只有这一段 JSON，可以跨行
    LogStatus!(alert);
}
```

See also: `LogStatus`, `状态栏组件`, `badge`, `markdown`

##### badge

状态标签：一组带圆点的小标签，在行内显示，可以跟在一行文字后面。

Fields:

- `type` (string): 必填，固定为 `badge`。
- `items` (object数组): 必填。至少一个有 `text` 的标签。
- `items[].text` (string): 必填。标签文字。
- `items[].color` (string): 颜色，默认 `primary`。取值见`状态栏组件`。
- `id` (string): 稳定标识。组件的个数或顺序会变化时设置，状态栏刷新时组件不重建。
- `span` (number): 在所在`grid`中占几列。默认 `1`。

在标题文字后面显示运行模式和运行状态。

```javascript
function main() {
    LogStatus("均线策略", {type: "badge", items: [
        {text: IsVirtual() ? "回测" : "实盘", color: "muted"},
        {text: "运行中", color: "up"}
    ]})
}
```

```python
def main():
    LogStatus("均线策略", {"type": "badge", "items": [
        {"text": "回测" if IsVirtual() else "实盘", "color": "muted"},
        {"text": "运行中", "color": "up"}
    ]})
```

```rust
fn main() {
    let mode = if IsVirtual() { "回测" } else { "实盘" };
    let item = |text: &str, color: &str| format!(r#"{{"text": "{}", "color": "{}"}}"#, text, color);
    let badge = format!(
        r#"{{"type": "badge", "items": [{}, {}]}}"#,
        item(mode, "muted"), item("运行中", "up")
    );
    // 文字和组件在同一行：组件放在最后，JSON 写成一行
    LogStatus!("均线策略", badge);
}
```

See also: `LogStatus`, `状态栏组件`, `alert`, `kpi`

#### Chart-options

此JSON用于配置自定义绘图函数```Chart()```的图表设置信息，图表库采用Highcharts。此处仅列出几个基本配置字段。

Fields:

- `__isStock` (string): 平台扩展字段。设置为true时，使用Highstocks图表；设置为false时，使用Highcharts图表。
- `extension` (object): ```json
{
    layout: 'single', // 不参与分组，单独显示，默认为分组模式 'group'
    height: 300,      // 指定高度
}
```
- `title` (string): 图表标题
- `xAxis` (object): X轴配置。
- `yAxis` (object): Y轴配置。
- `series` (object): 图表数据系列。

简单的绘图示例：
```javascript
// 在JavaScript语言中，chart是一个对象。在使用Chart函数之前，需要先声明一个用于配置图表的对象变量chart
var chart = {
    // 该字段标记图表是否为股票图表，可以尝试改为false运行查看效果
    __isStock: true,
    // 缩放工具
    tooltip: {xDateFormat: '%Y-%m-%d %H:%M:%S, %A'},
    // 标题
    title : { text : '差价分析图'},
    // 选择范围
    rangeSelector: {
        buttons:  [{type: 'hour',count: 1, text: '1h'}, {type: 'hour',count: 3, text: '3h'}, {type: 'hour', count: 8, text: '8h'}, {type: 'all',text: 'All'}],
        selected: 0,
        inputEnabled: false
    },
    // 坐标轴横轴（X轴），当前设置的类型为时间
    xAxis: { type: 'datetime'},
    // 坐标轴纵轴（Y轴），默认数值随数据大小自动调整
    yAxis : {
        // 标题
        title: {text: '差价'},
        // 是否启用右侧纵轴
        opposite: false
    },
    // 数据系列，该属性保存各个数据系列（线、K线图、标签等）
    series : [
        // 索引为0，data数组内存储该索引系列的数据
        {name : "line1", id : "线1,buy1Price", data : []},
        // 索引为1，设置了dashStyle:'shortdash'，即设置为虚线
        {name : "line2", id : "线2,lastPrice", dashStyle : 'shortdash', data : []}
    ]
}
function main(){
    // 调用Chart函数，初始化图表
    var ObjChart = Chart(chart)
    // 清空图表
    ObjChart.reset()
    while(true){
        // 获取本次轮询的时间戳（毫秒级时间戳），用于确定写入图表X轴的位置
        var nowTime = new Date().getTime()
        // 获取行情数据
        var ticker = _C(exchange.GetTicker)
        // 从行情数据的返回值中获取买一价
        var buy1Price = ticker.Buy
        // 获取最后成交价，为避免两条线重合，加1处理
        var lastPrice = ticker.Last + 1
        // 使用时间戳作为X值，买一价作为Y值，传入索引0的数据序列
        ObjChart.add(0, [nowTime, buy1Price])
        // 同上
        ObjChart.add(1, [nowTime, lastPrice])
        Sleep(2000)
    }
}
```

See also: `Chart`

#### KLineChart-options

该JSON用于配置自定义绘图函数```KLineChart```的图表参数。此处仅列出几个基本配置字段。

Fields:

- `overlay` (bool): 是否叠加在主图上。
- `xAxis` (object): X轴配置参数。
- `yAxis` (object): Y轴配置参数。
- `candle` (object): K线图配置参数。

参见[使用KLineChart函数绘图的专题文章](https://www.youquant.com/digest-topic/9471)。

See also: `KLineChart`

#### SetData-data

该JSON用于设置```exchange.SetData()```函数所要加载的数据。该JSON数据为数组结构，其中每个元素也是一个数组，即```[time, data]```。

Fields:

- `time` (number): 数据的时间戳，标记该条数据（data）的时间。
- `data` (string / number / bool / object / array / any): data是```exchange.SetData()```函数加载的数据中某个时间对应的一条数据内容。策略运行时，```exchange.GetData()```函数根据当前时间获取对应时间戳的数据。

回测系统中加载数据，策略回测运行时获取数据的示例：
```javascript
/*backtest
start: 2020-01-21 00:00:00
end: 2020-02-12 00:00:00
period: 1d
basePeriod: 1d
exchanges: [{"eid":"Futures_CTP","currency":"FUTURES"}]
*/
function main() {
    exchange.SetData("test", [[1579536000000, _D(1579536000000)], [1579622400000, _D(1579622400000)], [1579708800000, _D(1579708800000)]])
    while(true) {
        Log(exchange.GetData("test"))
        Sleep(1000 * 60 * 60 * 24)
    }
}
```

See also: `exchange.SetData`, `exchange.GetData`

#### EventLoop-return

该JSON是```EventLoop()```函数返回的数据结构。```EventLoop()```函数监听以下事件：1、任意WebSocket的可读数据事件；2、```HttpQuery_Go()```函数并发任务的完成事件；3、JavaScript语言策略中通过```threading.Thread()```函数创建的线程发送的消息事件。

Fields:

- `Seq` (number): 事件序列号。
- `Event` (string): 事件名称。
- `ThreadId` (number): 事件线程ID。
- `Index` (number): 事件索引。
- `Nano` (number): 纳秒时间戳。

在JavaScript语言策略中，当并发执行的线程（通过```threading.Thread()```函数创建）使用线程对象的```postMessage()```函数发送消息时，接收消息的线程中```EventLoop()```函数会监听到以下事件数据结构：
```json
{
    "Seq":4,
    "Event":"thread",
    "ThreadId":1,
    "Index":0,
    "Nano":1727592066508674000
}
```

See also: `EventLoop`

#### DBExec-return

该JSON是```DBExec()```函数返回的数据结构；使用```Dial()```函数创建的对象的```exec()```方法执行SQL语句时，也会返回该JSON数据结构。

Fields:

- `columns` (array): 查询数据的列名，为字符串数组。
- `values` (array): 查询的具体数据，其中每条数据与列名一一对应。values字段的值是一个二维数组，其中每个元素为一个数组，代表一条数据记录。

查询数据库中的数据示例：
```json
{
    "columns":["TS","HIGH","OPEN","LOW","CLOSE","VOLUME"],
    "values":[
        [1518970320000,100,99.1,90,100,12345.6],
        [1518960320000,100,99.1,90,100,12345.6]
    ]
}
```

See also: `DBExec`, `Dial`

#### Thread.join-return

该JSON是```Thread```对象的成员函数```join()```返回的数据结构，保存了```JavaScript```语言策略中并发线程的相关信息。```Thread```对象指线程对象，通过```threading.Thread()```方法创建。

Fields:

- `id` (number): 线程ID。
- `terminated` (bool): 线程是否被强制终止。
- `elapsed` (number): 线程的运行时间（纳秒）。
- `ret` (number): 线程函数的返回值。

以下代码测试```Thread```对象的```join()```函数的超时机制，并打印输出```join()```函数的返回值。
```javascript
function testFunc() {
    for (var i = 0; i < 5; i++) {
        Log(i)
        Sleep(300)
    }
}

function main() {
    var t1 = threading.Thread(testFunc)
    Log(t1.join(1000))  // undefined
    Log(t1.join())      // {"id":1,"terminated":false,"elapsed":1506864000}
}
```

See also: `join`

## 内置变量

交易所对象`exchange`、`exchanges`，以及订单状态、订单类型、持仓方向、开平仓、K线周期和日志类型等常量组。

每个常量组的目录页有「常量｜值｜含义」总表；常量是数值，可以直接与结构体字段比较，例如```order.Status == ORDER_STATE_CLOSED```。

### EXCHANGE

交易所对象：`exchange`是实盘或回测配置里添加的第一个交易所对象，`exchanges`是全部交易所对象按添加顺序组成的数组，```exchanges[0]```就是```exchange```。

行情、交易、账户、期货等函数都是交易所对象的成员函数，例如```exchange.GetTicker()```、```exchanges[1].GetAccount()```，只作用于该对象绑定的账户。

#### exchange

策略实盘设置、回测设置中添加的第一个交易所对象。所有与交易所（此处为泛指，具体包括：商品期货市场、期货公司的前置服务器等）的交互都通过该对象的成员函数实现。

输出第一个交易所对象的名称和标签。

```javascript
function main() {
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    Log("实盘页面或者回测页面上，添加的第一个交易所对象名字：", exchange.GetName(), "，标签：", exchange.GetLabel())
}
```

```python
def main():
    Log("实盘页面或者回测页面上，添加的第一个交易所对象名字：", exchange.GetName(), "，标签：", exchange.GetLabel())
```

```rust
fn main() {
    // 不使用接口获取数据的测试，就无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅仅是测试
    Log!("实盘页面或者回测页面上，添加的第一个交易所对象名字：", exchange.GetName(), "，标签：", exchange.GetLabel());
}
```

See also: `exchanges`, `exchange.GetName`, `exchange.GetLabel`

#### exchanges

交易所对象数组，包含策略实盘设置和回测设置中添加的所有交易所对象，exchanges[0]即为`exchange`。

在策略实盘设置或回测设置中添加的交易所对象，按照添加的先后顺序依次对应exchanges[0]、exchanges[1]、exchanges[2]、... exchanges[n]。

遍历全部交易所对象，输出名称和标签。

```javascript
function main() {
    // 不使用接口获取数据的测试，无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅作测试
    for(var i = 0; i < exchanges.length; i++) {
        Log("添加的交易所对象索引（第一个为0，以此类推）：", i, "名称：", exchanges[i].GetName(), "标签：", exchanges[i].GetLabel())
    }
}
```

```python
def main():
    for i in range(len(exchanges)):
        Log("添加的交易所对象索引（第一个为0，以此类推）：", i, "名称：", exchanges[i].GetName(), "标签：", exchanges[i].GetLabel())
```

```rust
fn main() {
    // 不使用接口获取数据的测试，无需使用exchange.IO("status")函数判断连接状态，也不用设置合约代码，因为这里仅作测试
    for i in 0..exchanges.len() {
        Log!("添加的交易所对象索引（第一个为0，以此类推）：", i, "名称：", exchanges[i].GetName(), "标签：", exchanges[i].GetLabel());
    }
}
```

See also: `exchange`, `exchange.GetName`, `exchange.GetLabel`

### ORDER_STATE

订单状态常量：`Order`结构```Status```字段的取值，判断订单是否完成时直接与这些常量比较。

| 常量 | 值 | 含义 |
| - | - | - |
| `ORDER_STATE_PENDING` | ```0``` | 订单未完成 |
| `ORDER_STATE_CLOSED` | ```1``` | 订单已完成 |
| `ORDER_STATE_CANCELED` | ```2``` | 订单已取消 |
| `ORDER_STATE_UNKNOWN` | ```3``` | 订单状态未知（其它状态） |

#### ORDER_STATE_PENDING

`Order` 结构中的 ```Status``` 属性的值，表示订单状态为待成交状态。

ORDER_STATE_PENDING 的值为 0。

See also: `ORDER_STATE_CLOSED`, `ORDER_STATE_CANCELED`, `ORDER_STATE_UNKNOWN`

#### ORDER_STATE_CLOSED

`Order` 结构中的 ```Status``` 属性的值，表示订单状态为已完成。

ORDER_STATE_CLOSED 的值为 1。

See also: `ORDER_STATE_PENDING`, `ORDER_STATE_CANCELED`, `ORDER_STATE_UNKNOWN`

#### ORDER_STATE_CANCELED

`Order` 结构中的 ```Status``` 属性的值，表示订单状态为已取消。

ORDER_STATE_CANCELED 的值为 2。

See also: `ORDER_STATE_PENDING`, `ORDER_STATE_CLOSED`, `ORDER_STATE_UNKNOWN`

#### ORDER_STATE_UNKNOWN

`Order` 结构中的 ```Status``` 属性的值，表示订单状态为未知状态（其他状态）。

ORDER_STATE_UNKNOWN 的值为 3。

对于 ```ORDER_STATE_UNKNOWN``` 状态，可以查询 `Order` 结构中的 ```Info``` 字段获取详细信息。这些常量名可以直接在策略代码中与 Order 结构的 Status 属性进行比较，判断是否相等以确定订单状态。打印这些常量名将显示其对应的数值。以下其他常量名同理，不再赘述。

See also: `ORDER_STATE_PENDING`, `ORDER_STATE_CLOSED`, `ORDER_STATE_CANCELED`

### ORDER_TYPE

订单类型常量：`Order`结构```Type```字段的取值，表示买单或卖单。

| 常量 | 值 | 含义 |
| - | - | - |
| `ORDER_TYPE_BUY` | ```0``` | 买单 |
| `ORDER_TYPE_SELL` | ```1``` | 卖单 |

#### ORDER_TYPE_BUY

`Order` 结构中的 ```Type``` 属性值，表示买入订单类型。

ORDER_TYPE_BUY 的值为 0。

See also: `ORDER_TYPE_SELL`

#### ORDER_TYPE_SELL

`Order` 结构中的 ```Type``` 属性值，表示卖出订单类型。

ORDER_TYPE_SELL 的值为 1。

See also: `ORDER_TYPE_BUY`

### POSITION_DIRECTION

持仓方向常量：`Position`结构```Type```字段的取值；区分今仓、昨仓时，```PD_LONG```、```PD_SHORT```表示今仓。

| 常量 | 值 | 含义 |
| - | - | - |
| `PD_LONG` | ```0``` | 多头持仓（区分今昨仓时为今仓） |
| `PD_SHORT` | ```1``` | 空头持仓（区分今昨仓时为今仓） |
| `PD_LONG_YD` | ```2``` | 昨日多头持仓 |
| `PD_SHORT_YD` | ```3``` | 昨日空头持仓 |

#### PD_LONG

`Position` 结构中的 ```Type``` 属性值，表示多头仓位类型（如果区分今仓和昨仓，PD_LONG 表示今仓）。

PD_LONG 的值为 0。

对于合约市场的多头持仓，使用 exchange.SetDirection("closebuy_today") 设置平仓方向来平掉该类型的仓位。

See also: `PD_SHORT`, `PD_LONG_YD`, `PD_SHORT_YD`

#### PD_SHORT

`Position` 结构中的 ```Type``` 属性值，表示空头仓位类型（如果区分今仓和昨仓，PD_SHORT 表示今仓）。

PD_SHORT 的值为 1。

对于合约市场的空头持仓，使用 exchange.SetDirection("closesell_today") 设置平仓方向来平掉此类型的持仓。

See also: `PD_LONG`, `PD_LONG_YD`, `PD_SHORT_YD`

#### PD_LONG_YD

`Position`结构中的```Type```属性的值，表示昨日多头持仓类型。

PD_LONG_YD的值为2。

对于合约市场的昨日多头持仓，使用```exchange.SetDirection("closebuy")```设置平仓方向来平掉该类型的持仓。

See also: `PD_LONG`, `PD_SHORT`, `PD_SHORT_YD`

#### PD_SHORT_YD

`Position` 结构中的 ```Type``` 属性值，表示昨日空头仓位类型。

PD_SHORT_YD 的值为 3。

对于合约市场的昨日空头持仓，使用 exchange.SetDirection("closesell") 设置平仓方向来平掉该类型的持仓。

See also: `PD_LONG`, `PD_SHORT`, `PD_LONG_YD`

### ORDER_OFFSET

开平仓常量：`Order`结构```Offset```字段的取值，表示订单是开仓还是平仓。

| 常量 | 值 | 含义 |
| - | - | - |
| `ORDER_OFFSET_OPEN` | ```0``` | 开仓 |
| `ORDER_OFFSET_CLOSE` | ```1``` | 平仓 |

#### ORDER_OFFSET_OPEN

`Order` 结构中的 ```Offset``` 属性值，表示订单为开仓方向。

ORDER_OFFSET_OPEN 的值为 0。

See also: `ORDER_OFFSET_CLOSE`

#### ORDER_OFFSET_CLOSE

`Order` 结构中的 ```Offset``` 属性的值，表示订单为平仓方向。

ORDER_OFFSET_CLOSE 的值为 1。

See also: `ORDER_OFFSET_OPEN`

### PERIOD

K线周期常量，值为周期的秒数，用作`exchange.GetRecords`等函数的```period```参数。

| 常量 | 值 | 含义 |
| - | - | - |
| `PERIOD_M1` | ```60``` | 1分钟 |
| `PERIOD_M3` | ```180``` | 3分钟 |
| `PERIOD_M5` | ```300``` | 5分钟 |
| `PERIOD_M15` | ```900``` | 15分钟 |
| `PERIOD_M30` | ```1800``` | 30分钟 |
| `PERIOD_H1` | ```3600``` | 1小时 |
| `PERIOD_H2` | ```7200``` | 2小时 |
| `PERIOD_H4` | ```14400``` | 4小时 |
| `PERIOD_H6` | ```21600``` | 6小时 |
| `PERIOD_H12` | ```43200``` | 12小时 |
| `PERIOD_D1` | ```86400``` | 1日 |
| `PERIOD_D3` | ```259200``` | 3日 |
| `PERIOD_W1` | ```604800``` | 1周 |

#### PERIOD_M1

表示1分钟K线周期的常量，值为60。

See also: `exchange.GetRecords`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`,  `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`,  `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_M3

表示3分钟K线周期的常量，值为180。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_M5

表示5分钟K线周期的常量，值为300。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_M15

表示15分钟K线周期的常量，值为900。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_M30

表示30分钟K线周期的常量，值为1800。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_H1

表示1小时K线周期的常量，值为3600。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_H2

表示2小时K线周期的常量，值为7200。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_H4

表示4小时K线周期的常量，值为14400。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_H6

表示6小时K线周期的常量，值为21600。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_H12

表示12小时K线周期的常量，值为43200。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_D1`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_D1

表示日K线周期的常量，其值为86400（秒）。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D3`, `PERIOD_W1`

#### PERIOD_D3

表示3日K线周期的常量，值为259200。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_W1`

#### PERIOD_W1

表示1周K线周期的常量，值为604800。

See also: `exchange.GetRecords`, `PERIOD_M1`, `PERIOD_M3`, `PERIOD_M5`, `PERIOD_M15`, `PERIOD_M30`, `PERIOD_H1`, `PERIOD_H2`, `PERIOD_H4`, `PERIOD_H6`, `PERIOD_H12`, `PERIOD_D1`, `PERIOD_D3`

### LOG_TYPE

日志类型常量：`exchange.Log`的```orderType```参数取值，决定输出的是买单、卖单还是撤单日志（只输出日志，不下单）。

| 常量 | 值 | 含义 |
| - | - | - |
| `LOG_TYPE_BUY` | ```0``` | 买单日志 |
| `LOG_TYPE_SELL` | ```1``` | 卖单日志 |
| `LOG_TYPE_CANCEL` | ```2``` | 撤单日志 |

#### LOG_TYPE_BUY

`exchange.Log` 函数的 ```LogType``` 参数可选值，用于设置 ```exchange.Log``` 函数输出买入订单日志。

LOG_TYPE_BUY 的值为 0。

See also: `LOG_TYPE_SELL`, `LOG_TYPE_CANCEL`

#### LOG_TYPE_SELL

`exchange.Log` 函数的 ```LogType``` 参数可选值，用于设置 ```exchange.Log``` 函数输出的日志类型为卖出订单日志。

LOG_TYPE_SELL 的值为 1。

See also: `LOG_TYPE_BUY`, `LOG_TYPE_CANCEL`

#### LOG_TYPE_CANCEL

`exchange.Log` 函数的 ```LogType``` 参数可选值，用于设置 ```exchange.Log``` 函数输出撤单日志。

LOG_TYPE_CANCEL 的值为 2。

See also: `LOG_TYPE_BUY`, `LOG_TYPE_SELL`
