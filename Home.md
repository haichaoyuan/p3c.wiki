Welcome to the p3c wiki!

## 手动构建
### pmd 项目 打Jar 包
0. pmd 项目， maven 构建
1. 点击task里的 clean命令, package 命令，会在target文件下打出 jar包，直接使用
2. install 命令，install 到 .m2 文件下

### idea Plugin 构建
0. gradle 项目，kotlin 语言
1. ./gradlew clean buildDependents build， /build/distributions文件下

## 规则编写
### 官方PMD项目
#### pmd-bin
下载的pmd-bin-5.4.1【PMD可执行版本】
- bin
- designer.bat【界面工具，能将java源代码转化为AST（抽象语法树）】
- bgastviewer.bat【界面工具，与designer.bat功能相似】cpd.bat【用来查找重复代码的工具，命令行版】，Mac 只能使用这个，也好用
- cpdgui.bat【用来查找重复代码的工具，GUI版】
- pmd.bat【Window平台下运行PMD需要使用的文件】
- run.sh【Linux平台下运行PMD需要使用的文件】lib【该目录存放PMD运行依赖的jar包，包括第三方jar包和各种语言的模块jar包】

#### pmd-src
一些原先就有的规则，可以参考
- pmd-core【PMD的核心执行调度模块】
- pmd-java 【针对java语言的检测模块】
- src ->main
- rule 【该目录下存放已经编写好的java规则文件】
- basic【基础类规则】
- AvoidBranchingStatementAsLastInLoopRule.java【避免在循环的最后使用分支语句】
- AvoidMultipleUnaryOperatorsRule.java【避免一元运算符的多重使用】
- codesize【代码体积类规则】
- resources
- rulesets【java规则对应的xml文件】
- android.xml【PMD运行时使用该文件会调用安卓类规则进行扫描】
- basic.xml【PMD运行时使用该文件会调用基础类规则进行扫描】

注意： bat文件是window,mac 下使用sh文件，命令如下： ./run.sh bgastviewer

### 自定义规则实现思路
1. 明确想要自定义的规则
2. 列举会触发这种规则的所有不同的写法
3. 使用 designer.bat 分析所有写法的抽象语法树的特定
4. 编写规则代码捕捉这种特点
5. 创建自己的xml规则文件，内容包括规则的相关信息
6. 运行PMD 扫描错误代码，验证是否触发自定义规则

### 优先级别
priority:优先级别，从高到低依次是1-Blocker(阻塞), 2-Critical(危险), 3-Urgent(紧急), 4-important, 5-Warning；