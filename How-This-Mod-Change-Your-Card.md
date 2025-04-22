**请注意,此节的部分目前为dev分支内容**

# 为什么wiki有这个部分
我们怀疑在此节的内容极有可能导致无法预测的兼容性问题, 而问题发生的可能性恐怕仅仅比使用SpirePatch覆盖游戏底层逻辑导致的问题的发生概率小一点. 因此, 虽然目前没有已知的兼容性问题, 但此部分内容对于未来可能的冲突的修复大有帮助.  
此部分包括`AbstractPlayerPatch`, `QuizRelic`和`QuizScreen`多个模块的关联操作, 因此存在冗余操作和潜在问题的情况是很有可能的.  

# 逻辑流程
当玩家使用某张卡牌的时候, 最终将调用AbstractPlayer.useCard方法. 此方法将在重新计算卡牌数据后调用卡牌本身的use方法, 因此, 我们实际上是需要在按照游戏计算卡牌实际数据(例如使攻击根据玩家的力量层数增加)后, 根据玩家测验的得分额外调整卡牌的三大数据. 由于额外的调整仅在卡牌即将打出时触发, 因此玩家在其他任何时候看到的卡牌数据是不受得分影响的, 这就保证了得分的时效性.  
不过, 此时另一个问题是, 我们必须等待玩家的测验完成. 然而, STS并没有阻断某个函数的方法, 所以如果我们仅仅在调用useCard方法的开头触发测验, 实际的顺序并不满足需求:
```mermaid
graph LR
  玩家打出卡牌 --> 卡牌被使用;
  卡牌被使用 --useCard方法结束--> 触发测验;
  触发测验--> 测验结束;
```
很明显, 问题在于STS必须在useCard方法结束后才能调用触发测验的相关方法. 因此, 如果玩家需要接受一个测验, 我们的补丁通过SpireReturn在useCard的方法开头结束此方法来主动提前测验. 在此过程中, 除了向玩家遗物中第一个QuizRelic发送测验请求之外, AbstractPlayerPatch还会记录此次useCard方法的参数.  
  
当玩家完成测验后, 数据将从QuizScreen发送至QuizRelic, 此时QuizRelic将根据AbstractPlayerPatch的记录数据主动调用一次useCard方法. 由于此次调用QuizRelic拥有测验数据, AbstractPlayerPatch不会中断测验, 而是在调用卡牌的use方法前向QuizRelic发送修改卡牌参数的请求, QuizRelic会根据记录的分数修改卡牌参数. 随后, AbstractPlayerPatch和QuizRelic清除数据以待下次玩家打出卡牌.  
```mermaid
sequenceDiagram
AbstractPlayer -->> AbstractPlayerPatch: useCard
AbstractPlayerPatch -->> AbstractPlayerPatch: (no data) save useCard data
AbstractPlayerPatch ->> QuizRelic: msg: need a quiz
AbstractPlayerPatch ->> AbstractPlayer: stop useCard
QuizRelic ->> QuizScreen: build & send quiz data
QuizScreen ->> QuizScreen: waiting for ans
QuizScreen ->> QuizRelic: score & other data
AbstractPlayerPatch -->> QuizRelic: (passive) offer data
QuizRelic ->> AbstractPlayer: trigger useCard
AbstractPlayer -->> AbstractPlayerPatch: useCard
AbstractPlayerPatch ->> QuizRelic: (with data): send card to change
AbstractPlayerPatch -->> AbstractPlayerPatch: clear data
QuizRelic -->> AbstractPlayer: changed card
QuizRelic -->> QuizRelic: clear data
AbstractPlayer ->> AbstractPlayer: use the changed card
```