<h1>
<a id="user-content-rtmp低延时配置" class="anchor" href="#rtmp%E4%BD%8E%E5%BB%B6%E6%97%B6%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RTMP低延时配置</h1>

<p>配置SRS为Realtime模式，使用RTMP可以将延迟降低到0.8-3秒，可以应用到对实时性要求不苛刻的地方，譬如视频会议（其实视频会议，以及人类在开会的时候，正常时候是会有人讲，有人在听在想，然后换别人讲，其实1秒左右延迟没有问题的，除非要吵架，就需要0.3秒左右的延迟）。</p>

<p>配置最低延迟的服务器详细信息可以参考：<a href="v2_CN_LowLatency">LowLatency</a>，本文举例说明部署的实例步骤。</p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考<a href="v2_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all --with-ssl <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，编写SRS配置文件。</strong>详细参考<a href="v2_CN_LowLatency">LowLatency</a></p>

<p>将以下内容保存为文件，譬如<code>conf/realtime.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/realtime.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
vhost __defaultVhost__ {
    gop_cache       off<span class="pl-k">;</span>
    queue_length    10<span class="pl-k">;</span>
    min_latency     on<span class="pl-k">;</span>
    mr {
        enabled     off<span class="pl-k">;</span>
    }
    mw_latency      100<span class="pl-k">;</span>
    tcp_nodelay     on<span class="pl-k">;</span>
}</pre></div>

<p><strong>第四步，启动SRS。</strong>详细参考<a href="v2_CN_LowLatency">LowLatency</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/realtime.conf</pre></div>

<p><strong>第五步，启动推流编码器。</strong>详细参考<a href="v2_CN_LowLatency">LowLatency</a></p>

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

<p>备注：测量延迟，可以使用FMLE推流时，将智能手机的秒表功能打开，用FMLE摄像头对着秒表，然后对比FMLE的摄像头的图像，和服务器分发的头像的延迟，就知道精确的延迟多大。参考：<a href="http://blog.csdn.net/win_lin/article/details/12615591">延迟的测量</a>，如下图所示：
<img src="https://camo.githubusercontent.com/791b11b32302d7c68fde24505e0926c06e7fc29d/687474703a2f2f696d672e626c6f672e6373646e2e6e65742f32303133313031313133343932323138373f77617465726d61726b2f322f746578742f6148523063446f764c324a736232637559334e6b626935755a58517664326c7562476c75646d6c772f666f6e742f3561364c354c32542f666f6e7473697a652f3430302f66696c6c2f49304a42516b46434d413d3d2f646973736f6c76652f37302f677261766974792f536f75746845617374" alt="latency" data-canonical-src="http://img.blog.csdn.net/20131011134922187?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvd2lubGludmlw/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast"></p>

<p><strong>第六步，观看RTMP流。</strong>详细参考<a href="v2_CN_LowLatency">LowLatency</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code></p>

<p>注意：不要使用VLC观看，<strong>VLC的延迟会很大</strong>，虽然VLC能看到流。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream">http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=<strong>defaultVhost</strong>&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>