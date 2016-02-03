<h1>
<a id="user-content-srs-for-linux-arm" class="anchor" href="#srs-for-linux-arm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS for linux-arm</h1>

<p>arm芯片上，如何使用SRS？一般arm上的硬件可以获取到h.264裸码流。有几个方案：</p>

<ul>
<li>arm推送RTMP到SRS：从arm上将h.264裸码流包装成flv流，使用<a href="v1_CN_SrsLibrtmp">srs-librtmp</a>，或者librtmp，将flv格式的包以RTMP发送到SRS。</li>
<li>arm推送h.264裸码流到SRS（目前还不支持）：可以使用自定义协议，可以不必使用RTMP这么复杂的协议，使用socket将h.264裸码流发送到SRS，SRS服务器端将裸码流打包成RTMP分发。</li>
<li>arm上运行SRS：在arm上运行SRS，使用上面两个方案将h.264裸码流推送到arm上的SRS。客户端或者RTMP边缘直接从arm上的SRS源站取RTMP流。</li>
</ul>

<h2>
<a id="user-content-why-run-srs-on-arm" class="anchor" href="#why-run-srs-on-arm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Why run SRS on ARM?</h2>

<p>ARM跑SRS主要原因：</p>

<ul>
<li>arm设备，像摄像头，比较多，譬如一万个摄像头，如果有中心服务器，都往上面推，中心服务器就完蛋了。</li>
<li>用户看摄像头时，一般需要装插件，一般摄像头只能出rtmp。所以没法用浏览器flash直接看。所以arm上跑个srs，就可以让用户直接打开。</li>
<li>arm上跑srs，每个摄像头都是服务器，相当于分布式服务器。不过都是源站。</li>
</ul>

<p>SRS在ARM上主要是源站：</p>

<ul>
<li>只需要st，ssl，提供基本的RTMP流源站即可。</li>
<li>不需要http-parser，nginx，ffmpeg，api-server，边缘，其他都不需要。</li>
<li>支持RTMP/HLS，RTMP需要ssl，HLS不需要额外的支持，只是切片成文件。</li>
</ul>

<h2>
<a id="user-content-ubuntu-cross-build-srs" class="anchor" href="#ubuntu-cross-build-srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Ubuntu Cross Build SRS</h2>

<p>srs使用的默认gcc/g++编译出来的srs无法在arm下使用，必须使用arm编译器。</p>

<p>推荐在Ubuntu12下交叉编译，Ubuntu12对交叉编译支持得比较完善。CentOS6不太好使。</p>

<p>以Ubuntu12为例，arm编译器的安装：</p>

<div class="highlight highlight-source-shell"><pre>sudo aptitude install -y gcc-arm-linux-gnueabi g++-arm-linux-gnueabi</pre></div>

<p>编译工具对比：</p>

<table>
<thead>
<tr>
<th>x86</th>
<th>armhf(v7cpu)</th>
</tr>
</thead>
<tbody>
<tr>
<td>gcc</td>
<td>arm-linux-gnueabi-gcc</td>
</tr>
<tr>
<td>g++</td>
<td>arm-linux-gnueabi-g++</td>
</tr>
<tr>
<td>ar</td>
<td>arm-linux-gnueabi-ar</td>
</tr>
<tr>
<td>as</td>
<td>arm-linux-gnueabi-as</td>
</tr>
<tr>
<td>ld</td>
<td>arm-linux-gnueabi-ld</td>
</tr>
<tr>
<td>ranlib</td>
<td>arm-linux-gnueabi-ranlib</td>
</tr>
<tr>
<td>strip</td>
<td>arm-linux-gnueabi-strip</td>
</tr>
</tbody>
</table>

<p>交叉编译SRS：</p>

<div class="highlight highlight-source-shell"><pre>./configure --with-arm-ubuntu12 <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p>其中，</p>

<ul>
<li>--with-arm-ubuntu12：必选，指定为arm编译。注意目前只支持ubuntu，CentOS的交叉环境不好搭。</li>
<li>--with-ssl：默认开启，可关闭。支持复杂握手。参考：<a href="v1_CN_RTMPHandshake">握手协议</a>
</li>
<li>--with-hls：默认开启，可关闭。支持将RTMP流切成HLS片。注意不会编译nginx，在i386/x86_64平台上srs会编译nginx用于分发。</li>
<li>--with-http-server: 默认开启，可关闭。开启<a href="v1_CN_HTTPServer">内嵌的http服务器分发hls</a>。</li>
<li>--with-http-api: 默认开启，可关闭。支持<a href="v1_CN_HTTPApi">http api</a>。</li>
<li>--with-librtmp：默认关闭，可开启。编译客户端库，arm客户端可以调用这个库将流推送到srs。</li>
</ul>

<p>编译成功后，srs即为arm上可运行：</p>

<div class="highlight highlight-source-shell"><pre>winlin@winlin-VirtualBox:<span class="pl-k">~</span>/srs$ file objs/srs
objs/srs: ELF 32-bit LSB executable, ARM, version 1 (SYSV), statically linked, 
<span class="pl-k">for</span> GNU/Linux 2.6.31, BuildID[sha1]=0xfba434cea50d6b02fd6e21ce67f01c39772c724b, 
not stripped</pre></div>

<p>备注：在x86和arm平台切换时，譬如之前是为arm编译的，现在为x86平台编译，不需要手动删除东西，直接执行configure就可以，脚本会自动判断。</p>

<p>备注：srs都是使用静态链接，不依赖st/ssl，链接.a库。</p>

<h2>
<a id="user-content-use-other-cross-build-tools" class="anchor" href="#use-other-cross-build-tools" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Use Other Cross build tools</h2>

<p>ubuntu12默认的arm交叉编译工具是arm7，如何使用自己的交叉编译工具：</p>

<ul>
<li>修改configure后编译。</li>
<li>导出环境变量，然后configure和编译。</li>
</ul>

<p><strong>第一种方法，修改configure并编译</strong>：</p>

<div class="highlight highlight-source-shell"><pre>SrsArmCC=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-gcc<span class="pl-pds">"</span></span>
SrsArmGCC=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-gcc<span class="pl-pds">"</span></span>
SrsArmCXX=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-g++<span class="pl-pds">"</span></span>
SrsArmAR=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ar<span class="pl-pds">"</span></span>
SrsArmLD=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ld<span class="pl-pds">"</span></span>
SrsArmRANDLIB=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ranlib<span class="pl-pds">"</span></span></pre></div>

<p>修改后和前面一样运行configure和make：</p>

<div class="highlight highlight-source-shell"><pre>./configure --with-arm-ubuntu12 --with-ssl --with-hls --with-librtmp <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第二种方法，导出环境变量并编译：</strong></p>

<div class="highlight highlight-source-shell"><pre><span class="pl-k">export</span> SrsArmCC=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-gcc<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
<span class="pl-k">export</span> SrsArmGCC=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-gcc<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
<span class="pl-k">export</span> SrsArmCXX=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-g++<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
<span class="pl-k">export</span> SrsArmAR=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ar<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
<span class="pl-k">export</span> SrsArmLD=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ld<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
<span class="pl-k">export</span> SrsArmRANDLIB=<span class="pl-s"><span class="pl-pds">"</span>arm-linux-gnueabi-ranlib<span class="pl-pds">"</span></span> <span class="pl-k">&amp;&amp;</span>
./configure --with-arm-ubuntu12 --with-ssl --with-hls --with-librtmp <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p>拷贝到目标机器上执行即可。</p>

<h2>
<a id="user-content-raspberrypi" class="anchor" href="#raspberrypi" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RaspberryPi</h2>

<p>可以在arm环境下直接编译，如果可以的话，譬如raspbian。</p>

<p>我个人买了个树莓派（应该是B型），在京东上买的，树莓派基本上跑起来很容易。参考：<a href="http://blog.csdn.net/win_lin/article/details/22468687">RaspberryPi</a></p>

<p>我用的是respberrypi最新的img，运行起来后发现什么都有。gcc/g++/gdb/git，应有尽有。发现release的那些包，ubuntu12下面编译出来的包是armv7的，raspberrypi是armv6的体系，所以跑不了。</p>

<p>干脆就git clone了一个srs，在pi下面直接编译，速度是慢点，但以后就快了，然打包放到release中，其他pi就不用自己编译了。</p>

<p>RaspberryPi默认推荐的系统是debian，即Raspbian。官方的源在国内很慢，推荐用东软或者清华的源：</p>

<div class="highlight highlight-source-shell"><pre>sudo cp /etc/apt/sources.list /etc/apt/sources.list.old
sudo vi /etc/apt/sources.list</pre></div>

<p>系统默认的源是：</p>

<div class="highlight highlight-source-shell"><pre>deb http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi</pre></div>

<p>可以改为下表的Source：</p>

<table>
<thead>
<tr>
<th>说明</th>
<th>Source</th>
</tr>
</thead>
<tbody>
<tr>
<td>东软</td>
<td>deb <a href="http://mirrors.neusoft.edu.cn/raspbian/raspbian">http://mirrors.neusoft.edu.cn/raspbian/raspbian</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>清华</td>
<td>deb <a href="http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/">http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>成都凝聚工作室</td>
<td>deb <a href="http://raspbian.cnssuestc.org/raspbian/">http://raspbian.cnssuestc.org/raspbian/</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>华中科大</td>
<td>deb <a href="http://mirrors.hustunique.com/raspbian/raspbian">http://mirrors.hustunique.com/raspbian/raspbian</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>中科大</td>
<td>deb <a href="http://mirrors.ustc.edu.cn/raspbian/raspbian/">http://mirrors.ustc.edu.cn/raspbian/raspbian/</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>中山大学</td>
<td>deb <a href="http://mirror.sysu.edu.cn/raspbian/">http://mirror.sysu.edu.cn/raspbian/</a> wheezy main contrib non-free rpi</td>
</tr>
<tr>
<td>新加坡大学</td>
<td>deb <a href="http://mirror.nus.edu.sg/raspbian/raspbian">http://mirror.nus.edu.sg/raspbian/raspbian</a> wheezy main contrib non-free rpi</td>
</tr>
</tbody>
</table>

<p>然后更新安装源：</p>

<div class="highlight highlight-source-shell"><pre>sudo apt-get update</pre></div>

<p>若需要在RaspberryPi下编译srs，需要：</p>

<ul>
<li>安装lsb_release，package打包需要：<code>sudo aptitude install -y lsb_release</code>
</li>
<li>安装zip，打包需要：<code>sudo aptitude install -y zip</code>
</li>
<li>编译srs：<code>./configure --pi &amp;&amp; make</code>
</li>
<li>打包srs：<code>./scripts/package.sh --pi</code>
</li>
</ul>

<p>就可以生成安装包，譬如<code>objs/SRS-RaspberryPi7-armv6l-0.9.37.zip</code>。</p>

<h2>
<a id="user-content-armel-and-armhf" class="anchor" href="#armel-and-armhf" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Armel and Armhf</h2>

<p>有时候总是碰到<code>Illegal instruction</code>，那是编译器的目标CPU太高，虚拟机的CPU太低。
参考：<a href="http://stackoverflow.com/questions/14253626/arm-cross-compiling">http://stackoverflow.com/questions/14253626/arm-cross-compiling</a></p>

<p>写一个简单的测试程序，测试编译环境：</p>

<div class="highlight highlight-source-c++"><pre><span class="pl-c">/*</span>
<span class="pl-c"> arm-linux-gnueabi-g++ -o test test.cpp -static</span>
<span class="pl-c"> arm-linux-gnueabi-strip test</span>
<span class="pl-c">*/</span>
#<span class="pl-k">include</span> <span class="pl-s"><span class="pl-pds">&lt;</span>stdio.h<span class="pl-pds">&gt;</span></span>

<span class="pl-k">int</span> <span class="pl-en">main</span>(<span class="pl-k">int</span> argc, <span class="pl-k">char</span>** argv) {
    <span class="pl-c1">printf</span>(<span class="pl-s"><span class="pl-pds">"</span>hello, arm!<span class="pl-cce">\n</span><span class="pl-pds">"</span></span>);
    <span class="pl-k">return</span> <span class="pl-c1">0</span>;
}</pre></div>

<p>编译出test后，使用工具查看目标CPU：</p>

<div class="highlight highlight-source-shell"><pre>arm-linux-gnueabi-readelf --file-header --arch-specific <span class="pl-c1">test</span>
运行结果如下：
  Machine:                           ARM
File Attributes
  Tag_CPU_name: <span class="pl-s"><span class="pl-pds">"</span>7-A<span class="pl-pds">"</span></span>
  Tag_CPU_arch: v7</pre></div>

<p>可见Ubuntu12的交叉环境是cpuv7（debian armhf），所以arm虚拟机需要是v7的。</p>

<p>若使用debian armel，cpu是v5的，信息如下：</p>

<div class="highlight highlight-source-shell"><pre>root@debian-armel:<span class="pl-k">~</span># cat /proc/cpuinfo 
Processor   <span class="pl-c1">:</span> ARM926EJ-S rev 5 (v5l)
CPU revision    <span class="pl-c1">:</span> 5</pre></div>

<p>若使用debian armhf，cpu是v7的，信息如下：</p>

<div class="highlight highlight-source-shell"><pre>root@debian-armhf:<span class="pl-k">~</span># cat /proc/cpuinfo 
Processor   <span class="pl-c1">:</span> ARMv7 Processor rev 0 (v7l)
CPU architecture: 7</pre></div>

<p>将测试程序编译后scp到arm虚拟机，可以运行：</p>

<div class="highlight highlight-source-shell"><pre>root@debian-armhf:<span class="pl-k">~</span># ./test 
hello, arm<span class="pl-k">!</span></pre></div>

<h2>
<a id="user-content-install-qemu" class="anchor" href="#install-qemu" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Install QEMU</h2>

<p>qemu可以模拟arm的环境，可以在CentOS/Ubuntu下先编译安装qemu（yum/aptitude安装的好像不全）。</p>

<p>qemu依赖于SDL（图形界面），SDL依赖于图形linux，所以最好用ubuntu桌面版和CentOS开发版，进入图形界面后安装sdl。</p>

<ul>
<li>CentOS SDL安装：<code>sudo yum install -y SDL-devel</code>
</li>
<li>Ubuntu SDL安装：<code>sudo aptitude install -y libsdl1.2-dev</code>
</li>
</ul>

<p>然后下载qemu，好像网站被墙了，所以可以用迅雷下，它的p2p网络会去找这个文件：</p>

<div class="highlight highlight-text-html-basic"><pre>http://wiki.qemu-project.org/download/qemu-1.7.0.tar.bz2</pre></div>

<p>编译和安装qemu</p>

<div class="highlight highlight-source-shell"><pre>tar xf qemu-1.7.0.tar.bz2 <span class="pl-k">&amp;&amp;</span> <span class="pl-c1">cd</span> qemu-1.7.0 <span class="pl-k">&amp;&amp;</span> ./configure <span class="pl-k">&amp;&amp;</span> make <span class="pl-k">&amp;&amp;</span> sudo make install</pre></div>

<p>qemu两个重要的工具：</p>

<div class="highlight highlight-source-shell"><pre>/usr/local/bin/qemu-img
/usr/local/bin/qemu-system-arm</pre></div>

<h2>
<a id="user-content-start-arm-vm" class="anchor" href="#start-arm-vm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Start ARM VM</h2>

<p>网络安装很慢，而且有时候安装失败。可以直接使用别人提供的已经安装好的镜像，QEMU的磁盘文件和引导镜像。</p>

<p>首先是下载编译qemu，参考前面一章。</p>

<p>下载已经安装好的镜像(armhf对应ubuntu12交叉环境），引导内核：</p>

<ul>
<li><a href="http://people.debian.org/%7Eaurel32/qemu/armhf/vmlinuz-3.2.0-4-vexpress">vmlinuz-3.2.0-4-vexpress</a></li>
<li><a href="http://people.debian.org/%7Eaurel32/qemu/armhf/initrd.img-3.2.0-4-vexpress">initrd.img-3.2.0-4-vexpress</a></li>
<li><a href="http://people.debian.org/%7Eaurel32/qemu/armhf/debian_wheezy_armhf_standard.qcow2">debian_wheezy_armhf_standard.qcow2</a></li>
</ul>

<p>下载后直接启动qemu：</p>

<div class="highlight highlight-source-shell"><pre>qemu-system-arm -M vexpress-a9 -kernel vmlinuz-3.2.0-4-vexpress \
    -initrd initrd.img-3.2.0-4-vexpress -drive if=sd,file=debian_wheezy_armhf_standard.qcow2 \
    -append <span class="pl-s"><span class="pl-pds">"</span>root=/dev/mmcblk0p2<span class="pl-pds">"</span></span></pre></div>

<p>登录信息：</p>

<ul>
<li>ROOT密码：root</li>
<li>用户名：user</li>
<li>用户密码：user</li>
</ul>

<h2>
<a id="user-content-arm-vm-network" class="anchor" href="#arm-vm-network" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ARM VM Network</h2>

<p>arm虚拟机如何对外提供服务？桥接的方式很麻烦，有一种简单的方式，就是<a href="http://en.wikibooks.org/wiki/QEMU/Networking">端口转发</a>，启动qemu时指定宿主host的端口和虚拟机的端口绑定，这样就可以访问宿主的端口来访问虚拟机了。譬如：</p>

<div class="highlight highlight-source-shell"><pre>qemu-system-arm -M vexpress-a9 -kernel vmlinuz-3.2.0-4-vexpress \
    -initrd initrd.img-3.2.0-4-vexpress -drive if=sd,file=debian_wheezy_armhf_standard.qcow2 \
    -append <span class="pl-s"><span class="pl-pds">"</span>root=/dev/mmcblk0p2<span class="pl-pds">"</span></span> \
    -redir tcp:8000::80 -redir tcp:4450::445 -redir tcp:2200::22 -redir tcp:19350::1935</pre></div>

<p>备注：注意，端口不能太小，譬如800:80就不行。</p>

<p>启动后，连接宿主的2200就可以登录到arm虚拟机。访问宿主的8000就是访问arm的80，访问19350就是访问arm的流媒体1935。445是samba端口，宿主可以将arm的共享挂载到自己的目录，对外提供共享。</p>

<p>其实，只要能开放22和服务端口（1935），就可以啦，可以通过scp拷贝文件。从宿主host拷贝文件到arm虚拟机：</p>

<div class="highlight highlight-source-shell"><pre>scp -P 2200 objs/srs root@localhost:<span class="pl-k">~</span></pre></div>

<p>输入密码就可以拷贝过去，结果如下：</p>

<div class="highlight highlight-source-shell"><pre>root@debian-armel:<span class="pl-k">~</span># uname -a
Linux debian-armel 3.2.0-4-versatile <span class="pl-c">#1 Debian 3.2.51-1 armv5tejl GNU/Linux</span>
root@debian-armel:<span class="pl-k">~</span># ls -lh
total 3.3M
-rwxr-xr-x 1 root root 3.3M Mar 15 19:01 srs
root@debian-armel:<span class="pl-k">~</span># file srs
srs: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), dynamically linked (uses shared 
libs), <span class="pl-k">for</span> GNU/Linux 2.6.24, BuildID[sha1]=0x678e75d2547bc219be05864ef6582a3a7a4ad734, 
not stripped</pre></div>

<p>若srs编译时指定arm，则可以启动，推流和观看宿主的19350，就是arm提供服务了。</p>

<h2>
<a id="user-content-the-srs-license-for-arm" class="anchor" href="#the-srs-license-for-arm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>The SRS License for ARM</h2>

<p>ARM设备大多是消费类产品，所以对于依赖的软件授权（License）很敏感，nginx-rtmp/crtmpserver都是GPL授权，
对于需要目标用户在国外的ARM设备还是SRS的MIT-License更商业友好。</p>

<p>License也是很多ARM厂商考虑SRS的原因。</p>

<h2>
<a id="user-content-debian-arm-vm" class="anchor" href="#debian-arm-vm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Debian ARM VM</h2>

<p>除了直接使用已有的镜像，还可以通过网络安装（但网络比较慢，安装过程容易出错，不推荐）。</p>

<p>创建虚拟机使用的硬盘：</p>

<div class="highlight highlight-source-shell"><pre>qemu-img create -f raw hda.img 4G</pre></div>

<p>安装方式，可以选择网络安装，下载网络安装镜像后启动。</p>

<p>网络安装，先下载内核镜像：</p>

<ul>
<li><a href="http://ftp.de.debian.org/debian/dists/stable/main/installer-armel/current/images/versatile/netboot/initrd.gz">initrd.gz</a></li>
<li><a href="http://ftp.de.debian.org/debian/dists/stable/main/installer-armel/current/images/versatile/netboot/vmlinuz-3.2.0-4-versatile">vmlinuz-3.2.0-4-versatile</a></li>
</ul>

<p>开始安装：</p>

<div class="highlight highlight-source-shell"><pre>qemu-system-arm -machine versatilepb -kernel vmlinuz-3.2.0-4-versatile \
    -hda hda.img -initrd initrd.gz -append <span class="pl-s"><span class="pl-pds">"</span>root=/dev/ram<span class="pl-pds">"</span></span> -m 256</pre></div>

<p>安装过程中，镜像源选择China或者Taiwan。</p>

<p>安装完成后，需要从hda.img硬盘中将启动映像拷贝出来，下次qemu就从它开始引导。</p>

<div class="highlight highlight-source-shell"><pre>file -s hda.img 
<span class="pl-c">#hda.img: x86 boot sector; </span>
<span class="pl-c">#    partition 1: ID=0x83, starthead 32, startsector 2048, 7936000 sectors; </span>
<span class="pl-c">#    partition 2: ID=0x5, starthead 63, startsector 7940094, 446466 sectors, code offset 0xb8</span>
<span class="pl-c">#第一扇区的起始地址是2048，挂载映像到文件夹：</span>
mkdir -p disk <span class="pl-k">&amp;&amp;</span> sudo mount ./hda.img ./disk -o offset=<span class="pl-s"><span class="pl-pds">$((</span><span class="pl-c1">2048</span><span class="pl-k">*</span><span class="pl-c1">256</span><span class="pl-pds">))</span></span>
<span class="pl-c">#取出启动内核：</span>
cp disk/boot/initrd.img-3.2.0-4-versatile <span class="pl-c1">.</span>
<span class="pl-c">#使用新启动内核启动：</span>
qemu-system-arm -machine versatilepb -kernel vmlinuz-3.2.0-4-versatile \
    -hda hda.img -initrd initrd.img-3.2.0-4-versatile -m 256 -append <span class="pl-s"><span class="pl-pds">"</span>root=/dev/sda1<span class="pl-pds">"</span></span></pre></div>

<h2>
<a id="user-content-st-arm-bug-fix" class="anchor" href="#st-arm-bug-fix" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ST-ARM-BUG-FIX</h2>

<p>st在arm上有个bug，原因是setjmp.h的布局变了。st在setjmp后，开辟新的stack空间，所以需要将sp设置为新开辟的空间。</p>

<ul>
<li>i386的sp偏移量是4：env[0].__jmp_buf[4]=(long)sp</li>
<li>x86_64的sp偏移量是6：env[0].__jmp_buf[6]=(long)sp</li>
<li>armhf(v7cpu)的sp偏移量是8，但是st写的是20，所以就崩溃了。</li>
</ul>

<p>实际上是因为i386和x86_64的setjmp是汇编写的，st自己实现的，所以这个偏移量是有效的。
但是对于arm，st是使用的默认的setjmp，即libc的函数，而libc的这个jmpbuf是有变更的，
在2.4以上甚至都不是公开的了（这是为何st要自己实现的原因），具体参考：
<a href="https://github.com/simple-rtmp-server/srs/issues/182">bug #182</a>, 
<a href="https://github.com/simple-rtmp-server/srs/issues/190">bug #190</a></p>

<div class="highlight highlight-source-shell"><pre>// md.h
        <span class="pl-c">#elif defined(__i386__)</span>
            <span class="pl-c">#if defined(__GLIBC__) &amp;&amp; __GLIBC__ &gt;= 2</span>
                <span class="pl-c">#define MD_GET_SP(_t) (_t)-&gt;context[0].__jmpbuf[4]</span>
        <span class="pl-c">#elif defined(__amd64__) || defined(__x86_64__)</span>
            <span class="pl-c">#define MD_GET_SP(_t) (_t)-&gt;context[0].__jmpbuf[6]</span>
        <span class="pl-c">#elif defined(__arm__)</span>
            <span class="pl-c">#if defined(__GLIBC__) &amp;&amp; __GLIBC__ &gt;= 2</span>
                <span class="pl-c">#define MD_GET_SP(_t) (_t)-&gt;context[0].__jmpbuf[20]</span></pre></div>

<p>x86_64的setjmp的env参数的布局：<a href="https://gfiber.googlesource.com/kernel/prism/+/dbb415ed05d5cea3d84dec3400669fb4f9b4c727%5E/arch/um/sys-x86_64/setjmp.S">参考资料</a></p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># The jmp_buf is assumed to contain the following, in order:</span>
<span class="pl-c">#       %rbx                 7</span>
<span class="pl-c">#       %rsp (post-return)   6</span>
<span class="pl-c">#       %rbp                 5</span>
<span class="pl-c">#       %r12                 4</span>
<span class="pl-c">#       %r13                 3</span>
<span class="pl-c">#       %r14                 2</span>
<span class="pl-c">#       %r15                 1</span>
<span class="pl-c">#       &lt;return address&gt;     0</span>
// 从下往上数，sp是第6。所以st写的6是对的。</pre></div>

<p>arm直接看头文件的说明：</p>

<div class="highlight highlight-source-shell"><pre>// /usr/arm-linux-gnueabi/include/bits/setjmp.h
<span class="pl-c">#ifndef _ASM</span>
/<span class="pl-k">*</span> The exact <span class="pl-c1">set</span> of registers saved may depend on the particular core
   <span class="pl-k">in</span> use, as some coprocessor registers may need to be saved.  The C
   Library ABI requires that the buffer be 8-byte aligned, and
   recommends that the buffer contain 64 words.  The first 28 words
   are occupied by v1-v6, sl, fp, sp, pc, d8-d15, and fpscr.  (Note
   that d8-15 require 17 words, due to the use of fstmx.)  <span class="pl-k">*</span>/
typedef int __jmp_buf[64] __attribute__<span class="pl-s"><span class="pl-pds">((</span>__aligned__ (<span class="pl-c1">8</span><span class="pl-pds">))</span></span>)<span class="pl-k">;</span>
<span class="pl-c">#endif</span>
//布局应该是：words=ints
0-5: v1-v6 
6: sl
7: fp
8: sp
9: pc
10-26: d8-d15 17words
27: fpscr
//所以应该sp是env[8]，设置它就对了。</pre></div>

<p>修正方法，srs已经打了patch，会向st提交：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#define MD_GET_SP(_t) (_t)-&gt;context[0].__jmpbuf[20]</span></pre></div>

<p>改为：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#define MD_GET_SP(_t) (_t)-&gt;context[0].__jmpbuf[8]</span></pre></div>

<p>运行结果：</p>

<div class="highlight highlight-source-shell"><pre>root@debian-armhf:<span class="pl-k">~</span># uname -a
Linux debian-armhf 3.2.0-4-vexpress <span class="pl-c">#1 SMP Debian 3.2.51-1 armv7l GNU/Linux</span>
root@debian-armhf:<span class="pl-k">~</span># file srs
srs: ELF 32-bit LSB executable, ARM, version 1 (SYSV), statically linked, 
<span class="pl-k">for</span> GNU/Linux 2.6.31, BuildID[sha1]=0xba18634b92775bdb1314ea02db23b1e233d30df3, 
not stripped
root@debian-armhf:<span class="pl-k">~</span># ./srs -c conf/srs.conf 
[2014-03-16 09:48:30.114][error][0][0] end of file. ret=409
[2014-03-16 09:48:30.120][trace][1][0] server started, listen at port=1935, fd=3
[2014-03-16 09:48:30.126][trace][2][0] thread cycle start
[2014-03-16 09:48:31.344][trace][3][11] get peer ip success. ip=192.168.2.101, send_to=30000000, recv_to=30000000
[2014-03-16 09:48:31.355][trace][3][11] simple handshake success.
[2014-03-16 09:48:31.363][trace][3][11] rtmp connect app success. 
tcUrl=rtmp://192.168.2.111:19350/live, pageUrl=, swfUrl=rtmp://192.168.2.111:19350/live, 
schema=rtmp, vhost=__defaultVhost__, port=19350, app=live
[2014-03-16 09:48:31.376][trace][3][11] <span class="pl-c1">set</span> ack window size to 2500000
[2014-03-16 09:48:31.381][trace][3][11] identify ignore messages except AMF0/AMF3 <span class="pl-c1">command</span> message. <span class="pl-c1">type</span>=0x5
[2014-03-16 09:48:31.387][trace][3][11] identify client success. <span class="pl-c1">type</span>=FMLEPublish, stream_name=livestream
[2014-03-16 09:48:31.393][trace][3][11] <span class="pl-c1">set</span> output chunk size to 60000
[2014-03-16 09:48:31.393][trace][3][11] <span class="pl-c1">set</span> chunk_size=60000 success
[2014-03-16 09:48:32.888][trace][3][11] <span class="pl-k">&lt;</span>- <span class="pl-k">time</span>=1065756, obytes=4168, ibytes=4973, okbps=22, ikbps=26
[2014-03-16 09:48:32.896][trace][3][11] dispatch metadata success.
[2014-03-16 09:48:32.898][trace][3][11] process onMetaData message success.
[2014-03-16 09:48:32.935][trace][3][11] <span class="pl-c1">set</span> input chunk size to 157
[2014-03-16 09:48:33.895][trace][3][11] <span class="pl-k">&lt;</span>- <span class="pl-k">time</span>=1066860, obytes=4168, ibytes=49187, okbps=13, ikbps=156
[2014-03-16 09:48:35.391][trace][3][11] <span class="pl-k">&lt;</span>- <span class="pl-k">time</span>=1067984, obytes=4168, ibytes=82561, okbps=8, ikbps=164</pre></div>

<p>备注：另外，ST还有个bug，多进程启动时，st只能在fork之后启动。否则会有问题。</p>

<p>see: <a href="https://github.com/simple-rtmp-server/srs/issues/190">https://github.com/simple-rtmp-server/srs/issues/190</a></p>