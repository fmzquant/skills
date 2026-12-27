# MyLanguage (麦语言) functions and keywords (generated)

| Name | 说明 | Description |
|---|---|---|
| `CIRCLEDOT` | 画圆点 | Draw a dot |
| `BID1VOL` | 取得TICK图该笔TICK的买一量 | Get the tick's latest buying volume |
| `DASHDOTDOT` | 画双点虚线 | Draw a double dotted line |
| `MIN` | (A,B),取A，B中较小者 | take the smaller between A and B |
| `TRADE_AGAIN` | (N), 含有该函数的加减仓模型中,同一指令行可以连续出N个信号 | in the addition and subtraction position model with this function, the same command line can continuously send N signals |
| `COLORYELLOW` | 黄色 | yellow |
| `YEAR` | 取得年份（1970-2033） | Year of acquisition (1970-2033) |
| `BKPRICEAV` | 返回数据合约多头开仓均价 | Return data contract long position average price |
| `BK` | 买开仓 | Buy long open positions |
| `COLORGREEN` | 绿色 | green |
| `SKLOW` | 返回数据合约卖开仓以来的最低价 | Return the lowest price since the data contract was short sell |
| `BP` | 买平仓 | buy to cover |
| `ISUP` | 判断该周期是否收阳，如果K线为阳线返回1，否则返回0 | Determine whether the cycle is positive or not. If the K line is a positive line, return 1; otherwise, return 0 |
| `EXP` | (X),求e的X次幂 | find the X power of e |
| `LINETHICK1` | 实线 粗细度为1 | Solid line Thickness is 1 |
| `LINETHICK3` | 实线 粗细度为3 | Solid line Thickness is 3 |
| `LINETHICK2` | 实线 粗细度为2 | Solid line Thickness is 2 |
| `LINETHICK5` | 实线 粗细度为5 | Solid line Thickness is 5 |
| `MULTSIG` | (Sec1,Sec2,N,INTERVAL), 设置一根k线多信号的指令价方式（TICK逐笔回测，可设置回测精度）， 开仓信号出信号Sec1秒下单，不复核 平仓信号出信号Sec2秒下单，不复核， 一根K线最大的信号个数为N,INTERVAL代表数据时间间隔 | set one k-line multi-signal command price mode (TICK one-by-one backtest, can set the backtest accuracy), open position when the signal appear Sec1 seconds to place an order, no review, close position when the signal appear Sec2 seconds to place an order, no review, the maximum number of signals of a K line is N, INTERVAL represents the data time interval |
| `CONDBARS` | (A,B),取得最近满足A、B条件的k线间周期数 | the number of cycles between k lines that have recently met the A and B conditions |
| `LINETHICK6` | 实线 粗细度为6 | Solid line Thickness is 6 |
| `LAST` | (X,N1,N2),判断过去N1到N2周期内，是否一直满足条件X 一直满足返回1，否则返回0 | judge whether the condition X has been satisfied to return 1 in the past N1 to N2 cycle, otherwise it returns 0 |
| `COLORBLACK` | 黑色 | black |
| `ASK1VOL` | 取得TICK图该笔TICK的卖一量 | Get the tick's latest selling volume |
| `SKPRICEAV` | 返回数据合约空头开仓均价 | Return data contract short position average price |
| `COLORSTICK` | 画柱线，大于0为红色，小于0为青色 | Plot line, greater than 0 is red, less than 0 is cyan |
| `BID2VOL` | 取得TICK图该笔TICK的买二量 | Get the tick's second latest selling volume |
| `EVERY` | (X,N),判断过去一定周期N内，是否一直满足条件X  如果一直满足返回1，否则返回0 | judge whether the condition X has been satisfied for a certain period of time in the past N. If it is always satisfied, return 1; otherwise, return 0 |
| `COLORGRAY` | 灰色 | gray |
| `TRACING_ORDER` | 自动连续追价 | Automatic continuous price chasing |
| `SAR` | (N, Step, Max)，取抛物转向值N为周期数，Step为步长，Max为极值 | take the parabolic turning value N as the number of cycles, Step is the step size, Max is the extreme value |
| `FLOOR` | (A),取沿A数值减小方向最接近的整数 | taking the nearest integer along the direction in which the value of A decreases |
| `NORMPDF` | (X,MU,SIGMA),返回参数为MU和SIGMA的正态分布密度函数在X处的值 | return the value of the normal distribution density function at X at parameters MU and SIGMA |
| `SUM` | (X,N)，求X在N个周期内的总和 | find the sum of X in N cycles |
| `ASK5` | 取得TICK图该笔TICK的卖五价 | Get the tick's fifth latest selling volume |
| `ASK4` | 取得TICK图该笔TICK的卖四价 | Get the tick's fourth latest selling volume |
| `V` | 取成交量 | get the volume |
| `IFELSE` | (X,A,B),若满足条件X则取A，否则取B | if the condition X is satisfied, take A, otherwise take B |
| `ASK1` | 取得TICK图该笔TICK的卖一价 | Get the tick's latest buying price |
| `ASK3` | 取得TICK图该笔TICK的卖三价 | Get the tick's third latest buying price |
| `ASK4VOL` | 取得TICK图该笔TICK的卖四量 | Get the tick's fourth latest selling volume |
| `H` | 最高价 | highest price |
| `COLORLIGHTBLUE` | 浅蓝色 | Light blue |
| `PERIOD` | 自动读取当前技术图表周期 | Automatically read the current technical chart cycle |
| `CROSS` | (A,B), A从下方向上穿过B时取1(Yes)，否则取0(No) | (A, B), A takes 1 (Yes) when passing through B from below, otherwise it takes 0 (No) |
| `HIGH` | 取最高价 | get the highest price |
| `BKPRICE` | 返回数据合约最近一次买开信号价位 | Return the data contract last time to buy the signal price |
| `VAR` | (X,N)，求X在N周期内的样本方差 | find the sample variance of X in the N period |
| `BARSLAST` | (X),求上一次条件X满足到现在的周期数 | find the last condition X meets the current number of cycles |
| `STDP` | (X,N)，求X的N日总体标准差 | find the N-day overall standard deviation of X |
| `MINUTE` | 取某个周期的分钟数（0-59） | Take the number of minutes in a cycle (0-59) |
| `MINPRICE1` | 取模组交易合约的最小变动价位 | get the minimum price change of the module trading contract |
| `#IMPORT` | [MIN, 1/5/15/30/60/1440, FORMULA] 引用公式 | Reference Formula |
| `BARPOS` | 取某K线的位置 | get the position of a K line |
| `MYVOL` | 取下单手数 | get the number of sent orders |
| `MONEY` | 返回账户可用资金 | Return account available funds |
| `MONTH` | 取得某周期的月份（1-12） | Get the month of a certain period (1-12) |
| `COVAR` | (X,Y,N) 求X、Y在N个周期内的协方差 | Find the covariance of X and Y in N cycles |
| `EXIST` | (X,N),判断过去周期N内，是否有满足条件X  如果有满足X条件的K线，返回1如果没有满足X条件的K线，则返回0 | judges whether the condition X is satisfied in the past period N. If there is a K line that satisfies the X condition, return 1. if the K line that does not satisfy the X condition, returned 0. |
| `BARSBK` | 取上一次买开信号位置 | get the last buy long signal location |
| `ASK3VOL` | 取得TICK图该笔TICK的卖三量 | Get the tick's third latest selling volume |
| `MAX` | (A,B),取A，B中较大者 | get the larger of A, B |
| `MARGIN` | 保证金率 | Margin Rate |
| `ISLASTSPK` | 判断上一个指令是否是卖平开 | Determine if the previous instruction is "sell to close long position and sell short to open position immediately" |
| `DMA` | (X,A),求X的动态移动平均 A必须小于1大于0 | find the dynamic moving average of X. A must be less than 1 and greater than 0 |
| `EMA` | (X,N),求X的N日指数加权移动平均值 | find the N-day exponentially weighted moving average of X |
| `REVERSE` | (X)，取－X | get - x |
| `COINS` | 账户中的币数 | The number of coins in the account |
| `HV` | (X,N)求X在N个周期内的最高值(不包含当前K线) | find the highest value of X in N cycles (excluding the current K line) |
| `AUTOFILTER` | 启用一开一平信号过滤机制 | Enable one open position and one close position signal filtering mechanism |
| `SKEWNESS` | (X,N) 求X在N个周期内的偏度系数 | Find the skewness coefficient of X in N cycles |
| `WEEKDAY` | 取得星期数（0-6） | Get the number of weeks (0-6) |
| `NODRAW` | 不画线 | Do not draw lines |
| `COLORBLUE` | 蓝色 | blue |
| `ROUND` | (N,M),对N指定M位小数进行四舍五入 | specify the M decimal places for N to round off |
| `SELECT` | 在附合条件的K线上标记 | mark on the K line of the attached condition |
| `CROSSUP` | (A,B), 表示当A从下方向上穿过B时返回1(Yes)，否则返回0(No) | it means that 1 (Yes) is returned when A passes through B from below, otherwise it returns 0 (No) |
| `MULTSIG_MIN` | (min1,min2,N),设置一根k线多信号的指令价方式（逐分钟回测） 开仓信号出信号min1分钟下单，不复核 平仓信号出信号min2分钟下单，不复核， 一根K线最大的信号个数为N | (min1, min2, N), set a k-line multi-signal command price mode (return every minute), open position when the signal appear Min1 minutes to place an order, no review, closing position when the signal appear min2 minutes to place an order, no Review, the maximum number of signals for a K line is N |
| `OPEN` | 取得开盘价 | Get the opening price |
| `LLV` | (X,N),求X在N个周期内的最小值 | find the minimum value of X in N cycles |
| `OPISTICK` | 画竖线，K线为阳线为红色，K线为阴线为青色 | Draw a vertical line, the K line is the red when it is positive; cyan when it is negative. |
| `SIN` | (X)，求X的正弦值 | get the sine of X |
| `LINETHICK7` | 实线 粗细度为7 | Solid line Thickness is 7 |
| `ACOS` | (X),求X的反余弦值 | get the inverse cosine of X |
| `NUMPOW` | (X,N,M),自然数幂方和   X为基础变量，N为自然数，M为实数 | natural number power and X are base variables, N is a natural number, M is a real number |
| `COLORCYAN` | 青色 | Cyan |
| `COUNT` | (X,N),统计N周期中满足X条件的周期数 若N为0则从第一个周期开始 | count the number of cycles that satisfy the X condition in the N cycle. If N is 0, start from the first cycle |
| `C` | 收盘价 | closing price |
| `SQUARE` | (X)，求X的平方 | find the square of X |
| `O` | 开盘价 | Opening price |
| `BARSSINCEN` | 统计N周期内第一次条件成立到当前的周期数 | Count the first condition was met in the N cycle to the current number of cycles |
| `RANGE` | (A,B,C),判断是否A大于B同时小于C，如果是则返回1，否则返回0 | determine whether A is greater than B and also less than C, if yes, return 1, otherwise return 0 |
| `BARSCOUNT` | (COND) 返回COND第一个有效值的位置到当前的周期数 | returns the position of the first valid value of COND to the current number of cycles |
| `DOT` | 画点线 | Draw a line |
| `UNIT` | 取加载数据合约的交易单位 | get the transaction unit of the loaded data contract |
| `BID3VOL` | 取得TICK图该笔TICK的买三量 | Get the tick's third latest buying volume |
| `ISLASTBP` | 判断上一个指令是否是买平 | Determine if the previous instruction is buy to cover to close position |
| `VOL` | 取成交量 | get the trading volume |
| `TIMESTAMP` | 返回当前周期的时间戳 | Returns the timestamp of the current cycle |
| `COLORWHITE` | 白色 | White |
| `CLOSEOUT` | 清仓指令,平掉所有方向的持仓 | close all position order, close the positions in all directions |
| `MV` | (A,...P),取A到P的均值 | get the mean of A to P |
| `SKHIGH` | 返回数据合约卖开仓以来的最高价 | The highest price since the return of the data contract to sell short any position |
| `TIME` | 取周期的时数，分钟周期表示为0900，秒周期表示为090000 | get the number of cycles, the minute period is represented as 0900, and the second period is represented as 090000 |
| `NOT` | (X),不满足条件X，不满足条件X返回1，否则返回0 | does not satisfy the condition X, does not satisfy the condition X returns 1, otherwise returns 0 |
| `NOP` | 空语句 | empty statement |
| `BARSSINCE` | 第一个条件成立到当前的周期数 | From the first condition is established to the current number of cycles |
| `RAND` | (X,Y) 产生随机数的随机函数,返回范围在X到Y之间的随机数 | A random function that produces a random number, returning a random number between X and Y |
| `COS` | (X),求X的余弦值 | find the cosine of X |
| `ASK5VOL` | 取得TICK图该笔TICK的卖五量 | Get the tick's fifth latest selling volume |
| `BID5` | 取得TICK图该笔TICK的买五价 | Get the tick's fifth latest buying price |
| `BID4` | 取得TICK图该笔TICK的买四价 | Get the tick's fourth latest buying price |
| `BID3` | 取得TICK图该笔TICK的买三价 | Get the tick's third latest buying price |
| `BID2` | 取得TICK图该笔TICK的买二价 | Get the tick's second latest buying price |
| `BID1` | 取得TICK图该笔TICK的买一价 | Get the tick's latest buying price |
| `NEW` | 取得TICK图该笔TICK的最新价 | Get the tick's latest price |
| `ISDOWN` | 判断该周期是否收阴 如果为阴线返回1，否则返回0 | Determine whether the cycle is negative. returns 1 if it is negative, otherwise return 0 |
| `REF` | (X,N),取X在N个周期前的值 | take the value of X before N cycles |
| `SMA` | (X,N,M)，求X的N个周期内的扩展指数加权移动平均 M为权重，N为周期数 | find the extended exponential weighted moving average in N cycles of X is the weight, N is the number of cycles |
| `LOG` | (X)求X的常用对数 | Find the common logarithm of X |
| `SLOPE` | (X,N)，求X的N周期的线型回归的斜率 | find the slope of the linear regression of the N period of X |
| `VOLUMESTICK` | 画柱线，K线为阳线为红色，K线为阴线为青色 | draw the column line, the K line is the red when it is positive; cyan when it is negative. |
| `ISLASTBAR` | ,判断是否是最后一个K线，如果为最后一根K线返回1，否则返回0 | determine whether it is the last K line, if it is, returns 1, otherwise returns 0 |
| `MEDIAN` | (X,N) 求X在N个周期内的中位数 | Find the median of X in N cycles |
| `SPK` | 卖平后卖开新仓 | Selling short a new position after selling (closed a long position) |
| `SMMA` | (X,N),表示当前K线上X在N个周期的通畅移动平均线 | indicating the smooth moving average of X on the current K line in N cycles |
| `MIN1` | (A...P),取A...P中的最小值（支持2-16个参数进行比较） | take the minimum value in A...P (support 2-16 parameters for comparison) |
| `MINPRICE` | 取数据合约的最小变动价位 | get the minimum price change of the data contract |
| `SKPRICE` | 返回数据合约最近一次卖开信号价位 | return data contract latest short sell signal price |
| `SORT` | (TYPE,POS,N1,N2,...,N16); 按升(降)序排列，取第POS个参数对应的数值 | Arrange in ascending (descending) order, get the value corresponding to the POS parameter |
| `HARMEAN` | (X,N) 求X在N个周期内的调和平均值 | Find the harmonic mean of X in N cycles |
| `ISLASTBPK` | 判断上一个指令是否是买平开 | Determine if the previous instruction is a "buy to cover and buy long immediately" |
| `ISLASTCLOSEOUT` | 判断上一个指令是否是全平 | Determine if the previous instruction is fully close all position |
| `SETSIGPRICETYPE` | (SIG,PRICE,IsCancel) 设置SIG指令的委托方式 SIG为指令，PRICE为委托价格，IsCancel为是否启用终止下单 | (SIG, PRICE, IsCancel) Set the delegate mode of the SIG command. SIG is the command, PRICE is the commission price, and IsCancel is whether to enable the termination order. |
| `VALUEWHEN` | (COND,X)，取满足条件COND时的X值 | get the X value when the condition COND is satisfied |
| `CROSSDOWN` | (A,B), 表示当A从上方向下穿过B时返回1(Yes)，否则返回0(No) | it means that 1 (Yes) is returned when A passes through B from above, otherwise it returns 0 (No) |
| `BETWEEN` | (A,B,C) ,A处于B和C之间时取1(Yes)，否则取0(No) | (A, B, C), take 1 (Yes) when A is between B and C, otherwise take 0 (No) |
| `MA` | (X , N),求X在N个周期内的简单移动平均 | (X , N), find the simple moving average of X in N cycles |
| `COLORLIGHTGREY` | 浅灰色 | Light grey |
| `KURTOSIS` | (X,N) 求X在N个周期内的峰度系数 | (X, N) Find the kurtosis coefficient of X in N cycles |
| `TAN` | (X)，求X的正切值 | find the tangent of X |
| `#END` | 结束公式 | End formula |
| `INTPART` | (X),取X的整数部分 | (X), take the integer part of X |
| `INFO` | (COND, MSG, ...) 当COND条件满足时输出日志信息 | (COND, MSG, ...) When the COND condition meets the most output log information |
| `MONEYTOT` | 返回当前账户权益 | Return current account equity |
| `COLORRED` | 红色 | Red |
| `EMA2` | (X,N),求X的N个周期的线性加权平均值 | (X, N), find the linear weighted average of the N periods of X |
| `SKVOL` | 返回模型当前的空头持仓 | Returns the current short position of the model |
| `SP` | 卖平仓 | sell to close position |
| `BARSTATUS` | 返回当前周期的位置状态  1表示当前周期是第一个周期，2表示是最后一个周期，0表示当前周期处于中间位置 | Returns the position status of the current cycle. 1 indicates that the current cycle is the first cycle, 2 indicates the last cycle, and 0 indicates that the current cycle is in the middle position. |
| `NEW_ORDER` | 最新价 | Latest price |
| `ISLASTBK` | 判断上一个指令是否是买开 | Determine if the previous instruction is buy long |
| `SK` | 卖开仓 | sell short |
| `EXIT` | (MSG) 输出信息并退出策略 | output information and exit strategy |
| `ISEQUAL` | 判断该周期是否平盘，如果K线为平盘返回1，否则返回0 | Determine whether the cycle is without position. If the K line is, return 1; otherwise, return 0 |
| `ISLASTSTOP` | 判断上一个指令是否是STOP指令 | Determine if the previous instruction is a STOP instruction |
| `COLORLIGHTGREEN` | 浅绿色 | Light green |
| `#EXPORT` | FORMULA 开始声明一个公式 | FORMULA starts declaring a formula |
| `VARP` | (X,N)，求X的N周期总体方差 | (X, N), find the N-period population variance of X |
| `BPK` | 买平后买开新仓 | buy long a new position after buy to cover closed a position |
| `MAX1` | (A...P),取A...P中的最大值（支持2-16个参数进行比较） | get the maximum value in A...P (supporting 2-16 parameters for comparison) |
| `CLOSE` | 取收盘(最新)价 | get the closing price (latest) price |
| `ABS` | (X),求X的绝对值 | find the absolute value of X |
| `LOW` | 取得当根K线的最低价 | Get the lowest price of the current K line |
| `DATE` | ,取某周期的日期数（700101-331231） | the number of dates in a certain period (700101-331231) |
| `NULL` | 返回空值 | return null value |
| `BKVOL` | 返回模型当前的多头持仓 | Returns the current long position of the model |
| `LLVBARS` | (X,N),求N周期内X最低值到当前周期数 | (X, N),find the lowest value of X in the N period to the current number of cycles |
| `AVEDEV` | (X,N),求X在N周期内的平均绝对偏差 | (X, N), find the average absolute deviation of X in the N period |
| `ATAN` | (X),求X的反正切值 | (X), find the inverse tangent of X |
| `DASHDOT` | 画点虚线 | Draw a dotted line |
| `LN` | (X),求X的自然对数 | (X), find the natural logarithm of X |
| `ISLASTSP` | 判断上一个指令是否是卖平 | Determine if the previous instruction is sell to close a position |
| `ASK2` | 取得TICK图该笔TICK的卖二价 | Get the tick's second latest selling price |
| `COLORLIGHTRED` | 浅红色 | Light red |
| `LV` | (X,N)求X在N个周期内的最小值(不包含当前K线) | (X, N) find the minimum value of X in N cycles (excluding the current K line) |
| `DEVSQ` | (X,N) ,求X的N个周期的数据偏差平方和 | (X, N), find the sum of squared data deviations of N cycles of X |
| `ISLASTSK` | 判断上一个指令是否是卖开 | Determine if the previous instruction is selling short |
| `MODE` | (X,N) 求X在N个周期内最常出现的值 | (X, N) Find the most frequently occurring value of X in N cycles |
| `SGN` | (X)，判断X正负数 （若X>0返回1,若X<0返回-1,否则返回0） | (X), judge X positive and negative numbers (if X>0 returns 1, if X<0 returns -1, otherwise returns 0) |
| `BID5VOL` | 取得TICK图该笔TICK的买五量 | Get the tick's fifth latest buying volume |
| `COEFFICIENTR` | (X,Y,N) 求X、Y在N个周期内的皮尔森相关系数 | (X, Y, N) Find the Pearson correlation coefficient of X and Y in N cycles |
| `DAY` | ,取某周期的日数（1-31） | get the number of days in a cycle (1-31) |
| `LONGCROSS` | (A,B,N),判断A在是否在N个周期内都小于B 如果是则返回1，否则返回0 | (A, B, N), determine whether A is less than B in N cycles. If yes, return 1; otherwise, return 0 |
| `STD` | (X,N)，求X在N个周期内的样本标准差 | (X, N), find the sample standard deviation of X in N cycles |
| `BARSBP` | 取上一次买平信号位置 | get the last buy to cover signal position |
| `COLORMAGENTA` | 紫红色 | Fuchsia |
| `ASIN` | (X),求X的反正弦值 | (X), find the inverse sine of X |
| `MEDIAN1` | (A,..,P),求A...P的中位数（支持最多16个参数） | (A,..,P), find the median of A...P (supports up to 16 parameters) |
| `LINETHICK4` | 实线 粗细度为4 | Solid line Thickness is 4 |
| `EMAWH` | （X,N),求X的N日指数加权移动平均值 | (X, N), find the N-day exponentially weighted moving average of X |
| `BARSSK` | 取上一次卖开信号位置 | get the last sell short signal position |
| `L` | 最低价 | lowest price |
| `ISNULL` | (N) 判断空值，如果N为空值返回1，否则返回0 | (N) determine null value, return 1 if N is null, otherwise return 0 |
| `WMA` | (X, N) 线性加权移动平均 | (X, N) linear weighted moving average |
| `HOUR` | 取某周期的小时（0-23） | get the hour of a cycle (0-23) |
| `BARSSP` | 取上一次卖平信号位置 | Take the last sell to close a position signal position |
| `CORRELATION` | (X,Y,N) 求X、Y在N个周期内的相关系数 | (X, Y, N) Find the correlation coefficient of X and Y in N cycles |
| `CUBE` | (X),求X的三次方 | (X), find the third power of X |
| `IF` | (X,A,B),若满足条件X则取A，否则取B | (X, A, B), if the condition X is satisfied, take A, otherwise take B |
| `DASH` | 画虚线 | Draw a dotted line |
| `CEILING` | (X,Y) 返回指定实数(X)在沿绝对值增大的方向上第一个能整除基数(Y)的值 | (X,Y) Returns the value of the first real divisible base (Y) in the direction along which the absolute value is increased in the absolute value (X) |
| `ISCONTRACT` | ('CODE') 当前是否为指定的合约 | weather it is currently the specified contract |
| `HHV` | (X,N),求X在N个周期内的最高值 | (X, N), find the highest value of X in N cycles |
| `FORCAST` | (X,N),求X的N周期线性回归预测值 | (X, N), find the N-period linear regression prediction of X |
| `SQRT` | (X)，求X的平方根 | (X), find the square root of X |
| `BKHIGH` | 返回数据合约买开仓以来的最高价 | The highest price since the return of the data contract to buy long any position |
| `SUMBARS` | (X,A):求多少个周期的X向前累加能够大于等于A | (X, A): get the cycles of X forward accumulation that can be greater than or equal to A |
| `BID4VOL` | 取得TICK图该笔TICK的买四量 | Get the tick's fourth latest buying volume |
| `POW` | (X,Y),求X的Y次幂 | (X, Y), find the Y power of X |
| `BKLOW` | 返回数据合约买开仓以来的最低价 | Return the lowest price since the data contract was bought long any position |
| `MOD` | (A,B),A对B求模 | (A, B), A to B to modeling |
| `ASK2VOL` | 取得TICK图该笔TICK的卖二量 | Get the tick's second latest selling volume |
| `HHVBARS` | (X,N),求N周期内X最高值到当前周期数 | (X, N), find the highest value of X in the N period to the current number of cycles |
| `DRAWTEXT` | (COND,PRICE,TEXT),满足条件时在 PRICE 的位置写字。后面可以加颜色、ALIGN0/1/2（左、中、右）和 FONTSIZE12 | write TEXT at PRICE when the condition holds. A color, ALIGN0/1/2 (left, center, right) and FONTSIZE12 can follow |
| `KTEXT` | (COND,POSITION,PRICE,ALIGN,COLOR,TEXT),满足条件时写字，POSITION 是往前几根 K 线，ALIGN 0 左 1 中 2 右 | write TEXT when the condition holds. POSITION is how many bars back, ALIGN is 0 left, 1 center, 2 right |
| `DRAWNUMBER` | (COND,PRICE,NUMBER,PRECISION,COLOR),满足条件时在 PRICE 的位置写数字，PRECISION 是小数位数 | write NUMBER at PRICE with PRECISION decimals when the condition holds |
| `WORD` | (TYPE,TEXT),在 K 线上写字，TYPE 为 1 写在最高价，为 0 写在最低价。写成：条件,WORD(1,'字') | write TEXT on the bar, at the high when TYPE is 1 and at the low when it is 0. Write: condition,WORD(1,'text') |
| `DRAWICON` | (COND,PRICE,ICON),满足条件时在 PRICE 的位置画箭头，低处向上，高处向下 | draw an arrow at PRICE when the condition holds: up when it is low, down when it is high |
| `ICON` | (TYPE,ICON),在 K 线上画箭头，TYPE 为 1 画在最高价，为 0 画在最低价 | draw an arrow on the bar, at the high when TYPE is 1 and at the low when it is 0 |
| `DRAWLINE` | (COND1,P1,COND2,P2,COLOR),同一根 K 线两个条件都满足时，从 P1 到 P2 画竖线 | draw a vertical line from P1 to P2 on a bar where both conditions hold |
| `DRAWLINE3` | (COND1,P1,N1,COND2,P2,N2,EXPAND),两个条件都满足时，从 N1 根前的 P1 到 N2 根前的 P2 画线 | when both conditions hold, draw a line from P1 of N1 bars ago to P2 of N2 bars ago |
| `DRAWSL` | (COND,DATA,SLOPE,LEN,EXPAND,COLOR),满足条件时从 DATA 开始画斜率为 SLOPE、长 LEN 根的线。EXPAND 0 不延长 1 向左 2 向右 3 两边 | when the condition holds, draw a line from DATA with SLOPE per bar and LEN bars long. EXPAND is 0 none, 1 left, 2 right, 3 both |
| `DRAWTRENDLINE` | (COND1,P1,COND2,P2,COLOR),趋势线：从满足 COND1 的 P1 到其后第一次满足 COND2 的 P2，并向后延长 | trend line from P1 where COND1 holds to P2 where COND2 first holds after it, extended to the right |
| `DRAWTRENDLINE1` | (COND1,P1,COND2,P2,COLOR),趋势线，终点跟着最后一次满足 COND2 的位置走 | trend line whose end follows the last bar where COND2 holds |
| `DRAWANGLELINE` | (COND1,P1,COND2,P2,RATIO,COLOR),角度线：和趋势线一样取两点，高度乘以 RATIO | angle line between the same two points as a trend line, with the height multiplied by RATIO |
| `DRAWANGLELINE1` | (COND1,P1,COND2,P2,RATIO,COLOR),角度线，终点跟着最后一次满足 COND2 的位置走 | angle line whose end follows the last bar where COND2 holds |
| `DRAWGOLDENLINE` | (COND1,P1,COND2,P2,RATIO,COLOR),黄金分割线：在两点之间 RATIO 的高度画水平线 | golden section: a horizontal line at RATIO of the height between the two points |
| `DRAWGOLDENLINE1` | (COND1,P1,COND2,P2,RATIO,COLOR),黄金分割线，终点跟着最后一次满足 COND2 的位置走 | golden section whose end follows the last bar where COND2 holds |
| `DRAWWAVERULER` | (COND1,P1,COND2,P2,COND3,P3,RATIO,COLOR),波浪尺：依次找三个点，从第三点按前两点的高度乘 RATIO 画水平线 | wave ruler: finds three points in turn, then draws a horizontal line from the third at RATIO of the height of the first two |
| `DRAWHORIZONTALLINE` | (COND,PRICE,COLOR),满足条件时在 PRICE 画水平线，到下一次满足为止 | draw a horizontal line at PRICE when the condition holds, until it holds again |
| `HORLINE` | (COND,PRICE,COLOR),满足条件时在 PRICE 画水平线，到下一次满足为止 | draw a horizontal line at PRICE when the condition holds, until it holds again |
| `VERTLINE` | (COND,COLOR),满足条件时画竖线 | draw a vertical line across the chart when the condition holds |
| `PARTLINE` | (COND,DATA,COLOR),只画满足条件的那一段线，不满足的断开 | draw the line only where the condition holds, with gaps elsewhere |
| `POLYLINE` | (COND,DATA,COLOR),把满足条件的各点用折线连起来 | join the points where the condition holds |
| `DRAWCOLORLINE` | (COND,DATA,COLOR1,COLOR2),画线，满足条件的部分用 COLOR1，其余用 COLOR2 | draw a line in COLOR1 where the condition holds and in COLOR2 elsewhere |
| `FILLRGN` | (COND,DATA1,DATA2,COLOR),满足条件时填充 DATA1 和 DATA2 之间的区域 | fill the area between DATA1 and DATA2 where the condition holds |
| `STICKLINE` | (COND,P1,P2,COLOR,EMPTY),满足条件时从 P1 到 P2 画柱子，EMPTY 为 1 是空心 | draw a bar from P1 to P2 when the condition holds, hollow when EMPTY is 1 |
| `STICKLINE1` | (COND,P1,P2,COLOR,EMPTY),满足条件时从 P1 到 P2 画柱子，EMPTY 为 1 是空心 | draw a bar from P1 to P2 when the condition holds, hollow when EMPTY is 1 |
| `STICK` | (COND,P1,P2,WIDTH,COLOR,EMPTY),满足条件时从 P1 到 P2 画柱子，WIDTH 是宽度 | draw a bar from P1 to P2 when the condition holds, WIDTH is its width |
| `DRAWCOLUMNCHART` | (X,C1,C2),在副图画柱状图：X 是高度，C1 决定向上还是向下，C2 决定红色还是绿色 | column chart in a pane: X is the height, C1 decides up or down, C2 decides red or green |
| `DRAWKLINE` | (WIDTH,COLOR1,EMPTY1,COLOR2,EMPTY2),给 K 线换颜色：COLOR1 是阳线的，COLOR2 是阴线的 | recolor the bars: COLOR1 for rising bars, COLOR2 for falling ones |
| `DRAWKLINE1` | (HIGH,OPEN,LOW,CLOSE),用给出的四个价格画 K 线 | draw candles from the four prices given |
| `DRAWKLINE2` | (WIDTH,COLOR1,EMPTY1,COLOR2,EMPTY2),给 K 线换颜色：COLOR1 是阳线的，COLOR2 是阴线的 | recolor the bars: COLOR1 for rising bars, COLOR2 for falling ones |
| `DRAWCOLORKLINE` | (COND,COLOR,EMPTY),满足条件的 K 线换成 COLOR 颜色 | paint the bars where the condition holds |
| `DRAWGBK` | (COND,COLOR1,COLOR2),满足条件时给背景上色 | color the background where the condition holds |
| `RGB` | (R,G,B),任意颜色，三个数都是 0 到 255 | any color, each number from 0 to 255 |
| `SETSTYLECOLOR` | (STYLE,COLOR),把线型和颜色写在一起，例如 SETSTYLECOLOR(LINETHICK2,COLORRED) | a line style together with a color, such as SETSTYLECOLOR(LINETHICK2,COLORRED) |
| `TRENDLINES` | (COND1,P1,COND2,P2),趋势线在当前 K 线上的价位 | the price of the trend line at the current bar |
| `TRENDLINES1` | (COND1,P1,COND2,P2),趋势线在当前 K 线上的价位，终点跟着最后一次满足 COND2 的位置走 | the price of the trend line at the current bar, its end follows the last bar where COND2 holds |
| `ANGLELINE` | (COND1,P1,COND2,P2,RATIO),角度线在当前 K 线上的价位 | the price of the angle line at the current bar |
| `ANGLELINE1` | (COND1,P1,COND2,P2,RATIO),角度线在当前 K 线上的价位，终点跟着最后一次满足 COND2 的位置走 | the price of the angle line at the current bar, its end follows the last bar where COND2 holds |
| `GOLDENLINE` | (COND1,P1,COND2,P2,RATIO),黄金分割线的价位 | the price of the golden section line |
| `GOLDENLINE1` | (COND1,P1,COND2,P2,RATIO),黄金分割线的价位，终点跟着最后一次满足 COND2 的位置走 | the price of the golden section line, its end follows the last bar where COND2 holds |
| `WAVERULER` | (COND1,P1,COND2,P2,COND3,P3,RATIO),波浪尺的价位 | the price of the wave ruler line |
| `HORIZONTALLINE` | (COND,X),最近一次满足条件时 X 的值 | the value of X at the last bar where the condition held |
| `PEAK` | (X,N,M,TYPE),倒数第 M 个已经确认的峰的数值。从最高点回落 N 才算，TYPE 为 1 时 N 是百分比 | the M-th last confirmed peak of X. It is confirmed once X falls by N, a percentage when TYPE is 1 |
| `TROUGH` | (X,N,M,TYPE),倒数第 M 个已经确认的谷的数值。从最低点回升 N 才算，TYPE 为 1 时 N 是百分比 | the M-th last confirmed trough of X. It is confirmed once X rises by N, a percentage when TYPE is 1 |
| `PEAKBARS` | (X,N,M,TYPE),倒数第 M 个已经确认的峰到现在有几根 K 线 | bars since the M-th last confirmed peak of X |
| `TROUGHBARS` | (X,N,M,TYPE),倒数第 M 个已经确认的谷到现在有几根 K 线 | bars since the M-th last confirmed trough of X |
| `FILTER` | (COND,N),条件满足后，接下来的 N 根里不再算满足 | once the condition holds, it is ignored for the next N bars |
| `BARSLASTCOUNT` | (COND),条件连续满足了几根 K 线 | how many bars in a row the condition has held |
| `CROSS2` | (A,B,N),N 根以内 A 第偶数次上穿 B 时为 1 | 1 when A crosses above B for an even time within N bars |
| `DIVERGENCE` | (X1,X2,N,L,TYPE),L 根以内 X1 创了新高、X2 没有（顶背离）时为 1，TYPE 为 -1 是底背离 | 1 when X1 makes a new high within L bars and X2 does not. TYPE -1 looks for lows |
| `EXPMA` | (X,N),指数加权移动平均，和 EMA 一样 | exponential moving average, the same as EMA |
| `LWMA` | (X,N),线性加权移动平均 | linearly weighted moving average |
| `WMA` | (X,N),线性加权移动平均 | linearly weighted moving average |
| `TRMA` | (X,N),三角移动平均 | triangular moving average |
| `TSMA` | (X,N),时间序列移动平均，线性回归在当前 K 线上的值 | time series moving average, the linear regression value at the current bar |
| `ADMA` | (X,N,P,Q),自适应均线，P、Q 是最快和最慢时的周期 | adaptive moving average, P and Q are its fastest and slowest periods |
| `REFWH` | (X,N),N 根以前的 X，K 线不够时取最早的一根 | X of N bars ago, or of the first bar when there are not enough |
| `SAR` | (N,STEP,MAX),抛物转向，STEP 是步长，MAX 是极限值，例如 SAR(4,2,20) | parabolic SAR, STEP is the step and MAX the limit, such as SAR(4,2,20) |
| `INFO` | (COND,MSG,...),满足条件时记一条日志 | write a log line when the condition holds |
| `RAND` | (X,Y),X 到 Y 之间的随机整数 | a random whole number between X and Y |
| `AVPRICE` | 这根 K 线的均价，用 (H+L+C)/3 计算 | average price of the bar, computed as (H+L+C)/3 |
| `SETTLE` | 当天的均价，用 K 线的 (H+L+C)/3 按成交量加权 | average price of the day, (H+L+C)/3 of the bars weighted by volume |
| `OPI` | 持仓量 | open interest |
| `CDATE` | 这根 K 线的日期 | date of the bar |
| `NOW_TIME` | 现在的时间，例如 930 | the time now, such as 930 |
| `ISLASTKLINE` | 是不是最后一根 K 线 | whether this is the last bar |
| `KLINESTART` | K 线刚开始时为 1 | 1 when the bar has just started |
| `KLINEEND` | K 线走完时为 1 | 1 when the bar is complete |
| `LASTSIG` | 上一个信号，可以和 BK、SK、BP、SP、BPK、SPK 比较，例如 LASTSIG=BK | the last signal, compare it with BK, SK, BP, SP, BPK or SPK, such as LASTSIG=BK |
| `PROFIT` | 持仓盈亏 | profit of the open positions |
| `OFFSETPROFIT` | 平仓盈亏 | profit of the closed positions |
| `LONG_VOL` | 多头持仓手数 | size of the long position |
| `SHORT_VOL` | 空头持仓手数 | size of the short position |
| `LONG_PRICE` | 多头开仓价 | entry price of the long position |
| `SHORT_PRICE` | 空头开仓价 | entry price of the short position |
| `LONG_TIME` | 多头开仓时间 | entry time of the long position |
| `SHORT_TIME` | 空头开仓时间 | entry time of the short position |
| `BKPRICE1` | 交易合约最近一次买开的价格 | last price bought to open |
| `SKPRICE1` | 交易合约最近一次卖开的价格 | last price sold to open |
| `UNIT1` | 交易合约的交易单位 | contract size |
| `VOLMARGIN` | 持仓占用的保证金 | margin used by the positions |
| `MONEYRATIO` | 保证金占权益的比例 | margin used as a share of the equity |
| `UNITLIMIT` | 一次最多下单的手数 | most lots in one order |
| `NEXTDELIVERYDAY` | 下一个交割日 | next delivery day |
| `ISDELIVERYDAY` | 今天是不是交割日 | whether today is a delivery day |
| `MONO_SIGNAL` | 一根 K 线只出一个信号 | only one signal per bar |
| `SETSIGMAXNUM` | (N),一天最多出 N 个信号 | at most N signals a day |
| `SETDEALPERCENT` | (N),每次用可用资金的百分之 N 下单 | use N percent of the available money for each order |
| `IF` | (X,A,B),满足条件 X 取 A，否则取 B | A when the condition X holds, B otherwise |
| `EXIT` | (MSG),停止策略并记下原因。写成：条件,EXIT('原因') | stop the strategy and log the reason. Write: condition,EXIT('reason') |
| `BARSSINCE` | (COND),第一次满足条件到现在有几根 K 线 | bars since the condition first held |
| `BARSSINCEN` | (COND,N),N 根以内第一次满足条件到现在有几根 K 线 | bars since the condition first held within the last N bars |
| `DATA` | (NAME),读取外部数据 | read external data |
| `COUNTSIG` | (SIG,N),N 根以内有几个 SIG 信号，SIG 可以是 BK、SK、BP、SP、BPK、SPK、CLOSEOUT | how many SIG signals in the last N bars, SIG is BK, SK, BP, SP, BPK, SPK or CLOSEOUT |
| `ENTRYSIG_PLACE` | (N),这次持仓第 N 个开仓信号到现在有几根 K 线 | bars since the N-th entry signal of this position |
| `ENTRYSIG_PRICE` | (N),这次持仓第 N 个开仓信号的价格 | price of the N-th entry signal of this position |
| `ENTRYSIG_VOL` | (N),这次持仓第 N 个开仓信号的手数 | lots of the N-th entry signal of this position |
| `EXITSIG_PLACE` | (N),这次持仓第 N 个平仓信号到现在有几根 K 线 | bars since the N-th exit signal of this position |
| `EXITSIG_PRICE` | (N),这次持仓第 N 个平仓信号的价格 | price of the N-th exit signal of this position |
| `EXITSIG_VOL` | (N),这次持仓第 N 个平仓信号的手数 | lots of the N-th exit signal of this position |
| `REFSIG_VOL` | (SIG,N),倒数第 N 个 SIG 信号的手数，反手指令取开仓的手数 | lots of the N-th last SIG signal, for a reversal the lots opened |
| `REFSIG_PRICE` | (SIG,N),倒数第 N 个 SIG 信号的价格 | price of the N-th last SIG signal |
| `REFSIG_PLACE` | (SIG,N),倒数第 N 个 SIG 信号到现在有几根 K 线 | bars since the N-th last SIG signal |
| `CONTRACT` | 当前合约的名称 | name of the current contract |
| `CLOSEMINUTE` | 离收盘还有几分钟 | minutes until the market closes |
| `ACCOUNTMONEY` | 账户的可用资金 | available money of the account |
| `ACCOUNTMONEYTOT` | 账户的总权益 | total equity of the account |
| `DAYBARPOS` | 这根 K 线是当天第几根 | the position of this bar within its day |
| `BAMBOOLINE` | 画竹节线 | draw a bamboo line |
