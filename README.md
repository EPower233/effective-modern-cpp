# Effective Modern C++

[在线阅读](https://epower233.github.io/effective-modern-cpp/) · [中文目录](https://epower233.github.io/effective-modern-cpp/zh/) · [English contents](https://epower233.github.io/effective-modern-cpp/en/) · [EPower 的计算机书架](https://github.com/EPower233/EPower-Books)

Scott Meyers 著，高博译。全书围绕 C++11 和 C++14 展开，共 42 个条款，讨论类型推导、智能指针、移动语义、lambda 表达式和并发。可从[译者序](https://epower233.github.io/effective-modern-cpp/zh/translator.html)与[绪论](https://epower233.github.io/effective-modern-cpp/zh/introduction.html)了解全书用语，也可按[英文索引](https://epower233.github.io/effective-modern-cpp/en/index-of-terms.html)查找概念。

## 按主题选读

| 条款 | 中文 | English |
| ---: | --- | --- |
| 1 | [模板类型推导](https://epower233.github.io/effective-modern-cpp/zh/item-01.html) | [Item 1](https://epower233.github.io/effective-modern-cpp/en/item-01.html) |
| 8 | [优先使用 nullptr](https://epower233.github.io/effective-modern-cpp/zh/item-08.html) | [Item 8](https://epower233.github.io/effective-modern-cpp/en/item-08.html) |
| 25 | [std::move 与 std::forward](https://epower233.github.io/effective-modern-cpp/zh/item-25.html) | [Item 25](https://epower233.github.io/effective-modern-cpp/en/item-25.html) |
| 31 | [避免默认捕获模式](https://epower233.github.io/effective-modern-cpp/zh/item-31.html) | [Item 31](https://epower233.github.io/effective-modern-cpp/en/item-31.html) |

## 版本与示例代码

英文版版权页注明 © 2015 Scott Meyers，简体中文版由中国电力出版社于 2018 年出版。示例代码的使用范围及署名格式见[出版商声明](https://epower233.github.io/effective-modern-cpp/zh/publisher-statement.html)和[英文原文](https://epower233.github.io/effective-modern-cpp/en/publisher.html)。

[中文版权与出版信息](https://epower233.github.io/effective-modern-cpp/zh/copyright.html) · [英文版权页](https://epower233.github.io/effective-modern-cpp/en/title-page.html) · [致谢](https://epower233.github.io/effective-modern-cpp/zh/acknowledgments.html)

## 阅读与检索

有两种语言的章节可选“中文”“English”或“中英对照”。对照时，宽屏左右并排，窄屏上下排列，两种语言随页面一起滚动。

按 `Ctrl+K`、`⌘K` 或 `/` 搜索全书。打开 **Aa** 可调字号、行距和纸色，也可打开“单页与打印版”。用“书签与笔记”标记段落，回到首页可继续阅读。进度、书签和笔记保存在当前浏览器。

## 同系列

[Effective C++](https://epower233.github.io/effective-cpp/) · [More Effective C++](https://epower233.github.io/more-effective-cpp/) · [Effective STL](https://epower233.github.io/effective-stl/)

## 本地预览

在仓库根目录使用 Node.js 22，以下命令适用于 Bash。

```sh
npm ci
export PAGES_BASE_PATH=/effective-modern-cpp/
npm run build
npm run preview
```

打开终端显示的预览地址。若从网站根路径提供内容，将 `PAGES_BASE_PATH` 设为 `/`。
