Welcome to the CoreProtectSkAddon wiki!

# Type 类型
## COResult
数组数据，使用循环 loop-index
 
# Expression 表达式

## [co] perform lookup
```
[co] perform lookup " +
                        "[in %-timespan%] " +
                        "[with restrict user[s] %-strings%] " +
                        "[with exclude user[s] %-strings%] " +
                        "[with restrict block[s] %-objects%] " +
                        "[with exclude block[s] %-objects%] " +
                        "[with action[s] %-integers%] " +
                        "in %integer% " +
                        "of %location%"
```

## 写入聊天日志
```
[co] log %player%('[s] chat| chat[ted]) %string%
```

例子：
```
set {_r} to co log player's chat r8r8r8
```

## 写入放置日志
```
[co] log %string%('[s] placement| place[d]) %material% with %blockdata% (of|at) %location%")
```

例子：
```
set {_r} to co log
```

## 解析结果 从lookpup中获得的数组不能直接被读取，需要通过下面的表达式获得结果

### action id
```
[the] action[ ]id of %coresult%"
```

### 
```
[the] action[ ]string of %coresult%
```