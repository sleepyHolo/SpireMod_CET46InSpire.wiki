# BaseMod 控制台命令
**此部分仅于dev分支**
## quiz
> quiz [relic] [lexicon] [id]

用于立即触发指定测验, 仅能在某局游戏中使用.  
relic 用于指定目标遗物, 默认为 rnd (随机遗物), 可略.  
lexicon 用于指定目标词库, 默认为 rnd (随机词库), 可略. 注意当relic为rnd时lexicon**必须**为rnd(或忽略).  
id 用于指定单词序列, 不能超出目标词库的单词范围. **当且仅当**此参数忽略时为随机单词. 注意当relic或lexicon为rnd时此参数**必须**忽略.  
  
另外, 此命令的触发遗物为`RelicLibrary`的对应遗物, 因此对玩家游戏进程没有任何影响.  