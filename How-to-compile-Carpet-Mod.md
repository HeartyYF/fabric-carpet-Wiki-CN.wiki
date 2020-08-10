# 如何从源码编译 Fabric Carpet .jar 文件

紧随潮流，快人一步。（我更建议你等正式版发布。）

1) clone 你想编译的 branch 到你电脑上。比如，你想编译 1.15.2 的话，那是我们的 master branch，如果是最新的 1.16 版本的话，到 1.16 branch，点 code -> download zip 就行。你会用 git 的话更好。
2) 解压。
3) 在解压了所有文件的目录下执行 `gradlew remapJar` 。
4) 生成地 .jar 文件应该在 `fabric-carpet\build\libs` 目录下。其中有两个文件：
![image](https://i.imgur.com/lFne1mI.png)
5) 把没有 -dev 后缀的那个复制到你的 mods 文件夹里，希望它管用吧。