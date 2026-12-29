---
layout: doc
title: "Effective Modern C++"
pageClass: book-frontispiece
sidebar: false
aside: false
outline: false
prev: false
next: false
comment: false
---

<div class="book-folio">
<header class="folio-title">
<figure id="book-cover" class="folio-cover">

![Effective Modern C++ 中文版封面](/figures/effective-modern-cpp/zh/cover.jpg)

</figure>
<div class="folio-byline">
<span class="folio-edition">中英双语</span>
<h1 lang="en">Effective Modern C++</h1>
<p>C++11 与 C++14 · 42 个条款</p>
<span class="folio-author" lang="en">Scott Meyers</span>
</div>
<div class="folio-actions">

[从第 1 条读起](zh/item-01.md) [Start with Item 1](en/item-01.md)

</div>
<div id="book-resume"></div>
</header>
<nav id="book-contents" class="folio-index" aria-label="全书目录">
<div class="folio-head">
<h2>全书目录</h2>

[中文目录](zh/index.md) [English contents](en/index.md)

</div>
<div class="folio-entry">
<div class="chapter-pair"><span>01</span><a href="./zh/chapter-01.html">型别推导</a><a lang="en" href="./en/chapter-01.html">Deducing Types</a></div>
<details>
<summary aria-label="第 01 章，条款 1 至 4">条款 1–4</summary>
<div class="item-pair"><span>01</span><a href="./zh/item-01.html">理解模板型别推导</a><a lang="en" href="./en/item-01.html">Understand template type deduction&#46;</a></div>
<div class="item-pair"><span>02</span><a href="./zh/item-02.html">理解 auto 型别推导</a><a lang="en" href="./en/item-02.html">Understand auto type deduction&#46;</a></div>
<div class="item-pair"><span>03</span><a href="./zh/item-03.html">理解 decltype</a><a lang="en" href="./en/item-03.html">Understand decltype&#46;</a></div>
<div class="item-pair"><span>04</span><a href="./zh/item-04.html">掌握查看型别推导结果的方法</a><a lang="en" href="./en/item-04.html">Know how to view deduced types&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>02</span><a href="./zh/chapter-02.html">auto</a><a lang="en" href="./en/chapter-02.html">auto</a></div>
<details>
<summary aria-label="第 02 章，条款 5 至 6">条款 5–6</summary>
<div class="item-pair"><span>05</span><a href="./zh/item-05.html">优先选用 auto，而非显式型别声明</a><a lang="en" href="./en/item-05.html">Prefer auto to explicit type declarations&#46;</a></div>
<div class="item-pair"><span>06</span><a href="./zh/item-06.html">当 auto 推导的型别不符合要求时，使用带显式型别的初始化物习惯用法</a><a lang="en" href="./en/item-06.html">Use the explicitly typed initializer idiom when auto deduces undesired types&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>03</span><a href="./zh/chapter-03.html">转向现代 C++</a><a lang="en" href="./en/chapter-03.html">Moving to Modern C++</a></div>
<details>
<summary aria-label="第 03 章，条款 7 至 17">条款 7–17</summary>
<div class="item-pair"><span>07</span><a href="./zh/item-07.html">在创建对象时注意区分 &#40;&#41; 和 &#123;&#125;</a><a lang="en" href="./en/item-07.html">Distinguish between &#40;&#41; and &#123;&#125; when creating objects&#46;</a></div>
<div class="item-pair"><span>08</span><a href="./zh/item-08.html">优先选用 nullptr，而非 0 或 NULL</a><a lang="en" href="./en/item-08.html">Prefer nullptr to 0 and NULL&#46;</a></div>
<div class="item-pair"><span>09</span><a href="./zh/item-09.html">优先选用别名声明，而非 typedef</a><a lang="en" href="./en/item-09.html">Prefer alias declarations to typedefs&#46;</a></div>
<div class="item-pair"><span>10</span><a href="./zh/item-10.html">优先选用限定作用域的枚举型别，而非不限作用域的枚举型别</a><a lang="en" href="./en/item-10.html">Prefer scoped enums to unscoped enums&#46;</a></div>
<div class="item-pair"><span>11</span><a href="./zh/item-11.html">优先选用删除函数，而非 private 未定义函数</a><a lang="en" href="./en/item-11.html">Prefer deleted functions to private undefined ones&#46;</a></div>
<div class="item-pair"><span>12</span><a href="./zh/item-12.html">为意在改写的函数添加 override 声明</a><a lang="en" href="./en/item-12.html">Declare overriding functions override&#46;</a></div>
<div class="item-pair"><span>13</span><a href="./zh/item-13.html">优先选用 const&#95;iterator，而非 iterator</a><a lang="en" href="./en/item-13.html">Prefer const&#95;iterators to iterators&#46;</a></div>
<div class="item-pair"><span>14</span><a href="./zh/item-14.html">只要函数不会发射异常，就为其加上 noexcept 声明</a><a lang="en" href="./en/item-14.html">Declare functions noexcept if they won’t emit exceptions&#46;</a></div>
<div class="item-pair"><span>15</span><a href="./zh/item-15.html">只要有可能使用 constexpr，就使用它</a><a lang="en" href="./en/item-15.html">Use constexpr whenever possible&#46;</a></div>
<div class="item-pair"><span>16</span><a href="./zh/item-16.html">保证 const 成员函数的线程安全性</a><a lang="en" href="./en/item-16.html">Make const member functions thread safe&#46;</a></div>
<div class="item-pair"><span>17</span><a href="./zh/item-17.html">理解特殊成员函数的生成机制</a><a lang="en" href="./en/item-17.html">Understand special member function generation&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>04</span><a href="./zh/chapter-04.html">智能指针</a><a lang="en" href="./en/chapter-04.html">Smart Pointers</a></div>
<details>
<summary aria-label="第 04 章，条款 18 至 22">条款 18–22</summary>
<div class="item-pair"><span>18</span><a href="./zh/item-18.html">使用 std&#58;&#58;unique&#95;ptr 管理具备专属所有权的资源</a><a lang="en" href="./en/item-18.html">Use std&#58;&#58;unique&#95;ptr for exclusive&#45;ownership resource management&#46;</a></div>
<div class="item-pair"><span>19</span><a href="./zh/item-19.html">使用 std&#58;&#58;shared&#95;ptr 管理具备共享所有权的资源</a><a lang="en" href="./en/item-19.html">Use std&#58;&#58;shared&#95;ptr for shared&#45;ownership resource management&#46;</a></div>
<div class="item-pair"><span>20</span><a href="./zh/item-20.html">对于类似 std&#58;&#58;shared&#95;ptr 但有可能空悬的指针使用 std&#58;&#58;weak&#95;ptr</a><a lang="en" href="./en/item-20.html">Use std&#58;&#58;weak&#95;ptr for std&#58;&#58;shared&#95;ptr&#45;like pointers that can dangle&#46;</a></div>
<div class="item-pair"><span>21</span><a href="./zh/item-21.html">优先选用 std&#58;&#58;make&#95;unique 和 std&#58;&#58;make&#95;shared，而非直接使用 new</a><a lang="en" href="./en/item-21.html">Prefer std&#58;&#58;make&#95;unique and std&#58;&#58;make&#95;shared to direct use of new&#46;</a></div>
<div class="item-pair"><span>22</span><a href="./zh/item-22.html">使用 Pimpl 习惯用法时，将特殊成员函数的定义放到实现文件中</a><a lang="en" href="./en/item-22.html">When using the Pimpl Idiom&#44; define special member functions in the implementation file&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>05</span><a href="./zh/chapter-05.html">右值引用、移动语义和完美转发</a><a lang="en" href="./en/chapter-05.html">Rvalue References, Move Semantics, and Perfect Forwarding</a></div>
<details>
<summary aria-label="第 05 章，条款 23 至 30">条款 23–30</summary>
<div class="item-pair"><span>23</span><a href="./zh/item-23.html">理解 std&#58;&#58;move 和 std&#58;&#58;forward</a><a lang="en" href="./en/item-23.html">Understand std&#58;&#58;move and std&#58;&#58;forward&#46;</a></div>
<div class="item-pair"><span>24</span><a href="./zh/item-24.html">区分万能引用和右值引用</a><a lang="en" href="./en/item-24.html">Distinguish universal references from rvalue references&#46;</a></div>
<div class="item-pair"><span>25</span><a href="./zh/item-25.html">针对右值引用实施 std&#58;&#58;move，针对万能引用实施 std&#58;&#58;forward</a><a lang="en" href="./en/item-25.html">Use std&#58;&#58;move on rvalue references&#44; std&#58;&#58;forward on universal references&#46;</a></div>
<div class="item-pair"><span>26</span><a href="./zh/item-26.html">避免依万能引用型别进行重载</a><a lang="en" href="./en/item-26.html">Avoid overloading on universal references&#46;</a></div>
<div class="item-pair"><span>27</span><a href="./zh/item-27.html">熟悉依万能引用型别进行重载的替代方案</a><a lang="en" href="./en/item-27.html">Familiarize yourself with alternatives to overloading on universal references&#46;</a></div>
<div class="item-pair"><span>28</span><a href="./zh/item-28.html">理解引用折叠</a><a lang="en" href="./en/item-28.html">Understand reference collapsing&#46;</a></div>
<div class="item-pair"><span>29</span><a href="./zh/item-29.html">假定移动操作不存在、成本高、未使用</a><a lang="en" href="./en/item-29.html">Assume that move operations are not present&#44; not cheap&#44; and not used&#46;</a></div>
<div class="item-pair"><span>30</span><a href="./zh/item-30.html">熟悉完美转发的失败情形</a><a lang="en" href="./en/item-30.html">Familiarize yourself with perfect forwarding failure cases&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>06</span><a href="./zh/chapter-06.html">lambda 表达式</a><a lang="en" href="./en/chapter-06.html">Lambda Expressions</a></div>
<details>
<summary aria-label="第 06 章，条款 31 至 34">条款 31–34</summary>
<div class="item-pair"><span>31</span><a href="./zh/item-31.html">避免默认捕获模式</a><a lang="en" href="./en/item-31.html">Avoid default capture modes&#46;</a></div>
<div class="item-pair"><span>32</span><a href="./zh/item-32.html">使用初始化捕获将对象移入闭包</a><a lang="en" href="./en/item-32.html">Use init capture to move objects into closures&#46;</a></div>
<div class="item-pair"><span>33</span><a href="./zh/item-33.html">对 auto&#38;&#38; 型别的形参使用 decltype，以 std&#58;&#58;forward 之</a><a lang="en" href="./en/item-33.html">Use decltype on auto&#38;&#38; parameters to std&#58;&#58;forward them&#46;</a></div>
<div class="item-pair"><span>34</span><a href="./zh/item-34.html">优先选用 lambda 式，而非 std&#58;&#58;bind</a><a lang="en" href="./en/item-34.html">Prefer lambdas to std&#58;&#58;bind&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>07</span><a href="./zh/chapter-07.html">并发 API</a><a lang="en" href="./en/chapter-07.html">The Concurrency API</a></div>
<details>
<summary aria-label="第 07 章，条款 35 至 40">条款 35–40</summary>
<div class="item-pair"><span>35</span><a href="./zh/item-35.html">优先选用基于任务而非基于线程的程序设计</a><a lang="en" href="./en/item-35.html">Prefer task&#45;based programming to thread&#45;based&#46;</a></div>
<div class="item-pair"><span>36</span><a href="./zh/item-36.html">如果异步是必要的，则指定 std&#58;&#58;launch&#58;&#58;async</a><a lang="en" href="./en/item-36.html">Specify std&#58;&#58;launch&#58;&#58;async if asynchronicity is essential&#46;</a></div>
<div class="item-pair"><span>37</span><a href="./zh/item-37.html">使 std&#58;&#58;thread 型别对象在所有路径皆不可联结</a><a lang="en" href="./en/item-37.html">Make std&#58;&#58;threads unjoinable on all paths&#46;</a></div>
<div class="item-pair"><span>38</span><a href="./zh/item-38.html">对变化多端的线程句柄析构函数行为保持关注</a><a lang="en" href="./en/item-38.html">Be aware of varying thread handle destructor behavior&#46;</a></div>
<div class="item-pair"><span>39</span><a href="./zh/item-39.html">考虑针对一次性事件通信使用以 void 为模板型别实参的期值</a><a lang="en" href="./en/item-39.html">Consider void futures for one&#45;shot event communication&#46;</a></div>
<div class="item-pair"><span>40</span><a href="./zh/item-40.html">对并发使用 std&#58;&#58;atomic，对特种内存使用 volatile</a><a lang="en" href="./en/item-40.html">Use std&#58;&#58;atomic for concurrency&#44; volatile for special memory&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>08</span><a href="./zh/chapter-08.html">微调</a><a lang="en" href="./en/chapter-08.html">Tweaks</a></div>
<details>
<summary aria-label="第 08 章，条款 41 至 42">条款 41–42</summary>
<div class="item-pair"><span>41</span><a href="./zh/item-41.html">针对可复制的形参，在移动成本低并且一定会被复制的前提下，考虑将其按值传递</a><a lang="en" href="./en/item-41.html">Consider pass by value for copyable parameters that are cheap to move and always copied&#46;</a></div>
<div class="item-pair"><span>42</span><a href="./zh/item-42.html">考虑置入而非插入</a><a lang="en" href="./en/item-42.html">Consider emplacement instead of insertion&#46;</a></div>
</details>
</div>
<div class="folio-refs">

[译者序](./zh/translator.md) [绪论](./zh/introduction.md) [英文索引](./en/index-of-terms.md) [作者简介（英文）](./en/about-the-author.md)

</div>
</nav>
</div>

<style src="./.vitepress/theme/frontispiece.css"></style>
