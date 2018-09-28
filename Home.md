Welcome to the p3c wiki!

## 手动构建
### pmd 项目 打Jar 包
0. pmd 项目， maven 构建
1. 点击task里的 clean命令, package 命令，会在target文件下打出 jar包，直接使用
2. install 命令，install 到 .m2 文件下

### idea Plugin 构建
0. gradle 项目，kotlin 语言
1. ./gradlew clean buildDependents build， /build/distributions文件下