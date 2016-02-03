<h1>
<a id="user-content-集成开发环境" class="anchor" href="#%E9%9B%86%E6%88%90%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>集成开发环境</h1>

<p>xcode开发SRS，参考：<a href="https://github.com/simple-rtmp-server/srs/issues/155#issuecomment-77995950">SRS for osx</a>.</p>

<p>windows/linux下开发srs的IDE：<a href="http://blog.csdn.net/win_lin/article/details/39579799">http://blog.csdn.net/win_lin/article/details/39579799</a></p>

<p>我也比较过其他的IDE，可以参考：<a href="http://blog.csdn.net/win_lin/article/details/8142981">开源日志：关于IDE/源代码编辑</a></p>

<h2>
<a id="user-content-qtcreator" class="anchor" href="#qtcreator" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>QtCreator</h2>

<p>SRS添加了QT的配置文件，使用QT打开<code>simple-rtmp-server/trunk/src/qt/srs/srs-qt.pro</code>即可。</p>

<h2>
<a id="user-content-jetbrains" class="anchor" href="#jetbrains" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>JetBrains</h2>

<p>JetBrains终于放出来c++的IDE了。目前是60天的预览版，下载：<a href="http://www.jetbrains.com/clion/">http://www.jetbrains.com/clion/</a></p>

<p>CLion的主要亮点：</p>

<ol>
<li>windows下linux程序的IDE。别纠缠vs是不是王中之王，用vs打开srs代码错误就一坨一坨的，没法正常使用。</li>
<li>可以忽略编译，当作编辑器使用。windows下的linux代码无法编译过，mingw有时也不好使，但是CLion可以当作编辑器使用。</li>
<li>支持基本功能：函数跳转，类跳转，头文件跳转，hpp和cpp直接跳转，智能提示，没用的宏定义的提示。</li>
<li>支持FindUsage：函数或者类在什么地方使用了，这个功能对于代码阅读和修改很有用。</li>
<li>支持Refactor：Rename，Extract，Move，ChangeSignature，PullMemberUp/Down众多减少苦力的功能。</li>
<li>还有个牛逼的东西，选中后按CTRL+F，自动高亮。这个是非常非常常用的功能，比notepad++好。upp就是没有这个愁死我了。</li>
<li>InspectCode，代码检查，分析代码潜在的问题，譬如我检查srs有：一千个拼写问题，没有用到的代码2百行，类型检查1百个，声明问题2个。
术业有专攻，JetBrains的IDE做得非常之用心，只要CLion出来，我就果断抛弃upp。</li>
</ol>

<p>使用方法：OpenProject，选择srs的trunk目录下的CMakeLists.txt，点OK即可。</p>

<p>linux版的，在centos下也挺好用，需要下载cmake2.8：<a href="http://www.cmake.org/files/v2.8/cmake-2.8.12.2.tar.gz">http://www.cmake.org/files/v2.8/cmake-2.8.12.2.tar.gz</a>和gdb：<a href="http://ftp.gnu.org/gnu/gdb/gdb-7.7.tar.gz">http://ftp.gnu.org/gnu/gdb/gdb-7.7.tar.gz</a>，然后指定toolchain为：/usr/local/bin/cmake和/usr/local/bin/gdb，因为centos6默认的cmake和gdb都太老了。</p>

<p>另外，还需要java虚拟机，可以下载jdk7之类：jdk-7u45-linux-x64.tar.gz，然后编辑环境脚本：<code>sudo vi /etc/profile</code>，在文件尾部加入：</p>

<pre><code># winlin
JAVA_HOME=/usr/local/jdk1.7.0_45
PATH=$PATH:$JAVA_HOME/bin
CLASSPATH=.:$JAVA_HOME/bin/dt.jar:$JAVA_HOME/lib/tools.jar
export JAVA_HOME
export PATH
export CLASSPATH
</code></pre>

<p>假设jdk7解压在/usr/local/jdk1.7.0_45的话。解压clion后，执行bin/clion.sh脚本即可，在centos图形界面下执行。</p>

<h2>
<a id="user-content-upp开发srs" class="anchor" href="#upp%E5%BC%80%E5%8F%91srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>UPP开发SRS</h2>

<p>SRS使用UPP的开发，好处是：</p>

<ul>
<li>只需要一个配置文件，不会在源码生成乱七八糟的文件。像vs之类就讨厌这个。</li>
<li>不编译，只用来编辑代码，因为windows下面编译过不了。在linux编译和调试。</li>
<li>hpp和cpp之间跳转方便，可以方便的在类成员函数和实现之间跳转。</li>
<li>解析宏定义，类定义和函数，模板函数等等，解析都正确，不像SourceInsight解析不对。</li>
</ul>

<p>下面讲讲使用过程：</p>

<p><strong>第一步，下载和安装upp</strong></p>

<p><a href="http://sourceforge.net/project/downloading.php?group_id=93970&amp;filename=upp-win32-5485.exe">http://sourceforge.net/project/downloading.php?group_id=93970&amp;filename=upp-win32-5485.exe</a></p>

<p><strong>第二步，打开UPP后，新建assembly</strong></p>

<p><img src="https://camo.githubusercontent.com/35c9ffc4d48e275dd0f3cdab0c259ca73f579f17/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7570702f3030312e6e65772e617373656d626c792e706e67" alt="新建assembly" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/upp/001.new.assembly.png"></p>

<p><strong>第三步，导入srs</strong></p>

<p><img src="https://camo.githubusercontent.com/f5593b762e8a77c214a9724666f39dc592e9712f/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7570702f3030322e73657475702e617373656d626c792e706e67" alt="导入srs" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/upp/002.setup.assembly.png"></p>

<p><img src="https://camo.githubusercontent.com/fe8b4d1f0838d0e9f1d5717287dadd88c6c1e33e/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7570702f3030332e6f70656e2e617373656d626c792e706e67" alt="导入srs" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/upp/003.open.assembly.png"></p>

<p><strong>OK</strong></p>

<p><img src="https://camo.githubusercontent.com/0dc0b0ee06ede05c38293db254ca0ce42f776ed6/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7570702f3030342e6f6b2e706e67" alt="导入srs" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/upp/004.ok.png"></p>

<p><strong>设置智能补全键，按CTRL+J出现说明</strong>4</p>

<p>默认的智能补全键是CTRL+空格键，这个组合键实际上用来切换输入法。</p>

<p>打开 Setup=&gt;Keyboard shortcuts=&gt;Ide，找到Assist并设置（在最后），设置如下图：</p>

<p><img src="https://camo.githubusercontent.com/6de763c016f86fd2dd5e5088a23e5bf00dc2c666/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7570702f3030352e6173736973742e73686f7274637574732e706e67" alt="智能补全键" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/upp/005.assist.shortcuts.png"></p>

<p>注意：记得把Navigate的快件键改为CTRL+F1（CTRL+J，在前面点位置），否则Assist的新快捷键不会生效。</p>

<p>非常简单！</p>