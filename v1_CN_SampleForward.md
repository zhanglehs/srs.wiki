<a id="user-content-rtmp流转发forward部署实例" class="anchor" href="#rtmp%E6%B5%81%E8%BD%AC%E5%8F%91forward%E9%83%A8%E7%BD%B2%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RTMP流转发（Forward）部署实例</h1>

<p>SRS可以将送到SRS的流转发给其他RTMP服务器，实现简单集群/热备功能，也可以实现一路流热备（譬如编码器由于带宽限制，只能送一路流到RTMP服务器，要求RTMP服务器能将这路流也转发给其他RTMP备用服务器，实现主备容错集群）。</p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p>Forward就是SRS将流拷贝输出给其他的RTMP服务器，以SRS转发给SRS为例：</p>

<ul>
<li>主SRS：Master, 编码器推流到主SRS，主SRS将流处理的同时，将流转发到备SRS</li>
<li>备SRS：Slave, 主SRS转发流到备SRS，就像编码器推送流到备用SRS一样。
我们的部署实例中，主SRS侦听1935端口，备SRS侦听19350端口。</li>
</ul>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考<a href="v1_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all --with-ssl <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，编写主SRS配置文件。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<p>将以下内容保存为文件，譬如<code>conf/forward.master.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/forward.master.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
pid                 ./objs/srs.master.pid<span class="pl-k">;</span>
srs_log_tank        file<span class="pl-k">;</span>
srs_log_file        ./objs/srs.master.log<span class="pl-k">;</span>
vhost __defaultVhost__ {
    forward         127.0.0.1:19350<span class="pl-k">;</span>
}</pre></div>

<p><strong>第四步，启动主SRS，主SRS将流转发到备SRS。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/forward.master.conf</pre></div>

<p><strong>第五步，编写备SRS配置文件。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<p>将以下内容保存为文件，譬如<code>conf/forward.slave.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/forward.slave.conf</span>
listen              19350<span class="pl-k">;</span>
pid                 ./objs/srs.slave.pid<span class="pl-k">;</span>
srs_log_tank        file<span class="pl-k">;</span>
srs_log_file        ./objs/srs.slave.log<span class="pl-k">;</span>
vhost __defaultVhost__ {
}</pre></div>

<p><strong>第六步，启动备SRS，主SRS将流转发到备SRS。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/forward.slave.conf</pre></div>

<p>注意：启动srs后查看下srs是否启动成功，错误可以查看日志。</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ sudo netstat -anp<span class="pl-k">|</span>grep srs
tcp        0      0 0.0.0.0:1935                0.0.0.0:<span class="pl-k">*</span>                   LISTEN      7826/srs            
tcp        0      0 0.0.0.0:19350               0.0.0.0:<span class="pl-k">*</span>                   LISTEN      7834/srs</pre></div>

<p><strong>第七步，启动推流编码器。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<p>使用FFMPEG命令推流：</p>

<div class="highlight highlight-source-shell"><pre>    <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
        ./objs/ffmpeg/bin/ffmpeg -re -i ./doc/source.200kbps.768x320.flv \
        -vcodec copy -acodec copy \
        -f flv -y rtmp://192.168.1.170/live/livestream<span class="pl-k">;</span> \
        sleep 1<span class="pl-k">;</span> \
    <span class="pl-k">done</span></pre></div>

<p>或使用FMLE推流：</p>

<div class="highlight highlight-source-shell"><pre>FMS URL: rtmp://192.168.1.170/live
Stream: livestream</pre></div>

<p>涉及的流包括：</p>

<ul>
<li>编码器推送的流：rtmp://192.168.1.170/live/livestream</li>
<li>主SRS转发的流：rtmp://192.168.1.170:19350/live/livestream</li>
<li>观看主SRS的流：rtmp://192.168.1.170/live/livestream</li>
<li>观看备SRS的流：rtmp://192.168.1.170:19350/live/livestream</li>
</ul>

<p><strong>第八步，观看主SRS的RTMP流。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p><strong>第九步，观看备SRS的RTMP流。</strong>详细参考<a href="v1_CN_Forward">Forward</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170:19350/live/livestream</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=19350">srs-player-19350</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>