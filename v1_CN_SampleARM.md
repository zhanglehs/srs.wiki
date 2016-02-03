<h1>
<a id="user-content-arm上部署srs实例" class="anchor" href="#arm%E4%B8%8A%E9%83%A8%E7%BD%B2srs%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ARM上部署SRS实例</h1>

<p>SRS可以在SRS上作为服务器运行，播放器可以从arm设备上取流播放；arm也可以作为客户端推流到外部srs服务器，使用srs-librtmp库。</p>

<p>编译和搭建ARM环境，详细信息可以参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a>，本文举例说明部署的实例步骤。</p>

<p><strong>假设编译为Ubuntu12的IP是：192.168.1.170</strong><br>
<strong>假设ARM虚拟设备：1935映射到Ubuntu12的19350端口，22映射到2200端口。即访问Ubuntu的19350就是访问ARM虚拟机的1935（流媒体）；访问Ubuntu的2200就是访问ARM虚拟机的22（SSH登录）。</strong> 
详细信息可以参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a></p>

<h2>
<a id="user-content-ubuntu12交叉编译srs" class="anchor" href="#ubuntu12%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Ubuntu12交叉编译SRS</h2>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --arm <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，将SRS发送到ARM虚拟机。</strong>详细参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a></p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># 密码为：root</span>
scp -P 2200 objs/srs  root@localhost:<span class="pl-k">~</span>
scp -P 2200 conf/rtmp.conf root@localhost:<span class="pl-k">~</span></pre></div>

<h2>
<a id="user-content-arm上启动srs" class="anchor" href="#arm%E4%B8%8A%E5%90%AF%E5%8A%A8srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ARM上启动SRS</h2>

<p>登录到Ubuntu的2200端口，就是登录到了ARM虚拟设备。</p>

<p><strong>第四步，启动SRS。</strong>详细参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/rtmp.conf</pre></div>

<p><strong>第五步，启动推流编码器。</strong>详细参考：<a href="v1_CN_SrsLinuxArm">SrsLinuxArm</a></p>

<p>使用FFMPEG命令推流：</p>

<div class="highlight highlight-source-shell"><pre>    <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
        ./objs/ffmpeg/bin/ffmpeg -re -i ./doc/source.200kbps.768x320.flv \
        -vcodec copy -acodec copy \
        -f flv -y rtmp://192.168.1.170:19350/live/livestream<span class="pl-k">;</span> \
        sleep 1<span class="pl-k">;</span> \
    <span class="pl-k">done</span></pre></div>

<p>或使用FMLE推流：</p>

<div class="highlight highlight-source-shell"><pre>FMS URL: rtmp://192.168.1.170:19350/live
Stream: livestream</pre></div>

<h2>
<a id="user-content-用户机器" class="anchor" href="#%E7%94%A8%E6%88%B7%E6%9C%BA%E5%99%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>用户机器</h2>

<p>在用户的Windows机器上观看流。</p>

<p><strong>第六步，观看RTMP流。</strong></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170:19350/live/livestream</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>