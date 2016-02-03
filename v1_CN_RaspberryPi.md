<h1><a id="user-content-performance-benchmark-for-srs-on-raspberrypi" class="anchor" href="#performance-benchmark-for-srs-on-raspberrypi" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Performance benchmark for SRS on RaspberryPi</h1>

<p>SRS支持arm，在树莓派上成功运行，本文记录了树莓派的性能指标。</p>

<h2>
<a id="user-content-install-srs" class="anchor" href="#install-srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Install SRS</h2>

<p>树莓派下安装和运行SRS，有以下方式：</p>

<ul>
<li>编译源站和运行：SRS在arm/raspberrypi下的编译，参考<a href="v1_CN_SrsLinuxArm#raspberrypi">Build: RaspberryPi</a>
</li>
<li>直接下载binary文件，然后安装运行，下载RespberryPi的安装包：<a href="http://winlinvip.github.io/simple-rtmp-server/releases/">Github站点</a> 或者 <a href="http://ossrs.net/srs/releases/">国内镜像站点</a>。安装方法见页面。</li>
</ul>

<p>查看SRS是否启动：<code>/etc/init.d/srs status</code></p>

<h2>
<a id="user-content-raspberrypi" class="anchor" href="#raspberrypi" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RaspberryPi</h2>

<p>本次测试的硬件环境如下：</p>

<ul>
<li>
<a href="http://item.jd.com/1014155.html">RaspberryPi</a>：B型</li>
<li>
<strong>SoC</strong> BroadcomBCM2835(CPU,GPU,DSP,SDRAM,USB)</li>
<li>
<strong>CPU</strong> ARM1176JZF-S(ARM11) 700MHz</li>
<li>
<strong>GPU</strong> Broadcom VideoCore IV, OpenGL ES 2.0, 1080p 30 h.264/MPEG-4 AVC decoder</li>
<li>
<strong>RAM</strong> 512MByte</li>
<li>
<strong>USB</strong> 2 x USB2.0</li>
<li>
<strong>VideoOutput</strong> Composite RCA(PAL&amp;NTSC), HDMI(rev 1.3&amp;1.4), raw LCD Panels via DSI 14 HDMI resolution from 40x350 to 1920x1200 plus various PAL and NTSC standards</li>
<li>
<strong>AudioOutput</strong> 3.5mm, HDMI</li>
<li>
<strong>Storage</strong> SD/MMC/SDIO socket</li>
<li>
<strong>Network</strong> 10/100 ethernet</li>
<li>
<strong>Device</strong> 8xGPIO, UART, I2C, SPI bus, +3.3V, +5V, ground(nagetive)</li>
<li>
<strong>Power</strong> 700mA(3.5W) 5V</li>
<li>
<strong>Size</strong> 85.60 x 53.98 mm(3.370 x 2.125 in)</li>
<li>
<strong>OS</strong> Debian GNU/linux, Fedora, Arch Linux ARM, RISC OS, XBMC</li>
</ul>

<p>另外，直播不会用到SD卡，所以可以忽略不计，用的是class2，4GB的卡。</p>

<p>软件环境如下：</p>

<ul>
<li>RaspberryPi提供的img：2014-01-07-wheezy-raspbian.img</li>
<li>
<strong>uname</strong>: Linux raspberrypi 3.10.25+ #622 PREEMPT Fri Jan 3 18:41:00 GMT 2014 armv6l GNU/Linux</li>
<li>
<strong>cpu</strong>: arm61</li>
<li>
<strong>服务器</strong>: srs 0.9.38</li>
<li>
<strong>服务器类型</strong>: raspberry pi</li>
<li>
<strong>客户端</strong>：<a href="https://github.com/winlinvip/st-load">st-load</a>
</li>
<li>
<strong>客户端类型</strong>: 虚拟机，CentOS6</li>
<li>
<strong>观看客户端</strong>: PC win7, flash</li>
<li>
<strong>网络</strong>: 百兆交换机（pi只支持百兆）</li>
</ul>

<p>流信息：</p>

<ul>
<li>码率：200kbps</li>
<li>分辨率：768x320</li>
<li>音频：30kbps</li>
</ul>

<p>环境搭建参考：<a href="v1_CN_SrsLinuxArm#raspberrypi">SRS: arm</a></p>

<h2>
<a id="user-content-os-settings" class="anchor" href="#os-settings" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>OS settings</h2>

<p>超过1024的连接数测试需要打开linux的限制。且必须以root登录和执行。</p>

<ul>
<li>设置连接数：<code>ulimit -HSn 10240</code>
</li>
<li>查看连接数：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 <span class="pl-k">~</span>]# <span class="pl-c1">ulimit</span> -n
10240</pre></div>

<ul>
<li><p>重启srs：<code>sudo /etc/init.d/srs restart</code></p></li>
<li><p>注意：启动服务器前必须确保连接数限制打开。</p></li>
</ul>

<h2>
<a id="user-content-publish-and-play" class="anchor" href="#publish-and-play" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Publish and Play</h2>

<p>可以使用centos虚拟机推流到srs，或者用FMLE推流到raspberry-pi的SRS。假设raspberry-pi服务器的ip是<code>192.168.1.105</code>，请换成你自己的服务器ip。</p>

<p>推送RTMP流到服务器和观看。</p>

<ul>
<li>启动FFMPEG循环推流：</li>
</ul>

<div class="highlight highlight-source-shell"><pre><span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
    ./objs/ffmpeg/bin/ffmpeg \
        -re -i doc/source.200kbps.768x320.flv \
        -acodec copy -vcodec copy \
        -f flv -y rtmp://192.168.1.105:1935/live/livestream<span class="pl-k">;</span> \
    sleep 1<span class="pl-k">;</span> 
<span class="pl-k">done</span></pre></div>

<pre><code>
* 查看服务器的地址：`192.168.1.105`

```bash
[root@dev6 nginx-rtmp]# ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 08:00:27:8A:EC:94  
          inet addr:192.168.1.105  Bcast:192.168.2.255  Mask:255.255.255.0
</code></pre>

<ul>
<li>SRS的流地址：<code>rtmp://192.168.1.105:1935/live/livestream</code>
</li>
<li>通过srs-players播放SRS流：<a href="http://winlinvip.github.io/simple-rtmp-server/trunk/research/players/srs_player.html?server=192.168.1.105&amp;port=1935&amp;app=live&amp;amp;stream=livestream&amp;vhost=192.168.1.105&amp;autostart=true">播放SRS的流</a>
</li>
</ul>

<h2>
<a id="user-content-client" class="anchor" href="#client" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Client</h2>

<p>使用linux工具模拟RTMP客户端访问，参考：<a href="https://github.com/winlinvip/st-load">st-load</a></p>

<p>st_rtmp_load为RTMP流负载测试工具，单个进程可以模拟1000至3000个客户端。为了避免过高负载，一个进程模拟800个客户端。</p>

<ul>
<li>编译：<code>./configure &amp;&amp; make</code>
</li>
<li>启动参数：<code>./objs/st_rtmp_load -c 800 -r &lt;rtmp_url&gt;</code>
</li>
</ul>

<h2>
<a id="user-content-record-data" class="anchor" href="#record-data" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Record Data</h2>

<p>测试前，记录SRS的各项资源使用指标，用作对比。</p>

<ul>
<li>查看服务器端srs消耗的CPU：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>pid=<span class="pl-s"><span class="pl-pds">`</span>ps aux<span class="pl-k">|</span>grep srs<span class="pl-k">|</span>grep objs<span class="pl-k">|</span>awk <span class="pl-s"><span class="pl-pds">'</span>{print $2}<span class="pl-pds">'</span></span><span class="pl-pds">`</span></span> <span class="pl-k">&amp;&amp;</span> top -p <span class="pl-smi">$pid</span></pre></div>

<ul>
<li>查看客户端st-load消耗的CPU：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>pid=<span class="pl-s"><span class="pl-pds">`</span>ps aux<span class="pl-k">|</span>grep load<span class="pl-k">|</span>grep rtmp<span class="pl-k">|</span>awk <span class="pl-s"><span class="pl-pds">'</span>{print $2}<span class="pl-pds">'</span></span><span class="pl-pds">`</span></span> <span class="pl-k">&amp;&amp;</span> top -p <span class="pl-smi">$pid</span></pre></div>

<ul>
<li>查看客户端连接数命令：</li>
</ul>

<div class="highlight highlight-source-shell"><pre><span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
    srs_connections=<span class="pl-s"><span class="pl-pds">`</span>sudo netstat -anp<span class="pl-k">|</span>grep 1935<span class="pl-k">|</span>grep ESTABLISHED<span class="pl-k">|</span>wc -l<span class="pl-pds">`</span></span><span class="pl-k">;</span>  \
    <span class="pl-c1">echo</span> <span class="pl-s"><span class="pl-pds">"</span>srs_connections: <span class="pl-smi">$srs_connections</span><span class="pl-pds">"</span></span><span class="pl-k">;</span>  \
    sleep 5<span class="pl-k">;</span>  \
<span class="pl-k">done</span></pre></div>

<ul>
<li>查看客户端消耗带宽(不影响服务器CPU)，其中，单位是bytes，需要乘以8换算成网络用的bits，设置dstat为30秒钟统计一次，数据更准：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 <span class="pl-k">~</span>]$ dstat 30
----total-cpu-usage---- -dsk/total- -net/lo- ---paging-- ---system--
usr sys idl wai hiq siq<span class="pl-k">|</span> <span class="pl-c1">read</span>  writ<span class="pl-k">|</span> recv  send<span class="pl-k">|</span>  <span class="pl-k">in</span>   out <span class="pl-k">|</span> int   csw 
  0   0  96   0   0   3<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>1860B   58k<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>2996   465 
  0   1  96   0   0   3<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>1800B   56k<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>2989   463 
  0   0  97   0   0   2<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>1500B   46k<span class="pl-k">|</span>   0     0 <span class="pl-k">|</span>2979   461 </pre></div>

<ul>
<li>数据见下表：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>1.0%</td>
<td>3MB</td>
<td>3</td>
<td>不适用</td>
<td>不适用</td>
<td>不适用</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<p>期望带宽(E带宽)：譬如测试码率为200kbps时，若模拟1000个并发，应该是1000*200kbps=200Mbps带宽。</p>

<p>实际带宽(A带宽)：指服务器实际的吞吐率，服务器性能下降时（譬如性能瓶颈），可能达不到期望的带宽，会导致客户端拿不到足够的数据，也就是卡顿的现象。</p>

<p>客户端延迟(延迟)：粗略计算即为客户端的缓冲区长度，假设服务器端的缓冲区可以忽略不计。一般RTMP直播播放器的缓冲区设置为0.8秒，由于网络原因，或者服务器性能问题，数据未能及时发送到客户端，就会造成客户端卡（缓冲区空），网络好时将队列中的数据全部给客户端（缓冲区变大）。</p>

<p>st-load(srs-bench/sb)：指模拟500客户端的st-load的平均CPU。一般模拟1000个客户端没有问题，若模拟1000个，则CPU简单除以2。</p>

<p>其中，“不适用”是指还未开始测试带宽，所以未记录数据。</p>

<h2>
<a id="user-content-benchmark-srs-0938" class="anchor" href="#benchmark-srs-0938" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Benchmark SRS 0.9.38</h2>

<p>本章测试SRS使用Epoll机制的性能。</p>

<p>开始启动st-load模拟客户端并发测试SRS的性能。</p>

<p>树莓派一般10个以内的连接比较常用，所以我们先测试10个链接的情况。加上推流链接实际上11个。</p>

<ul>
<li>启动10客户端：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>./objs/st_rtmp_load -c 10 -r rtmp://192.168.1.105:1935/live/livestream <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">&amp;</span></pre></div>

<ul>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>17%</td>
<td>1.4MB</td>
<td>11</td>
<td>2.53Mbps</td>
<td>2.6Mbps</td>
<td>1.3%</td>
<td>1.7秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟10个连接的st-load，共20个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>23%</td>
<td>2MB</td>
<td>21</td>
<td>4.83Mbps</td>
<td>5.5Mbps</td>
<td>2.3%</td>
<td>1.5秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟10个连接的st-load，共30个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>50%</td>
<td>4MB</td>
<td>31</td>
<td>7.1Mbps</td>
<td>8Mbps</td>
<td>4%</td>
<td>2秒</td>
</tr>
</tbody>
</table>

<p>SRS使用epoll时，RaspberryPi B型，230Kbps视频性能测试如下表：</p>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>17%</td>
<td>1.4MB</td>
<td>11</td>
<td>2.53Mbps</td>
<td>2.6Mbps</td>
<td>1.3%</td>
<td>1.7秒</td>
</tr>
<tr>
<td>SRS</td>
<td>23%</td>
<td>2MB</td>
<td>21</td>
<td>4.83Mbps</td>
<td>5.5Mbps</td>
<td>2.3%</td>
<td>1.5秒</td>
</tr>
<tr>
<td>SRS</td>
<td>50%</td>
<td>4MB</td>
<td>31</td>
<td>7.1Mbps</td>
<td>8Mbps</td>
<td>4%</td>
<td>2秒</td>
</tr>
</tbody>
</table>

<p>可见，RaspberryPi B型，SD卡class4，能支持的并发，SRS使用EPOLL时，码率为230kbps时，大约为xxxx个，网络带宽占用xxxxMbps。</p>

<h2>
<a id="user-content-benchmark-srs-0972" class="anchor" href="#benchmark-srs-0972" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Benchmark SRS 0.9.72</h2>

<p>一次性能测试记录：</p>

<ul>
<li>硬件：raspberry-pi，B型，700MHZCPU，500MB内存，百兆有线网络</li>
<li>编码器：SRS自己采集，视频码率516kbps，音频码率63kbps，数据码率580kbps。时长220秒。avatar宣传片。</li>
<li>服务器：SRS 0.9.72。服务器至少有一个连接：采集程序推流到SRS。</li>
<li>客户端：flash播放器，RTMP协议，st-load（RTMP负载测试工具）</li>
</ul>

<p>数据如下：</p>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>Mem</th>
<th>Conn</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>5%</td>
<td>2MB</td>
<td>2</td>
<td>1Mbps</td>
<td>1.2Mbps</td>
<td>0%</td>
<td>1.5秒</td>
</tr>
<tr>
<td>SRS</td>
<td>20%</td>
<td>2MB</td>
<td>12</td>
<td>6.9Mbps</td>
<td>6.6Mbps</td>
<td>2.8%</td>
<td>2秒</td>
</tr>
<tr>
<td>SRS</td>
<td>36%</td>
<td>2.4MB</td>
<td>22</td>
<td>12.7Mbps</td>
<td>12.9Mbps</td>
<td>2.3%</td>
<td>2.5秒</td>
</tr>
<tr>
<td>SRS</td>
<td>47%</td>
<td>3.1MB</td>
<td>32</td>
<td>18.5Mbps</td>
<td>18.5Mbps</td>
<td>5%</td>
<td>2.0秒</td>
</tr>
<tr>
<td>SRS</td>
<td>62%</td>
<td>3.4MB</td>
<td>42</td>
<td>24.3Mbps</td>
<td>25.7Mbps</td>
<td>9.3%</td>
<td>3.4秒</td>
</tr>
<tr>
<td>SRS</td>
<td>85%</td>
<td>3.7MB</td>
<td>52</td>
<td>30.2Mbps</td>
<td>30.7Mbps</td>
<td>13.6%</td>
<td>3.5秒</td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-cubieboard-benchmark" class="anchor" href="#cubieboard-benchmark" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>cubieboard benchmark</h2>

<p>cubieboard是armv7 CPU，双核，性能比树莓派强很多。初步测试SRS支持300个客户端，占用一个CPU80%，可惜没有多进程；要是有多进程，能支持600个客户端，比较实用了。</p>