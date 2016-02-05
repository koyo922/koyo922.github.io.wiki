<style>
.koyo-li {
	margin-top: 2em;
}
</style>

## 目录

* TOC

## 动机
1. 整理自己的技术经验（每次搭建/配置/调试都很费劲，总结一下方便以后看）
2. 提供一个让自己坚持使用Github的理由

## 步骤

##### 1) 在本机上安装Jekyll（顺便鄙视一下某社比 **GFW** 还要变态的网络代理）

``` bash
sudo gem install -n /usr/local/bin --http-proxy=http://proxy.xxx.co.jp:8080 jekyll
echo "here"
```

1. 可能不需要sudo
2. Mac OSX EI Caption (10.11.2)以上版本引入了“rootless”的概念，禁止对一部分系统目录的读写（即使sudo也不行）；可以禁用该属性或者通过`-n /usr/local/bin`的方法来将软件安装到非关键区域[^non-critical]
3. 如果公司的网络要走http代理的话，记得加上`--http-proxy`选项

##### 2) 从<http://jekyllthemes.org>上clone一个自己喜欢的Jekyll模板并*重命名*

~~~
cd ~/learn/
git clone git@github.com:streetturtle/jekyll-clean-dark.git koyo922.github.io
~~~
这篇博客写完之后，我又换了一个更好看/更符合中文习惯的模板  
来自于黄玄的Github <https://github.com/Huxpro/huxblog-boilerplate>

