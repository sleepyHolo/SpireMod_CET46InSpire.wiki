# 添加词库
由于此模组不支持类似basemod的使用反射等实现的自定义要素的添加,因此添加词库最好修改源码,随后再重新构建模组.当然,您也可以尝试使用SpirePatch进行修补,但此方法的可行性未经验证.  
# 词库格式
要为模组添加新词库,需要UIString格式的json词库文件.  
词库须包含一个info数据,其TEXT[0]为此词库的单词总数.以下为CET4的info数据:
```json
"CET46:CET4_info": {
    "TEXT": [
        "4028"
    ]
}
```
请尽量避免键名称冲突,这可能导致词库缩水或由于ArrayList范围过大导致的游戏崩溃.  
余下数据是具体的单词数据,其键使用`f"{词库前缀}{id}"`. id为0至词库单词总数-1,词库前缀可随意规定,请同样小心名称冲突(虽然这里的冲突理论上不会导致游戏崩溃).TEXT[0]是单词本身,而余下是此单词的释义.释义不允许不存在,否则会导致游戏崩溃.作为一个例子:
```json
"CET46:CET4_3": {
    "TEXT": [
        "above",
        "prep. 在…上面; \n超过; 大于; 不至于",
        "adv. 在上面; \n超过; 更大; 上文",
        "adj. 上述的"
    ]
}
```
换行使用'\n'而非STS通常的' NL '.建议每行宽度16字符,不超过两行,否则将超出button大小.  
# 添加遗物
遗物部分直接继承CETRelic,实现所有遗物基础的`getUpdatedDescription`和`makeCopy`即可.惯例在玩家打出卡牌时触发测验.  
```java
@Override
public void onPlayCard(AbstractCard card, AbstractMonster m) {
    // line 286 in GameActionManager
    flash();
    this.addToTop(new RelicAboveCreatureAction(AbstractDungeon.player, this));
    this.addToTop(new CET4QuizAction());
}
```
Action见后.  
遗物使用的图片可以在ImageElements类的`initialize`方法通过`ImageMaster.loadImage`添加,也可以在创建时直接load(即不额外注册).  
# 添加行为
测验行为继承QuizAction即可.  
```java
public class CET6QuizAction  extends QuizAction {
    private static final String LEXICON;
    private static final String VOCABULARY_ID;
    private static final int VOCABULARY_SIZE;

    public CET6QuizAction() {
        super(LEXICON, VOCABULARY_ID, VOCABULARY_SIZE);
    }

    static {
        LEXICON = "CET6";
        VOCABULARY_ID = "CET46:CET6_";
        // do not use:
        // VOCABULARY_SIZE = Integer.parseInt(CardCrawlGame.languagePack.getUIString("CET46:CET6_info").TEXT[0]);
        VOCABULARY_SIZE = CET46Settings.VOCABULARY_SIZE 
    }
}
```
LEXICON是单词所属的词库,即在界面显示的词库.  
VOCABULARY_ID是json使用的词库前缀,必须保证`f"{VOCABULARY_ID}{intId}"`能够组合成合法的UIString键.  
VOCABULARY_SIZE是词库大小.请注意应该检查是否所使用的字段对应的json文件存在,故推荐在CET46Settings中定义并仅在此处调用.参见v0.4.1的崩溃情况.  
# 更新配置
需要在CET46Panel中配置是否启用新遗物的键.参见[BaseMod-Mod Config and Panel](https://github.com/daviscook477/BaseMod/wiki/Mod-Config-and-Panel).  
以CET6为例,其对应属性是loadCET6.
对于所有应该重新启动游戏才能够更新的设置,需要额外在CET46Settings内配置.  
```java
public class CET46Settings {
    // ..
    public static boolean CET6Available = true;
    public static void init() {
        // ..
        CET46Settings.CET6Available = CET46Panel.loadCET6;
    }
}
```
对于注册遗物和加载字符串,应检查CET46Panel中的属性:
```java
//CET46Initializer.java
    public void receiveEditRelics() {
        // ..
        if (CET46Panel.loadCET6) {
            BaseMod.addRelic(new BookOfCET6(), RelicType.SHARED);
            UnlockTracker.markRelicAsSeen(BookOfCET6.ID);
        }
    }

    public void loadVocabulary() {
        // ..
        if (CET46Panel.loadCET4 || CET46Panel.loadCET6) {
            BaseMod.loadCustomStringsFile(UIStrings.class, "CET46Resource/vocabulary/CET4.json");
        }
        if (CET46Panel.loadCET6) {
            BaseMod.loadCustomStringsFile(UIStrings.class, "CET46Resource/vocabulary/CET6.json");
        }
    }
```
需要避免在游戏中遇到未加载的字段,因此即使玩家设置四级词汇出现率为0也应该加载四级词汇(由于四级词汇出现率可以在游戏进行中调整而不必重启游戏).  
对于在游戏过程中判定是否启用某个遗物,则应该检查CET46Settings中的属性.这是基于这样的逻辑:首先,CET46Panel的属性可以在游戏中调整,因此对于需要词库的处理,检查这里的字段是不安全的,这时必须检查CET46Settings的相应属性.但是,由于CET46Settings在`receivePostInitialize`方法中初始化,故在模组加载中的属性检查将永远返回默认值.这导致初始化时需要检定的字段是CET46Panel的属性.  
# 更新事件选项
首先,在CallOfCETEvent.BookEnum中加入表征新书的字段(叫什么名字都行,反正不靠名字来检查).  
随后,在`checkBookAvailable`方法的switch中增加相应书的启用检定,例如:
```java
public static boolean checkBookAvailable(BookEnum b) {
    switch (b) {
        case CET4:
            return CET46Settings.CET4Available;  // 返回CET46Settings中的检查属性
        // ..
    }
    // ..
}
```
在`getBookOption`方法的switch增加相应书的事件选项字符串:  
```java
// ..
case CET4:
    return eventStrings.OPTIONS[4];
```
当然,你需要确保字符串存在.  
在`getBookRelic`方法的switch增加相应书的事件选择后获得的遗物:  
```java
case CET4:
    return RelicLibrary.getRelic(BookOfCET4.ID).makeCopy();
```
# 完结撒花
你成功增加了一个词库!  
<small>(就是这样,应该吧,希望我没有忘记什么(小声bb))</small>