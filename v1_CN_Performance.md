<div id="wiki-body" class="gollum-markdown-content instapaper_body">
      <div class="markdown-body">
        <p>|  | |# Performance Banchmark</p>

<p>对比SRS和高性能nginx-rtmp的Performance，SRS为单进程，nginx-rtmp支持多进程，为了对比nginx-rtmp也只开启一个进程。</p>

<p>提供详细的性能测试的过程，可以为其他性能测试做参考，譬如测试nginx-rtmp的多进程，和srs的forward对比之类。</p>

<p>最新的性能测试数据，请参考<a href="https://github.com/simple-rtmp-server/srs/tree/develop#performance">performance</a>。</p>

<h2>
<a id="user-content-hardware" class="anchor" href="#hardware" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Hardware</h2>

<p>本次对比所用到的硬件环境，使用虚拟机，客户端和服务器都运行于一台机器，避开网络瓶颈。</p>

<ul>
<li>硬件: 笔记本上的虚拟机</li>
<li>系统: CentOS 6.0 x86_64 Linux 2.6.32-71.el6.x86_64</li>
<li>CPU: 3 Intel(R) Core(TM) i7-3520M CPU @ 2.90GHz</li>
<li>内存: 2007MB</li>
</ul>

<h2>
<a id="user-content-os" class="anchor" href="#os" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>OS</h2>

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
<a id="user-content-nginx-rtmp" class="anchor" href="#nginx-rtmp" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>NGINX-RTMP</h2>

<p>NGINX-RTMP使用的版本信息，以及编译参数。</p>

<ul>
<li>NGINX: nginx-1.5.7.tar.gz</li>
<li>NGINX-RTMP: nginx-rtmp-module-1.0.4.tar.gz</li>
<li>下载页面，包含编译脚本：<a href="http://download.csdn.net/download/winlinvip/6795467">下载nginx-rtmp</a>
</li>
<li>编译参数：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>./configure --prefix=<span class="pl-s"><span class="pl-pds">`</span><span class="pl-c1">pwd</span><span class="pl-pds">`</span></span>/../_release \
--add-module=<span class="pl-s"><span class="pl-pds">`</span><span class="pl-c1">pwd</span><span class="pl-pds">`</span></span>/../nginx-rtmp-module-1.0.4 \
--with-http_ssl_module <span class="pl-k">&amp;&amp;</span> make <span class="pl-k">&amp;&amp;</span> make install</pre></div>

<ul>
<li>配置nginx：<code>_release/conf/nginx.conf</code>
</li>
</ul>

<div class="highlight highlight-source-shell"><pre>user  root<span class="pl-k">;</span>
worker_processes  1<span class="pl-k">;</span>
events {
    worker_connections  10240<span class="pl-k">;</span>
}
rtmp{
    server{
        listen 19350<span class="pl-k">;</span>
        application live{
            live on<span class="pl-k">;</span>
        }
    }
}</pre></div>

<ul>
<li>确保连接数没有限制：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 nginx-rtmp]# <span class="pl-c1">ulimit</span> -n
10240</pre></div>

<ul>
<li>启动命令：<code>./_release/sbin/nginx</code>
</li>
<li>确保nginx启动成功：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 nginx-rtmp]# netstat -anp<span class="pl-k">|</span>grep 19350
tcp        0      0 0.0.0.0:19350               0.0.0.0:<span class="pl-k">*</span>                   LISTEN      6486/nginx</pre></div>

<h2>
<a id="user-content-srs" class="anchor" href="#srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS</h2>

<p>SRS接受RTMP流，并转发给nginx-rtmp做为对比。</p>

<p>SRS的版本和编译参数。</p>

<ul>
<li>SRS: <a href="https://github.com/simple-rtmp-server/srs/releases/tag/0.9">SRS 0.9</a>
</li>
<li>编译参数：<code>./configure &amp;&amp; make</code>
</li>
<li>配置SRS：<code>conf/srs.conf</code>
</li>
</ul>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
max_connections     10240<span class="pl-k">;</span>
vhost __defaultVhost__ {
    forward         127.0.0.1:19350<span class="pl-k">;</span>
}</pre></div>

<ul>
<li>确保连接数没有限制：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 trunk]# <span class="pl-c1">ulimit</span> -n
10240</pre></div>

<ul>
<li>启动命令：<code>nohup ./objs/srs -c conf/srs.conf &gt;/dev/null 2&gt;&amp;1 &amp;</code>
</li>
<li>确保srs启动成功：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 trunk]# netstat -anp<span class="pl-k">|</span>grep <span class="pl-s"><span class="pl-pds">"</span>1935 <span class="pl-pds">"</span></span>
tcp        0      0 0.0.0.0:1935                0.0.0.0:<span class="pl-k">*</span>                   LISTEN      6583/srs</pre></div>

<h2>
<a id="user-content-publish-and-play" class="anchor" href="#publish-and-play" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Publish and Play</h2>

<p>使用ffmpeg推送SRS的实例流到SRS，SRS转发给nginx-rtmp，可以通过vlc/srs-players观看。</p>

<p>推送RTMP流到服务器和观看。</p>

<ul>
<li>启动FFMPEG循环推流：</li>
</ul>

<div class="highlight highlight-source-shell"><pre><span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
    ./objs/ffmpeg/bin/ffmpeg \
        -re -i doc/source.200kbps.768x320.flv \
        -acodec copy -vcodec copy \
        -f flv -y rtmp://127.0.0.1:1935/live/livestream<span class="pl-k">;</span> \
    sleep 1<span class="pl-k">;</span> 
<span class="pl-k">done</span></pre></div>

<ul>
<li>查看服务器的地址：<code>192.168.2.101</code>
</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 nginx-rtmp]# ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 08:00:27:8A:EC:94  
          inet addr:192.168.2.101  Bcast:192.168.2.255  Mask:255.255.255.0</pre></div>

<ul>
<li>SRS的流地址：<code>rtmp://192.168.2.101:1935/live/livestream</code>
</li>
<li>通过srs-players播放SRS流：<a href="http://winlinvip.github.io/simple-rtmp-server/trunk/research/players/srs_player.html?server=192.168.2.101&amp;port=1935&amp;app=live&amp;stream=livestream&amp;vhost=192.168.2.101&amp;autostart=true">播放SRS的流</a>
</li>
<li>nginx-rtmp的流地址：<code>rtmp://192.168.2.101:19350/live/livestream</code>
</li>
<li>通过srs-players播放nginx-rtmp流：<a href="http://winlinvip.github.io/simple-rtmp-server/trunk/research/players/srs_player.html?server=192.168.2.101&amp;port=19350&amp;app=live&amp;stream=livestream&amp;vhost=192.168.2.101&amp;autostart=true">播放nginx-rtmp的流</a>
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

<p>测试前，记录SRS和nginx-rtmp的各项资源使用指标，用作对比。</p>

<ul>
<li>top命令：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>srs_pid=<span class="pl-s"><span class="pl-pds">`</span>ps aux<span class="pl-k">|</span>grep srs<span class="pl-k">|</span>grep conf<span class="pl-k">|</span>awk <span class="pl-s"><span class="pl-pds">'</span>{print $2}<span class="pl-pds">'</span></span><span class="pl-pds">`</span></span><span class="pl-k">;</span> \
nginx_pid=<span class="pl-s"><span class="pl-pds">`</span>ps aux<span class="pl-k">|</span>grep nginx<span class="pl-k">|</span>grep worker<span class="pl-k">|</span>awk <span class="pl-s"><span class="pl-pds">'</span>{print $2}<span class="pl-pds">'</span></span><span class="pl-pds">`</span></span><span class="pl-k">;</span> \
load_pids=<span class="pl-s"><span class="pl-pds">`</span>ps aux<span class="pl-k">|</span>grep objs<span class="pl-k">|</span>grep st_rtmp_load<span class="pl-k">|</span>awk <span class="pl-s"><span class="pl-pds">'</span>{ORS=",";print $2}<span class="pl-pds">'</span></span><span class="pl-pds">`</span></span><span class="pl-k">;</span> \
top -p <span class="pl-smi">$load_pids$srs_pid</span>,<span class="pl-smi">$nginx_pid</span></pre></div>

<ul>
<li>查看连接数命令：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>srs_connections=<span class="pl-s"><span class="pl-pds">`</span>netstat -anp<span class="pl-k">|</span>grep srs<span class="pl-k">|</span>grep ESTABLISHED<span class="pl-k">|</span>wc -l<span class="pl-pds">`</span></span><span class="pl-k">;</span> \
nginx_connections=<span class="pl-s"><span class="pl-pds">`</span>netstat -anp<span class="pl-k">|</span>grep nginx<span class="pl-k">|</span>grep ESTABLISHED<span class="pl-k">|</span>wc -l<span class="pl-pds">`</span></span><span class="pl-k">;</span> \
<span class="pl-c1">echo</span> <span class="pl-s"><span class="pl-pds">"</span>srs_connections: <span class="pl-smi">$srs_connections</span><span class="pl-pds">"</span></span><span class="pl-k">;</span> \
<span class="pl-c1">echo</span> <span class="pl-s"><span class="pl-pds">"</span>nginx_connections: <span class="pl-smi">$nginx_connections</span><span class="pl-pds">"</span></span><span class="pl-k">;</span></pre></div>

<ul>
<li>查看服务器消耗带宽，其中，单位是bytes，需要乘以8换算成网络用的bits，设置dstat为30秒钟统计一次，数据更准：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>[root@dev6 nginx-rtmp]# dstat -N lo 30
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
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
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
<tr>
<td>nginx-rtmp</td>
<td>0.7%</td>
<td>8MB</td>
<td>2</td>
<td>不适用</td>
<td>不适用</td>
<td>不适用</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<p>期望带宽(E带宽)：譬如测试码率为200kbps时，若模拟1000个并发，应该是1000*200kbps=200Mbps带宽。</p>

<p>实际带宽(A带宽)：指服务器实际的吞吐率，服务器性能下降时（譬如性能瓶颈），可能达不到期望的带宽，会导致客户端拿不到足够的数据，也就是卡顿的现象。</p>

<p>客户端延迟(C延迟)：粗略计算即为客户端的缓冲区长度，假设服务器端的缓冲区可以忽略不计。一般RTMP直播播放器的缓冲区设置为0.8秒，由于网络原因，或者服务器性能问题，数据未能及时发送到客户端，就会造成客户端卡（缓冲区空），网络好时将队列中的数据全部给客户端（缓冲区变大）。</p>

<p>st-load(srs-bench/sb)：指模拟500客户端的st-load的平均CPU。一般模拟1000个客户端没有问题，若模拟1000个，则CPU简单除以2。</p>

<p>其中，“不适用”是指还未开始测试带宽，所以未记录数据。</p>

<p>其中，srs的三个连接是：</p>

<ul>
<li>FFMPEG推流连接。</li>
<li>Forward给nginx RTMP流的一个连接。</li>
<li>观看连接：<a href="http://winlinvip.github.io/simple-rtmp-server/trunk/research/players/srs_player.html?server=192.168.2.101&amp;port=1935&amp;app=live&amp;stream=livestream&amp;vhost=192.168.2.101&amp;autostart=true">播放地址</a>
</li>
</ul>

<p>其中，nginx-rtmp的两个连接是：</p>

<ul>
<li>SRS forward RTMP的一个连接。</li>
<li>观看连接：<a href="http://winlinvip.github.io/simple-rtmp-server/trunk/research/players/srs_player.html?server=192.168.2.101&amp;port=19350&amp;app=live&amp;stream=livestream&amp;vhost=192.168.2.101&amp;autostart=true">播放地址</a>
</li>
</ul>

<h2>
<a id="user-content-benchmark-srs" class="anchor" href="#benchmark-srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Benchmark SRS</h2>

<p>开始启动st-load模拟客户端并发测试SRS的性能。</p>

<ul>
<li>启动500客户端：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>./objs/st_rtmp_load -c 500 -r rtmp://127.0.0.1:1935/live/livestream <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">&amp;</span></pre></div>

<ul>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>9.0%</td>
<td>8MB</td>
<td>503</td>
<td>100Mbps</td>
<td>112Mbps</td>
<td>12.6%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共1000个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>23.6%</td>
<td>13MB</td>
<td>1003</td>
<td>200Mbps</td>
<td>239Mbps</td>
<td>16.6%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共1500个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>38.6%</td>
<td>20MB</td>
<td>1503</td>
<td>300Mbps</td>
<td>360Mbps</td>
<td>17%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共2000个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>65.2%</td>
<td>34MB</td>
<td>2003</td>
<td>400Mbps</td>
<td>480Mbps</td>
<td>22%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共2500个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>72.9%</td>
<td>38MB</td>
<td>2503</td>
<td>500Mbps</td>
<td>613Mbps</td>
<td>24%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<p>由于虚拟机能力的限制，只能测试到2500并发。</p>

<h2>
<a id="user-content-benchmark-nginxrtmp" class="anchor" href="#benchmark-nginxrtmp" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Benchmark NginxRTMP</h2>

<p>开始启动st-load模拟客户端并发测试SRS的性能。</p>

<ul>
<li>启动500客户端：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>./objs/st_rtmp_load -c 500 -r rtmp://127.0.0.1:19350/live/livestream <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">&amp;</span></pre></div>

<ul>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>8.3%</td>
<td>13MB</td>
<td>502</td>
<td>100Mbps</td>
<td>120Mbps</td>
<td>16.3%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共1000个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>27.3%</td>
<td>19MB</td>
<td>1002</td>
<td>200Mbps</td>
<td>240Mbps</td>
<td>30%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共1500个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>42.3%</td>
<td>25MB</td>
<td>1502</td>
<td>300Mbps</td>
<td>400Mbps</td>
<td>31%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共2000个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>48.9%</td>
<td>31MB</td>
<td>2002</td>
<td>400Mbps</td>
<td>520Mbps</td>
<td>33%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<ul>
<li>再启动一个模拟500个连接的st-load，共2500个连接。</li>
<li>客户端开始播放30秒以上，并记录数据：</li>
</ul>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>74.2%</td>
<td>37MB</td>
<td>2502</td>
<td>500Mbps</td>
<td>580Mbps</td>
<td>35%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<p>由于虚拟机能力的限制，只能测试到2500并发。</p>

<h2>
<a id="user-content-performance-compare" class="anchor" href="#performance-compare" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Performance Compare</h2>

<p>CentOS6 x86_64虚拟机，SRS和nginx-rtmp的数据对比如下：</p>

<table>
<thead>
<tr>
<th>Server</th>
<th>CPU</th>
<th>内存</th>
<th>连接数</th>
<th>E带宽</th>
<th>A带宽</th>
<th>sb</th>
<th>C延迟</th>
</tr>
</thead>
<tbody>
<tr>
<td>nginx-rtmp</td>
<td>8.3%</td>
<td>13MB</td>
<td>502</td>
<td>100Mbps</td>
<td>120Mbps</td>
<td>16.3%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>SRS</td>
<td>9.0%</td>
<td>8MB</td>
<td>503</td>
<td>100Mbps</td>
<td>112Mbps</td>
<td>12.6%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>nginx-rtmp</td>
<td>27.3%</td>
<td>19MB</td>
<td>1002</td>
<td>200Mbps</td>
<td>240Mbps</td>
<td>30%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>SRS</td>
<td>23.6%</td>
<td>13MB</td>
<td>1003</td>
<td>200Mbps</td>
<td>239Mbps</td>
<td>16.6%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>nginx-rtmp</td>
<td>42.3%</td>
<td>25MB</td>
<td>1502</td>
<td>300Mbps</td>
<td>400Mbps</td>
<td>31%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>SRS</td>
<td>38.6%</td>
<td>20MB</td>
<td>1503</td>
<td>300Mbps</td>
<td>360Mbps</td>
<td>17%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>nginx-rtmp</td>
<td>48.9%</td>
<td>31MB</td>
<td>2002</td>
<td>400Mbps</td>
<td>520Mbps</td>
<td>33%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>SRS</td>
<td>65.2%</td>
<td>34MB</td>
<td>2003</td>
<td>400Mbps</td>
<td>480Mbps</td>
<td>22%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>nginx-rtmp</td>
<td>74.2%</td>
<td>37MB</td>
<td>2502</td>
<td>500Mbps</td>
<td>580Mbps</td>
<td>35%</td>
<td>0.8秒</td>
</tr>
<tr>
<td>SRS</td>
<td>72.9%</td>
<td>38MB</td>
<td>2503</td>
<td>500Mbps</td>
<td>613Mbps</td>
<td>24%</td>
<td>0.8秒</td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-performance-banchmark-4k" class="anchor" href="#performance-banchmark-4k" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Performance Banchmark 4k</h2>

<p>今天做了性能优化，默认演示流（即采集doc/source.200kbps.768x320.flv文件为流）达到4k以上并发没有问题。</p>

<pre><code>[winlin@dev6 srs]$ ./objs/srs -v
0.9.130
</code></pre>

<pre><code>top - 19:52:35 up 1 day, 11:11,  8 users,  load average: 1.20, 1.05, 0.92
Tasks: 171 total,   4 running, 167 sleeping,   0 stopped,   0 zombie
Cpu0  : 26.0%us, 23.0%sy,  0.0%ni, 34.0%id,  0.3%wa,  0.0%hi, 16.7%si,  0.0%st
Cpu1  : 26.4%us, 20.4%sy,  0.0%ni, 34.1%id,  0.7%wa,  0.0%hi, 18.4%si,  0.0%st
Cpu2  : 22.5%us, 15.4%sy,  0.0%ni, 45.3%id,  1.0%wa,  0.0%hi, 15.8%si,  0.0%st
Mem:   2055440k total,  1972196k used,    83244k free,   136836k buffers
Swap:  2064376k total,     3184k used,  2061192k free,   926124k cached

  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND                                                                          
17034 root      20   0  415m 151m 2040 R 94.4  7.6  14:29.33 ./objs/srs -c console.conf                                                        
 1063 winlin    20   0  131m  68m 1336 S 17.9  3.4  54:05.77 ./objs/st_rtmp_load -c 800 -r rtmp://127.0.0.1:1935/live/livestream               
 1011 winlin    20   0  132m  68m 1336 R 17.6  3.4  54:45.53 ./objs/st_rtmp_load -c 800 -r rtmp://127.0.0.1:1935/live/livestream               
18736 winlin    20   0  113m  48m 1336 S 17.6  2.4   1:37.96 ./objs/st_rtmp_load -c 800 -r rtmp://127.0.0.1:1935/live/livestream               
 1051 winlin    20   0  131m  68m 1336 S 16.9  3.4  53:25.04 ./objs/st_rtmp_load -c 800 -r rtmp://127.0.0.1:1935/live/livestream               
18739 winlin    20   0  104m  39m 1336 R 15.6  2.0   1:25.71 ./objs/st_rtmp_load -c 800 -r rtmp://127.0.0.1:1935/live/livestream   
</code></pre>

<pre><code>[winlin@dev6 ~]$ dstat -N lo 30
----total-cpu-usage---- -dsk/total- ---net/lo-- ---paging-- ---system--
usr sys idl wai hiq siq| read  writ| recv  send|  in   out | int   csw 
  3   2  92   0   0   3|  11k   27k|   0     0 |   1B   26B|3085   443 
 32  17  33   0   0  17| 273B   60k|  69M   69M|   0     0 |4878  6652 
 34  18  32   0   0  16|   0    38k|  89M   89M|   0     0 |4591  6102 
 35  19  30   0   0  17| 137B   41k|  91M   91M|   0     0 |4682  6064 
 33  17  33   0   0  17|   0    31k|  55M   55M|   0     0 |4920  7785 
 33  18  31   0   0  17|2867B   34k|  90M   90M|   0     0 |4742  6530 
 32  18  33   0   0  17|   0    31k|  66M   66M|   0     0 |4922  7666 
 33  17  32   0   0  17| 137B   39k|  65M   65M|   0     0 |4841  7299 
 35  18  30   0   0  17|   0    28k| 100M  100M|   0     0 |4754  6752 
 32  17  33   0   0  18|   0    41k|  44M   44M|   0     0 |5130  8251 
 34  18  32   0   0  16|   0    30k| 104M  104M|   0     0 |4456  5718 
</code></pre>

<p><img src="https://camo.githubusercontent.com/fd4bdeb0511037bf48bcb773734a37bc9d04d9c6/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f7372732e346b2e706e67" alt="SRS监控4k并发" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/srs.4k.png"></p>

<p>不过我是在虚拟机测试，物理机的实际情况还有待数据观察。</p>

<h2>
<a id="user-content-performance-banchmark-6k" class="anchor" href="#performance-banchmark-6k" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Performance Banchmark 6k</h2>

<p>SRS2.0.15（注意是SRS2.0，而不是SRS1.0）支持6k客户端，522kbps的流可以跑到近4Gbps带宽，单进程。参考：<a href="https://github.com/simple-rtmp-server/srs/issues/194">https://github.com/simple-rtmp-server/srs/issues/194</a></p>

<h2>
<a id="user-content-performance-banchmark-75k" class="anchor" href="#performance-banchmark-75k" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Performance Banchmark 7.5k</h2>

<p>SRS2.0.30支持7.5k客户端，参考：<a href="https://github.com/simple-rtmp-server/srs/issues/217">https://github.com/simple-rtmp-server/srs/issues/217</a></p>