<h1>
<a id="user-content-srs-http-flv集群部署实例" class="anchor" href="#srs-http-flv%E9%9B%86%E7%BE%A4%E9%83%A8%E7%BD%B2%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS-HTTP-FLV集群部署实例</h1>

<p>SRS支持HTTP FLV直播流集群分发，详细参考<a href="v2_CN_DeliveryHttpStream#about-http-flv">HTTP FLV</a></p>

<p>SRS的HTTP FLV边缘只能使用单进程，如何做到多进程呢？可以使用HTTP反向代理，SRS提供了go-sharp，支持根据SRS边缘的负载均衡以及心跳检测。参考：<a href="https://github.com/simple-rtmp-server/go-sharp">go-sharp</a></p>

<p>本例子部署了三个SRS，侦听不同的端口（实际可以部署到不同的机器，侦听同一个端口），一个作为Origin源站，两个作为Edge边缘。推RTMP流到源站或者边缘后，可以通过任何Edge观看，和RTMP的效果一样，集群的延迟在0.8-3秒。</p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考<a href="v2_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all \
    --with-hls --with-ssl --with-http-server \
    --with-http-api <span class="pl-k">&amp;&amp;</span> 
make</pre></div>

<p><strong>第三步，编写SRS源站配置文件。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<p>将以下内容保存为文件，譬如<code>conf/http.flv.live.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/http.flv.live.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
http_server {
    enabled         on<span class="pl-k">;</span>
    listen          8080<span class="pl-k">;</span>
    dir             ./objs/nginx/html<span class="pl-k">;</span>
}
vhost __defaultVhost__ {
    http_remux {
        enabled     on<span class="pl-k">;</span>
        mount       [vhost]/[app]/[stream].flv<span class="pl-k">;</span>
        hstrs       on<span class="pl-k">;</span>
    }
}</pre></div>

<p><strong>第四步，编写SRS边缘配置文件。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<p>将以下内容保存为文件，譬如<code>conf/http.flv.live.edge1.conf</code>和<code>conf/http.flv.live.edge2.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/http.flv.live.edge1.conf</span>
listen              19351<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
pid                 objs/srs.flv.19351.pid<span class="pl-k">;</span>
srs_log_file        objs/srs.flv.19351.log<span class="pl-k">;</span>
http_server {
    enabled         on<span class="pl-k">;</span>
    listen          8081<span class="pl-k">;</span>
    dir             ./objs/nginx/html<span class="pl-k">;</span>
}
vhost __defaultVhost__ {
    mode remote<span class="pl-k">;</span>
    origin 127.0.0.1<span class="pl-k">;</span>
    http_remux {
        enabled     on<span class="pl-k">;</span>
        mount       [vhost]/[app]/[stream].flv<span class="pl-k">;</span>
        hstrs       on<span class="pl-k">;</span>
    }
}</pre></div>

<p><strong>第五步，启动SRS。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/http.flv.live.conf <span class="pl-k">&amp;&amp;</span>
./objs/srs -c conf/http.flv.live.edge1.conf <span class="pl-k">&amp;&amp;</span>
./objs/srs -c conf/http.flv.live.edg2.conf</pre></div>

<p><strong>第六步，启动推流编码器。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<p>使用FFMPEG命令推流：</p>

<div class="highlight highlight-source-shell"><pre>    <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
        ./objs/ffmpeg/bin/ffmpeg -re -i ./doc/source.200kbps.768x320.flv \
        -vcodec copy -acodec copy \
        -f flv -y rtmp://192.168.1.170/live/livestream<span class="pl-k">;</span> \
        sleep 1<span class="pl-k">;</span> \
    <span class="pl-k">done</span></pre></div>

<p>或使用支持FMLE推流：</p>

<div class="highlight highlight-source-shell"><pre>FMS URL: rtmp://192.168.1.170/live
Stream: livestream</pre></div>

<p>源站，生成的流地址为：</p>

<ul>
<li>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code>
</li>
<li>HTTP FLV: <code>http://192.168.1.170:8080/live/livestream.flv</code>
</li>
</ul>

<p>边缘1，生成的流地址为：</p>

<ul>
<li>RTMP流地址为：<code>rtmp://192.168.1.170:19351/live/livestream</code>
</li>
<li>HTTP FLV: <code>http://192.168.1.170:8081/live/livestream.flv</code>
</li>
</ul>

<p>边缘2，生成的流地址为：</p>

<ul>
<li>RTMP流地址为：<code>rtmp://192.168.1.170:19352/live/livestream</code>
</li>
<li>HTTP FLV: <code>http://192.168.1.170:8082/live/livestream.flv</code>
</li>
</ul>

<p><strong>第七步，观看RTMP流。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<p>源站RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>边缘1的RTMP流地址为：<code>rtmp://192.168.1.170:19351/live/livestream</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=19351">srs-player-19351</a></p>

<p>边缘2的RTMP流地址为：<code>rtmp://192.168.1.170:19352/live/livestream</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=19352">srs-player-19352</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p><strong>第八步，观看HTTP流。</strong>详细参考<a href="v2_CN_DeliveryHttpStream">HTTP FLV</a></p>

<p>源站HTTP FLV流地址为： <code>http://192.168.1.170:8080/live/livestream.flv</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://www.ossrs.net/players/jwplayer6.html?vhost=192.168.1.170&amp;stream=livestream.flv&amp;server=192.168.1.170&amp;port=1935&amp;hls_autostart=true">jwplayer-flv</a></p>

<p>边缘1的HTTP FLV流地址为： <code>http://192.168.1.170:8081/live/livestream.flv</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://www.ossrs.net/players/jwplayer6.html?vhost=192.168.1.170&amp;stream=livestream.flv&amp;server=192.168.1.170&amp;port=1935&amp;hls_port=8081&amp;hls_autostart=true">jwplayer-flv-8081</a></p>

<p>边缘2的HTTP FLV流地址为： <code>http://192.168.1.170:8082/live/livestream.flv</code>，可以使用VLC观看，或者使用在线SRS播放器播放：<a href="http://www.ossrs.net/players/jwplayer6.html?vhost=192.168.1.170&amp;stream=livestream.flv&amp;server=192.168.1.170&amp;port=1935&amp;hls_port=8082&amp;hls_autostart=true">jwplayer-flv-8081</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>